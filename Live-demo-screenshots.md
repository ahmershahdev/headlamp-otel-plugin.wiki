These captures came from Chrome running the Headlamp v0.46.0 demo with OpenTelemetry Operator v0.164.0 on kind. The tests used the `otel-demo-reader` identity. All five journeys passed in three browser contexts. [GitHub Actions run](https://github.com/ahmershahdev/headlamp-otel-plugin/actions/runs/48066201980) · [Report and original screenshots](https://github.com/ahmershahdev/headlamp-otel-plugin/actions/runs/48066201980/artifacts/16169307987)

## Cluster health

The **No ready backends** filter selects the incident in `otel-demo-incidents`. **Open path** opens the affected workload and keeps the selection on reload.

![Cluster health with cluster, namespace, and issue filters](https://raw.githubusercontent.com/ahmershahdev/headlamp-otel-plugin/main/assets/screenshots/cluster-health.png)

## Per-signal workload path

The demo workload reports Python injection evidence. Traces and metrics target `demo-collector:4318` from the pod environment. OTLP logs are disabled.

![Workload path showing Instrumentation and separate traces, metrics, and logs destinations](https://raw.githubusercontent.com/ahmershahdev/headlamp-otel-plugin/main/assets/screenshots/troubleshooting.png)

## Missing ready backends

The workload path shows `empty-collector:4318` for all three signals. Cluster health reports zero ready EndpointSlice backends for that Service.

![Workload path showing all three OTLP signals targeting the empty collector Service](https://raw.githubusercontent.com/ahmershahdev/headlamp-otel-plugin/main/assets/screenshots/incident-backends.png)

## Collector list and pipelines

The demo includes an OTLP collector and a Prometheus collector configured for target allocation. The traces pipeline passes through a batch processor.

![Collector list showing the demo and scrape collectors](https://raw.githubusercontent.com/ahmershahdev/headlamp-otel-plugin/main/assets/screenshots/collectors.png)

![Collector detail showing the traces and metrics pipelines](https://raw.githubusercontent.com/ahmershahdev/headlamp-otel-plugin/main/assets/screenshots/pipelines.png)

## Workload map

The map lists visible workloads with the requested language, Instrumentation, and observed injection evidence.

![Workload map with the healthy Python workload and incident fixtures](https://raw.githubusercontent.com/ahmershahdev/headlamp-otel-plugin/main/assets/screenshots/workloads.png)

[Watch the narrated walkthrough](https://ahmershah.dev/projects/headlamp-otel-plugin/walkthrough-720.mp4)
