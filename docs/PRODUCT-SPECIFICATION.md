# Product Specification

## 1. Product summary

Pearl Orient is the working project name for a Windows hybrid desktop workspace. The final product/brand name remains undecided.

The product consolidates a user's web applications and native Windows applications into one organized workspace. It aims to reduce repeated Alt+Tab switching, window hunting, and the effort of rebuilding a work setup.

### Product statement

**One workspace for the applications people use to get work done.**

### Product category

Hybrid desktop productivity and application workspace software.

### Target platform

- Windows 10 (subject to supported WebView2/runtime and OS API compatibility)
- Windows 11

Windows 10 support must be verified against the specific Windows 10 releases and runtime dependencies selected for the product.

### Intended users

- Virtual assistants
- Administrative staff
- Remote employees
- Customer support representatives
- Business owners and operators
- Developers and technical professionals
- Other users who routinely work across multiple applications

## 2. Problem statement

People who perform multi-application work often keep several websites and desktop programs open simultaneously. They repeatedly switch between windows, minimize and restore applications, search for the correct window, and manually arrange their screens.

This creates friction and makes it harder to monitor related work at the same time.

The product provides a central workspace to organize applications and their status while allowing the original applications to continue running.

## 3. Goals

1. Bring supported web applications into one desktop window.
2. Register, launch, and monitor native Windows applications.
3. Arrange web panels and supported native windows in a coherent workspace.
4. Save workspace layouts and user preferences locally.
5. Restore a prior workspace without unnecessarily launching duplicate processes.
6. Make application integration capabilities visible to the user.
7. Keep the initial product useful without requiring a cloud account.

## 4. Non-goals

The initial product will not:

- Replace Windows Explorer or the Windows shell.
- Build a new browser engine.
- Guarantee that every native application can be embedded.
- Reimplement the internal features of third-party applications.
- Bypass application authentication, DRM, security restrictions, or website framing policies.
- Silently capture passwords or application content.
- Automate every application without an explicit supported integration.
- Require a cloud service for core workspace configuration.

## 5. Core user experience

### 5.1 Main shell

The desktop shell contains:

- Navigation sidebar
- Workspace canvas
- Application dock
- Activity/status area
- Global search and controls
- Settings and profile controls

### 5.2 Workspace canvas

The canvas is the primary working area. Users can:

- Add and remove application panels.
- Resize panels.
- Arrange panels in rows and columns.
- Split the canvas horizontally or vertically.
- Move panels between supported regions.
- Pin frequently used applications.
- Save and restore layouts.

The canvas must remain usable at common laptop and desktop resolutions. Layouts should degrade gracefully on smaller screens.

### 5.3 Application dock

The dock lists registered applications and indicates their known state, such as:

- Embedded
- Running in an external window
- Minimized
- Not running
- Unavailable or inaccessible

A process being present is not proof that the application is responsive. The UI must distinguish process state from verified application health.

### 5.4 Workspace profiles

Users can create separate workspaces, for example:

- Virtual Assistant
- Administration
- Customer Support
- Development
- Personal

A profile stores application assignments, layout preferences, and launch behavior. It must not store website passwords or copy sensitive application data.

## 6. Application integration modes

Every application registration must declare its integration capability.

### Mode A — Embedded web application

A website is displayed in a dedicated WebView2-based panel.

Examples may include email, calendar, spreadsheets, CRM portals, and project management websites, subject to each service's terms, authentication behavior, and embedding restrictions.

Requirements:

- Dedicated webview instance or explicitly managed profile.
- Persistent storage according to user-selected profile settings.
- Clear origin/domain visibility.
- Navigation controls and error handling.
- Permission prompts for camera, microphone, location, notifications, and downloads.
- No access to another application's cookies or storage by default.
- Respect Content Security Policy, X-Frame-Options, authentication, and provider restrictions.

### Mode B — Managed native Windows window

The application remains a normal Windows window. The workspace can manage supported window operations.

Potential capabilities:

- Launch an executable or shortcut.
- Detect process and top-level window information.
- Focus or activate a window.
- Minimize, restore, and close only with user intent.
- Position and resize windows when permitted.
- Associate the window with a workspace.
- Reconnect to an existing window after workspace restart.

The application remains an independent Windows process. The workspace must not imply that it is embedded.

### Mode C — Launch and monitor

Some applications cannot be safely embedded or reliably controlled. The workspace can register and launch them, and report basic process information where available.

This is a valid integration level, not an error.

### Native window embedding policy

Embedding an external native window is an advanced compatibility feature, not a universal guarantee. It may involve Windows parenting/ownership, focus, input, DPI, accessibility, rendering, and application-specific behavior.

Only attempt embedding for applications that pass explicit compatibility tests. Provide a reliable external-window fallback. Never force embedding when it causes instability or breaks normal application behavior.

## 7. Functional requirements

### FR-01 — Register a website

Users can add a web application by entering a URL and a display name.

### FR-02 — Register a desktop application

Users can select an installed application, shortcut, or executable path. The app must validate the target and display the selected launch target before saving.

### FR-03 — Launch and stop

Users can launch a registered application. Closing a workspace must not automatically terminate unrelated applications. Any process termination must require a clear user action and confirmation where appropriate.

### FR-04 — Multi-panel layout

Users can add, resize, move, and remove web panels. Layout state must persist.

### FR-05 — Native window management

The workspace can enumerate and manage supported top-level windows using narrow native commands. Unsupported actions must return an explicit capability or error state.

### FR-06 — Workspace profiles

Users can create, rename, duplicate, select, and delete workspace profiles.

### FR-07 — Session recovery

The workspace restores its own layout and attempts to reconnect to existing native windows. It must avoid duplicate launches unless the user chooses to relaunch.

### FR-08 — Status center

The product shows known process, window, and webview states with timestamps where useful. It must not present an unverified process check as a full application health check.

### FR-09 — User preferences

Users can configure theme, startup behavior, restoration behavior, application launch preferences, and privacy settings.

### FR-10 — Local persistence

Workspace configuration and application metadata are stored locally.

## 8. Non-functional requirements

### Performance

- Keep the desktop shell responsive while panels load.
- Lazy-load inactive web panels where practical.
- Avoid creating unnecessary WebView instances.
- Monitor memory usage per panel where possible.
- Avoid continuous high-frequency polling of native windows.
- Support graceful recovery from a crashed webview.

### Reliability

- A failed panel must not crash the whole workspace.
- Native integration failures must not terminate the target application.
- Session restoration must tolerate missing or moved executables.
- Invalid URLs and launch targets must be reported clearly.

### Security and privacy

- Local-first configuration.
- No automatic upload of browsing or application data.
- Narrow Tauri command permissions.
- Strict separation of webview origins and storage profiles.
- Validate URLs and executable paths.
- Do not expose arbitrary shell execution to web content.
- Store secrets only in an OS-backed credential store if a future feature truly requires them.
- Require explicit consent for sensitive permissions and automation.

### Accessibility

- Keyboard navigation for core workspace controls.
- Visible focus states.
- Scalable text and layout.
- Labels for icons and status indicators.
- Avoid relying on color alone to convey application state.

## 9. Proposed interface modules

1. Home / Overview
2. My Workspace
3. Application Library
4. Workspace Profiles
5. Activity Center
6. Notifications
7. Settings
8. Integration / Extension Manager (later phase)

## 10. MVP scope

The MVP must demonstrate:

1. A Windows desktop shell.
2. Two or more independently navigable embedded web applications.
3. Resizable and rearrangeable web panels.
4. Registration and launch of at least one native Windows application.
5. Detection and display of its process/window state.
6. Focus and minimize/restore for a supported native window.
7. A saved workspace layout.
8. Restoration after application restart.

Native window embedding is not required for the first MVP. The external-window management path must work first; embedding can follow after compatibility validation.

## 11. Success measures

- A user can set up a workspace without technical assistance.
- A saved workspace restores its panel layout consistently.
- Multiple web applications remain independently usable.
- A native application can be launched and managed without falsely appearing embedded.
- Failure of one integration does not crash the workspace.
- The application remains responsive on the minimum supported hardware profile.
