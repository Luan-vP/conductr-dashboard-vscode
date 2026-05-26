# conductr-dashboard-vscode

VSCode extension that consumes the [`conductr`](https://github.com/Luan-vP/conductr) daemon and renders a read-only dashboard for projects, PRs, cadence schedules, and idle findings.

This is one of two outlets (the other is [`conductr-dashboard-android`](https://github.com/Luan-vP/conductr-dashboard-android)). Both consume the same data model + command surface, defined in [`docs/dashboard-api.md`](https://github.com/Luan-vP/conductr/blob/develop/docs/dashboard-api.md) of the main `conductr` repo.

## Status

Scaffolding pending — see issue [Luan-vP/conductr#150](https://github.com/Luan-vP/conductr/issues/150) for the v1 implementation plan.

## Architecture

- Connects to the conductr daemon via Unix socket (`/run/user/<uid>/conductr-daemon.sock`).
- Subscribes to the daemon's SSE channel for push updates.
- Imports `@conductr/dashboard-core` (npm package built from [`crates/conductr-dashboard-core`](https://github.com/Luan-vP/conductr)) for shared types and assembly logic.
- v1 is read-only: no triggering orchestrate, no merging PRs from the extension. Commands ship with daemon v2 + this extension's v2 surface.

## v1 panels

1. **Conductr sidebar** — explorer-view tree of projects, cadence, pod health.
2. **Status bar item** — cycle / PR / finding counts at a glance.
3. **Cadence staff webview** — musical-notation render of the schedule.
4. **Idle findings inbox webview** — all open `idle-finding` issues grouped by severity.
5. **PR triage webview** — open PRs grouped by repo and status.

## Cross-links

- API contract: [Luan-vP/conductr#146](https://github.com/Luan-vP/conductr/issues/146)
- Daemon v1: [Luan-vP/conductr#147](https://github.com/Luan-vP/conductr/issues/147)
- Dashboard core crate: [Luan-vP/conductr#149](https://github.com/Luan-vP/conductr/issues/149)
- Sister outlet (Android): [conductr-dashboard-android](https://github.com/Luan-vP/conductr-dashboard-android)
