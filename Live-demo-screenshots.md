# Live demo screenshots

These views were captured in Chrome against Headlamp 0.46.0 and a kind cluster running the OpenTelemetry Operator. The [verification run](https://github.com/ahmershahdev/headlamp-otel-plugin/actions/runs/47813883511) contains the screenshots and execution logs.

## Collectors

Two collector workloads are ready. The deployment receives OTLP data, and the StatefulSet uses a target allocator.

![Collector list with both workloads ready](https://raw.githubusercontent.com/wiki/ahmershahdev/headlamp-otel-plugin/assets/collectors.png)

## Pipelines

The `demo` collector shows its metrics and traces paths. Traces run through the batch processor.

![Live traces and metrics pipeline graph](https://raw.githubusercontent.com/wiki/ahmershahdev/headlamp-otel-plugin/assets/pipelines.png)

## Workload map

The Python deployment references the demo Instrumentation and has injection evidence on its running pod.

![Workload map showing Python injection evidence](https://raw.githubusercontent.com/wiki/ahmershahdev/headlamp-otel-plugin/assets/workloads.png)
