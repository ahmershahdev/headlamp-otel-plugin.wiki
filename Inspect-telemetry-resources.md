| View | What to check |
| --- | --- |
| **Collectors** | Name, namespace, mode, replicas, ready state, age, and pipeline graph |
| **Collector diagnostics** | Undefined or unused components, missing exporters, unready collector pods, and related Operator events |
| **Instrumentation** | Configured exporter endpoint, context propagators, and sampler |
| **Workload map** | Injection annotations, the resolved Instrumentation, and injection evidence from visible pods |
| **Open path** | OTLP destinations for traces, metrics, and logs, configuration source, Service port, ready EndpointSlice backends, and the collector link |
| **Cluster health** | Findings on visible workloads, filterable by cluster, namespace, and issue |
| **Target allocators** | Collector-level allocation settings and standalone resources when the installed Operator serves the API |

## Pipelines and API versions

The Collectors view reads `opentelemetry.io/v1beta1` first and supports `v1alpha1` on older clusters. The graph reads `spec.config.service.pipelines`. A lane shows the receiver set, ordered processors, and exporter set for one named pipeline. Instrumentation and standalone TargetAllocator use `opentelemetry.io/v1alpha1`.

## Injection and OTLP evidence

The workload map considers annotations on workload templates and pods, plus namespace defaults. A workload annotation of `true` can inherit a named namespace default. The view follows controller ownership to observed pods and looks for the Operator's language-specific init containers or, for Go, its sidecar. SDK-only requests are displayed without claiming that an agent was injected.

The workload path keeps destinations per signal and can show different observations during a rollout. A Service with ready EndpointSlices has eligible backends for the inspected port. Collector logs and the downstream telemetry backend provide delivery evidence. [Resource ERD](https://github.com/ahmershahdev/headlamp-otel-plugin/wiki/Architecture-and-resource-model#resource-relationships) · [Troubleshoot telemetry](https://github.com/ahmershahdev/headlamp-otel-plugin/wiki/Troubleshoot-telemetry)
