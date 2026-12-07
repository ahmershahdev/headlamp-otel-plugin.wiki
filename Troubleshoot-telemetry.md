# Troubleshoot a workload's telemetry configuration

1. In Headlamp, open **OpenTelemetry / Workload map** and select the intended cluster and namespace.
2. Find the workload and language. Review the pod count under **Injection** and open **Open path**.
3. Follow the **Instrumentation** link to inspect the selected resource. If the workload has no pod injection evidence, compare the workload annotation, the selected resource, and the creation time of its pods.
4. Check the configured Service and port. For a supported Service DNS name, the plugin follows the Service's collector owner reference and verifies its namespace and UID. If the port is missing, compare the Instrumentation endpoint with the Service ports and the collector receiver configuration.
5. Follow the **Collector** link or review the pipelines in the panel. Each lane shows the configured receivers, processors, and exporters in order. Use **Diagnostics** to check collector pod readiness, configuration warnings, and Kubernetes events.

The path is based on Kubernetes configuration and pod evidence. Application-level overrides, endpoints outside the supported Service DNS patterns, and telemetry delivery to the exporter destination require separate verification.

## Live kind demo

Run the [kind demo](Install-and-run) and open the path for the Python workload named `instrumented` in `otel-demo`. It uses the `demo` Instrumentation and the `demo-collector` Service on port 4318.

![Headlamp showing the demo workload, Instrumentation, collector Service, and configured pipeline](https://raw.githubusercontent.com/wiki/ahmershahdev/headlamp-otel-plugin/assets/troubleshooting.png)

The screenshot comes from the [verified kind and Chrome run](https://github.com/ahmershahdev/headlamp-otel-plugin/actions/runs/47823313546).
