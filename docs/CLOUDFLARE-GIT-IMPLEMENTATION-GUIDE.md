# Pearl Orient — Cloudflare + Git Implementation Guide

> **Status:** Planning guide only. This document does not claim that application code, Cloudflare resources, CI workflows, or deployments exist.
> **Working product name:** TBD. “Pearl Orient” is the repository/project identifier, not an approved final brand.
> **Target:** Windows 10/11 desktop application with an optional Cloudflare cloud layer.

## 1. Architecture at a glance

Pearl Orient is a local-first Windows workspace that organizes web applications and supported native Windows applications.

| Layer | Technology | Responsibility |
|---|---|---|
| Desktop | Tauri 2, React, TypeScript, Rust, WebView2 | UI, embedded web apps, Windows process/window control |
| Local data | SQLite | Layouts, app registry, preferences, session state |
| Cloud API | Cloudflare Workers | Authenticated sync API and server-side logic |
| Cloud relational data | D1 | Account metadata, device registrations, synced workspace metadata |
| Cloud object storage | R2 | Optional backups, exports, shared assets |
| AI routing (later) | AI Gateway | AI provider routing/observability; not a model itself |
| Source control | Git + GitHub | Version history, review, migrations, docs, CI and releases |
| Automation | GitHub Actions | Desktop CI/build/release and API CI/deployment |

**Core rule:** the desktop app must remain useful offline. SQLite is the local source of truth. Cloudflare is optional and synchronizes only data the user chooses.

## 2. Cloudflare responsibilities and boundaries

- **Workers:** API endpoints for authentication callbacks, device registration, workspace synchronization and backup metadata.
- **D1:** structured cloud records; not a replacement for local SQLite.
- **R2:** larger backup/export objects. Keep object metadata and ownership references in D1.
- **AI Gateway:** add only when an AI feature is approved. Keep provider keys server-side; never ship them in the desktop binary.
- **Access:** suitable for private staff/admin tools where appropriate. It is not automatically the customer-account login system for a public desktop product.
- **Turnstile:** optional bot protection for public forms/account flows, with server-side token verification.

Do not upload open browser content, passwords, cookies, local files, or application data by default. Sync only explicitly selected data.

## 3. Suggested monorepo layout

```text
pearl-orient-web/
  apps/
    desktop/                 # Tauri 2 + React + TypeScript
  services/
    api/                     # Cloudflare Worker API
  packages/
    shared/                  # Shared types/API contracts; no secrets
  migrations/
    d1/                      # Versioned D1 SQL migrations
    local/                   # SQLite migrations
  infra/
    cloudflare/              # Non-secret environment/config templates
  docs/
    PRODUCT-SPECIFICATION.md
    TECHNICAL-ARCHITECTURE.md
    ROADMAP.md
    DECISIONS.md
    CLOUDFLARE-GIT-IMPLEMENTATION-GUIDE.md
  .github/
    workflows/
      desktop-ci.yml
      desktop-release.yml
      api-ci.yml
      api-deploy.yml
```

Add folders only when their milestone starts. Keep build output, local databases, signing certificates, API tokens, .env files and user data out of Git.

## 4. Git workflow

Recommended branches:

| Branch | Purpose |
|---|---|
| `main` | Protected, reviewable baseline |
| `feature/<name>` | One feature or change |
| `fix/<name>` | One bug fix |
| `release/<version>` or tag `vX.Y.Z` | Release preparation |

Typical sequence:

```bash
git status
git switch main
git pull --ff-only
git switch -c feature/workspace-shell

# Make one logical change, then inspect it
git status
git diff
git add <specific-files>
git commit -m "feat(desktop): add workspace shell"
git push -u origin feature/workspace-shell
```

Then open a GitHub Pull Request into `main`, review the diff, confirm no secrets/unrelated files were added, wait for required checks, and merge only after review. Pull the merged `main` before starting the next task.

Protect `main`: require pull requests and relevant CI checks; prevent force pushes. Avoid force-pushing shared branches or resetting/reverting without an explicit recovery plan.

## 5. GitHub repository setup

1. Open [anzadrian01/pearl-orient-web](https://github.com/anzadrian01/pearl-orient-web).
2. Keep `main` as the default branch.
3. Enable branch protection/rulesets: require pull requests, require applicable checks, prevent force pushes.
4. Add issue labels: bug, feature, documentation, security, desktop, api, cloudflare, release.
5. Create a GitHub Project board: Backlog, Ready, In Progress, Review, Testing, Done.
6. Commit application source, Worker source, SQL migrations, tests, workflow files and documentation.
7. Never commit credentials or user data.

The existing product/architecture documents are planning documents. This guide does not claim app implementation or Cloudflare setup.

## 6. Create Cloudflare resources (when the API milestone is approved)

Resource creation can incur usage/billing depending on plan and usage. Check current Cloudflare limits and pricing first.

1. Sign in to the correct Cloudflare account.
2. Create a dedicated Worker for the Pearl Orient API.
3. Create a D1 database for cloud metadata.
4. Create an R2 bucket for optional backups/exports.
5. Separate development and production resources. Do not point local development at production data.
6. Bind D1 and R2 to the Worker using least-privilege bindings.
7. Store secrets only in Cloudflare secret management or an approved CI secret store.
8. Record non-secret resource identifiers in reviewed environment configuration.

| Environment | Worker | D1 | R2 |
|---|---|---|---|
| Local/dev | dev API | dev DB or local test DB | dev bucket |
| Preview | preview deployment | isolated preview DB where practical | preview bucket/prefix |
| Production | production API | production DB | production bucket |

Do not assume preview deployments isolate all bindings automatically. Explicitly inspect preview variables, secrets, D1 and R2 resources before enabling previews.

## 7. Worker API and database migrations

The Worker is a server-side API, not the Windows desktop app. It must authenticate callers, authorize every workspace/account access, validate inputs and return stable responses.

- Start with a health endpoint and minimal authenticated profile/device endpoint.
- Define sync conflict rules, revision/version fields, timestamps and device identity before implementing sync.
- Store D1 schema changes as versioned SQL migrations in Git.
- Use parameterized SQL; never concatenate user input into SQL.
- Test migrations against a disposable/dev database before production.
- Use R2 for object data, not relational queries. Store object keys and ownership metadata in D1.
- Keep shared API types/contracts in `packages/shared` and test them.

Example migration sequence:

```text
migrations/d1/
  0001_create_accounts.sql
  0002_create_devices.sql
  0003_create_workspaces.sql
  0004_add_sync_revision.sql
```

**CLI rule:** Cloudflare's current guidance distinguishes new projects using the `cf` CLI from existing projects configured with Wrangler. Choose one CLI per project. Do not mix them casually or add a Wrangler config just to copy an example. At implementation time, verify the exact resource, migration and deploy commands against the selected CLI version.

## 8. Connect GitHub to Cloudflare

There are two different deliverables:

- The **Tauri desktop app** is built for Windows and distributed as a Windows installer/bundle. It is not deployed as a Worker.
- The **Worker API** is deployed to Cloudflare. A Git push can trigger its deployment.

Cloudflare offers Workers Builds Git integration. In the Cloudflare dashboard:

1. Open **Workers & Pages** and select the Worker.
2. Open **Settings → Builds → Connect**.
3. Authorize the Cloudflare GitHub App for only the repository required.
4. Select the GitHub repository.
5. Configure the Worker root directory (for this monorepo, likely `services/api`).
6. Configure build/deploy commands and set `main` as the production branch.
7. Enable preview builds only after preview bindings and data isolation are configured.

Cloudflare documents that the Worker name in the dashboard must match the name in the Worker configuration in the selected root directory. A mismatch can fail a build.

**Deployment CLI decision:** for a brand-new Cloudflare project, follow current `cf` CLI guidance. If the project is intentionally configured with Wrangler, keep it on Wrangler and pin its version. Before adding `api-deploy.yml`, verify the exact deploy command and authentication method against the installed CLI and current Cloudflare docs. Never add an unverified deployment command to production automation.

If using GitHub Actions for Worker deployment, create a narrowly scoped Cloudflare API token and store it as a GitHub Actions secret (for example, `CLOUDFLARE_API_TOKEN`). Never put token values in YAML, source code, `.env.example`, docs or commit history.

Workers Builds can build production-branch pushes and create previews for non-production branches. A preview URL is not production. Configure preview secrets and bindings deliberately.

## 9. GitHub Actions for the Windows app

Use a Windows runner to check and package Tauri. Match the workflow to the actual package manager, lockfile, scripts, Rust targets and Tauri version.

Typical CI checks:

- Install the pinned Node.js version and dependencies from the lockfile.
- Run formatting/lint checks and frontend tests.
- Run Rust formatting, `cargo check` and Rust tests.
- Build the frontend and compile the Tauri Windows app.
- Upload build artifacts for review on pull requests/manual runs.
- Publish a GitHub Release only from an approved release tag after acceptance testing.

Tauri provides an official GitHub Actions guide and `tauri-action` for building Windows bundles and attaching artifacts to GitHub Releases. Pin action versions, use minimum permissions, and store signing certificates/private keys in encrypted GitHub secrets if code signing is introduced.

A successful workflow is not proof that the installer works. Install and test the release candidate on supported Windows versions.

## 10. Secrets and security checklist

- Never commit `.env`, API tokens, OAuth secrets, signing keys, certificates or database exports.
- Commit `.env.example` with placeholder names only.
- Use GitHub Actions Secrets for CI credentials and Cloudflare secrets for Worker runtime credentials.
- Use least-privilege Cloudflare API tokens; do not use a Global API Key.
- Never embed Cloudflare API tokens, AI provider keys or privileged credentials in the desktop binary.
- Use a deliberate public-app sign-in flow; do not treat Cloudflare Access as the default consumer identity system.
- Use HTTPS, input validation, authorization checks, rate limiting and safe error messages.
- Keep SQLite local unless the user enables sync/backup.
- Do not sync browser cookies, passwords, session tokens or arbitrary files.
- Review dependency updates and GitHub Actions permissions.

## 11. Testing and release gates

| Gate | Evidence required |
|---|---|
| Desktop CI | Frontend checks, Rust checks/tests and Windows build pass in a recorded workflow |
| Worker CI | Type checks/tests and API contract tests pass |
| D1 migration | Tested on disposable/dev DB; production migration plan reviewed |
| R2 | Upload/download authorization and object ownership tests pass |
| Sync | Offline edits, reconnect, conflict handling and multi-device behavior tested |
| Security | Secret scan, permissions review, authz tests and input validation reviewed |
| Windows acceptance | Installer installed and key tasks verified on supported Windows versions |
| Release | Version/tag, notes, installer, checksums if used, and recovery notes recorded |

Use distinct status labels: **NOT STARTED, IN PROGRESS, CHANGED, COMMITTED, PUSHED, TESTED, DEPLOYED, VERIFIED**. A commit is not a test; a successful build is not proof of runtime behavior; deployment is not proof of correct production behavior.

## 12. Suggested implementation order

1. Approve architecture and Git workflow; keep final product name undecided.
2. Create the monorepo structure and Tauri desktop skeleton.
3. Add desktop CI; confirm a clean Windows build before adding Cloudflare.
4. Implement local SQLite workspace model and session persistence.
5. Prove the MVP: two embedded web apps and one managed external Windows app.
6. Create the Worker API and health endpoint.
7. Create development D1/R2 resources and bind them to the development Worker.
8. Add authentication and device registration.
9. Add sync only after conflict behavior is specified.
10. Add D1 migrations and API tests to Git.
11. Automate Worker deployment after the CLI/deployment path is verified.
12. Create production resources only after dev/preview tests pass.
13. Add GitHub Release automation for the Windows installer after installation testing.

Do not start with AI Gateway, team collaboration, remote control or broad cloud backup. Prove the core workspace first.

## 13. Definition of done for each Git change

- Correct repository, branch and latest commit inspected before editing.
- Change limited to the requested scope.
- Diff reviewed; no secrets or unrelated modifications.
- Relevant automated checks run and actual results recorded.
- Documentation and roadmap statuses accurately reflect the work.
- Commit message describes the change; commit SHA recorded.
- Change pushed and remote file/commit verified.
- If deployed, deployment status and runtime behavior verified separately.

## 14. Official references

- [Cloudflare Workers Builds](https://developers.cloudflare.com/workers/ci-cd/builds/)
- [Cloudflare Git integration](https://developers.cloudflare.com/workers/ci-cd/builds/git-integration/)
- [Cloudflare GitHub integration](https://developers.cloudflare.com/workers/ci-cd/builds/git-integration/github-integration/)
- [Cloudflare build branches and previews](https://developers.cloudflare.com/workers/ci-cd/builds/build-branches/)
- [Cloudflare D1](https://developers.cloudflare.com/d1/)
- [Cloudflare R2](https://developers.cloudflare.com/r2/)
- [Cloudflare Workers secrets](https://developers.cloudflare.com/workers/configuration/secrets/)
- [Cloudflare cf CLI guidance](https://developers.cloudflare.com/cf/agents/)
- [Tauri 2 GitHub Actions](https://v2.tauri.app/distribute/pipelines/github/)
- [Tauri GitHub Action](https://github.com/tauri-apps/tauri-action)
- [GitHub Actions](https://docs.github.com/actions)

## 15. Project status at the time this guide was prepared

| Area | Status |
|---|---|
| Product and architecture docs | Previously committed; retrieved from `main` for this guide |
| Cloudflare resources | NOT STARTED / not inspected in this task |
| Tauri application source | NOT STARTED |
| Worker API source | NOT STARTED |
| D1/R2 resources | NOT STARTED / not created in this task |
| GitHub Actions workflows | NOT STARTED / not created in this task |
| Build, tests and deployment | NOT STARTED / not run in this task |

This is a plan, not evidence that Cloudflare resources, source code, CI workflows or a Windows installer exist.
