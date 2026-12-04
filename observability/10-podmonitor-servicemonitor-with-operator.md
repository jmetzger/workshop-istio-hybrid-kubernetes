# ServiceMonitor and PodMonitor: the same scraping with the Prometheus Operator

## What we do

In the exercises so far, Prometheus scrapes by a ConfigMap (the Istio sample add-on, **no operator**). In many companies Prometheus is installed with the **Prometheus Operator** (`kube-prometheus-stack`). There you do not edit a ConfigMap. You create **`ServiceMonitor`**, **`PodMonitor`** and **`PrometheusRule`** objects.

**Yes, it works for the certificate metrics too.** Same metrics, other place for the configuration.

In this page you:

1. Pick the right monitor for each source of certificate metrics.
2. Write a `ServiceMonitor` for the certificate exporter and for istiod, and a `PodMonitor` for the Envoy sidecars.
3. Write the alert rule as a `PrometheusRule`.
4. Meet the one trap that makes everything silently do nothing: the label `release`.

> **Our lab has no operator.** Nothing here runs on your cluster as it is. We tested it on the test cluster `tln12` (cluster a, Istio 1.29.9) with `kube-prometheus-stack` installed into a separate namespace, then removed it again (release, namespace and CRDs). If you want to try it yourself, install the chart into its own namespace first (see the end of the page).

## Which monitor for what

| Monitor | Selects | In our mesh |
|---|---|---|
| `ServiceMonitor` | **Services** (labels, port name) | the certificate exporter (`x509-certificate-exporter`), istiod |
| `PodMonitor` | **Pods** directly (labels, container port) | Envoy sidecars and gateways (port 15090). They have no service of their own. |

## The certificate metrics

| Metric | Source | In our lab |
|---|---|---|
| `x509_cert_not_after` | `x509-certificate-exporter` (port 9793) | present. This is the metric of the certificate exercise. |
| `envoy_server_days_until_first_cert_expiring` | sidecars and gateways (15090, `/stats/prometheus`) | present, but **always 0**: it counts whole days, and our certificates live 10 minutes |
| `citadel_server_root_cert_expiry_timestamp`, `citadel_server_cert_chain_expiry_timestamp` | istiod (15014) | **missing**: with `ISTIO_CA=csr` istio-csr issues the certificates, not istiod |

## 1. ServiceMonitor for the certificate exporter

The service of the exporter is headless and has a port named `metrics` (9793).

```yaml
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: x509-exporter
  namespace: istio-system
  labels:
    release: kps            # must match the selector of the Prometheus, see "The trap"
spec:
  selector:
    matchLabels:
      app.kubernetes.io/name: x509-certificate-exporter
  endpoints:
  - port: metrics
    interval: 30s
```

## 2. ServiceMonitor for istiod

The service `istiod` has a port named `http-monitoring` (15014).

```yaml
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: istiod
  namespace: istio-system
  labels:
    release: kps
spec:
  selector:
    matchLabels:
      app: istiod
  endpoints:
  - port: http-monitoring
    interval: 30s
```

## 3. PodMonitor for the Envoy sidecars and gateways

```yaml
apiVersion: monitoring.coreos.com/v1
kind: PodMonitor
metadata:
  name: envoy-stats
  namespace: istio-system
  labels:
    release: kps
spec:
  selector:
    matchExpressions:
    - {key: istio-prometheus-ignore, operator: DoesNotExist}
  namespaceSelector:
    any: true
  podMetricsEndpoints:
  - path: /stats/prometheus
    targetPort: 15090
    interval: 15s
```

Measured: 9 pods became targets (the Bookinfo sidecars and the ingress gateway), all `up`.

## 4. The alert rule as a PrometheusRule

```yaml
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: istio-certs
  namespace: istio-system
  labels:
    release: kps
spec:
  groups:
  - name: istio-certs
    rules:
    - alert: CertificateExpiresSoon
      expr: (x509_cert_not_after - time()) < 7 * 86400
      for: 5m
      labels: {severity: warning}
      annotations:
        summary: "Certificate {{ $labels.secret_name }} expires in less than 7 days"
```

The expression is the same as the rule `CertificateExpiresSoon` in our ConfigMap. In the test the rule was `ok` and `istiod-tls` was already `pending`. With a test threshold of `< 36500 * 86400` the rule fired at once for all 5 certificates.

**Do not use** `envoy_server_days_until_first_cert_expiring < 7` here. With 10-minute certificates the metric is always 0 and the rule goes `pending` immediately.

## The trap: the label `release`

The Prometheus of the operator only takes monitors and rules whose labels match its selector. With `kube-prometheus-stack` this is `release: <name of the Helm release>`:

```
kubectl -n op-test get prometheus -o jsonpath='{.items[0].spec.serviceMonitorSelector}'
{"matchLabels":{"release":"kps"}}
```

**Measured:** Without the label, `kubectl apply` created everything without an error, but Prometheus showed only its own 3 targets. No error, no warning. After `kubectl label ... release=kps` all 14 targets were `up` within about 75 seconds.

If you do not want to label every object, change the chart values:

```yaml
prometheus:
  prometheusSpec:
    serviceMonitorSelectorNilUsesHelmValues: false
    podMonitorSelectorNilUsesHelmValues: false
    ruleSelectorNilUsesHelmValues: false
```

Then Prometheus takes all monitors and rules in the cluster.

Also check `serviceMonitorNamespaceSelector` and `podMonitorNamespaceSelector`. By default the operator watches all namespaces. If you restrict it, `istio-system` must be in the list.

## Check it

```
kubectl -n istio-system get servicemonitor,podmonitor,prometheusrule
```

In the Prometheus UI: *Status*, *Targets* shows `serviceMonitor/istio-system/...` and `podMonitor/istio-system/...`. *Alerts* shows `CertificateExpiresSoon`. The query `count(x509_cert_not_after)` returned 5 in our test.

## Try it yourself (optional)

Only in a cluster where you may create CRDs, and only in its own namespace. The values below switch off everything we do not need:

```
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
cat > op-values.yaml <<'YAML'
alertmanager: {enabled: false}
grafana: {enabled: false}
nodeExporter: {enabled: false}
kubeStateMetrics: {enabled: false}
kubeApiServer: {enabled: false}
kubelet: {enabled: false}
kubeControllerManager: {enabled: false}
kubeEtcd: {enabled: false}
kubeScheduler: {enabled: false}
kubeProxy: {enabled: false}
coreDns: {enabled: false}
defaultRules: {create: false}
prometheusOperator:
  admissionWebhooks: {enabled: false}
  tls: {enabled: false}
prometheus:
  prometheusSpec:
    retention: 2h
YAML
helm upgrade --install kps prometheus-community/kube-prometheus-stack -n op-test --create-namespace -f op-values.yaml --wait
```

Clean up (the CRDs stay after `helm uninstall`, remove them by hand):

```
helm uninstall kps -n op-test
kubectl delete ns op-test
kubectl get crd -o name | grep monitoring.coreos.com | xargs kubectl delete
rm -f op-values.yaml
```

## Not tested

- Alertmanager and `AlertmanagerConfig` with the operator (switched off in the test). The rule fires in Prometheus, the delivery was not checked.
- `prometheusServiceMonitor.create=true` in the Helm chart of the certificate exporter (the chart can create the `ServiceMonitor` itself).
