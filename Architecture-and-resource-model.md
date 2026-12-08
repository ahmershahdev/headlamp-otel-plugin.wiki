The plugin registers views inside Headlamp and uses the Headlamp SDK to read the selected clusters. React views render the results of pure TypeScript models for collector configuration, injection mapping, OTLP destinations, and health findings. [Plugin entry point](https://github.com/ahmershahdev/headlamp-otel-plugin/blob/main/src/index.tsx) · [Model code](https://github.com/ahmershahdev/headlamp-otel-plugin/tree/main/src/model)

## Resource relationships

This ERD shows Kubernetes objects and the observations derived by the plugin. An annotation requests Instrumentation. An inferred DNS name links an observation to a Service, and the Service's labels and owner references link it to EndpointSlices and a collector.

```mermaid
erDiagram
    WORKLOAD o|..o{ POD : "owns through controller chain"
    WORKLOAD o|..o{ INJECTION_REQUEST : "requests on template"
    POD o|..o{ INJECTION_REQUEST : "requests or inherits"
    INSTRUMENTATION o|..o{ INJECTION_REQUEST : "resolves request"
    INJECTION_REQUEST ||--|{ OTLP_OBSERVATION : "yields per signal"
    SERVICE o|..o{ OTLP_OBSERVATION : "matches inferred DNS target"
    SERVICE ||..o{ ENDPOINT_SLICE : "matches service name label"
    ENDPOINT_SLICE ||--o{ BACKEND : "lists"
    COLLECTOR o|..o{ SERVICE : "owns when reference matches"
    COLLECTOR ||--o{ PIPELINE : "defines"
    PIPELINE }o..o{ COMPONENT : "references"

    INSTRUMENTATION {
        string namespace
        string name
    }
    OTLP_OBSERVATION {
        string signal
        string source
        string state
    }
    SERVICE {
        string namespace
        string name
    }
    BACKEND {
        string targetUid
        boolean ready
        boolean terminating
    }
    PIPELINE {
        string name
        string signal
    }
```

An injection request belongs to one subject, either a workload template or a pod. It can inherit a namespace annotation. An OTLP observation links to a Service only when the target can be inferred and matched in the same cluster. A Service links to a collector only when a matching owner reference has the same name, namespace, and UID. Pipeline components are scoped to their collector. Target allocator settings can be embedded in a collector, and the plugin also lists standalone TargetAllocator resources where the API exists.

## Workload path

```mermaid
sequenceDiagram
    actor User
    participant UI as Headlamp plugin
    participant API as Kubernetes API via Headlamp SDK
    participant Model as TypeScript model

    User->>UI: Open a workload path
    UI->>API: Read visible workload, pod, and Instrumentation data
    API-->>UI: Objects allowed by cluster and namespace permissions
    UI->>Model: Resolve injection and OTLP destinations by signal
    Model-->>UI: Signal observations and inferred Service targets
    opt Selected destination matches a Service
        UI->>API: Read Service, EndpointSlices, and collector data
        API-->>UI: Ports, endpoints, and ownership
        UI->>Model: Evaluate backend readiness and collector configuration
        Model-->>UI: Service status and collector diagnostics
    end
    UI-->>User: Show evidence for the selected workload and signal
```

This sequence shows the data dependencies. Headlamp can reuse list data across views. The plugin reports configuration and observed readiness. Live telemetry delivery can be checked in collector logs and the destination backend. [Troubleshooting decision flow](https://github.com/ahmershahdev/headlamp-otel-plugin/wiki/Troubleshoot-telemetry)
