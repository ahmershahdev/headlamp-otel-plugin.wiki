## Install in Headlamp Desktop

1. Open **Plugin Catalog** and clear **Only official plugins**.
2. Search for **OpenTelemetry Operator** and install the plugin.
3. Select your Kubernetes cluster and open **OpenTelemetry** in the sidebar.

The catalog serves tagged releases. To try the current source, build and package it with Node.js 22. [Artifact Hub](https://artifacthub.io/packages/headlamp/headlamp-otel-plugin/headlamp-otel-plugin) · [GitHub releases](https://github.com/ahmershahdev/headlamp-otel-plugin/releases)

```sh
npm ci
npm run build
npm run package
```

Extract the plugin archive into your installation's Headlamp plugin directory and restart Headlamp. [Headlamp manual installation](https://headlamp.dev/docs/latest/development/plugins/building/#manual-installation)

## Kubernetes permissions

The plugin uses Headlamp's authenticated Kubernetes client and selected clusters. Grant `get`, `list`, and `watch` on the resources needed by the views.

| API group | Resources |
| --- | --- |
| Core | `namespaces`, `pods`, `services`, `events` |
| `apps` | `deployments`, `replicasets`, `statefulsets`, `daemonsets` |
| `batch` | `jobs`, `cronjobs` |
| `discovery.k8s.io` | `endpointslices` |
| `opentelemetry.io` | `opentelemetrycollectors`, `instrumentations`, `targetallocators` where served |

An inaccessible read can leave Cluster health results incomplete. The demo role shows the permissions used by the read-only browser tests. [Demo reader role](https://github.com/ahmershahdev/headlamp-otel-plugin/blob/main/demo/reader.yaml)

## Run the read-only kind demo

Use Node.js 22, PowerShell, Docker, kind, and kubectl. From the repository root, run the commands below.

```powershell
npm ci
./demo/kind.ps1
npm run build
$collectors = ./demo/headlamp.ps1 -ReadOnly
$collectors
```

Open the printed URL. The preview binds to localhost and authenticates using a short-lived token for `otel-demo-reader`. The cluster provisioning script writes a local kubeconfig to `demo/kubeconfig`, which you can import into Headlamp Desktop for manual exploration. The browser preview creates its own reader credentials.

- Open **Collectors → demo** to inspect the traces and metrics pipelines.
- Open **Workload map → instrumented → Open path** in `otel-demo` to see a healthy collector Service.
- In **Cluster health**, select `otel-demo-incidents` to explore an unavailable port, an unavailable Instrumentation, and a Service with no ready backends.
- Open **Target allocators → scrape** to inspect collector-level allocation settings.

To refresh the one-hour reader token, stop the preview and launch it again with `./demo/headlamp.ps1 -ReadOnly`. To clean up the demo entirely, stop the preview and delete the named kind cluster.

```powershell
docker stop headlamp-otel-demo-ui
kind delete cluster --name headlamp-otel-demo
```

[Live screenshots](https://github.com/ahmershahdev/headlamp-otel-plugin/wiki/Live-demo-screenshots) · [Repeat the browser tests](https://github.com/ahmershahdev/headlamp-otel-plugin/wiki/Troubleshoot-and-develop#repeat-the-browser-tests)
