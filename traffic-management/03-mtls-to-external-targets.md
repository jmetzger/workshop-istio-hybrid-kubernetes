# Calling an external mTLS server from the mesh (TLS origination)

An app in the cluster speaks plain HTTP. The server outside the mesh only accepts mTLS (it wants a client certificate). How do you connect the two without changing the app?

## The idea in one sentence

The **sidecar** accepts the plain HTTP request from the app and opens the **mTLS connection** to the server. This is called **TLS origination**.

![TLS origination](/images/egress-mtls-flow.svg)

For the basics of mTLS and the three certificates (CA, server, client) see [Client certificates at the ingress gateway](../ingress-gateway/03-mtls-with-the-ingress-gateway.md). Here the roles are turned around: **your sidecar is the client**.

## Which objects do what

![Which object does what](/images/egress-mtls-objects.svg)

| Object | Job |
|---|---|
| `ServiceEntry` | Tells Istio the external host exists. Port 80 (HTTP) for the app, `targetPort: 443` for the real connection. |
| `DestinationRule` | Says: use `MUTUAL` TLS for this host and which certificate files to use. |
| `Secret` + pod annotations | Bring `client.crt`, `client.key` and the server's `ca.crt` into the sidecar as files. |

You need three files in the sidecar:

| File | Meaning |
|---|---|
| `tls.crt` | The **client certificate**. It proves who *we* are. The server must trust its CA. |
| `tls.key` | The key of that certificate. Stays secret. |
| `ca.crt` | The CA that signed the **server's** certificate. The sidecar uses it to check the server. |

## Exercise (about 15 minutes)

We build a small "external" server **inside** the cluster so that you can test everything. It requires a client certificate, just like the real server. It runs in its own namespace **without** sidecar, so Istio treats it as "outside".

### Step 1: Certificates

```bash
mkdir -p ~/egress-mtls && cd ~/egress-mtls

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

# Client certificate
openssl req -newkey rsa:2048 -nodes \
  -subj "/O=Training/CN=client1" \
  -keyout client.key -out client.csr
openssl x509 -req -in client.csr -days 30 \
  -CA ca.crt -CAkey ca.key -CAcreateserial \
  -extfile <(printf "extendedKeyUsage=clientAuth") \
  -out client.crt
```

### Step 2: The "external" server (nginx with mTLS)

```bash
kubectl create namespace egress-mtls-server

kubectl create -n egress-mtls-server secret generic server-cert \
  --from-file=tls.crt=server.crt \
  --from-file=tls.key=server.key \
  --from-file=ca.crt=ca.crt

cat <<'EOF' | kubectl apply -n egress-mtls-server -f -
apiVersion: v1
kind: ConfigMap
metadata:
  name: nginx-conf
data:
  default.conf: |
    server {
      listen [::]:443 ssl;
      ssl_certificate /certs/tls.crt;
      ssl_certificate_key /certs/tls.key;
      ssl_client_certificate /certs/ca.crt;
      ssl_verify_client on;
      location / {
        return 200 "hello, client certificate: $ssl_client_s_dn\n";
      }
    }
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: mtls-server
spec:
  replicas: 1
  selector:
    matchLabels: {app: mtls-server}
  template:
    metadata:
      labels: {app: mtls-server}
    spec:
      containers:
      - name: nginx
        image: nginx:1.27
        volumeMounts:
        - {name: conf, mountPath: /etc/nginx/conf.d}
        - {name: certs, mountPath: /certs}
      volumes:
      - name: conf
        configMap: {name: nginx-conf}
      - name: certs
        secret: {secretName: server-cert}
---
apiVersion: v1
kind: Service
metadata:
  name: mtls-server
spec:
  selector: {app: mtls-server}
  ports:
  - {port: 443, targetPort: 443}
EOF

kubectl rollout status -n egress-mtls-server deploy/mtls-server
```

(`listen [::]:443` because our lab is IPv6-only.)

### Step 3: The client pod with the certificates in the sidecar

The Secret goes into the namespace of the **client**. The two annotations mount it into the sidecar (not into the app container).

```bash
kubectl create namespace egress-mtls-client
kubectl label namespace egress-mtls-client istio-injection=enabled

kubectl create -n egress-mtls-client secret generic server-mtls \
  --from-file=tls.crt=client.crt \
  --from-file=tls.key=client.key \
  --from-file=ca.crt=ca.crt

cat <<'EOF' | kubectl apply -n egress-mtls-client -f -
apiVersion: v1
kind: Pod
metadata:
  name: client
  annotations:
    sidecar.istio.io/userVolume: '[{"name":"server-mtls","secret":{"secretName":"server-mtls"}}]'
    sidecar.istio.io/userVolumeMount: '[{"name":"server-mtls","mountPath":"/etc/server-mtls","readOnly":true}]'
spec:
  containers:
  - name: client
    image: curlimages/curl:8.11.1
    command: ["sleep", "3600"]
EOF

kubectl wait -n egress-mtls-client pod/client --for=condition=Ready
```

### Step 4: ServiceEntry

```bash
cat <<'EOF' | kubectl apply -n egress-mtls-client -f -
apiVersion: networking.istio.io/v1
kind: ServiceEntry
metadata:
  name: server-example-com
spec:
  hosts: [server.example.com]
  location: MESH_EXTERNAL
  resolution: DNS
  ports:
  - {number: 80, name: http, protocol: HTTP, targetPort: 443}
  endpoints:
  - address: mtls-server.egress-mtls-server.svc.cluster.local
EOF
```

With a real server you do not need `endpoints`. Istio then resolves `server.example.com` with DNS. We need it here because the name `server.example.com` does not exist in DNS.

### Step 5: First try, without the DestinationRule

For the test we map the name to the service IP (a real name would be in DNS):

```bash
IP=$(kubectl get svc -n egress-mtls-server mtls-server -o jsonpath='{.spec.clusterIP}')

kubectl exec -n egress-mtls-client client -c client -- \
  curl -s --resolve server.example.com:80:[$IP] http://server.example.com/
```

Expected: the server complains.

```
<title>400 The plain HTTP request was sent to HTTPS port</title>
```

The sidecar already sends the request to port 443, but still as plain HTTP.

### Step 6: DestinationRule with MUTUAL

```bash
cat <<'EOF' | kubectl apply -n egress-mtls-client -f -
apiVersion: networking.istio.io/v1
kind: DestinationRule
metadata:
  name: server-example-com
spec:
  host: server.example.com
  trafficPolicy:
    portLevelSettings:
    - port:
        number: 80
      tls:
        mode: MUTUAL
        clientCertificate: /etc/server-mtls/tls.crt
        privateKey: /etc/server-mtls/tls.key
        caCertificates: /etc/server-mtls/ca.crt
        sni: server.example.com
EOF

sleep 5

kubectl exec -n egress-mtls-client client -c client -- \
  curl -s --resolve server.example.com:80:[$IP] http://server.example.com/
```

Expected:

```
hello, client certificate: CN=client1,O=Training
```

The app still used `http://` and port 80. The server saw our client certificate.

If you get the 400 error again, wait a few seconds and repeat. The configuration needs a moment to arrive in the sidecar.

### Step 7: What happens with `SIMPLE` instead of `MUTUAL`?

`SIMPLE` is normal TLS: the sidecar checks the server, but sends **no** client certificate.

```bash
cat <<'EOF' | kubectl apply -n egress-mtls-client -f -
apiVersion: networking.istio.io/v1
kind: DestinationRule
metadata:
  name: server-example-com
spec:
  host: server.example.com
  trafficPolicy:
    portLevelSettings:
    - port:
        number: 80
      tls:
        mode: SIMPLE
        caCertificates: /etc/server-mtls/ca.crt
        sni: server.example.com
EOF

sleep 5

kubectl exec -n egress-mtls-client client -c client -- \
  curl -s --resolve server.example.com:80:[$IP] http://server.example.com/
```

Expected:

```
<title>400 No required SSL certificate was sent</title>
```

TLS works, but the server wants a client certificate. Now apply the `DestinationRule` of Step 6 again (mode `MUTUAL`) and check that you get the `hello` answer back.

### Step 8: Rotate the client certificate (no pod restart)

Client certificates expire. What happens when you replace one? We make a second client certificate with another name (`client2`) and put it into the Secret:

```bash
openssl req -newkey rsa:2048 -nodes \
  -subj "/O=Training/CN=client2" \
  -keyout client2.key -out client2.csr
openssl x509 -req -in client2.csr -days 30 \
  -CA ca.crt -CAkey ca.key -CAcreateserial \
  -extfile <(printf "extendedKeyUsage=clientAuth") \
  -out client2.crt

kubectl create -n egress-mtls-client secret generic server-mtls \
  --from-file=tls.crt=client2.crt \
  --from-file=tls.key=client2.key \
  --from-file=ca.crt=ca.crt \
  --dry-run=client -o yaml | kubectl apply -f -
```

Now **wait 150 seconds and send no requests**. Then:

```bash
kubectl exec -n egress-mtls-client client -c client -- \
  curl -s --resolve server.example.com:80:[$IP] http://server.example.com/
```

Expected:

```
hello, client certificate: CN=client2,O=Training
```

The pod was **not** restarted. Look at what the sidecar did:

```bash
kubectl logs -n egress-mtls-client client -c istio-proxy | grep "file certificate"
```

You see lines like `event for file certificate /etc/server-mtls/ca.crt : CHMOD, pushing to proxy`. The sidecar watches the files and loads the new certificate.

Why the wait, and why no requests? Two delays add up:

1. Kubernetes updates the files of a mounted Secret only after some time (about a minute in our test).
2. The sidecar keeps its connection to the server open (keep-alive). The new certificate is only used for **new** connections. In our test we sent a request every 10 seconds for 5 minutes and still got `client1`, because the same connection stayed open. After an idle pause the server closed it and the next request used `client2`.

So a rotation takes effect within a few minutes, and a busy connection can keep the old certificate longer. The server must trust **both** certificates during that time (same CA: no problem).

The cleanup is at the end of the page, after the egress gateway variant (it uses the namespaces from this exercise).

## Things to know

### `MUTUAL` or `ISTIO_MUTUAL`?

| Mode | Certificates | Use for |
|---|---|---|
| `ISTIO_MUTUAL` | The mesh's own workload certificates | Traffic between workloads **inside** the mesh |
| `MUTUAL` | Your own files (`clientCertificate`, `privateKey`, `caCertificates`) | An **external** server with its own CA |

For an external server it is always `MUTUAL`.

### `credentialName` did not work on the sidecar

For a gateway you would write `credentialName: server-mtls` and Istio reads the Secret. In our lab (Istio 1.29.9) this did **not** work for a sidecar: the request still went out as plain HTTP, and `istioctl analyze` warned `TLS mode set to MUTUAL but no caCertificates are set`. That is why this page mounts the Secret as files with the two annotations.

A new client certificate needs no pod restart: update the Secret and the sidecar picks up the new files (see Step 8). It takes a few minutes, though. Plan the rotation **before** the old certificate expires.

### The app must really use `http://`

If the app already calls `https://server.example.com`, the sidecar sees encrypted bytes and cannot add a second TLS layer. In this case use `PASSTHROUGH` (no mesh features on the traffic) or change the app to `http://`.

### The server name

- `sni` sets the name the sidecar sends in the TLS handshake. Many servers choose their certificate by this name. Set it. (In our test the call also worked without `sni`, because our server has only one certificate.)
- The server certificate must have the host name in its SAN, or the sidecar refuses it.

### Sidecar or egress gateway?

With the sidecar variant **every** pod that has the Secret mounted holds the client certificate and connects to the server itself. If you want one central point for all outgoing traffic (one firewall rule, audit, a single place for the client certificate), use an **egress gateway**. See the next section.

## Variant: through an egress gateway

The app (and its sidecar) now has **no** certificate at all. The sidecar sends the plain HTTP request to the egress gateway, and the gateway opens the mTLS connection.

```
App --HTTP--> sidecar --(mesh mTLS)--> egress gateway --mTLS with client cert--> server
```

For a gateway `credentialName` **does** work: the gateway reads the Secret directly from Kubernetes. That is simpler than the files of the sidecar variant. Continue in the same lab (the server and the client pod from the exercise are still there).

### Step 1: The egress gateway

Our lab has only an ingress gateway. We start an egress gateway in its own namespace. The `gateway` injection template makes a gateway pod from a plain Deployment:

```bash
kubectl create namespace istio-egress
kubectl label namespace istio-egress istio-injection=enabled

cat <<'EOF' | kubectl apply -n istio-egress -f -
apiVersion: apps/v1
kind: Deployment
metadata:
  name: istio-egressgateway
spec:
  replicas: 1
  selector:
    matchLabels: {istio: egressgateway}
  template:
    metadata:
      labels:
        istio: egressgateway
        sidecar.istio.io/inject: "true"
      annotations:
        inject.istio.io/templates: gateway
    spec:
      containers:
      - {name: istio-proxy, image: auto}
---
apiVersion: v1
kind: Service
metadata:
  name: istio-egressgateway
spec:
  selector: {istio: egressgateway}
  ports:
  - {name: http2, port: 80, targetPort: 80}
---
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: istio-egressgateway-sds
rules:
- apiGroups: [""]
  resources: [secrets]
  verbs: [get, watch, list]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: istio-egressgateway-sds
roleRef: {apiGroup: rbac.authorization.k8s.io, kind: Role, name: istio-egressgateway-sds}
subjects:
- {kind: ServiceAccount, name: default}
EOF

kubectl rollout status -n istio-egress deploy/istio-egressgateway
```

The `Role` is important: the gateway must be allowed to **read Secrets** in its namespace. (The Helm chart `istio/gateway` creates this Role for you. We built the gateway by hand, so we add it.)

### Step 2: The Secret with the client certificate, in the namespace of the gateway

```bash
kubectl create -n istio-egress secret generic server-mtls \
  --from-file=tls.crt=client.crt \
  --from-file=tls.key=client.key \
  --from-file=ca.crt=ca.crt
```

### Step 3: Gateway, VirtualService, DestinationRule

First remove the sidecar variant from the client namespace, then create the new objects in `istio-egress`:

```bash
kubectl delete -n egress-mtls-client destinationrule,serviceentry --all

cat <<'EOF' | kubectl apply -n istio-egress -f -
apiVersion: networking.istio.io/v1
kind: ServiceEntry
metadata:
  name: server-example-com
spec:
  hosts: [server.example.com]
  location: MESH_EXTERNAL
  resolution: DNS
  ports:
  - {number: 80, name: http, protocol: HTTP, targetPort: 443}
  endpoints:
  - address: mtls-server.egress-mtls-server.svc.cluster.local
---
apiVersion: networking.istio.io/v1
kind: Gateway
metadata:
  name: egress-gw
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
spec:
  host: server.example.com
  trafficPolicy:
    portLevelSettings:
    - port: {number: 80}
      tls:
        mode: MUTUAL
        credentialName: server-mtls
        sni: server.example.com
EOF
```

What each part does:

| Object | Job |
|---|---|
| `Gateway` | The egress gateway accepts plain HTTP for `server.example.com` on port 80 |
| `VirtualService`, first rule | For traffic **from the mesh**: send it to the egress gateway |
| `VirtualService`, second rule | For traffic **at the gateway**: send it on to the external host |
| `DestinationRule` | The gateway uses `MUTUAL` with the client certificate from the Secret `server-mtls` |

### Step 4: Test

```bash
kubectl exec -n egress-mtls-client client -c client -- \
  curl -s --resolve server.example.com:80:[$IP] http://server.example.com/
```

Expected:

```
hello, client certificate: CN=client1,O=Training
```

Check that the gateway really has the certificate:

```bash
istioctl proxy-config secret -n istio-egress deploy/istio-egressgateway
```

You see `kubernetes://server-mtls` (the client certificate) and `kubernetes://server-mtls-cacert` (the CA), both `ACTIVE`.

If the request fails with `TLS error: Secret is not supplied by SDS`, the status of `kubernetes://server-mtls` is `WARMING`. Either the Secret is in the wrong namespace, or the gateway tried to read it before the `Role` existed and did not try again. In our test the second case happened, and `kubectl rollout restart -n istio-egress deploy/istio-egressgateway` fixed it.

### Step 5: Rotate the certificate at the gateway

Same idea as before, but now there is **one** place to update (no matter how many apps call the server). Use `client2.crt` from Step 8 of the exercise:

```bash
kubectl create -n istio-egress secret generic server-mtls \
  --from-file=tls.crt=client2.crt \
  --from-file=tls.key=client2.key \
  --from-file=ca.crt=ca.crt \
  --dry-run=client -o yaml | kubectl apply -f -
```

Wait 100 seconds without sending requests, then call the server again. Expected: `CN=client2`.

The gateway picks up the new Secret within seconds (Istio watches it, no kubelet delay). Our test, with a request every 5 seconds, still showed the old certificate for a while, because the gateway kept its connection to the server open. After an idle pause the next connection used the new certificate. Same rule as for the sidecar: **new** connections get the new certificate.

### What the gateway does not do for you

The gateway is a central exit, but it does not **force** the traffic through it. A pod can still call the server directly, if the network allows it. To really close the other doors, add a `NetworkPolicy` (or firewall rule) that allows outgoing traffic only from the egress gateway. We did not test this.

### Cleanup

```bash
kubectl delete namespace egress-mtls-client egress-mtls-server istio-egress
rm -rf ~/egress-mtls
```

## If it does not work

| Symptom | Cause |
|---|---|
| `400 The plain HTTP request was sent to HTTPS port` | No (or wrong) `DestinationRule`. Check host and port number (the **ServiceEntry port**, here 80). |
| `400 No required SSL certificate was sent` | Mode is `SIMPLE`, or `clientCertificate` is missing |
| `curl: (6) Could not resolve host` | The name is not in DNS. Real name: fix DNS. Test: use `--resolve` as above. |
| `503` with `UF` or `URX` in the sidecar log | Handshake failed: wrong CA, name not in the server's SAN, wrong `sni` |
| `certificate verify failed` | `ca.crt` is not the CA that signed the server's certificate |
| Server says `unknown ca` | The server does not trust the CA of our client certificate |
| Works for some pods only | The pod was started before the annotations/Secret existed. Restart it. |

Useful commands:

```bash
istioctl analyze -n egress-mtls-client
istioctl proxy-config cluster -n egress-mtls-client client --fqdn server.example.com
kubectl logs -n egress-mtls-client client -c istio-proxy
openssl x509 -in client.crt -noout -subject -issuer -dates -ext extendedKeyUsage
```
