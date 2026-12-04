# Alerting: get notified when the mesh has a problem

## What we do

A dashboard only helps when somebody looks at it. An **alert** looks for you and tells you when something is wrong.

In this exercise you:

1. **Look at what is installed**: where the alert rules live and where they go.
2. **Create a rule** that fires when more than 5 percent of the requests to a service fail.
3. **Create a receiver**, a small web server that prints every notification it gets.
4. **Break a service on purpose** and watch the alert travel from Prometheus to Alertmanager to the receiver.
5. **Silence** an alert.

Measured in our lab (Istio 1.29.9, sidecar mode, the Prometheus and Alertmanager from the Istio sample add-ons, a test service `httpbin` in its own namespace in cluster a). The commands run on your bastion host as your lab user, in cluster a. The addresses of Prometheus and Alertmanager for your browser are in `~/monitoring-access.md`.

## How it works

![Alerting: the sidecars count, Prometheus scrapes them, holds the rules and finds the problem, Alertmanager decides who is told; a rule is inactive, pending or firing](/images/alerting-overview.svg)

```
Envoy sidecar <--(Prometheus scrapes istio_requests_total)-- Prometheus --(rule is true for 1 min)--> Alertmanager --> receiver
```

- **Prometheus** holds the **rules** and evaluates them every few seconds. A rule is a query plus a condition. Prometheus *finds* the problem.
- **Alertmanager** gets the alerts that fire. It decides **who is told and when**: it groups alerts, repeats them, and mutes them (silences). It knows nothing about rules.
- A rule goes through three states: `inactive` (condition false), `pending` (condition true, but not yet for the time in `for:`), `firing` (true long enough, the alert is sent).

Two things that surprise people:

- You do **not** see rules in the Alertmanager. You see them in **Prometheus** (menu **Alerts**). The Alertmanager shows only alerts that are `firing`.
- You cannot create a rule in the Alertmanager or in the Prometheus web page. Both pages are views. The only thing you change in the Alertmanager page is a **silence**.

**This lab has no Prometheus Operator.** There are no `PrometheusRule`, `PodMonitor` or `AlertmanagerConfig` resources. Prometheus and Alertmanager are plain deployments, and their configuration is in two ConfigMaps. Examples from the internet that start with `kind: PrometheusRule` do not work here. The part after `groups:` is the same (see the end of this page).

## Step 1: Look at what is installed

```
kubectl get crd | grep monitoring.coreos.com
kubectl -n istio-system get deploy prometheus alertmanager
kubectl -n istio-system get cm prometheus alertmanager
```

The first command prints nothing: no operator. The two deployments run, and the two ConfigMaps are the configuration.

Which rules does Prometheus know already?

```
kubectl -n istio-system exec deploy/prometheus -c prometheus-server -- wget -qO- localhost:9090/api/v1/rules | python3 -m json.tool | grep '"name"'
```

You see the group `lab` with `Watchdog`, `TargetDown` and `CertificateExpiresSoon`. The `Watchdog` fires **always** (`vector(1)`). It proves that the way from Prometheus to Alertmanager works. Open the Alertmanager in your browser at `/#/alerts` (not `/alerts`, that is a 404) and find `Watchdog`.

Where do the rules come from? Prometheus reads these files from the ConfigMap `prometheus`:

```
kubectl -n istio-system get cm prometheus -o jsonpath='{.data.prometheus\.yml}' | grep -A5 rule_files
```

`alerting_rules.yml` holds the rules of the lab. The keys `alerts` and `rules` are empty (`{}`) and are read as well. We use `alerts` for our own rules, so we do not touch the rules of the lab.

## Step 2: A service to break, and some traffic

```
kubectl create ns alert-test
kubectl label ns alert-test istio-injection=enabled
kubectl -n alert-test apply -f https://raw.githubusercontent.com/istio/istio/master/samples/httpbin/httpbin.yaml
kubectl -n alert-test run client --image=curlimages/curl --restart=Never -- sleep 3600
kubectl -n alert-test wait --for=condition=Ready pod --all --timeout=120s
```

Both pods are `2/2` (application and sidecar). Send some good requests:

```
kubectl -n alert-test exec client -- sh -c 'for i in $(seq 1 60); do curl -s -o /dev/null http://httpbin:8000/status/200; sleep 0.5; done'
```

Check that the metric arrives. Open Prometheus in your browser and run this query (menu **Graph**):

```
sum(rate(istio_requests_total{reporter="destination",destination_service_name="httpbin"}[1m]))
```

The value is greater than 0. `httpbin` answers with the status you ask for: `/status/200` is fine, `/status/500` is an error, `/delay/2` answers after 2 seconds.

## Step 3: Create the rules

We write the rules into a file and put the file into the ConfigMap with `patch`. No editor needed.

```
cat > prom-rules.yaml <<'EOF'
data:
  alerts: |
    groups:
      - name: istio-mesh
        rules:
          - alert: HighErrorRate
            expr: |
              sum by (destination_service_name, destination_workload_namespace) (rate(istio_requests_total{reporter="destination",response_code=~"5.."}[1m]))
              /
              sum by (destination_service_name, destination_workload_namespace) (rate(istio_requests_total{reporter="destination"}[1m])) > 0.05
            for: 1m
            labels: {severity: critical}
            annotations:
              summary: "{{ $labels.destination_service_name }}: more than 5% 5xx"
          - alert: HighLatencyP99
            expr: |
              histogram_quantile(0.99, sum by (le, destination_service_name) (rate(istio_request_duration_milliseconds_bucket{reporter="destination"}[2m]))) > 1000
            for: 1m
            labels: {severity: warning}
            annotations:
              summary: "{{ $labels.destination_service_name }}: P99 above 1s"
EOF
kubectl -n istio-system patch cm prometheus --type merge --patch-file prom-rules.yaml
```

What the first rule says: the share of answers with a status `5xx`, per target service, over the last minute, is above 5 percent, and this stays so for 1 minute (`for: 1m`). `reporter="destination"` counts each request once (the sidecar of the target, not the one of the caller). `severity` is a label we use later to decide where the alert goes.

There is no restart. A small container in the Prometheus pod (`configmap-reload`) loads the rules when the ConfigMap changes. This takes **one to two minutes**, because Kubernetes needs that long to bring the changed ConfigMap into the pod.

Check in Prometheus, menu **Alerts**: `HighErrorRate` and `HighLatencyP99` are green (`inactive`). Or:

```
kubectl -n istio-system exec deploy/prometheus -c prometheus-server -- wget -qO- localhost:9090/api/v1/rules | python3 -m json.tool | grep -e '"name"' -e '"health"'
```

`"health": "ok"` for every rule. If you made a mistake in the YAML, Prometheus keeps the old rules. The error is in the log: `kubectl -n istio-system logs deploy/prometheus -c prometheus-server`.

## Step 4: Create a receiver

The receiver of the lab (`lab`) has no integration on purpose. We add a small web server that prints everything it gets, and a route that sends our alerts to it.

```
kubectl -n istio-system create deployment webhook --image=mendhak/http-https-echo --port=8080
kubectl -n istio-system expose deployment webhook --port=8080
```

```
cat > am-config.yaml <<'EOF'
data:
  alertmanager.yml: |
    route:
      receiver: lab
      group_by: [alertname, destination_service_name]
      group_wait: 10s
      group_interval: 1m
      repeat_interval: 4h
      routes:
        - matchers: [severity=~"critical|warning"]
          receiver: webhook
    receivers:
      - name: lab
      - name: webhook
        webhook_configs:
          - url: http://webhook.istio-system.svc:8080/
            send_resolved: true
EOF
kubectl -n istio-system patch cm alertmanager --type merge --patch-file am-config.yaml
```

- `route` is the decision tree: everything goes to `lab`, except alerts with `severity` `critical` or `warning`: they go to `webhook`.
- `group_by`: alerts with the same `alertname` and service are sent in **one** notification. `group_wait` is how long Alertmanager waits for more alerts of the same group before the first notification.
- `send_resolved: true`: you also get a message when the problem is gone.

The Alertmanager has no reload container. Wait **one to two minutes** (same ConfigMap delay), then tell it to read the file:

```
kubectl -n istio-system exec deploy/alertmanager -- wget -qO- --post-data= localhost:9093/-/reload
```

Check in the Alertmanager page, menu **Status**: the configuration shows the receiver `webhook`.

## Step 5: Break the service

Open a **second terminal**. This sends one good and one failing request, over and over, and stops after 3 minutes. That is **50 percent errors**:

```
kubectl -n alert-test exec client -- timeout 180 sh -c 'while true; do curl -s -o /dev/null http://httpbin:8000/status/200; curl -s -o /dev/null http://httpbin:8000/status/500; sleep 0.5; done'
```

Watch in the first terminal and in the browser. Measured in our lab, counted from the start of the traffic:

| Time | Where | What |
|---|---|---|
| about 0:50 | Prometheus, **Alerts** | `HighErrorRate` is `pending` (yellow): true, but not yet for one minute |
| about 1:40 | Prometheus, **Alerts** | `firing` (red) |
| about 1:40 | Alertmanager, `/#/alerts` | the alert appears |
| a few seconds later | receiver | the notification arrived |

What you see in Prometheus, menu **Alerts**: the group `istio-mesh` (from the key `alerts`) with both rules, `HighErrorRate` is `FIRING`. The group `lab` with the rules of the lab is above it.

![Prometheus, page Alerts: group lab with Watchdog firing, TargetDown inactive, CertificateExpiresSoon pending; group istio-mesh with HighErrorRate and HighLatencyP99 firing](/images/alerting-1-prometheus-alerts.png)

Open the rule (click the arrow) to see what Prometheus knows: the query, `for: 1m`, the labels, the text of the summary, and below it the alert itself with its state, the time it is active and the current value (here 0.33, a third of the requests fail).

![Prometheus: the rule HighErrorRate opened. The query, for 1m, severity critical, and the firing alert for httpbin with value 0.328](/images/alerting-2-prometheus-rule-firing.png)

In the Alertmanager page (`/#/alerts`) the same alert is there once it fires, grouped by the receiver and by the labels from `group_by`: `Watchdog` goes to `lab`, `HighErrorRate` goes to `webhook`. (The picture in step 6 shows this page.)

Read the notification:

```
kubectl -n istio-system logs deploy/webhook | grep -e '"status"' -e '"alertname"' -e '"summary"'
```

You see `"status": "firing"`, `"alertname": "HighErrorRate"` and the summary text from the rule. When the traffic stops, the alert goes away after one or two minutes, and a second message with `"status": "resolved"` arrives.

You may see one more alert in the Alertmanager that you did not create: `CertificateExpiresSoon`. It belongs to the certificate exercise (the lab uses certificates with a short life), it is a real alert, and the webhook gets it too because its `severity` is `warning`.

## Step 6: Silence an alert

A silence tells the Alertmanager: do not send notifications for alerts that match this, for some time. The rule in Prometheus does not change, and the alert still **fires** there.

We silence the latency alert **before** it fires, and then make it fire.

**1. Create the silence.** In the Alertmanager page choose **Silences**, then **New Silence**. Matcher: name `alertname`, value `HighLatencyP99`. Duration 30 minutes. Fill in a creator and a comment, and save.

Without a browser, the same thing through the API of the Alertmanager:

```
kubectl -n istio-system exec deploy/alertmanager -- wget -qO- localhost:9093/api/v2/silences --header='Content-Type: application/json' --post-data="{\"matchers\":[{\"name\":\"alertname\",\"value\":\"HighLatencyP99\",\"isRegex\":false,\"isEqual\":true}],\"startsAt\":\"$(date -u +%Y-%m-%dT%H:%M:%S.000Z)\",\"endsAt\":\"$(date -u -d '+30 min' +%Y-%m-%dT%H:%M:%S.000Z)\",\"createdBy\":\"me\",\"comment\":\"exercise\"}"
```

The answer is the id of the silence. (We tested the command. We did not click through the web page.)

**2. Make the service slow.** `/delay/2` answers after 2 seconds, which is far above the 1 second of the rule. Four parallel loops, about 4 minutes, then the command ends by itself:

```
kubectl -n alert-test exec client -- sh -c 'for j in 1 2 3 4; do (for i in $(seq 1 120); do curl -s -m 6 -o /dev/null http://httpbin:8000/delay/2; done) & done; wait'
```

**3. Watch.** Measured in our lab, counted from the start of the traffic:

| Time | Where | What |
|---|---|---|
| about 1:10 | Prometheus, **Alerts** | `HighLatencyP99` is `pending` |
| about 2:00 | Prometheus, **Alerts** | `firing` |
| about 2:00 | Alertmanager | the alert is there, but its state is `suppressed`, not `active` |

In the Alertmanager page, silenced alerts are hidden by default. If you do not see it, tick **Silenced** in the filter bar. The page then shows the three groups: `Watchdog` (receiver `lab`), `HighErrorRate` (receiver `webhook`, active) and `HighLatencyP99` (receiver `webhook`, with the red mark **Silenced**).

![Alertmanager, page Alerts: Watchdog for the receiver lab, HighErrorRate for the receiver webhook, HighLatencyP99 for the receiver webhook with the red mark Silenced](/images/alerting-3-alertmanager-alerts.png)
 You can also ask the API:

```
kubectl -n istio-system exec deploy/alertmanager -- wget -qO- localhost:9093/api/v2/alerts | python3 -m json.tool | grep -e alertname -e '"state"' -e silencedBy -A1
```

The page **Silences** lists the silence. The buttons **View**, **Edit** and **Expire** are in this line. Every silence has an end time:

![Alertmanager, page Silences: one active silence with the matcher alertname=HighLatencyP99, with the buttons View, Edit and Expire](/images/alerting-4-alertmanager-silences.png)

**4. Look at the receiver.** The rule fires in Prometheus, but the receiver got nothing for it:

```
kubectl -n istio-system logs deploy/webhook | grep -c '"alertname": "HighLatencyP99"'
```

The answer is `0`. Compare with `HighErrorRate` from step 5: its notifications are in the same log.

**5. Remove the silence.** In the page **Silences** open the silence and choose **Expire**. From now on the alert is `active` again and is sent to the receiver. (A silence is also gone when the Alertmanager pod restarts.)

A note on grouping: the route has `group_by: [alertname, destination_service_name]`. Two services with the same alert give **two** notifications. Change `group_by` to `[alertname]` and they come in **one** (not tested here). Decide by the question: who should read this, and do they want one message or one per service?

## What to take with you

- **Rules live in Prometheus, routing lives in Alertmanager.** A rule you create does not show in the Alertmanager until it fires.
- In this lab both are ConfigMaps, changed with `kubectl patch --patch-file`. There is no operator.
- `for:` keeps a short spike from waking somebody up. The price is the delay: our alert fired about 100 seconds after the errors began.
- Alerts need **labels** (`severity`, the service name) because the routing uses them. Put into the labels what you want to route and group on, and into the annotations what a human should read.
- The Alertmanager forgets silences when its pod restarts (here the data is in an `emptyDir`).

## With a Prometheus Operator it would look like this

> **Not tested.** There is no operator in this lab. This is for those who know `kube-prometheus-stack` from their own clusters.

| Task | This lab (no operator) | With the operator |
|---|---|---|
| Scrape the Envoy sidecars | already part of the Prometheus here | a `PodMonitor` (port 15090, path `/stats/prometheus`) |
| Create a rule | key `alerts` in the ConfigMap `prometheus`, with `patch` | a resource `PrometheusRule`, with `kubectl apply -f` |
| Rule is loaded | `configmap-reload`, 1 to 2 minutes | the operator renders the config and reloads, a few seconds |
| Routing and receivers | ConfigMap `alertmanager`, then reload | `AlertmanagerConfig` (per namespace) or the secret `alertmanager-<name>` |
| See the rules | Prometheus, **Alerts** | the same, plus `kubectl get prometheusrule -A` |

The same rule as a `PrometheusRule`:

```yaml
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: istio-mesh
  namespace: monitoring
  labels:
    release: prom        # must match the release name of the stack, otherwise Prometheus ignores the rule
spec:
  groups:
    - name: istio-mesh
      rules:
        - alert: HighErrorRate
          expr: |
            sum by (destination_service_name, destination_workload_namespace) (rate(istio_requests_total{reporter="destination",response_code=~"5.."}[1m]))
            /
            sum by (destination_service_name, destination_workload_namespace) (rate(istio_requests_total{reporter="destination"}[1m])) > 0.05
          for: 1m
          labels: {severity: critical}
          annotations:
            summary: "{{ $labels.destination_service_name }}: more than 5% 5xx"
```

The body (`groups`, `rules`, `alert`, `expr`, `for`, `labels`) is **identical**. Only the wrapper `apiVersion`, `kind`, `metadata` is new, and you apply the file as its own resource instead of patching a shared ConfigMap. That is the big advantage of the operator: every rule is its own Kubernetes resource, which fits GitOps and one rule file per team.

Two traps with the operator:

- The label `release: <release name>` is missing or wrong: the rule does not show up in Prometheus. Check with `kubectl get prometheus -A -o jsonpath='{.items[*].spec.ruleSelector}'`.
- An `AlertmanagerConfig` gets a namespace matcher from the operator by default (`matcherStrategy`). Alerts from other namespaces then do not reach its receiver.

## Troubleshooting

| What you see | Why |
|---|---|
| Rule is not in the Alertmanager | Rules are in Prometheus. The Alertmanager shows only firing alerts |
| 404 in the Alertmanager page | The address is `/#/alerts`, not `/alerts` |
| New rule does not show up | Wrong indentation in the heredoc, or you did not wait two minutes yet. Log: `kubectl -n istio-system logs deploy/prometheus -c prometheus-server` |
| `istio_requests_total` is empty | The namespace has no label `istio-injection=enabled`, or the pods are `1/1` instead of `2/2` |
| Alert fires, but no message at the receiver | Alertmanager not reloaded yet, or `severity` of the alert does not match `routes.matchers` |
| `no matches for kind "PrometheusRule"` | No operator here: patch the ConfigMap |

## Clean up

```
kubectl delete ns alert-test
kubectl -n istio-system delete deploy/webhook svc/webhook
kubectl -n istio-system patch cm prometheus --type merge -p '{"data":{"alerts":"{}"}}'
rm -f prom-rules.yaml am-config.yaml
```

The route to the webhook can stay in the Alertmanager. Without the webhook the notifications go nowhere, the alerts are still in the page.
