# Load balancing to external targets

How Envoy spreads calls over several servers **outside the mesh**, and which settings decide it.

![Load balancing to an external target](/images/lb-overview.svg)

| Resource | Answers | Key fields |
|---|---|---|
| `ServiceEntry` | WHO: the external host and its endpoints | `hosts`, `location: MESH_EXTERNAL`, `resolution`, `endpoints`, `ports.protocol` |
| `DestinationRule` | HOW: algorithm, failover, TLS towards the target | `trafficPolicy.loadBalancer`, `outlierDetection`, `tls` |

`istiod` turns both into endpoints and clusters for the Envoy of the **caller**. Envoy picks the endpoint per request. Without a `ServiceEntry` the mesh has no endpoint list, so there is nothing to balance (the call just passes through to whatever DNS returns).

## The setup

We have no real external servers, so three small servers run in the namespace `external`. This namespace has **no sidecar injection**, so for the mesh they are "outside". Each answers with its own name.

```
mkdir -p ~/lb-external && cd ~/lb-external
kubectl create namespace external
for n in a b c; do
  kubectl -n external create deploy ext-$n --image=hashicorp/http-echo:1.0 -- /http-echo -listen=:5678 -text=ext-$n
  kubectl -n external expose deploy ext-$n --port=5678
done
kubectl -n external rollout status deploy/ext-a deploy/ext-b deploy/ext-c
```

The caller is a test pod `client` with a sidecar. The pod asks the sidecar to answer DNS (`ISTIO_META_DNS_CAPTURE`), because the host name `api.extern.example` does not exist in DNS. The sidecar knows it from the `ServiceEntry`.

```
cat > client.yml <<'EOF'
apiVersion: apps/v1
kind: Deployment
metadata:
  name: client
spec:
  replicas: 1
  selector:
    matchLabels:
      app: client
  template:
    metadata:
      labels:
        app: client
      annotations:
        proxy.istio.io/config: '{"proxyMetadata":{"ISTIO_META_DNS_CAPTURE":"true"}}'
    spec:
      containers:
      - name: curl
        image: curlimages/curl:8.11.1
        command: ["sleep", "infinity"]
EOF
kubectl apply -f client.yml
kubectl rollout status deploy/client
```

## Step 1: the ServiceEntry

`resolution: DNS` means: Envoy resolves the endpoint names and uses **all** addresses it gets. The three endpoints here are the three servers.

```
cat > 01-serviceentry.yml <<'EOF'
apiVersion: networking.istio.io/v1
kind: ServiceEntry
metadata:
  name: ext-api
spec:
  hosts:
  - api.extern.example
  location: MESH_EXTERNAL
  ports:
  - number: 80
    name: http
    protocol: HTTP
  resolution: DNS
  endpoints:
  - address: ext-a.external.svc.cluster.local
    ports:
      http: 5678
  - address: ext-b.external.svc.cluster.local
    ports:
      http: 5678
  - address: ext-c.external.svc.cluster.local
    ports:
      http: 5678
EOF
kubectl apply -f 01-serviceentry.yml
```

Thirty calls. Each answer names the server:

```
kubectl exec deploy/client -c curl -- sh -c 'for i in $(seq 1 30); do curl -s http://api.extern.example/; done' | sort | uniq -c
```

```
      8 ext-a
      8 ext-b
     14 ext-c
```

Without a `DestinationRule` the spread is not exactly equal (the numbers differ from run to run). Check what the sidecar knows:

```
istioctl proxy-config endpoints deploy/client --cluster "outbound|80||api.extern.example"
```

```
ENDPOINT                    STATUS      OUTLIER CHECK     CLUSTER
fd00:10:96::1:cd3:5678      HEALTHY     OK                outbound|80||api.extern.example
fd00:10:96::8:dd2d:5678     HEALTHY     OK                outbound|80||api.extern.example
fd00:10:96::9:d56b:5678     HEALTHY     OK                outbound|80||api.extern.example
```

Three endpoints, one per server (the addresses are the cluster IPs of the three services, yours differ).

## Step 2: the algorithm

The `DestinationRule` names the host of the `ServiceEntry`.

![The four algorithms](/images/lb-algorithms.svg)

The picture shows four algorithms. This page tries `LEAST_REQUEST` and `ROUND_ROBIN`. `RANDOM` is the same idea with a dice roll. `consistentHash` is on the next page.

```
cat > 02-destinationrule-least-request.yml <<'EOF'
apiVersion: networking.istio.io/v1
kind: DestinationRule
metadata:
  name: ext-api
spec:
  host: api.extern.example
  trafficPolicy:
    loadBalancer:
      simple: LEAST_REQUEST
EOF
kubectl apply -f 02-destinationrule-least-request.yml
```

```
kubectl exec deploy/client -c curl -- sh -c 'for i in $(seq 1 30); do curl -s http://api.extern.example/; done' | sort | uniq -c
```

```
     10 ext-a
     12 ext-b
      8 ext-c
```

`LEAST_REQUEST` looks at the open requests and picks among the servers with few. Our calls come one after the other, so the choice is close to random: the numbers differ from run to run (we saw `10/12/8` and `10/15/5`). It pays off when a server is slow. `ROUND_ROBIN` goes strictly in turns:

```
cat > 03-destinationrule-round-robin.yml <<'EOF'
apiVersion: networking.istio.io/v1
kind: DestinationRule
metadata:
  name: ext-api
spec:
  host: api.extern.example
  trafficPolicy:
    loadBalancer:
      simple: ROUND_ROBIN
EOF
kubectl apply -f 03-destinationrule-round-robin.yml
```

```
kubectl exec deploy/client -c curl -- sh -c 'for i in $(seq 1 30); do curl -s http://api.extern.example/; done' | sort | uniq -c
```

```
     10 ext-a
     10 ext-b
     10 ext-c
```

## Step 3: weights

A weight on an endpoint changes its share. Back to a simple algorithm, `ext-a` gets 8 times more than `ext-b` and `ext-c`:

```
cat > 04-serviceentry-weights.yml <<'EOF'
apiVersion: networking.istio.io/v1
kind: ServiceEntry
metadata:
  name: ext-api
spec:
  hosts:
  - api.extern.example
  location: MESH_EXTERNAL
  ports:
  - number: 80
    name: http
    protocol: HTTP
  resolution: DNS
  endpoints:
  - address: ext-a.external.svc.cluster.local
    weight: 8
    ports:
      http: 5678
  - address: ext-b.external.svc.cluster.local
    weight: 1
    ports:
      http: 5678
  - address: ext-c.external.svc.cluster.local
    weight: 1
    ports:
      http: 5678
EOF
kubectl apply -f 04-serviceentry-weights.yml
kubectl delete destinationrule ext-api
```

```
kubectl exec deploy/client -c curl -- sh -c 'for i in $(seq 1 50); do curl -s http://api.extern.example/; done' | sort | uniq -c
```

```
     40 ext-a
      5 ext-b
      5 ext-c
```

## Go further

This page was the simple case: plain HTTP, all servers healthy. The next page covers sticky routing with a header, what happens when a server fails (`outlierDetection`), the `resolution` modes and the protocol of the port: [Load balancing to external targets: the details](02a-load-balancing-to-external-targets-details.md). Keep the setup of this page for it.

## What was tested

All commands on this page were run as written in our lab (Istio 1.29.9), in this order. The numbers on the page are real, but they differ from run to run. The servers outside the mesh are three pods in the same cluster without a sidecar, not real remote servers.

## Clean up

```
kubectl delete destinationrule ext-api --ignore-not-found
kubectl delete serviceentry ext-api
kubectl delete deploy client
kubectl delete namespace external
```
