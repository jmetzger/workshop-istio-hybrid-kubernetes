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

- Every **client sidecar counts on its own**. A limit of 10 means 10 per client Envoy, not 10 for the whole mesh.
- With `subsets` in the `DestinationRule`, the limit applies per subset.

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
    connectionPool:            # circuit breaker: max load on the service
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
