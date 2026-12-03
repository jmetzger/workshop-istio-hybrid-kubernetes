# Calling an external mTLS server from the mesh

The app speaks plain HTTP. The server outside the mesh demands mTLS (a client certificate). The app does not change: **the sidecar (Envoy) does the mTLS.**

![The sidecar opens the mTLS connection](/images/egress-mtls-flow.svg)

Envoy is the one connecting to the server, so Envoy is the "client" and needs the client certificate. The app never sees a certificate.

The mesh's own certificates do not help here. The external server does not trust the mesh CA. You need a client certificate signed by the **server's** CA.

## What you need

| What | Where |
|---|---|
| `tls.crt` + `tls.key`: client certificate and key | Secret, mounted into the **sidecar** |
| `ca.crt`: the CA that signed the **server's** certificate | the same Secret |
| `ServiceEntry` | declares the external host |
| `DestinationRule` with `tls.mode: MUTUAL` | tells Envoy to use the certificate |

## 1. Secret and mount into the sidecar

```bash
kubectl create secret generic server-mtls \
  --from-file=tls.crt=client.crt \
  --from-file=tls.key=client.key \
  --from-file=ca.crt=ca.crt
```

Two annotations on the pod mount it into the sidecar (not into the app container):

```yaml
metadata:
  annotations:
    sidecar.istio.io/userVolume: '[{"name":"server-mtls","secret":{"secretName":"server-mtls"}}]'
    sidecar.istio.io/userVolumeMount: '[{"name":"server-mtls","mountPath":"/etc/server-mtls","readOnly":true}]'
```

## 2. ServiceEntry and DestinationRule

```yaml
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
---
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
```

The app calls `http://server.example.com/` (port 80). Envoy connects to port 443 with mTLS.

## Things to know

- **`MUTUAL`, not `ISTIO_MUTUAL`.** `ISTIO_MUTUAL` uses the mesh's own certificates (traffic inside the mesh). For an external server with its own CA it is `MUTUAL`.
- **The app must use `http://`.** If it already speaks `https://`, Envoy cannot add TLS on top.
- **Use file paths, not `credentialName`.** On a sidecar `DestinationRule` `credentialName` did not work in our lab (Istio 1.29.9): the request went out as plain HTTP. On a gateway it works.
- **Certificate rotation needs no pod restart.** Update the Secret and the sidecar loads the new files after a few minutes. Only **new** connections use the new certificate. A connection that stays open keeps the old one.
- **Without the `DestinationRule`** the server answers `400 The plain HTTP request was sent to HTTPS port`. With `SIMPLE` instead of `MUTUAL` it answers `400 No required SSL certificate was sent`.
- **Egress gateway:** if you want one central exit (one place for the certificate), the gateway does the mTLS instead of the sidecar. There `credentialName` works, and the Secret lives in the gateway's namespace. We tested this too, but this page does not describe it.

All of this was tested in our lab with a test server (nginx with `ssl_verify_client on`).
