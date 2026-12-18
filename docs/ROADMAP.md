# Development Roadmap

## Status legend

- **NOT STARTED** — no implementation work has been performed.
- **IN PROGRESS** — work is actively being performed.
- **IMPLEMENTED** — code exists for the described capability.
- **TESTED** — the stated tests were actually run and passed.
- **VERIFIED** — behavior was confirmed in the target runtime/environment.

Documentation status must never be confused with implementation status.

## Current status

The repository was empty when documentation work began. The following milestones are plans and are **NOT STARTED**.

## Milestone 0 — Product and architecture baseline

Deliverables:

- Product specification.
- Technical architecture.
- Development roadmap.
- Architecture decision record.
- MVP acceptance criteria.

Exit criteria:

- Product scope and integration modes are documented.
- Native embedding limitations are explicit.
- MVP scope is agreed before implementation begins.

## Milestone 1 — Desktop foundation

Scope:

- Initialize Tauri 2 project.
- Configure React and TypeScript.
- Create futuristic application shell.
- Build sidebar, workspace header, dock, and main canvas.
- Initialize SQLite and migrations.
- Add typed Tauri command boundary.

Acceptance criteria:

- Windows development build launches.
- UI navigation works.
- Local database initializes and persists.
- No native application management is claimed yet.

## Milestone 2 — Embedded web workspace

Scope:

- Register a website.
- Create and display multiple web panels.
- Add panel navigation and loading/error states.
- Implement resize and rearrange behavior.
- Persist layouts.
- Establish webview origin and permission policies.

Acceptance criteria:

- Two or more web applications can be used independently.
- A failed panel does not crash the shell.
- Layout survives application restart.
- Webview storage isolation is verified for the chosen implementation.

## Milestone 3 — Native application manager

Scope:

- Register executable/shortcut targets.
- Validate launch targets.
- Launch native applications.
- Enumerate processes and top-level windows.
- Associate windows with processes.
- Focus, minimize, restore, and reposition supported windows.

Acceptance criteria:

- At least one standard Windows application can be registered and launched.
- Running process and window states are represented accurately.
- Unsupported operations report explicit errors.
- Workspace exit does not unexpectedly terminate target applications.

## Milestone 4 — Hybrid workspace coordination

Scope:

- Show embedded and external applications in one workspace view.
- Associate native windows with workspace profiles.
- Provide external-window management controls.
- Implement optional native embedding experiments behind a capability flag.
- Add fallback to managed external-window mode.

Acceptance criteria:

- Web panels and at least one managed native application can be used in the same work session.
- UI clearly distinguishes embedded panels from external windows.
- Native embedding is enabled only for tested compatible applications.
- Failure to embed falls back without losing the application process.

## Milestone 5 — Profiles and session recovery

Scope:

- Create and manage workspace profiles.
- Save layouts and application assignments.
- Restore embedded web panels.
- Reconnect to existing native windows.
- Prevent duplicate launches.
- Add optional per-profile auto-launch settings.

Acceptance criteria:

- A user can save and reopen a workspace.
- Existing native windows are detected where possible.
- Missing applications do not block restoration.
- Auto-launch is user-configurable.

## Milestone 6 — Productivity and release hardening

Scope:

- Activity/status center.
- Supported notifications.
- Workspace templates.
- Accessibility improvements.
- Performance profiling.
- Security review.
- Installer and update strategy.
- User documentation.

Acceptance criteria:

- Core MVP tests pass on supported Windows versions.
- Installer can install and uninstall cleanly.
- Security and permission behavior is documented.
- Known compatibility limitations are published.

## MVP definition

The MVP is complete when it can:

1. Launch as a Windows desktop application.
2. Display at least two independent embedded web applications.
3. Resize and arrange those panels.
4. Register and launch a native Windows application.
5. Detect and display native process/window state.
6. Focus and minimize/restore a supported native window.
7. Save a workspace layout locally.
8. Restore the layout after restarting the workspace.

Native window embedding is a post-MVP capability unless a tested proof of concept demonstrates that it is reliable for the selected target applications.

## Hardware and performance target

The initial performance test profile should include a representative mid-range Windows PC:

- Intel Core i7 6th generation class CPU.
- 16 GB RAM.
- Discrete GPU comparable to an RX 580 8 GB.
- 144 Hz display.

This is a target test profile, not a claim that performance has been measured. The application should also be tested on integrated graphics and lower-resolution displays.

## Release gates

No milestone should be marked complete based only on code being written.

For each milestone, record:

- Commit SHA.
- Files changed.
- Build command and result.
- Test command and result.
- Runtime environment.
- Screenshots or logs where useful.
- Known limitations.
- Explicit status for implemented, committed, pushed, tested, and verified.

A successful build does not prove runtime correctness. A pushed commit does not prove deployment or end-user behavior.
