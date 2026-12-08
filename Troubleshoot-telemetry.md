## Follow a workload in Headlamp

1. In **OpenTelemetry → Cluster health**, select the cluster and namespace. Filter by **Issue**, then click **Open path** for the affected workload. You can also start from **Workload map**.
2. Check **Workload and Instrumentation**. Compare the requested Instrumentation with the pod count and injection evidence. For a missing agent, check the pod-template and namespace annotations, the resource reference, and when the pod was created.
3. In **OTLP endpoints**, check the relevant signal and its **Source**. Use **Inspect** to switch the Service panel to that destination. For a runtime-managed value, check the workload's configuration through your approved tools.
4. In **Kubernetes Service**, compare the configured port with the Service's TCP ports. Read the ready and total EndpointSlice backend counts. If the Service points to a collector, open its link.
5. Check **Collector** and **Diagnostics** for a pipeline for the signal, expected exporters, ready pods, and Operator events. Check collector logs and the telemetry backend to verify delivery.

```mermaid
flowchart TD
    Start["Open the workload path"] --> Injection{"Injection evidence matches the request?"}
    Injection -->|No| Policy["Check annotations, Instrumentation, and pod creation"]
    Injection -->|Yes or SDK-only| Endpoint{"Selected signal resolves to a Service?"}
    Endpoint -->|No| Env["Check runtime configuration, exporter choice, or external destination"]
    Endpoint -->|Yes| Port{"Service has the configured TCP port?"}
    Port -->|No| Config["Compare the endpoint, Service ports, and collector receivers"]
    Port -->|Yes| Backend{"Ready EndpointSlice backends?"}
    Backend -->|No| Pods["Check Service selectors and backing pod readiness"]
    Backend -->|Yes| Pipeline["Inspect collector pipelines, events, and downstream delivery"]
```

An **inaccessible** message indicates a read could not be completed. Check the selected cluster, allowed namespaces, and API permissions before treating the findings as complete.

## Reproduce the findings

| Demo workload | Where the path points |
| --- | --- |
| `instrumented` in `otel-demo` | Python injection and a ready `demo-collector:4318` Service for traces and metrics. OTLP logs are disabled. |
| `broken-port` in `otel-demo-incidents` | Destination port `9999`, which the collector Service does not expose |
| `missing-injection` in `otel-demo-incidents` | Unavailable Instrumentation and no observed injected init container |
| `no-ready-backends` in `otel-demo-incidents` | Matching Service and port with zero ready EndpointSlice backends |

[Start the demo](https://github.com/ahmershahdev/headlamp-otel-plugin/wiki/Install-and-run#run-the-read-only-kind-demo) · [See the verified screenshots](https://github.com/ahmershahdev/headlamp-otel-plugin/wiki/Live-demo-screenshots)
