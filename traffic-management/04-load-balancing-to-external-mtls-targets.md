# Load balancing to several external mTLS servers

Page [Calling an external mTLS server through an egress gateway](03-mtls-to-external-targets.md) had **one** server. Here the same service runs on **three** servers outside the mesh, all demanding a client certificate. The app still calls plain HTTP, and the egress gateway does two jobs: the mTLS and the balancing.

![Several mTLS servers behind the egress gateway](/images/egress-lb-flow.svg)

What is new compared to page 03:

* The `ServiceEntry` lists three `endpoints` instead of one host.
* The `DestinationRule` gets a `loadBalancer` and `outlierDetection` next to the `tls` settings.
* The balancing happens **in the gateway**, not in the sidecar of the app. The sidecar only sees one target: the gateway. So you look at the gateway to see the spread.

The basics of the algorithms and of `outlierDetection` are on [Load balancing to external targets](02-load-balancing-to-external-targets.md) and [the details](02a-load-balancing-to-external-targets-details.md).

## What you need from page 03

Do these parts of page 03 first, in a new directory. We use the same names, so the files and the Secret are the same:

1. [Before you start: the egress gateway must be running](03-mtls-to-external-targets.md#before-you-start-the-egress-gateway-must-be-running)
2. [0. Get the client certificate](03-mtls-to-external-targets.md#0-get-the-client-certificate), the part **For a test: be your own CA**. The server certificate is for `server.example.com`.
3. [1. Secret in the namespace of the gateway](03-mtls-to-external-targets.md#1-secret-in-the-namespace-of-the-gateway)

```
mkdir -p ~/mtls-lb && cd ~/mtls-lb
```

Do **not** apply the objects of page 03, section 2. Step 2 below replaces them (same names).

## Step 1: three servers that demand a client certificate

We have no real servers, so three nginx pods run in the namespace `external`, which has no sidecar injection. All three use the same server certificate (the same service on three machines) and `ssl_verify_client on`. Each answers with its own name. (`listen [::]:443`: the pods in our lab have only IPv6 addresses. With a plain `listen 443` nginx would listen on IPv4 only and every call would end in `Connection refused`.)

```
kubectl create namespace external
kubectl -n external create secret generic server-tls \
  --from-file=tls.crt=server.crt --from-file=tls.key=server.key --from-file=ca.crt=ca.crt
for n in a b c; do
kubectl -n external apply -f - <<EOT
apiVersion: v1
kind: ConfigMap
metadata:
  name: ext-$n
data:
  default.conf: |
    server {
      listen [::]:443 ssl;
      ssl_certificate /certs/tls.crt;
      ssl_certificate_key /certs/tls.key;
      ssl_client_certificate /certs/ca.crt;
      ssl_verify_client on;
      location / { return 200 "ext-$n\n"; }
    }
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: ext-$n
spec:
  replicas: 1
  selector:
    matchLabels:
      app: ext-$n
  template:
    metadata:
      labels:
        app: ext-$n
    spec:
      containers:
      - name: nginx
        image: nginx:1.27-alpine
        ports:
        - containerPort: 443
        volumeMounts:
        - {name: certs, mountPath: /certs}
        - {name: conf, mountPath: /etc/nginx/conf.d}
      volumes:
      - name: certs
        secret:
          secretName: server-tls
      - name: conf
        configMap:
          name: ext-$n
---
apiVersion: v1
kind: Service
metadata:
  name: ext-$n
spec:
  selector:
    app: ext-$n
  ports:
  - port: 443
EOT
done
kubectl -n external rollout status deploy/ext-a deploy/ext-b deploy/ext-c
```

The caller is the test pod `client`. It asks its sidecar to answer DNS, because `server.example.com` does not exist in DNS. (The same pod as on page 02. If it exists already, `apply` changes nothing.)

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

The servers really demand a certificate. A call from inside the cluster without one is refused:

```
kubectl exec deploy/client -c curl -- curl -sk https://ext-a.external.svc.cluster.local/
```

```
<html>
<head><title>400 No required SSL certificate was sent</title></head>
...
```

## Step 2: the objects

The same four objects as on page 03, with the names of page 03. Three things change: the `ServiceEntry` has three endpoints on port 443, the `DestinationRule` has a `loadBalancer`, and `subjectAltNames` stays (it checks the name in the certificate of **every** server).

**Watch the place of `loadBalancer`.** The `tls` settings of page 03 sit under `portLevelSettings`. Settings at the port level **replace** the settings at the top of `trafficPolicy` for that port, they are not merged. A `loadBalancer` or `outlierDetection` next to `portLevelSettings` is silently ignored on port 80 (we measured it: the gateway kept the default `LEAST_REQUEST` and no outlier detection). So put them **inside** the port entry, next to `tls`.

```
cat > 01-objects.yml <<'EOF'
apiVersion: networking.istio.io/v1
kind: ServiceEntry
metadata:
  name: server-example-com
  namespace: istio-egress
spec:
  hosts: [server.example.com]
  location: MESH_EXTERNAL
  resolution: DNS
  ports:
  - {number: 80, name: http, protocol: HTTP, targetPort: 443}
  endpoints:
  - address: ext-a.external.svc.cluster.local
    ports: {http: 443}
  - address: ext-b.external.svc.cluster.local
    ports: {http: 443}
  - address: ext-c.external.svc.cluster.local
    ports: {http: 443}
---
apiVersion: networking.istio.io/v1
kind: Gateway
metadata:
  name: egress-gw
  namespace: istio-egress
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
  namespace: istio-egress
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
  namespace: istio-egress
spec:
  host: server.example.com
  trafficPolicy:
    portLevelSettings:
    - port:
        number: 80
      loadBalancer:
        simple: ROUND_ROBIN
      tls:
        mode: MUTUAL
        credentialName: server-mtls
        sni: server.example.com
        subjectAltNames: [server.example.com]
EOF
kubectl apply -f 01-objects.yml
```

## Step 3: the spread

Thirty calls from the app. It speaks plain HTTP and knows nothing about certificates or servers:

```
kubectl exec deploy/client -c curl -- sh -c 'for i in $(seq 1 30); do curl -s http://server.example.com/; done' | sort | uniq -c
```

```
     10 ext-a
      9 ext-b
     11 ext-c
```

All three servers answer, and every call went over mTLS: without the client certificate of the gateway they would have refused it (Step 1). The numbers are close to equal but not exact, and differ from run to run.

The sidecar of the app sees one target, the gateway. The three servers are the endpoints in the **gateway**:

```
istioctl proxy-config endpoints -n istio-egress deploy/istio-egressgateway --cluster "outbound|80||server.example.com"
```

```
ENDPOINT                   STATUS      OUTLIER CHECK     CLUSTER
fd00:10:96::6:2cf1:443     HEALTHY     OK                outbound|80||server.example.com
fd00:10:96::8:d016:443     HEALTHY     OK                outbound|80||server.example.com
fd00:10:96::d:a360:443     HEALTHY     OK                outbound|80||server.example.com
```

Check that the `loadBalancer` really arrived in the gateway:

```
istioctl proxy-config cluster -n istio-egress deploy/istio-egressgateway --fqdn server.example.com -o json | grep lbPolicy || echo "no lbPolicy line: ROUND_ROBIN"
```

`ROUND_ROBIN` is the default value of Envoy and is left out of the output, so you see the echo. If the setting did **not** arrive (for example because it sits next to `portLevelSettings`), you see `"lbPolicy": "LEAST_REQUEST"`, the default of Istio.

## Step 4: a server fails

Take `ext-b` away and add `outlierDetection` to the `DestinationRule`:

```
kubectl -n external scale deploy/ext-b --replicas=0
cat > 02-destinationrule-outlier.yml <<'EOF'
apiVersion: networking.istio.io/v1
kind: DestinationRule
metadata:
  name: server-example-com
  namespace: istio-egress
spec:
  host: server.example.com
  trafficPolicy:
    portLevelSettings:
    - port:
        number: 80
      loadBalancer:
        simple: ROUND_ROBIN
      outlierDetection:
        consecutive5xxErrors: 2
        interval: 5s
        baseEjectionTime: 60s
        maxEjectionPercent: 100
      tls:
        mode: MUTUAL
        credentialName: server-mtls
        sni: server.example.com
        subjectAltNames: [server.example.com]
EOF
kubectl apply -f 02-destinationrule-outlier.yml
```

Call, then look at the **gateway** (the failed connections happen there):

```
sleep 8
kubectl exec deploy/client -c curl -- sh -c 'for i in $(seq 1 30); do curl -s -o /dev/null -w "%{http_code}\n" http://server.example.com/; done' | sort | uniq -c
kubectl exec -n istio-egress deploy/istio-egressgateway -- pilot-agent request GET clusters | grep 'outbound|80||server.example.com' | grep -E 'cx_connect_fail|rq_total|health_flags' | sed 's/outbound|80||server.example.com:://'
```

```
     30 200
[fd00:10:96::d:a360]:443::cx_connect_fail::0
[fd00:10:96::d:a360]:443::rq_total::15
[fd00:10:96::d:a360]:443::health_flags::healthy
[fd00:10:96::6:2cf1]:443::cx_connect_fail::2
[fd00:10:96::6:2cf1]:443::rq_total::0
[fd00:10:96::6:2cf1]:443::health_flags::/failed_outlier_check
[fd00:10:96::8:d016]:443::cx_connect_fail::0
[fd00:10:96::8:d016]:443::rq_total::15
[fd00:10:96::8:d016]:443::health_flags::healthy
```

All 30 calls are `200`. The dead server (middle endpoint, `ext-b`) got **2** failed connection attempts, then it is out: `failed_outlier_check`. The other two share the calls. The addresses and the order differ for you.

## What was tested

All commands on this page were run as written in our lab (Istio 1.29.9), after the three parts of page 03. The numbers are real, but differ from run to run. The three servers are pods in the same cluster without a sidecar, not real remote servers. Not tested: a server with a certificate for the wrong name (it should be refused because of `subjectAltNames`), and other algorithms than `ROUND_ROBIN` on this setup.

## Clean up

```
kubectl delete -f 01-objects.yml
kubectl delete deploy client
kubectl delete namespace external
```
