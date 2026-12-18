# Pearl Orient — Hybrid Desktop Workspace

> **Working product name:** TBD  
> **Status:** Documentation and architecture planning  
> **Target platform:** Windows 10 and Windows 11

Pearl Orient is a proposed hybrid desktop workspace that brings web applications and native Windows applications together in one customizable environment.

The central idea is simple:

**Keep the applications users need running, organize them in one workspace, and reduce constant window switching.**

The workspace is not intended to replace Windows or recreate a full browser. It is a productivity layer that coordinates web-based tools, supported desktop applications, layouts, and work sessions.

## Product direction

- **Application type:** Hybrid Windows desktop software
- **Visual direction:** Futuristic, dark, polished, modular interface
- **Web integration:** Embedded web applications using WebView2
- **Desktop integration:** Native Windows process and window management
- **Persistence:** Local-first configuration and workspace data
- **Proposed stack:** Tauri 2, React, TypeScript, Rust, SQLite

The product name is intentionally undecided. “Pearl Orient” is the repository/project identifier, not a finalized customer-facing brand.

## Core capabilities

1. Unified workspace dashboard
2. Embedded web application panels
3. Native Windows application registration and launching
4. Native window management and supported embedding
5. Resizable multi-panel layouts
6. Workspace profiles and templates
7. Application status monitoring
8. Session restoration
9. Notifications and activity center
10. Extensible integration model

## Native application compatibility

Not every Windows application can safely or reliably be embedded inside another window. The product will support capability-based integration:

- **Embedded:** Runs inside a workspace panel when technically supported.
- **Managed external window:** Remains a normal Windows window, but can be launched, focused, minimized, positioned, and tracked by the workspace.
- **Launch and monitor:** The workspace can start the application and report basic process state, but cannot embed or fully manage its UI.

The application must use the safest supported mode rather than forcing unsupported embedding.

## Documentation

- [Product specification](docs/PRODUCT-SPECIFICATION.md)
- [Technical architecture](docs/TECHNICAL-ARCHITECTURE.md)
- [Development roadmap and acceptance criteria](docs/ROADMAP.md)
- [Architecture decisions](docs/DECISIONS.md)

## Current implementation status

This repository was confirmed empty when the initial documentation was prepared. These files establish the product requirements and proposed architecture; they do **not** represent an implemented application.

No application code, installer, working prototype, or compatibility testing is claimed at this stage.

## Guiding principles

- Local-first by default.
- User-controlled application launching and session restoration.
- No unnecessary cloud dependency.
- Secure isolation between embedded web applications.
- Native operations exposed through narrow, permission-controlled commands.
- Incremental development with verifiable milestones.
- Never claim universal compatibility without testing.

## License

No license has been selected yet. Until a license is added, the repository's contents are not automatically granted an open-source license.
