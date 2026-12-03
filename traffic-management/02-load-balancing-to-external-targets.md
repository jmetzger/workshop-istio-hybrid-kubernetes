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

Now the sticky variant: the same value of the header `x-user` always goes to the same server.

```
cat > 04-destinationrule-hash.yml <<'EOF'
apiVersion: networking.istio.io/v1
kind: DestinationRule
metadata:
  name: ext-api
spec:
  host: api.extern.example
  trafficPolicy:
    loadBalancer:
      consistentHash:
        httpHeaderName: x-user
EOF
kubectl apply -f 04-destinationrule-hash.yml
```

```
for u in anna bob carl dora; do
  echo "== $u"
  kubectl exec deploy/client -c curl -- sh -c "for i in \$(seq 1 10); do curl -s -H 'x-user: $u' http://api.extern.example/; done" | sort | uniq -c
done
```

```
== anna
     10 ext-a
== bob
     10 ext-a
== carl
     10 ext-b
== dora
     10 ext-a
```

Every user always gets the same server. Which server a user gets differs from run to run (it depends on the addresses). Two users can land on the same one, and one server can get no user at all. That is the price of sticky.

## Step 3: weights

A weight on an endpoint changes its share. Back to a simple algorithm, `ext-a` gets 8 times more than `ext-b` and `ext-c`:

```
cat > 05-serviceentry-weights.yml <<'EOF'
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
kubectl apply -f 05-serviceentry-weights.yml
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

## Step 4: a server fails

Take `ext-b` away. First a helper that shows, per endpoint, how many connection attempts failed and whether Envoy has thrown the endpoint out:

```
kubectl apply -f 01-serviceentry.yml
cat > clusters.sh <<'EOF'
kubectl exec deploy/client -c istio-proxy -- pilot-agent request GET clusters | grep 'api.extern.example' | grep -E 'cx_connect_fail|rq_total|health_flags' | sed 's/outbound|80||api.extern.example:://'
EOF
chmod +x clusters.sh
kubectl -n external scale deploy/ext-b --replicas=0
```

Thirty calls, without `outlierDetection`:

```
kubectl exec deploy/client -c curl -- sh -c 'for i in $(seq 1 30); do curl -s -o /dev/null -w "%{http_code}\n" http://api.extern.example/; done' | sort | uniq -c
./clusters.sh
```

```
     30 200
[fd00:10:96::9:d56b]:5678::cx_connect_fail::0
[fd00:10:96::9:d56b]:5678::rq_total::15
[fd00:10:96::9:d56b]:5678::health_flags::healthy
[fd00:10:96::1:cd3]:5678::cx_connect_fail::7
[fd00:10:96::1:cd3]:5678::rq_total::0
[fd00:10:96::1:cd3]:5678::health_flags::healthy
[fd00:10:96::8:dd2d]:5678::cx_connect_fail::0
[fd00:10:96::8:dd2d]:5678::rq_total::15
[fd00:10:96::8:dd2d]:5678::health_flags::healthy
```

All 30 calls are `200`, but look at the middle endpoint (`ext-b`): **7 failed connection attempts.** Envoy retries a failed connect on another server, so the caller never sees the error. It still tries the dead server again and again, and every try costs time. The counter does not start at the same number for you, and the order of the endpoints differs.

Now tell Envoy to throw a server out after 2 errors in a row, for 60 seconds:

```
cat > 06-destinationrule-outlier.yml <<'EOF'
apiVersion: networking.istio.io/v1
kind: DestinationRule
metadata:
  name: ext-api
spec:
  host: api.extern.example
  trafficPolicy:
    outlierDetection:
      consecutive5xxErrors: 2
      interval: 5s
      baseEjectionTime: 60s
      maxEjectionPercent: 100
EOF
kubectl delete destinationrule ext-api --ignore-not-found
kubectl apply -f 06-destinationrule-outlier.yml
```

The counters start again from zero when the rule changes. Wait a few seconds and call again:

```
sleep 8
kubectl exec deploy/client -c curl -- sh -c 'for i in $(seq 1 30); do curl -s -o /dev/null -w "%{http_code}\n" http://api.extern.example/; done' | sort | uniq -c
./clusters.sh
```

```
     30 200
[fd00:10:96::9:d56b]:5678::cx_connect_fail::0
[fd00:10:96::9:d56b]:5678::rq_total::18
[fd00:10:96::9:d56b]:5678::health_flags::healthy
[fd00:10:96::1:cd3]:5678::cx_connect_fail::2
[fd00:10:96::1:cd3]:5678::rq_total::0
[fd00:10:96::1:cd3]:5678::health_flags::/failed_outlier_check
[fd00:10:96::8:dd2d]:5678::cx_connect_fail::0
[fd00:10:96::8:dd2d]:5678::rq_total::12
[fd00:10:96::8:dd2d]:5678::health_flags::healthy
```

Now only **2** failed attempts (`consecutive5xxErrors: 2`), then the endpoint is out: `failed_outlier_check`. It comes back after 60 seconds and is tested again. In `istioctl` the same endpoint shows `FAILED` in the column `OUTLIER CHECK`:

```
istioctl proxy-config endpoints deploy/client --cluster "outbound|80||api.extern.example"
```

Bring `ext-b` back:

```
kubectl -n external scale deploy/ext-b --replicas=1
kubectl -n external rollout status deploy/ext-b
kubectl delete destinationrule ext-api
```

## The protocol decides what Envoy can balance

* **`protocol: HTTP` on the port:** Envoy sees every request and balances per **request**. Header hash and retries work. This page used it.
* **`protocol: TLS` or `TCP`:** the app encrypts itself, Envoy sees only bytes. It balances per **connection**: a long-lived connection stays on one server. Header hash is not possible.

If you want per-request balancing for an HTTPS target, let the app speak plain HTTP on port 80 and let Istio start TLS: `ServiceEntry` port 80 with `targetPort: 443` and `tls.mode: SIMPLE` in the `DestinationRule`.

## `resolution`: which addresses are used

![resolution modes](/images/lb-resolution.svg)

| `resolution` | Behaviour |
|---|---|
| `STATIC` | exactly the IPs you list in `endpoints` |
| `DNS` | all addresses that DNS returns for the endpoint names |
| `DNS_ROUND_ROBIN` | only one address, and only **one** endpoint is allowed |

`kubectl apply` refuses `DNS_ROUND_ROBIN` with several endpoints: `DNS_ROUND_ROBIN mode cannot have multiple endpoints`. The test below uses one name that returns three addresses: a headless `Service` (no cluster IP, DNS returns the pod addresses).

```
kubectl label pod -n external -l 'app in (ext-a,ext-b,ext-c)' tier=ext
kubectl -n external apply -f - <<'EOF'
apiVersion: v1
kind: Service
metadata:
  name: ext-all
spec:
  clusterIP: None
  selector:
    tier: ext
  ports:
  - port: 5678
EOF
for mode in DNS DNS_ROUND_ROBIN; do
  echo "== $mode"
  kubectl apply -f - <<EOF
apiVersion: networking.istio.io/v1
kind: ServiceEntry
metadata:
  name: ext-api
spec:
  hosts: [api.extern.example]
  location: MESH_EXTERNAL
  ports:
  - {number: 80, name: http, protocol: HTTP}
  resolution: $mode
  endpoints:
  - address: ext-all.external.svc.cluster.local
    ports: {http: 5678}
EOF
  sleep 15
  kubectl exec deploy/client -c curl -- sh -c 'for i in $(seq 1 30); do curl -s http://api.extern.example/; done' | sort | uniq -c
  istioctl proxy-config endpoints deploy/client --cluster "outbound|80||api.extern.example"
done
```

```
== DNS
     11 ext-a
      5 ext-b
     14 ext-c
ENDPOINT                            STATUS      OUTLIER CHECK     CLUSTER
2a01:4f8:1c17:5cbc::1:bb59:5678     HEALTHY     OK                outbound|80||api.extern.example
2a01:4f8:1c17:5cbc::1:bb6d:5678     HEALTHY     OK                outbound|80||api.extern.example
2a01:4f8:1c17:5cbc::1:bb7f:5678     HEALTHY     OK                outbound|80||api.extern.example
== DNS_ROUND_ROBIN
     30 ext-c
ENDPOINT                            STATUS      OUTLIER CHECK     CLUSTER
2a01:4f8:1c17:5cbc::1:bb59:5678     HEALTHY     OK                outbound|80||api.extern.example
```

`DNS`: three addresses, all three servers get calls. `DNS_ROUND_ROBIN`: one address, all 30 calls go to the same server (which one differs from run to run). Use `DNS_ROUND_ROBIN` only when you want one address on purpose. `STATIC` is the same as `DNS` with IP addresses you write yourself (not tested on this page).

## What was tested

All commands on this page were run as written in our lab (Istio 1.29.9), in this order. The numbers on the page are real, but they differ from run to run. Not tested: `resolution: STATIC`, the cases `protocol: TLS` and `TCP` (above), TLS origination with `targetPort: 443`, and locality settings.

## Clean up

```
kubectl delete destinationrule ext-api --ignore-not-found
kubectl delete serviceentry ext-api
kubectl delete deploy client
kubectl delete namespace external
```
