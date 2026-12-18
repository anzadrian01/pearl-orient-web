# Architecture Decision Records

This file records decisions that shape the product. Update it when a decision changes; do not silently rewrite history.

## ADR-001 — Hybrid Windows desktop product

**Status:** Accepted

**Decision:** Build a Windows desktop application that combines embedded web applications with native Windows application management.

**Reason:** The core user need is to reduce switching between web and desktop applications without requiring users to stop using their existing tools.

**Consequences:** The product needs both a webview integration layer and a native Windows integration layer.

## ADR-002 — Support multiple native integration levels

**Status:** Accepted

**Decision:** Support embedded, managed-external-window, and launch-and-monitor modes.

**Reason:** Not every native Windows application can be safely embedded in another window.

**Consequences:** Application capabilities must be declared and tested. External-window management is the default fallback.

## ADR-003 — Tauri 2, React, TypeScript, and Rust

**Status:** Proposed for implementation

**Decision:** Use Tauri 2 for the desktop shell, React and TypeScript for the frontend, and Rust for native integration.

**Reason:** This separates presentation from native operations and provides a relatively lightweight Windows desktop architecture.

**Consequences:** Tauri capabilities and command permissions must be carefully configured. WebView2 availability and version behavior must be tested on target Windows installations.

## ADR-004 — SQLite local-first persistence

**Status:** Accepted

**Decision:** Use SQLite for workspace profiles, application metadata, layouts, preferences, and session metadata.

**Reason:** Core workspace configuration should work offline and not require a hosted account.

**Consequences:** Database migrations, backups, and schema versioning are required.

## ADR-005 — Native embedding is capability-gated

**Status:** Accepted

**Decision:** Do not promise that every Windows application can be embedded. Test embedding per application and fall back to a normal external window.

**Reason:** Native applications differ in window ownership, rendering, input, focus, DPI, privilege level, and popup behavior.

**Consequences:** The first MVP proves external-window management. Native embedding is a later, opt-in compatibility feature.

## ADR-006 — Documentation precedes implementation

**Status:** Accepted

**Decision:** Establish product scope, architecture, roadmap, and acceptance criteria before adding application code.

**Reason:** The product has meaningful platform and compatibility risks. Documenting the intended behavior reduces rework and prevents overpromising.

**Consequences:** The repository may initially contain documentation only. Documentation must not be reported as a working prototype.
