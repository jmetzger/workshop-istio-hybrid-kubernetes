# Client certificates at the Istio ingress gateway (mTLS)

A client has a certificate and wants to connect to the Istio ingress gateway with it. What do you need?

## The idea in one sentence

With normal HTTPS only the **server** shows an ID. With **mTLS** (mutual TLS) the **client** shows an ID too. The gateway only lets in clients whose ID it accepts.

![Plain TLS vs. mTLS](/images/mtls-ingress-idea.svg)

Think of an office building with an access card. Without a valid card you do not even get to the reception desk.

## The three certificates

You need three things. The important part: **the CA signs both certificates.**

![The three certificates](/images/mtls-ingress-certificates.svg)

| What | Purpose | Who has it |
|---|---|---|
| **CA** (`ca.crt` + `ca.key`) | Signs certificates. It is the "stamp". | `ca.key` stays secret. The gateway gets `ca.crt`. |
| **Server certificate** | Proves: "I am `app.example.com`". | The gateway (as a Kubernetes Secret) |
| **Client certificate** | Proves: "I am `client1`". | The client |

Rules of thumb:

- A `.crt` is public. You may hand it out.
- A `.key` is secret. It never leaves its owner.
- The **CA** is like a notary. The gateway trusts the notary, so everything the notary signed is trusted.

## What happens when the connection starts

![The handshake](/images/mtls-ingress-handshake.svg)

1. The client contacts the gateway and names the host.
2. The gateway shows its server certificate and asks for the client's certificate. The client checks the signature and the name.
3. The client sends its certificate and proves with its `client.key` that the certificate is really its own. The gateway checks it against `ca.crt`.
4. If everything fits, the encrypted HTTP request goes through. If not, the connection breaks **before** the app sees anything.

## How it fits together in Kubernetes

![Secret, Gateway, VirtualService](/images/mtls-ingress-objects.svg)

The gateway reads the certificates from a Secret. The `Gateway` points to it with `credentialName`. The `VirtualService` then routes to the app.

## Step 1: Create the certificates (openssl, for tests and training)

```bash
# CA
openssl req -x509 -newkey rsa:4096 -nodes -days 365 \
  -subj "/O=Training/CN=Training CA" \
  -keyout ca.key -out ca.crt

# Server certificate (the host name must be in the SAN)
openssl req -newkey rsa:2048 -nodes \
  -subj "/CN=app.example.com" \
  -keyout server.key -out server.csr

openssl x509 -req -in server.csr -days 365 \
  -CA ca.crt -CAkey ca.key -CAcreateserial \
  -extfile <(printf "subjectAltName=DNS:app.example.com\nextendedKeyUsage=serverAuth") \
  -out server.crt

# Client certificate
openssl req -newkey rsa:2048 -nodes \
  -subj "/O=Training/CN=client1" \
  -keyout client.key -out client.csr

openssl x509 -req -in client.csr -days 365 \
  -CA ca.crt -CAkey ca.key -CAcreateserial \
  -extfile <(printf "extendedKeyUsage=clientAuth") \
  -out client.crt
```

Check:

```bash
openssl verify -CAfile ca.crt server.crt client.crt
```

## Step 2: Create the Secret

The Secret must be in the **namespace of the ingress gateway pod**. In our lab that is `istio-ingress`.

```bash
kubectl create -n istio-ingress secret generic mtls-credential \
  --from-file=tls.key=server.key \
  --from-file=tls.crt=server.crt \
  --from-file=ca.crt=ca.crt
```

Here `ca.crt` is the CA that signed the **client** certificates.

## Step 3: Gateway and VirtualService

```yaml
apiVersion: networking.istio.io/v1
kind: Gateway
metadata:
  name: mtls-gateway
spec:
  selector:
    istio: ingressgateway
  servers:
  - port:
      number: 443
      name: https
      protocol: HTTPS
    hosts:
    - "app.example.com"
    tls:
      mode: MUTUAL                  # a client certificate is required
      credentialName: mtls-credential
---
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: app
spec:
  hosts: ["app.example.com"]
  gateways: ["mtls-gateway"]
  http:
  - route:
    - destination:
        host: app
        port:
          number: 80
```

## Step 4: Test

```bash
# With a client certificate: works
curl --cacert ca.crt \
     --cert client.crt --key client.key \
     --resolve "app.example.com:443:[$GATEWAY]" \
     https://app.example.com/

# Without a client certificate: the handshake fails (that is the point)
curl --cacert ca.crt \
     --resolve "app.example.com:443:[$GATEWAY]" \
     https://app.example.com/
```

`$GATEWAY` is the IPv6 address of the ingress gateway (see [exercise 1](01-expose-bookinfo-over-ipv6.md)).

Tested in the lab (Istio 1.29.9, IPv6 only, openssl certificates, Bookinfo `productpage` behind the gateway):

| Case | Result |
|---|---|
| No client certificate | The handshake fails: `tlsv13 alert certificate required` |
| Certificate from a different CA | The handshake fails: `tlsv1 alert unknown ca` |
| Valid certificate from the client CA | `HTTP 200` |

The cert-manager variant below was not tested.

## With cert-manager instead of openssl

In production, cert-manager issues the certificates and renews them. It also puts `ca.crt` into the Secret.

```yaml
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata: { name: selfsigned }
spec: { selfSigned: {} }
---
apiVersion: cert-manager.io/v1
kind: Certificate
metadata: { name: client-ca, namespace: cert-manager }
spec:
  isCA: true
  commonName: Client CA
  secretName: client-ca
  privateKey: { algorithm: ECDSA, size: 256 }
  issuerRef: { name: selfsigned, kind: ClusterIssuer }
---
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata: { name: client-ca-issuer }
spec:
  ca: { secretName: client-ca }
---
# Server certificate for the gateway
apiVersion: cert-manager.io/v1
kind: Certificate
metadata: { name: ingress-mtls, namespace: istio-ingress }
spec:
  secretName: mtls-credential
  dnsNames: ["app.example.com"]
  usages: [server auth]
  issuerRef: { name: client-ca-issuer, kind: ClusterIssuer }
---
# Client certificate
apiVersion: cert-manager.io/v1
kind: Certificate
metadata: { name: client1, namespace: default }
spec:
  secretName: client1-cert
  commonName: client1
  usages: [client auth]
  issuerRef: { name: client-ca-issuer, kind: ClusterIssuer }
```

The client certificate and key are then in the Secret `client1-cert` (keys `tls.crt` and `tls.key`). Export them into `client.crt` and `client.key` to use them with `curl`.

## The client already has a certificate (for example from a company CA)

Then you do **not** create a client certificate. Put only the **CA of the client** (with all intermediate certificates) into the `ca.crt` of the Secret. The server certificate may come from a completely different CA, for example Let's Encrypt.

You can also separate the server CA from the client CA with two Secrets:

- `mtls-credential` with `tls.crt` and `tls.key` (server)
- `mtls-credential-cacert` with only `ca.crt` (clients)

The gateway keeps `credentialName: mtls-credential`. Istio finds the `-cacert` Secret by its name.

## Who gets in? Any valid certificate, or only certain clients?

The gateway only checks: did my CA sign this certificate, and is it still valid? **Every** client with a certificate from this CA gets through.

If only `client1` may pass, you need an extra rule in the app or in an `AuthorizationPolicy`. For this the gateway can pass the client certificate on in the header `X-Forwarded-Client-Cert` (XFCC), which holds the subject and the certificate. With a separate CA for each group of clients you often do not need such rules at all.

## If it does not work

| Symptom | Cause |
|---|---|
| Handshake error although the client has a certificate | Secret in the wrong namespace, `ca.crt` missing, or it belongs to the wrong CA |
| `unknown ca` | The client certificate was not signed by the CA in `ca.crt` |
| `certificate verify failed` at the client | The server certificate does not have the host name in its SAN, or the CA is missing at the client (`--cacert`) |
| Intermediate certificate missing | Incomplete chain. Intermediate CAs belong into `ca.crt` (gateway) and into `client.crt` (client). |
| Certificate expired | `openssl x509 -in client.crt -noout -dates` |
| Connection works but HTTP 404 | The host in the `Gateway` and in the `VirtualService` differ |

Useful commands:

```bash
openssl x509 -in client.crt -noout -subject -issuer -dates -ext extendedKeyUsage
istioctl proxy-config secret -n istio-ingress deploy/istio-ingressgateway
kubectl logs -n istio-ingress deploy/istio-ingressgateway
```

## Do not mix it up with

- **mTLS at the ingress** (this page): the **external client** identifies itself with a certificate.
- **mTLS inside the mesh** (`PeerAuthentication`): pods talk to each other encrypted. See [mTLS between workloads](../security/01-mtls-permissive-and-strict.md). The client needs no certificate for that.
- **JWT / OIDC**: the client identifies itself with a token. See [OpenID Connect at the ingress gateway](02-oidc-with-the-ingress-gateway.md).
