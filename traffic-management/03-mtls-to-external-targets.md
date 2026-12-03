# Calling an external mTLS server through an egress gateway

The app speaks plain HTTP. The server outside the mesh demands mTLS (a client certificate). The app does not change: **the egress gateway does the mTLS.**

![Only the gateway holds the client certificate](/images/egress-gateway-flow.svg)

The sidecar of the app just forwards the HTTP request to the egress gateway. The gateway is Envoy too, and it is the one that connects to the server. So **only the gateway** needs the client certificate. The apps never see one.

Why a gateway and not the sidecar? One place holds the certificate, and one exit has to be opened in the firewall. (Without a gateway, every sidecar that calls the server needs the certificate mounted.)

The mesh's own certificates do not help here. The external server does not trust the mesh CA. You need a client certificate signed by the **server's** CA.

## What you need

| What | Where |
|---|---|
| `tls.crt` + `tls.key`: client certificate and key, and `ca.crt`: the CA of the **server** | Secret in the namespace of the egress gateway |
| `Gateway` | the egress gateway accepts HTTP for the server's host |
| `VirtualService` | app traffic goes to the gateway, gateway traffic goes to the server |
| `DestinationRule` with `tls.mode: MUTUAL` | the gateway uses the certificate from the Secret |
| `ServiceEntry` | declares the external host |

## Before you start: the egress gateway must be running

Everything below assumes an egress gateway pod in the namespace `istio-egress`. Our lab only has an ingress gateway, so install the egress gateway first. It is the same Helm chart as the ingress gateway, installed a second time:

```bash
kubectl create namespace istio-egress
kubectl label namespace istio-egress istio-injection=enabled

helm install istio-egressgateway istio/gateway -n istio-egress \
  --version 1.29.9 \
  --set labels.istio=egressgateway \
  --set service.type=ClusterIP
```

- Use the **same version** as your `istiod` (here 1.29.9).
- `labels.istio=egressgateway` is what the `Gateway` object below selects (`istio: egressgateway`).
- `service.type=ClusterIP`: the gateway is only used from inside the cluster, so it needs no external address.
- The chart also creates the `Role` and `RoleBinding` that let the gateway read Secrets in its namespace.

Check that it runs:

```bash
kubectl get deploy,svc,role -n istio-egress
```

You should see the deployment `istio-egressgateway` with `1/1` ready.

## 0. Get the client certificate

In real life the **owner of the server** signs your client certificate with their CA. You create the key and a certificate request (CSR) and send only the CSR. The private key never leaves you.

```bash
# 1. Key and certificate request. The CN is the name the server will see.
openssl req -newkey rsa:2048 -nodes \
  -subj "/O=MyCompany/CN=my-app" \
  -keyout client.key -out client.csr

# 2. Send client.csr to the server owner.
#    You get back client.crt (signed by their CA) and their ca.crt.

# 3. Check what you got
openssl x509 -in client.crt -noout -subject -issuer -dates -ext extendedKeyUsage
```

The certificate must allow `clientAuth` and must not be expired. `ca.crt` is the CA that signed the **server's** certificate. Envoy uses it to check the server.

### For a test: be your own CA

If you have no real server, create your own CA and sign everything yourself:

```bash
# CA
openssl req -x509 -newkey rsa:2048 -nodes -days 30 \
  -subj "/O=Training/CN=Training CA" \
  -keyout ca.key -out ca.crt

# Server certificate (the host name must be in the SAN)
openssl req -newkey rsa:2048 -nodes \
  -subj "/CN=server.example.com" \
  -keyout server.key -out server.csr
openssl x509 -req -in server.csr -days 30 \
  -CA ca.crt -CAkey ca.key -CAcreateserial \
  -extfile <(printf "subjectAltName=DNS:server.example.com\nextendedKeyUsage=serverAuth") \
  -out server.crt

# Client certificate: sign the CSR from above with the same CA
openssl x509 -req -in client.csr -days 30 \
  -CA ca.crt -CAkey ca.key -CAcreateserial \
  -extfile <(printf "extendedKeyUsage=clientAuth") \
  -out client.crt

# Check
openssl verify -CAfile ca.crt server.crt client.crt
```

The server gets `server.crt`, `server.key` and `ca.crt` (to check clients). The gateway gets `client.crt`, `client.key` and `ca.crt` (to check the server). With cert-manager the same can be done with `Certificate` objects, see [Client certificates at the ingress gateway](../ingress-gateway/03-mtls-with-the-ingress-gateway.md).

## 1. Secret in the namespace of the gateway

```bash
kubectl create -n istio-egress secret generic server-mtls \
  --from-file=tls.crt=client.crt \
  --from-file=tls.key=client.key \
  --from-file=ca.crt=ca.crt
```

The gateway must be allowed to **read Secrets** in its namespace. The Helm chart creates the needed `Role` and `RoleBinding` (see above). Create the Secret **after** the gateway is installed. If you built the gateway by hand, add the `Role` yourself, before the gateway starts.

## 2. The objects

```yaml
apiVersion: networking.istio.io/v1
kind: ServiceEntry
metadata:
  name: server-example-com
  namespace: istio-egress
spec:
  hosts: [server.example.com]
  location: MESH_EXTERNAL
  resolution: DNS
  ports:
  - {number: 80, name: http, protocol: HTTP, targetPort: 443}
---
apiVersion: networking.istio.io/v1
kind: Gateway
metadata:
  name: egress-gw
  namespace: istio-egress
spec:
  selector:
    istio: egressgateway
  servers:
  - port: {number: 80, name: http, protocol: HTTP}
    hosts: [server.example.com]
---
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: server-via-egress
  namespace: istio-egress
spec:
  hosts: [server.example.com]
  gateways: [mesh, egress-gw]
  http:
  - match:
    - gateways: [mesh]
      port: 80
    route:
    - destination:
        host: istio-egressgateway.istio-egress.svc.cluster.local
        port: {number: 80}
  - match:
    - gateways: [egress-gw]
      port: 80
    route:
    - destination:
        host: server.example.com
        port: {number: 80}
---
apiVersion: networking.istio.io/v1
kind: DestinationRule
metadata:
  name: server-example-com
  namespace: istio-egress
spec:
  host: server.example.com
  trafficPolicy:
    portLevelSettings:
    - port:
        number: 80
      tls:
        mode: MUTUAL
        credentialName: server-mtls
        sni: server.example.com
        subjectAltNames: [server.example.com]   # check the host name in the server certificate
```

![The two rules of the VirtualService](/images/egress-virtualservice-rules.svg)

The VirtualService has two rules, one for each station:

- **From the mesh** (the app's sidecar): send it to the egress gateway.
- **At the gateway**: send it on to the external host. There the `DestinationRule` turns it into mTLS on port 443.

The app calls `http://server.example.com/` (port 80) and changes nothing.

## Does the gateway check the server?

Envoy checks the server's certificate in two ways:

- **The CA:** the certificate must be signed by the CA in `ca.crt`. With a wrong CA the connection is refused (`upstream connect error`).
- **The host name:** the name in the certificate must match. This is what `subjectAltNames` in the `DestinationRule` is for.

Without `subjectAltNames` the host name is **not** checked as long as `sni` is set. We gave the server a certificate for `wrong.example.com` (signed by the right CA), and the gateway still connected to `server.example.com`. (In the Istio code, `setAutoSniAndAutoSanValidation` in `pilot/pkg/networking/core/cluster_tls.go`, Envoy only checks the name automatically when you set **no** `sni` and **no** `subjectAltNames`.)

What we tested with a wrong-name server certificate and a correct one:

| `DestinationRule` | Server certificate for `wrong.example.com` | Server certificate for `server.example.com` |
|---|---|---|
| `sni` set, no `subjectAltNames` | accepted (name not checked) | works |
| `sni` + `subjectAltNames: [server.example.com]` (the YAML above) | **refused** | works |
| no `sni`, no `subjectAltNames` | **refused** | works |

Use `subjectAltNames`, as in the YAML above. It makes the check explicit.

## Things to know

- **`MUTUAL`, not `ISTIO_MUTUAL`.** `ISTIO_MUTUAL` uses the mesh's own certificates (traffic inside the mesh). For an external server with its own CA it is `MUTUAL`.
- **The app must use `http://`.** If it already speaks `https://`, Envoy cannot add TLS on top.
- **`credentialName` works on the gateway**, so no files and no pod annotations are needed.
- **Check the gateway has the certificate:** `istioctl proxy-config secret -n istio-egress deploy/istio-egressgateway` shows `kubernetes://server-mtls` as `ACTIVE`.
- **`TLS error: Secret is not supplied by SDS`** means the secret is `WARMING`: it is in the wrong namespace, or the gateway tried to read it before it was allowed to. In our test a `kubectl rollout restart` of the gateway fixed the second case.
- **The host must resolve.** The gateway looks up `server.example.com` in DNS. If the name is not in DNS (for example in a test), the request fails with `no healthy upstream`. For a test, add `endpoints: [{address: <ip or name of the server>}]` to the `ServiceEntry`.
- **`istioctl analyze` warns** `IST0129 ... MUTUAL but no caCertificates are set`. On a gateway with `credentialName` you can ignore it: the CA comes from `ca.crt` in the Secret, and the connection works.
- **Rotation needs no restart.** Update the Secret and the gateway picks it up within seconds. Only **new** connections use the new certificate. A connection that stays open keeps the old one.
- **The gateway does not force the traffic through it.** A pod can still call the server directly if the network allows it. A `NetworkPolicy` that allows outgoing traffic only from the gateway closes this. We did not test that.
- **Without the `DestinationRule`**, the server answers `400 The plain HTTP request was sent to HTTPS port`. With `SIMPLE` instead of `MUTUAL` it answers `400 No required SSL certificate was sent`.

All of this was tested in our lab (Istio 1.29.9) with a test server (nginx with `ssl_verify_client on`). The YAML on this page was applied exactly as shown.
