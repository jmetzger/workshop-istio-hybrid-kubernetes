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

## 1. Secret in the namespace of the gateway

```bash
kubectl create -n istio-egress secret generic server-mtls \
  --from-file=tls.crt=client.crt \
  --from-file=tls.key=client.key \
  --from-file=ca.crt=ca.crt
```

The gateway must be allowed to **read Secrets** in its namespace. The Helm chart `istio/gateway` creates the needed `Role` and `RoleBinding`. If you built the gateway by hand, add them yourself.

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
```

The VirtualService has two rules:

- **From the mesh** (the app's sidecar): send it to the egress gateway.
- **At the gateway**: send it on to the external host. There the `DestinationRule` turns it into mTLS on port 443.

The app calls `http://server.example.com/` (port 80) and changes nothing.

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
