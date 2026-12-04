# Circuit breaker vs. outlier detection

Both live in the same place: `trafficPolicy` of a `DestinationRule`. Both protect a service. But they answer different questions.

![Circuit breaker vs. outlier detection](/images/cb-vs-outlier.svg)

| | Circuit breaker | Outlier detection |
|---|---|---|
| Istio field | `connectionPool` | `outlierDetection` |
| Question | Is there **too much load**? | Is **one pod** broken? |
| Looks at | Number of connections and open requests | Errors (5xx) per pod |
| Reaction | Extra requests get **503 immediately** | The bad pod is **removed from load balancing** for a while |
| Needs several pods? | No | **Yes** (otherwise nobody can take over) |

## Does the circuit breaker apply to the whole service?

**Yes.** The limits count requests to the **destination host** (all its pods together), not per pod. Two details:

- Every **client sidecar counts on its own**. A limit of 10 connections means 10 per client Envoy, not 10 for the whole mesh.
- With `subsets` in the `DestinationRule`, the limit applies per subset.

## What do the limits count?

| Field | What it counts |
|---|---|
| `tcp.maxConnections` | **TCP connections** to the service (not requests) |
| `http.http1MaxPendingRequests` | Requests **waiting for a free connection** (the queue) |
| `http.maxRequestsPerConnection` | Requests per connection. `1` means no keep-alive: every request gets its own connection |
| `http.http2MaxRequests` | **Concurrent requests** (HTTP/2 only) |

With HTTP/1.1, one connection carries one request at a time. So `maxConnections: 10` means about 10 requests in flight, plus `http1MaxPendingRequests: 10` waiting. Everything above that gets a 503 at once. With HTTP/2 many requests share one connection, so use `http2MaxRequests` there.

Outlier detection is the opposite: it works **per pod** and only skips the bad ones.

## Example

```yaml
apiVersion: networking.istio.io/v1
kind: DestinationRule
metadata:
  name: my-svc
spec:
  host: my-svc
  trafficPolicy:
    connectionPool:            # circuit breaker: limits towards the whole service
      http:
        http1MaxPendingRequests: 10
        maxRequestsPerConnection: 1
      tcp:
        maxConnections: 10
    outlierDetection:          # skip bad pods
      consecutive5xxErrors: 3
      interval: 10s
      baseEjectionTime: 30s
      maxEjectionPercent: 50
```

> Note: Istio's docs call both "circuit breaking". Remember it like this: **connectionPool = "too busy"**, **outlierDetection = "this one is sick"**.
