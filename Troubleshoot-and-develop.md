# Troubleshoot and develop

- **OpenTelemetry is missing from the sidebar.** Check **Settings → Plugins** in Headlamp, confirm the plugin archive extracted into its own directory, and restart Headlamp.
- **A resource list is empty or reports an access error.** Confirm the cluster context and allowed namespaces. The plugin uses Headlamp's Kubernetes credentials. Check `get`, `list`, and `watch` permissions for the Operator APIs. The workload map and diagnostics also read standard Kubernetes workload resources, pods, namespaces, and events.
- **A workload has no injection evidence.** Check annotations on the pod template and namespace, verify that the referenced Instrumentation exists, and inspect the actual pod for the Operator's injected containers. Compare its creation time with the Instrumentation and workload configuration.
- **The demo stalls on image pulls.** Use the installer output and `kubectl --kubeconfig demo/kubeconfig get pods -A` to find the failing registry or image once kind has created the cluster.

Run the same checks as CI before pushing changes.

```sh
npm run lint
npm run tsc
npm test
npm run build
```

Read the repository’s [contribution guide](https://github.com/ahmershahdev/headlamp-otel-plugin) for the development workflow.
