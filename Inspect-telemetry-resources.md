# Inspect telemetry resources

| View | What to check |
| --- | --- |
| Collectors | Namespace, mode, replicas, readiness, and age. Open a collector to inspect its pipeline graph. |
| Collector diagnostics | Undefined or unused components, missing exporters, unready collector pods, and Operator events for the collector. |
| Instrumentation | The configured exporter endpoint, context propagation, and sampler. |
| Workload map | Pod or workload annotations, the referenced Instrumentation, and the number of visible pods with injection evidence. |
| Target allocators | Collector-level settings and standalone TargetAllocator resources when the Operator serves that API. |

Each pipeline lane shows receivers, processors in execution order, and exporters. Pipeline lanes describe the collector’s configuration. For delivery health, use collector logs and your telemetry backend.

The workload map uses visible pod data. An init container shows that the Operator added instrumentation to a pod. Application startup and successful export depend on the workload and its endpoint.
