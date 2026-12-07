# Install and run

## Install in Headlamp Desktop

Download the plugin archive from the repository’s releases, or build it locally using Node.js 22.

```sh
npm ci
npm run build
npm run package
```

Extract the archive into your Headlamp plugins directory, restart Headlamp, and look for **OpenTelemetry** in the cluster sidebar. The default desktop directory on Windows is `%APPDATA%/Headlamp/Config/plugins`. On macOS and Linux, it is `~/.config/Headlamp/plugins`. See the [Headlamp packaging guide](https://headlamp.dev/docs/latest/development/plugins/building/#manual-installation).

## Run the kind demo

With Docker running and PowerShell, kind, and kubectl available, run this from the repository root.

```powershell
./demo/kind.ps1
```

Import `demo/kubeconfig` into Headlamp and choose **kind-headlamp-otel-demo**. Open **OpenTelemetry → Collectors → demo** to inspect the traces and metrics pipelines. Then open the **Workload map** to see the Python example and **Target allocators** to inspect the Prometheus example.

The demo uses the `otel-demo` namespace. Its kubeconfig is local to the repository and is ignored by Git.

## Open the local browser preview

Build the plugin and start the demo Headlamp container after creating the kind cluster.

```powershell
npm run build
./demo/headlamp.ps1
```

Open the printed URL on `127.0.0.1`. The preview uses the demo cluster and listens on loopback. Stop it with `docker stop headlamp-otel-demo-ui`.
