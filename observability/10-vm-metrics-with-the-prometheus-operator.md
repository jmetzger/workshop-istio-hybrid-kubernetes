# A VM in the mesh and the Prometheus Operator: PodMonitor, ServiceMonitor or ScrapeConfig?

![A VM with the Prometheus Operator: PodMonitor and ServiceMonitor find no target, only a fixed address (ScrapeConfig, or hand-written Endpoints) reaches the VM](/images/vm-metrics-operator-objects.svg)

## What we do

In [Make the expiry of certificates visible](02-certificate-expiry.md) (step 7) the VM `a-vm1` is put into the certificate table. The Istio agent on the VM reports `istio_agent_cert_expiry_seconds` on port 15020, and we add a job `vm-agents` to the ConfigMap of the Prometheus.

The question of this page: **our lab has no Prometheus Operator, but many companies do. Can you scrape the VM there with a `PodMonitor` or a `ServiceMonitor`?**

Short answer:

| Monitor | Works for the VM? |
|---|---|
| `PodMonitor` | **No.** A VM is not a pod. There is nothing to select. |
| `ServiceMonitor` on the Service of the VM (`diameter-adapter`) | **No.** The Service has no endpoints in Kubernetes (see below). |
| `ServiceMonitor` on a Service **without selector** and an `Endpoints` object you write by hand | **Yes**, but you maintain the VM address yourself. |
| **`ScrapeConfig`** with a static address | **Yes. This is the right tool**, and the one-to-one replacement of our ConfigMap job. |

Measured on the test cluster `tln12` (cluster a, Istio 1.29.9, VM `a-vm1` in the mesh). **Our lab has no operator.** For the test we installed `kube-prometheus-stack` into a separate namespace `op-test` and removed it again afterwards (release, namespace and CRDs). Nothing of this runs on your cluster as it is.

## Why PodMonitor and ServiceMonitor do not see the VM

A `PodMonitor` looks at pods, a `ServiceMonitor` looks at the **endpoints of a Service**. Both come from Kubernetes. The VM is known only to **Istio** (as a `WorkloadEntry`), not to the Kubernetes endpoints controller:

```
kubectl -n vm get workloadentry,svc,endpoints
```

```
NAME                                                              AGE   ADDRESS
workloadentry.networking.istio.io/diameter-adapter-2a01-...-net1  4h    2a01:4f8:c015:961a::1

NAME                       TYPE        CLUSTER-IP           PORT(S)
service/diameter-adapter   ClusterIP   fd00:10:96::a:7a80   8000/TCP

NAME                         ENDPOINTS
endpoints/diameter-adapter   <none>
```

The Service `diameter-adapter` exists and Istio sends traffic to the VM through it, but its Kubernetes `Endpoints` are **empty**. A `ServiceMonitor` on it finds no target. Also, the port of that Service is 8000 (the application), the metrics are on 15020.

**Measured:**

| What we created (label `release: kps`) | Targets in Prometheus |
|---|---|
| `PodMonitor` for `app=diameter-adapter`, port 15020 | none |
| `ServiceMonitor` for `app=diameter-adapter` | none |

Both objects were accepted without an error. There is just nothing to scrape, and nothing tells you why.

## The tool for the VM: ScrapeConfig

A `ScrapeConfig` is the operator version of `static_configs`. It is the same job as in our ConfigMap:

```yaml
apiVersion: monitoring.coreos.com/v1alpha1
kind: ScrapeConfig
metadata:
  name: vm-agents
  namespace: vm
  labels:
    release: kps            # must match the selector of the Prometheus, see "The trap"
spec:
  staticConfigs:
  - targets:
    - v6-tln12-a-vm1.do.t3isp.de:15020
    labels:
      pod: a-vm1
```

Compare with the job from step 7 of the certificate exercise:

| ConfigMap job | `ScrapeConfig` |
|---|---|
| `job_name: vm-agents` | name of the object (the job becomes `scrapeConfig/<namespace>/<name>`) |
| `static_configs[].targets` | `spec.staticConfigs[].targets` |
| `static_configs[].labels` | `spec.staticConfigs[].labels` |

**Measured:** about a minute after `kubectl apply`, the target `scrapeConfig/vm/vm-agents` was `up` and `istio_agent_cert_expiry_seconds{pod="a-vm1"}` returned the remaining seconds (457 at that moment). The label `pod: a-vm1` is what the certificate table shows as the name, so the dashboard works without a change.

### `ScrapeConfig` is still alpha

`ScrapeConfig` is `monitoring.coreos.com/v1alpha1`. `ServiceMonitor`, `PodMonitor` and `PrometheusRule` are `v1`. We checked this on 2026-12-04: the current Prometheus Operator (v0.95.2, chart `kube-prometheus-stack` 94.4.2) serves the CRD **only as `v1alpha1`**, and its documentation says: *"the ScrapeConfig custom resource definition is currently at Alpha level and will be graduated to Beta in a future release."*

What this means for you:

- It works and is widely used. Alpha here means: **the fields can still change**, with fewer promises than for `v1`.
- Read the release notes of the operator before an upgrade, and look for changes to `ScrapeConfig`.
- When the version changes (to `v1beta1` later), you have to change `apiVersion` in your objects.
- If your team does not accept alpha objects, there is another way that is not a separate object: `spec.additionalScrapeConfigs` on the `Prometheus` resource. It points to a key of a Secret that holds plain Prometheus jobs (the same text as in our ConfigMap). The operator **appends** them to the configuration it generates. The documentation warns that you are responsible for the text being valid and that such jobs can break after a Prometheus upgrade, so read the Prometheus release notes. We did not test it.

## Option: ServiceMonitor with a Service without selector

If you want a `ServiceMonitor` anyway (for example because the team only allows that kind of object), you can build the Service and its endpoints yourself:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: vm-agent
  namespace: vm
  labels:
    app: vm-agent
spec:
  ipFamilies: [IPv6]
  ports:
  - {name: agent, port: 15020, protocol: TCP}
---
apiVersion: v1
kind: Endpoints
metadata:
  name: vm-agent
  namespace: vm
subsets:
- addresses:
  - ip: "2a01:4f8:c015:961a::1"        # the address of your VM
  ports:
  - {name: agent, port: 15020, protocol: TCP}
---
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: vm-agent
  namespace: vm
  labels:
    release: kps
spec:
  selector:
    matchLabels:
      app: vm-agent
  endpoints:
  - {port: agent, path: /metrics}
```

**Measured:** target `serviceMonitor/vm/vm-agent/0` was `up` with `http://[2a01:4f8:c015:961a::1]:15020/metrics`.

Things to know:

- **A hand-written `EndpointSlice` alone is not enough.** We tried it first: no target appeared. The operator reads `Endpoints` by default (`serviceDiscoveryRole` of the Prometheus is empty, meaning `Endpoints`). Kubernetes mirrors an `Endpoints` object into a slice, but not the other way round. Write the `Endpoints`.
- The VM address is **hard-coded in the cluster**. If the VM gets a new address, the `Endpoints` are wrong and nobody updates them. The DNS name in the `ScrapeConfig` does not have this problem.
- The metric gets the labels of the Service (`job="vm-agent"`, `instance="[2a01:...]:15020"`), **not** `pod="a-vm1"`. To get the name in the certificate table, add `targetLabels` or a `relabelings` rule that sets `pod`.

## The trap: the label `release`

The Prometheus of the operator only takes monitors and scrape configs whose labels match its selector. With `kube-prometheus-stack` this is `release: <name of the Helm release>`:

```
kubectl -n op-test get prometheus -o jsonpath='{.items[0].spec.scrapeConfigSelector}'
```

```
{"matchLabels":{"release":"kps"}}
```

Without the label, `kubectl apply` works and nothing is scraped. No error, no warning. (In an earlier test with pods and services we measured exactly this: only the 3 own targets of the chart, until we added `release=kps`; then all targets were `up` after about 75 seconds.) To take everything without labels, set these in the chart values:

```yaml
prometheus:
  prometheusSpec:
    serviceMonitorSelectorNilUsesHelmValues: false
    podMonitorSelectorNilUsesHelmValues: false
    scrapeConfigSelectorNilUsesHelmValues: false
    ruleSelectorNilUsesHelmValues: false
```

Also check `scrapeConfigNamespaceSelector` and the other namespace selectors if you restrict them.

## The alert rule for the VM

The rule is the same as for every other workload, as a `PrometheusRule` instead of the key `alerts` in the ConfigMap. The metric of the agent counts in seconds, so it works with our 10-minute certificates:

```yaml
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: vm-cert
  namespace: vm
  labels:
    release: kps
spec:
  groups:
  - name: vm-cert
    rules:
    - alert: VMAgentCertificateExpiring
      expr: istio_agent_cert_expiry_seconds{pod="a-vm1"} < 120
      for: 1m
      labels: {severity: warning}
```

This rule was **not run** in the test (only the scraping of the VM was). For real certificates with 24 hours, use a longer threshold. Do not use `envoy_server_days_until_first_cert_expiring` for 10-minute certificates, it counts whole days and is always 0.

## Not tested

- The `PrometheusRule` for the VM above and the delivery to an Alertmanager (switched off in the test).
- A VM that is behind a firewall the Prometheus pod cannot reach. In our lab the pods reach the VM over IPv6.
- `Probe` or other ways to reach the VM.
