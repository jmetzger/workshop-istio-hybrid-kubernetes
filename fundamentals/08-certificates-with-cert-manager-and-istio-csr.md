# Who signs the certificates: cert-manager with istio-csr

![How a sidecar gets its certificate: cert-manager with istio-csr](/images/istio-csr-flow.svg)

Every sidecar needs a certificate for mTLS. By default `istiod` signs it. In our lab `istiod` is **not** the certificate authority (CA): cert-manager signs every certificate, and `istio-csr` is the link between Istio and cert-manager. Measured in our lab: Istio 1.29.9, sidecar mode, IPv6 only, cert-manager v1.21.3, istio-csr v0.19.1.

## The parts

| Part | What it is | What it does |
|---|---|---|
| **cert-manager** | A controller in the cluster (namespace `cert-manager`) | Signs what an `Issuer` allows it to sign |
| **`Issuer`** | An object of cert-manager | Says who signs. In our lab: type `ca`, the key of an intermediate CA lies in the `Secret istio-ca` |
| **istio-csr** | Its own program with its own pod and Helm chart, made by the cert-manager project. It is not a plugin | Speaks the certificate API of Istio towards the sidecars and creates a `CertificateRequest` for cert-manager |
| **`CertificateRequest`** | An object of cert-manager, one per request | Carries the request to cert-manager and the signed certificate back |
| **`istiod`** | The control plane | Sends the configuration only. `ENABLE_CA_SERVER` is `false` |

## What is different from the default

| | `istiod` is the CA (default) | cert-manager with istio-csr (our lab) |
|---|---|---|
| The sidecar asks | `istiod`, port `15012` | `istio-csr`, port `443` (`CA_ADDR`) |
| Who signs | `istiod` with its own key (or the `Secret cacerts`) | the `Issuer` of cert-manager |
| Lifetime of a workload certificate | 24 hours (Istio default, not measured here) | 1 hour by default (measured). **Our lab: 10 minutes** (measured), set with `app.server.maxCertificateDuration` in the Helm chart of istio-csr |
| A certificate request is visible in the cluster | no | yes, as a `CertificateRequest` (istio-csr deletes it after it is done) |
| The root certificate comes to the pods | from `istiod`, as `ConfigMap istio-ca-root-cert` | from `istio-csr`, as `ConfigMap istio-ca-root-cert` |

`istio-csr` runs **in every cluster**. In our lab both clusters have their own intermediate CA under one common root. That is why a sidecar in cluster a trusts a sidecar in cluster b.

## What a sidecar holds: the chain of trust

![Chain of trust: Root CA, Intermediate CA and leaf, and what a sidecar keeps in memory](/images/trust-chain.svg)

The chain is `Root CA` → `Intermediate CA` → leaf certificate. The intermediate CA signs every leaf, the root signs only the intermediate.

Every sidecar keeps two secrets in memory (in the `pilot-agent` and in Envoy, nothing on disk):

| Secret | Content |
|---|---|
| `default` | its own leaf, the intermediate certificate and the private key of the leaf (created in the pod, it never leaves it) |
| `ROOTCA` (the bundle) | the **public root certificate(s) only**, no intermediate, no leaf, no key |

In a handshake each side sends its leaf and the intermediate, never the root. The other side checks the signatures up to a root in its `ROOTCA`, the validity dates and the SPIFFE ID. Everything is checked **locally**: no OCSP, no CRL, no call to `istio-csr` or the PKI.

Look at what a sidecar holds:

```bash
istioctl proxy-config secret <pod> -n <namespace>
```

You see two lines, `default` and `ROOTCA`. Add `-o json` for the PEM data.

What follows from this (read from the source code of Istio and istio-csr, **not measured in our lab**):

- The root reaches a sidecar in the **answer to its certificate request**: `istio-csr` adds the root bundle as the last entry of the chain. A changed bundle therefore arrives at the latest when the sidecar renews its certificate (in our lab every 10 minutes at most) or when the pod restarts.
- `istio-csr` reloads its root file when it changes and refuses to hand out a chain that does not lead to one of its current roots.
- A new intermediate under the **same root** changes nothing for the sidecars: old and new leaves are both valid until the old ones expire.
- There is **no revocation**. If an intermediate key is stolen, the stolen intermediate stays valid until it expires or until its root is removed from the bundle of every sidecar. For a root change first add the new root, wait until every sidecar has it, only then remove the old one.

## If a CA is compromised

![A CA is compromised: four steps, and what a sidecar trusts before and after the restart](/images/trust-chain-compromise.svg)

**Istio does not learn about it.** There is no path from the PKI to the sidecars that could report a revocation (no CRL, no OCSP, no callback). A sidecar knows only what is in its `ROOTCA`. If the PKI declares a CA invalid, the mesh keeps trusting it until you change the bundle.

What to do (read from the source code, **not tried in our lab**):

1. **PKI:** create a new root and a new intermediate with new keys.
2. **cert-manager:** point the `Issuer` at the new intermediate.
3. **istio-csr:** put the new root into its root file and remove the old one. `istio-csr` reloads the file and refuses every chain that does not lead to one of its current roots. The `ConfigMap istio-ca-root-cert` is updated.
4. **Workloads:** restart all pods, at the same time if you can. A new sidecar fetches a leaf and the new bundle.

Until a pod is restarted it keeps the old bundle in memory and still accepts everything that was signed with the stolen key. Pods with the old and pods with the new bundle reject each other until all are restarted: that short outage is the price of the cut.

| Compromised | What to do |
|---|---|
| **The root** | Every intermediate and every leaf below it is worthless. All four steps. |
| **Only the intermediate** | A new intermediate alone is not enough: the stolen one stays valid until it expires, because nothing revokes it. To end it now, do all four steps with a new root as well. Short lifetimes for intermediates keep the window small. |

Do **not** keep the old root next to the new one in this case: a forged certificate would still validate against it. Having both roots in the bundle is right for a **planned** change: add the new root first, wait until every sidecar has it, then remove the old one.

A push of extra roots (next section) does not replace these steps: it cannot remove a root that `istio-csr` still delivers.

## Optional: push extra roots without a restart

![Trust anchors pushed from a SPIFFE bundle endpoint or from meshConfig through istiod to the sidecars in pods and on VMs](/images/trust-anchor-push.svg)

Normally a sidecar learns the roots from the answer of `istio-csr` to its certificate request, so a changed bundle arrives at the next renewal or restart. There is a second path for **extra** roots. It is off by default and **not built in our lab**; this is read from the source code of Istio 1.33, not tried:

1. Put the roots in `meshConfig.caCertificates`, either as `pem:` (a certificate) or as `spiffeBundleUrl:` (an HTTPS URL that serves the roots in SPIFFE format, for example from SPIRE).
2. Set `ISTIO_MULTIROOT_MESH=true` in `istiod`. It keeps one trust bundle from all sources, fetches the URL once and then every 30 minutes, and pushes the bundle to the sidecars when it changes.
3. Set `PROXY_CONFIG_XDS_AGENT=true` as an environment variable of the sidecar. Without it the `pilot-agent` does not ask for this push and ignores it.
4. The `pilot-agent` merges the pushed roots with the roots from the `istio-csr` answer (no duplicates) into `ROOTCA` and fetches a new leaf at once. No restart is needed.

It works the same for a sidecar in a pod and for the sidecar on a VM, because both run the same `pilot-agent`. On a VM the variable goes into `cluster.env` (see [how a VM joins the mesh](../virtual-machines/00-how-a-vm-joins-the-mesh.md)).

It works **together with `istio-csr`**: the roots from `istio-csr` stay, the pushed ones are added. It is useful for a **planned** root change, because the new root reaches every sidecar within about 30 minutes without waiting for each renewal. What it does not do:

- It does not remove a root that `istio-csr` still delivers. A root that comes **only** from the pushed bundle disappears again when it is removed from the source, because each fetch replaces what that source gave.
- It does not replace the restart after a compromise.
- The check at the handshake stays local in Envoy. Only the list of roots is fetched.
- If the URL cannot be fetched, `istiod` writes an error to its log. What happens to the roots of that source then, we did not follow to the end: test it before you rely on it.

## Which `Issuer`?

For Istio it makes no difference who signs in the end: `istio-csr` always creates a `CertificateRequest`, and only the `Issuer` object changes.

| `Issuer` | Where the CA key is | Remark |
|---|---|---|
| type `ca` | as a `Secret` in the cluster | our lab |
| Vault | in Vault | cert-manager asks Vault to sign |
| a company PKI | in the PKI | through an issuer for this PKI |
| ACME (Let's Encrypt) | | **does not work** for mesh certificates |

**Why not ACME?** ACME proves that you own a DNS name (with an HTTP or a DNS challenge). A mesh certificate has no DNS name. It carries the identity of a service account as a URI, for example `spiffe://cluster.local/ns/default/sa/bookinfo-productpage`. There is no ACME challenge for that. Here `istio-csr` does the proof itself: it asks the Kubernetes API whose token it got. For the certificate of an ingress gateway with a real DNS name, ACME works as usual. That is a different certificate.

## Two other ways to sign (not built in our lab)

`istio-csr` and the sidecar behave the same in both. Only the `Issuer` behind cert-manager changes.

**A: Vault behind cert-manager.** cert-manager has an issuer for Vault. It sends the request to Vault, and Vault signs with the key of the intermediate CA. The key never enters the cluster. The Vault role must allow URI SANs, because the identity of a workload is a SPIFFE URI.

![Variant A: Vault PKI behind cert-manager](/images/istio-csr-variant-vault-pki.svg)

**B: Only the CA of the company may sign, no intermediate CA for the mesh.** Then every workload certificate is signed by that CA, and cert-manager only forwards the request. This needs an issuer for this CA (for example ADCS, EJBCA or Venafi, through an extra issuer controller). Check three things with the owner of the CA:

* **Load:** one request per sidecar for every renewal. With a short lifetime this is a steady stream.
* **Availability:** if the CA is down, new pods get no certificate. Running pods live until their certificate expires.
* **Profile:** the CA must allow the URI SAN and the key usages that mTLS needs.

A constrained subordinate CA for the mesh (name constraints, path length 0) avoids all three. That is usually the better request.

![Variant B: only the company CA may sign](/images/istio-csr-variant-customer-ca.svg)

## Why this matters for debugging

* **Two things can fail now.** Without `istiod` a sidecar gets no new configuration. Without `istio-csr` or cert-manager it gets no new certificate.
* **A short lifetime.** A sidecar renews its certificate after half of its lifetime. If the CA is gone for longer than the rest of the lifetime, the certificate expires and new mTLS connections fail. With one hour this happens much sooner than with 24 hours. Our lab uses 10 minutes on purpose: you see a renewal every 5 minutes, and an outage of the CA shows its effect within minutes.
* **A VM needs a second address.** It must reach `istiod` **and** `istio-csr`. We come back to this in the VM exercise.

## Exercise: Look at it yourself

The commands run on your bastion host as your lab user.

The pods of cert-manager and istio-csr:

```
kubectl -n cert-manager get pods
```

```
NAME                                       READY   STATUS    RESTARTS   AGE
cert-manager-7b64759498-tszv8              1/1     Running   0          22m
cert-manager-cainjector-5d85cc9c99-m4q94   1/1     Running   0          22m
cert-manager-istio-csr-79bbfd7669-twxpr    1/1     Running   0          21m
cert-manager-webhook-674b6c7468-rsmps      1/1     Running   0          22m
```

The `Issuer` and the certificate of `istiod` itself (`istiod` also gets its certificate from cert-manager):

```
kubectl -n istio-system get issuer,certificate
```

```
NAME                              READY   AGE
issuer.cert-manager.io/istio-ca   True    21m

NAME                                 READY   SECRET       AGE
certificate.cert-manager.io/istiod   True    istiod-tls   21m
```

`istiod` is no CA:

```
kubectl -n istio-system get deploy istiod -o yaml | grep -A1 ENABLE_CA_SERVER
```

```
        - name: ENABLE_CA_SERVER
          value: "false"
```

The sidecar knows where to ask:

```
kubectl get pod -l app=productpage -o yaml | grep -A1 "name: CA_ADDR"
```

```
      - name: CA_ADDR
        value: cert-manager-istio-csr.cert-manager.svc:443
```

The certificate of the sidecar. Look at `NOT BEFORE` and `NOT AFTER`: ten minutes. Run the command again after five minutes: the sidecar has a new certificate already.

```
istioctl proxy-config secret deploy/productpage-v1
```

```
RESOURCE NAME     TYPE           STATUS     VALID CERT     SERIAL NUMBER                                NOT AFTER                NOT BEFORE
default           Cert Chain     ACTIVE     true           3c86c8408d15841d9f5fa1ab6a843ff50774d4de     2026-11-14T10:17:45Z     2026-11-14T10:07:45Z
ROOTCA            CA             ACTIVE     true           622ad438aac119a3c725647160f33603ba53e4f7     2026-12-14T09:31:53Z     2026-11-14T09:31:53Z
```

> **Info: what "Cert Chain" means.** The two lines have two roles. `default` (type `Cert Chain`) answers "who am I": the certificate of this pod, together with the certificates of the issuers behind it. A chain of trust: each certificate is signed by the next one, up to a root. `ROOTCA` answers "whom do I trust": the root with which the sidecar checks the chains of all other pods. The name `Cert Chain` is not an Istio term, it comes from Envoy (the field `certificate_chain` of the secret that the sidecar agent hands to Envoy). In our lab the chain of `productpage` has three certificates: the pod certificate, signed by `Intermediate CA tln2 a`, signed by `Lab Root CA tln2`, which signs itself and is the same certificate as `ROOTCA`. In a call, each side sends its chain and checks the chain of the other side against its own `ROOTCA`. This is why two clusters need the same root.

Who signed it, and for which identity:

```
istioctl proxy-config secret deploy/productpage-v1 -o json | jq -r ".dynamicActiveSecrets[0].secret.tlsCertificate.certificateChain.inlineBytes" | base64 -d | openssl x509 -noout -issuer -dates -ext subjectAltName
```

```
issuer=O = Lab, CN = Intermediate CA tln2 a
notBefore=Nov 13 14:21:15 2026 GMT
notAfter=Nov 13 15:21:15 2026 GMT
X509v3 Subject Alternative Name: 
    URI:spiffe://cluster.local/ns/default/sa/bookinfo-productpage
```

Your output shows the name of your own lab user in the issuer.

## Sources

* [cert-manager: istio-csr](https://cert-manager.io/docs/usage/istio-csr/)
* [Istio: Custom CA integration with cert-manager and istio-csr](https://istio.io/latest/docs/ops/integrations/certmanager/)

Not measured in our lab, from our own knowledge: the default lifetime of 24 hours when `istiod` is the CA, the issuers Vault and company PKI, the statement about ACME.

Previous: [How the sidecar gets into the pod](07-sidecar-injection.md)
