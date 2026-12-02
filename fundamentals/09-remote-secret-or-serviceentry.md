# Two ways to make a service of another cluster known: remote secret or ServiceEntry

## The question

`istiod` can only send a sidecar the addresses it knows. For a service in **another cluster** (or outside Kubernetes) there are two ways to tell `istiod`:

| | Remote secret | ServiceEntry |
|---|---|---|
| Who finds the services | `istiod` itself, by reading the API server of the other cluster | You, by hand: one object per service |
| What you need | A kubeconfig with read access to the other API server | Only the host name and an address you can reach |
| New service in the other cluster | Appears by itself | You write a new ServiceEntry |
| Address of the service changes | Follows by itself | You update the ServiceEntry |
| Typical use | Several clusters of **one** mesh (our lab) | Two separate meshes, other organisation, hosts outside Kubernetes (API, database, legacy system) |

## Variant 1: remote secret (our lab)

![istiod a and istiod b read the API server of the other cluster with a remote secret](/images/discovery-remote-secret.svg)

Each `istiod` holds a remote secret for the other cluster. It reads Services and Endpoints there and sends them to the sidecars. A sidecar in cluster a therefore knows the `reviews` pods of cluster a and b. You wrote no ServiceEntry. You set this up in [Connect cluster a and cluster b](../multi-cluster/00-connect-the-two-clusters.md).

## Variant 2: ServiceEntry

![istiod a reads a ServiceEntry that points to an address in the other mesh](/images/discovery-serviceentry.svg)

Use this when nobody may give `istiod` access to the other API server, or when there is no API server at all. `istiod` a does not see cluster b, so you tell it in a `ServiceEntry`: which host name the application calls, on which port, and at which address the service can be reached.

### How you would use it

> Example only. It is **not** part of the lab exercises and was not tested there. Replace the address with a real one: the address of a gateway in the other mesh, or of the service itself.

```
apiVersion: networking.istio.io/v1
kind: ServiceEntry
metadata:
  name: reviews-cluster-b
  namespace: bookinfo
spec:
  hosts:
  - reviews.cluster-b.mesh        # a name you choose, the application calls this
  location: MESH_INTERNAL         # the other side is in the mesh (mTLS works)
  ports:
  - number: 9080
    name: http
    protocol: HTTP
  resolution: STATIC              # use the addresses below, no DNS
  endpoints:
  - address: 2001:db8::b          # where the service of cluster b can be reached
```

Three notes:

* **`hosts`** is the name the caller uses. Choose a new name. Re-using `reviews.bookinfo.svc.cluster.local` would collide with the local Service.
* **`location`**: `MESH_INTERNAL` for a service with a sidecar of your own mesh or of a mesh with the same root certificate. `MESH_EXTERNAL` for everything else (internet, database). Then there is no mesh mTLS.
* **`resolution`**: `STATIC` for fixed addresses, `DNS` if the other side has a DNS name.

### The same object for a host outside Kubernetes

```
apiVersion: networking.istio.io/v1
kind: ServiceEntry
metadata:
  name: external-api
spec:
  hosts:
  - api.example.com
  location: MESH_EXTERNAL
  ports:
  - number: 443
    name: https
    protocol: TLS
  resolution: DNS
```

Now the call to `api.example.com` shows up in metrics, Kiali and traces, and a `VirtualService` or `DestinationRule` can act on it. With `outboundTrafficPolicy: REGISTRY_ONLY` in the mesh config, only hosts with a ServiceEntry are allowed out.

## Which one do I take?

* Clusters of **one** mesh and you may give `istiod` read access: **remote secret**. Less work and nothing goes out of date.
* No access, other trust or ownership, or a target outside Kubernetes: **ServiceEntry**.
* A VM in the mesh: neither. `istiod` registers it as a `WorkloadEntry` ([WorkloadGroup, WorkloadEntry and EndpointSlice](../virtual-machines/00-workloadgroup-workloadentry-endpointslice.md)).
