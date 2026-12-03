# Load balancing to external targets

How Envoy spreads traffic across several endpoints outside the mesh, and what decides whether it works.

## Overview

| Resource | Answers | Key fields |
|---|---|---|
| **ServiceEntry** | WHO: which external host and which endpoints exist | `hosts`, `location: MESH_EXTERNAL`, `resolution`, `endpoints`, `ports.protocol` |
| **DestinationRule** | HOW: algorithm, failover, TLS towards the target | `trafficPolicy.loadBalancer`, `outlierDetection`, `tls` |
| **istiod** | Translates both into xDS and pushes them to the sidecars | n/a |
| **Envoy sidecar** | Does the actual balancing, per request or per connection | n/a |

**In short:** the ServiceEntry puts the external endpoints into the mesh registry. The DestinationRule picks the algorithm. Without a ServiceEntry there is no endpoint list, so there is nothing to balance (and with `outboundTrafficPolicy: REGISTRY_ONLY` the traffic is blocked).

## The big picture

![Load balancing to an external target](/images/lb-overview.svg)

1. The app calls the external host, for example `http://api.extern.example`.
2. The Envoy sidecar already holds the endpoint list. istiod delivered it via xDS, built from the ServiceEntry.
3. Envoy picks an endpoint per request with the algorithm from the DestinationRule.
4. Endpoints that keep failing are ejected by `outlierDetection` and get no traffic for a while.

## Step 1: ServiceEntry with several endpoints

```yaml
apiVersion: networking.istio.io/v1
kind: ServiceEntry
metadata:
  name: ext-api
spec:
  hosts: [api.extern.example]
  location: MESH_EXTERNAL
  ports:
  - number: 80
    name: http
    protocol: HTTP
    targetPort: 443        # see "The protocol decides" below
  resolution: DNS          # or STATIC with IPs
  endpoints:
  - address: a.extern.example
    weight: 50
    locality: dc1/zone1    # optional, for locality balancing
  - address: b.extern.example
    weight: 50
    locality: dc2/zone1
```

### Which addresses does Envoy use? (`resolution`)

![resolution modes](/images/lb-resolution.svg)

| `resolution` | Behaviour | Use when |
|---|---|---|
| `STATIC` | Envoy uses exactly the IPs you list | the targets have fixed IPs |
| `DNS` | Envoy resolves the names asynchronously and balances across **all** returned A records | the target is a DNS name with several records, or you list several names |
| `DNS_ROUND_ROBIN` | Envoy uses only the **first** returned IP | you explicitly want one address (for example a CDN name), not real balancing |

Watch out: `DNS_ROUND_ROBIN` sounds like balancing but is not. If one name returns three IPs and you want all of them used, take `DNS`.

## Step 2: DestinationRule for the algorithm

```yaml
apiVersion: networking.istio.io/v1
kind: DestinationRule
metadata:
  name: ext-api
spec:
  host: api.extern.example
  trafficPolicy:
    loadBalancer:
      simple: LEAST_REQUEST        # ROUND_ROBIN | RANDOM | LEAST_REQUEST
      # sticky alternative:
      # consistentHash:
      #   httpHeaderName: x-user
    outlierDetection:
      consecutive5xxErrors: 3
      interval: 10s
      baseEjectionTime: 30s
    tls:
      mode: SIMPLE                 # Istio originates TLS towards the target
```

| Algorithm | Behaviour |
|---|---|
| `ROUND_ROBIN` | one after the other, the default |
| `LEAST_REQUEST` | prefers the endpoint with the fewest open requests |
| `RANDOM` | random choice |
| `consistentHash` | same key (header, cookie, source IP) always hits the same endpoint |

## The protocol decides what Envoy can balance

![Protocol trap](/images/lb-protocol.svg)

- **A: protocol `TLS` or `TCP`.** The app encrypts itself, so Envoy sees only bytes. It balances per **connection**. A long-lived connection then stays on one endpoint, and header hash and request retries are not available.
- **B: protocol `HTTP` plus `tls: SIMPLE`.** The app speaks plain HTTP, Envoy sees every request and balances per **request**. Envoy encrypts towards the target (TLS origination), which is why the ServiceEntry above has `targetPort: 443`.

Rule of thumb: if you want real load balancing, retries and HTTP metrics on an external target, let Istio do the TLS.

## Failover with outlierDetection

![outlierDetection](/images/lb-outlier.svg)

1. **Normal:** all endpoints are in the pool.
2. **Failure:** after `consecutive5xxErrors` errors in a row, the endpoint is ejected for `baseEjectionTime`. The remaining endpoints share the traffic.
3. **Return:** after the ejection time the endpoint rejoins. If it fails again it is ejected again, each time for longer.

Without `outlierDetection`, Envoy keeps sending requests to a broken endpoint. Locality failover (`localityLbSetting`) also only works with `outlierDetection` configured.

## Check it

```bash
# all endpoints with health status and weight
istioctl proxy-config endpoints <pod> --cluster "outbound|80||api.extern.example"

# cluster settings (algorithm, outlier detection)
istioctl proxy-config cluster <pod> --fqdn api.extern.example -o json
```

In the endpoint output, an ejected endpoint shows `UNHEALTHY` or `FAILED_OUTLIER_CHECK`.

## Pitfalls

- A ServiceEntry port with `protocol: TLS` or `TCP` cannot do per-request balancing (see above).
- `DNS_ROUND_ROBIN` uses only one IP.
- `locality` and failover settings do nothing without `outlierDetection`.
- If the traffic should leave the mesh at a central point, route it through an egress gateway with a Gateway and VirtualService. The DestinationRule with the balancing settings then belongs to the host that the gateway calls.
