# Windows App Development CLI — WinApp CLI v0.8

Shared by [Khaled Hammadi on X](https://x.com/KhaledHammadi32/status/2126658435621998691), linking Microsoft's [Windows App Development CLI v0.8 announcement](https://devblogs.microsoft.com/ifdef-windows/windows-app-development-cli-v0-8/). The post's gist is that an AI coding agent can inspect and interact with a running Windows app, not just edit its source.

## What the v0.8 article covers

- **WinUI DevTools (experimental preview):** inspect the live visual tree, properties, bindings, and layout; try property changes; leave element-specific comments that an agent can read and resolve. Live property edits are experiments and disappear when the app restarts; update the source separately to keep a change.
- **Agent-accessible UI commands:** `winapp devtools inspect`, `search`, `get-source`, `get-property`, and `set-property`, with JSON output available for tools.
- **Performance profiling:** record and analyze WinUI activity with `winapp perf`; ETW timing is not a GPU or displayed-frame-rate measurement.
- **C++ projects:** build/run `.vcxproj` projects and package them as MSIX, with Visual Studio/Build Tools prerequisites.
- **Other updates:** unique identities for parallel checkouts, richer UI recordings, and additional UI automation controls.

The article dates from November 9, 2026 and calls the WinUI DevTools feature an experimental preview, so behavior may change. The guide says DevTools starts by default for supported WinUI projects launched via `winapp run`; it is not started by default in CI or Windows Sandbox and can be disabled with `--devtools off`. Use these commands only on apps you own or are authorized to inspect, and review agent-proposed source changes before accepting them.

## Upstream and your fork

- Upstream: [microsoft/winappCli](https://github.com/microsoft/winappCli) — MIT licensed.
- Your fork: [benyamin-persia/winappCli](https://github.com/benyamin-persia/winappCli) — GitHub confirms its parent is `microsoft/winappCli`.
- [v0.8.0 release](https://github.com/microsoft/winappCli/releases/tag/v0.8.0)

## Official guides linked from the article

- [WinUI DevTools guide](https://github.com/microsoft/winappCli/blob/main/docs/guides/devtools.md)
- [Advanced DevTools guide](https://github.com/microsoft/winappCli/blob/main/docs/guides/devtools-advanced.md)
- [WinUI performance guide](https://github.com/microsoft/winappCli/blob/main/docs/guides/winui-performance.md)
- [C++ project workflow and usage docs](https://github.com/microsoft/winappCli/blob/main/docs/usage.md)
- [Microsoft's WinApp CLI installation announcement](https://devblogs.microsoft.com/ifdef-windows/windows-app-development-cli-v0-8/)

The article's install options are `winget install Microsoft.WinAppCLI` or `npm install --save-dev @microsoft/winappcli`. Check the current release notes and Windows/Visual Studio prerequisites before installing.
