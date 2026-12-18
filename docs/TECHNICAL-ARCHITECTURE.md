# Technical Architecture

## 1. Architecture overview

The proposed implementation is a local-first Windows desktop application using:

- Tauri 2 for the desktop shell and command boundary.
- React and TypeScript for the user interface.
- Rust for native Windows integration and application services.
- WebView2 for embedded web applications.
- SQLite for local configuration and workspace persistence.

This is a proposed architecture. No implementation is claimed by this document.

## 2. High-level architecture

```text
+------------------------------------------------------+
|                 React + TypeScript UI                |
|                                                      |
| Sidebar | Workspace Canvas | Dock | Activity | UI   |
+----------------------------+-------------------------+
                             |
                    Typed Tauri Commands
                             |
+----------------------------v-------------------------+
|                 Rust Application Core               |
|                                                      |
| Workspace Service | App Registry | Session Service  |
| Layout Service    | Status Service | Permission Gate |
+----------------------------+-------------------------+
                             |
             +---------------+----------------+
             |                                |
+------------v-------------+    +-------------v-------------+
|      Web Integration     |    |    Windows Integration    |
|                          |    |                           |
| WebView2 lifecycle       |    | Process discovery          |
| Navigation and origins   |    | Top-level window discovery |
| Per-app storage profiles |    | Focus/minimize/restore     |
| Permission mediation     |    | Position/resize (tested)   |
+------------+-------------+    | Optional embedding         |
             |                  +-------------+-------------+
             |                                |
             +---------------+----------------+
                             |
+----------------------------v-------------------------+
|                    SQLite / Local Data               |
| Workspaces | Applications | Layouts | Sessions       |
| Preferences | Activity metadata | Integration state |
+------------------------------------------------------+
```

## 3. Frontend architecture

### React application

The frontend owns presentation and user interaction. It must not directly perform arbitrary operating-system operations.

Suggested feature areas:

- `src/app` — application bootstrap and routing
- `src/components` — reusable visual components
- `src/features/workspaces` — workspace selection and management
- `src/features/canvas` — panel layout and drag/resize behavior
- `src/features/applications` — application library and registration
- `src/features/activity` — status and activity views
- `src/features/settings` — user preferences
- `src/services` — typed frontend service wrappers
- `src/stores` — shared UI state
- `src/types` — frontend domain types

Use a typed command client so UI components do not scatter raw Tauri invoke calls throughout the codebase.

## 4. Rust backend architecture

Suggested modules:

- `commands` — Tauri command entry points and input validation
- `domain` — core types and business rules
- `workspace` — profile and workspace services
- `applications` — registration and launch-target validation
- `webviews` — webview configuration and lifecycle support
- `windows` — Windows window discovery and management
- `processes` — process discovery and state
- `sessions` — save and restore logic
- `database` — SQLite access and migrations
- `security` — permissions, validation, and audit-relevant events

Keep platform-specific Windows code behind interfaces so the domain layer can be tested without launching real desktop windows.

## 5. Web application integration

Use Tauri's supported webview facilities and WebView2 on Windows.

Each embedded web application should have:

- Stable application ID.
- Validated HTTPS URL by default.
- Display name and icon metadata.
- Explicit navigation allowlist or policy.
- Storage/profile policy.
- Permission configuration.
- Loading, failed, and unavailable states.

### Isolation

Do not share cookies or local storage between unrelated applications by default. Use separate webview data directories or profiles where supported by the selected Tauri/WebView2 design.

Authentication behavior must be tested for each target service. Some websites prohibit embedding or depend on browser features that may behave differently in an embedded webview.

### Navigation and external links

- Restrict top-level navigation to configured origins where appropriate.
- Open untrusted external links in the system browser or a controlled new panel according to user settings.
- Block unsafe schemes and unexpected executable launches.
- Provide a clear way to identify the current origin.

### Permissions

Camera, microphone, location, notifications, downloads, and clipboard access must be mediated through explicit permission handling. Default to deny unless a feature requires and the user grants access.

## 6. Native Windows integration

Native application management is implemented in Rust using narrowly scoped Windows APIs.

Potential operations:

- Enumerate processes.
- Enumerate top-level windows.
- Associate windows with processes.
- Launch a validated executable or shortcut.
- Set foreground/focus where Windows permits.
- Minimize and restore.
- Move and resize windows where supported.
- Detect process exit and window destruction.

### Important limitations

Windows foreground activation restrictions may prevent guaranteed focus changes in some circumstances. Some applications use multiple processes, elevated privileges, custom windows, or unusual rendering surfaces. Window enumeration and process association therefore require defensive handling.

Do not assume one process equals one window or one application. Record process and window identifiers separately.

### Native window embedding

Embedding an external HWND is a separate, opt-in compatibility subsystem. It must be tested against each supported application and Windows version.

Potential problem areas include:

- Window ownership and parenting.
- Keyboard focus and accelerator routing.
- Mouse capture and drag behavior.
- DPI scaling and mixed-DPI monitors.
- Alt+Tab and taskbar behavior.
- Accessibility and UI Automation.
- Child window creation and popups.
- Elevated applications and integrity levels.
- GPU-accelerated or custom-rendered windows.

The default behavior is managed external windows. If embedding is unstable or unsupported, fall back to external-window mode.

## 7. Workspace and layout engine

Represent a workspace as a collection of registered applications and layout nodes.

A layout node should support:

- Split containers (horizontal or vertical).
- Panel references.
- Relative sizing.
- Minimum dimensions.
- Optional collapsed state.
- Stable IDs for restoration.

Store layout geometry as logical proportions rather than only absolute pixels, then adapt to the current window size and monitor DPI.

Native windows may be associated with a workspace layout region even when they remain external. The UI must visually distinguish a native external window from a genuinely embedded panel.

## 8. Application registry

An application registration should contain fields such as:

- `id`
- `display_name`
- `integration_kind` (web or native)
- `integration_mode` (embedded, managed_external, launch_monitor)
- `launch_target`
- `start_url` (web only)
- `icon_reference`
- `storage_profile_id` (web only)
- `capabilities`
- `created_at`
- `updated_at`

Avoid storing passwords, session cookies, or raw browser profile contents in the application registry.

## 9. SQLite data model

Proposed tables:

### workspaces

- id (primary key)
- name
- description
- is_default
- created_at
- updated_at

### applications

- id (primary key)
- display_name
- integration_kind
- integration_mode
- launch_target
- start_url
- icon_reference
- configuration_json
- created_at
- updated_at

### workspace_applications

- workspace_id
- application_id
- sort_order
- launch_on_open
- panel_reference

### layouts

- id (primary key)
- workspace_id
- name
- layout_json
- created_at
- updated_at

### sessions

- id (primary key)
- workspace_id
- started_at
- ended_at
- restore_metadata_json

### activity_events

- id (primary key)
- workspace_id
- application_id
- event_type
- event_metadata_json
- occurred_at

### preferences

- key (primary key)
- value_json
- updated_at

### integration_permissions

- id (primary key)
- application_id
- permission
- decision
- updated_at

Use schema migrations from the first database version. Validate and version JSON payloads stored in columns.

## 10. Session restoration

Restoration should be staged:

1. Load the last selected workspace and layout.
2. Render the desktop shell immediately.
3. Restore embedded web panels.
4. Inspect registered native applications and their known process/window state.
5. Reassociate with existing native windows where possible.
6. Launch only applications explicitly configured for auto-launch and only if no matching instance is found.
7. Report missing, inaccessible, or failed applications without blocking the entire workspace.

Do not automatically terminate native processes when the workspace exits.

## 11. Security model

- Use Tauri capabilities to restrict frontend access to commands and plugins.
- Validate every command input in Rust.
- Keep native commands small and purpose-specific.
- Never expose arbitrary shell execution to embedded websites.
- Do not allow untrusted web content to invoke privileged native commands.
- Validate executable paths and URL schemes.
- Prefer HTTPS for web applications.
- Isolate webview storage.
- Use OS-backed secret storage if secrets become necessary.
- Require user confirmation for destructive process actions.
- Keep logs free of passwords, cookies, tokens, and sensitive page content.

## 12. Performance strategy

- Create webviews only when needed.
- Lazy-load inactive workspace panels.
- Avoid excessive process/window polling.
- Use event-driven updates where practical.
- Debounce layout persistence.
- Keep expensive native operations off the UI thread.
- Handle webview crashes independently.
- Measure memory and CPU usage with representative workloads.

## 13. Testing strategy

### Unit tests

- Workspace and application domain rules.
- Layout serialization and migration.
- URL and executable validation.
- Session restoration decisions.
- Database migrations.

### Integration tests

- Tauri command validation.
- SQLite persistence.
- Webview lifecycle and navigation.
- Process/window discovery.

### Manual compatibility tests

- Notepad and File Explorer as initial native test targets.
- At least two web applications.
- Multi-monitor and mixed-DPI configurations.
- Minimize/restore/focus behavior.
- Application exit and restart.
- Missing executable and inaccessible website scenarios.

Native embedding must have a separate application-by-application compatibility matrix.

## 14. Proposed repository structure

```text
pearl-orient-web/
├── README.md
├── docs/
│   ├── PRODUCT-SPECIFICATION.md
│   ├── TECHNICAL-ARCHITECTURE.md
│   ├── ROADMAP.md
│   └── DECISIONS.md
├── src/
│   ├── app/
│   ├── components/
│   ├── features/
│   ├── services/
│   ├── stores/
│   └── types/
├── src-tauri/
│   ├── src/
│   │   ├── commands/
│   │   ├── domain/
│   │   ├── applications/
│   │   ├── webviews/
│   │   ├── windows/
│   │   ├── processes/
│   │   ├── workspace/
│   │   ├── sessions/
│   │   ├── database/
│   │   └── security/
│   ├── capabilities/
│   └── migrations/
└── tests/
```

This is a suggested target structure, not a report of files that already exist.
