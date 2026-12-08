## Fix local setup problems

| Symptom | What to check |
| --- | --- |
| OpenTelemetry is missing from the sidebar | Confirm the plugin is installed under **Settings → Plugins**, check the plugin directory if installed manually, then restart Headlamp. |
| The resource list is empty or incomplete | Check the selected cluster, allowed namespaces, served CRDs, and Kubernetes read permissions. |
| Headlamp can no longer read resources in the demo | The reader token expires after an hour. Stop the demo container and run `./demo/headlamp.ps1 -ReadOnly` again. |
| The demo stalls on image pulls | Run `kubectl --kubeconfig demo/kubeconfig get pods -A` and inspect events for the affected pod. |
| The browser runner exits before opening Chrome | Install Google Chrome, start the reader demo, and pass the printed Collectors URL and Playwright install directory. |

[Installation and permissions](https://github.com/ahmershahdev/headlamp-otel-plugin/wiki/Install-and-run) · [Diagnose workload telemetry](https://github.com/ahmershahdev/headlamp-otel-plugin/wiki/Troubleshoot-telemetry)

## Development checks

After enabling **Load development plugins** in Headlamp Desktop under **Settings → Plugins → Advanced**, run `npm start` from the repository root. Before pushing a change, run the local checks.

```sh
npm ci
npm run lint
npm run tsc
npm run test:coverage
npm run build
```

Use a focused branch and submit a pull request. The protected `main` branch requires the build and tests, live kind verification, and SonarCloud analysis before squash merge. [Contribution guide](https://github.com/ahmershahdev/headlamp-otel-plugin/blob/main/CONTRIBUTING.md)

## Repeat the browser tests

Run the [read-only demo](https://github.com/ahmershahdev/headlamp-otel-plugin/wiki/Install-and-run#run-the-read-only-kind-demo) and reuse `$collectors` in the same PowerShell session. With Google Chrome installed, run the commands below.

```powershell
$browser = Join-Path ([IO.Path]::GetTempPath()) 'headlamp-otel-browser'
npm install --prefix $browser --ignore-scripts --no-save playwright@1.56.1
node demo/verify-headlamp.mjs $collectors demo/.headlamp/journeys $browser 3
```

Start with `user-journeys.json` in the output directory or CI's `headlamp-demo` artifact. It records the viewport, completed workflows, and the task and URL for failed rounds. Failed rounds also save screenshots and Playwright traces. [Browser report](https://github.com/ahmershahdev/headlamp-otel-plugin/actions/runs/48066201980/artifacts/16169307987)
