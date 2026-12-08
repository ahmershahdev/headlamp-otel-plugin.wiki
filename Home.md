<p align="center">
  <img src="https://raw.githubusercontent.com/ahmershahdev/headlamp-otel-plugin/main/assets/logo.png" alt="Headlamp OpenTelemetry plugin logo" width="112">
</p>

# Headlamp OpenTelemetry Plugin

Find where OpenTelemetry configuration needs attention in Kubernetes. Use **OpenTelemetry → Cluster health** to find an issue, then follow the workload path to check injection, per-signal destinations, Service backends, and collector pipelines.

[![Cluster health filtered to the demo workload with no ready Service backends](https://raw.githubusercontent.com/ahmershahdev/headlamp-otel-plugin/main/assets/screenshots/cluster-health.png)](https://github.com/ahmershahdev/headlamp-otel-plugin/wiki/Live-demo-screenshots)

| Guide | Use it to |
| --- | --- |
| [Install and run](https://github.com/ahmershahdev/headlamp-otel-plugin/wiki/Install-and-run) | Install from the catalog, grant read access, or start the local kind demo |
| [Inspect telemetry resources](https://github.com/ahmershahdev/headlamp-otel-plugin/wiki/Inspect-telemetry-resources) | Understand each view and the resources it reads |
| [Troubleshoot telemetry](https://github.com/ahmershahdev/headlamp-otel-plugin/wiki/Troubleshoot-telemetry) | Follow each signal from the workload to its collector |
| [Architecture and resource model](https://github.com/ahmershahdev/headlamp-otel-plugin/wiki/Architecture-and-resource-model) | See how resources relate and how the plugin builds diagnostics |
| [Live demo screenshots](https://github.com/ahmershahdev/headlamp-otel-plugin/wiki/Live-demo-screenshots) | See verified Headlamp views for healthy and broken configurations |
| [Troubleshoot and develop](https://github.com/ahmershahdev/headlamp-otel-plugin/wiki/Troubleshoot-and-develop) | Fix setup issues and reproduce the read-only browser tests |

## Walkthrough and write-ups

The narrated walkthrough follows the verified kind demo from Cluster health through the workload path to the collector pipelines. The article reproduces a Service with no ready backends. The case study explains the design and read-only tests.

[Portfolio project](https://ahmershah.dev/projects/headlamp-otel-plugin) · [Watch the walkthrough (1:30)](https://ahmershah.dev/projects/headlamp-otel-plugin/walkthrough-720.mp4) · [Troubleshooting article](https://ahmershah.dev/blogs/otlp-service-with-no-ready-backends) · [Engineering case study](https://ahmershah.dev/blogs/headlamp-otel-plugin-case-study)

[Source repository](https://github.com/ahmershahdev/headlamp-otel-plugin) · [Artifact Hub](https://artifacthub.io/packages/headlamp/headlamp-otel-plugin/headlamp-otel-plugin) · [Owner website](https://ahmershah.dev) · [support@ahmershah.dev](mailto:support@ahmershah.dev)
