# AGENTS.md — build instructions for RepoPilot

Read this file fully before writing any code. The authoritative product spec is [docs/plan.md](docs/plan.md); the approved visual target is [docs/design/repopilot-slim.png](docs/design/repopilot-slim.png). If this file and the plan disagree, the plan wins.

## Current status

Planning stage. The concept is validated as a mockup only. Building starts with MVP items 1 and 2 (GitHub login + repo table) once the owner approves.

## Stack (decided)

- **Front end:** SvelteKit + TypeScript. Custom CSS only — no generic UI framework (no Tailwind component kits, no Material, no Bootstrap).
- **Back end / API layer:** Node + TypeScript. A thin layer between the front end and the GitHub API. Owns authentication, the CI/PR status cache, attention rules, and local data (collections, favorites).
- **Database:** SQLite (single file) to start. Migrate to Postgres only if phase 4/5 (webhooks, multi-account) demands concurrency.
- **GitHub access:** REST to start; evaluate GraphQL only when repo volume makes REST chatty (see open decision 2 in the plan).

## Architecture

Front end (SvelteKit) → RepoPilot API (TypeScript) → GitHub API. Local database holds only what GitHub does not have: collections, favorites, and the status cache. Keep the GitHub API behind the RepoPilot API — the front end never calls GitHub directly.

## Build order (follow the phases, do not skip ahead)

1. **MVP (phase 1):** GitHub OAuth login; list all repos of the account and the user's orgs; main table (name, description, visibility, CI status of the default branch, last-updated); attention rules (CI failing, unprotected default branch, vulnerable dependency) with an explicit reason in the "Attention" column; side panel (last check with log link, open PRs, protection state); top search and filters; single action "enable branch protection" from the panel. Nothing else — no batch actions, collections, favorites, archiving, repo creation, or drag-and-drop.
2. **Phase 2, organization:** local collections, favorites, collapsible sidebar sections, counters, multi-select with the action bar.
3. **Phase 3, batch actions with preview:** protect main, add tag, archive, move to collection. Every destructive action shows an item-by-item preview of what changes per repo and requires explicit confirmation.
4. **Phase 4, real time:** GitHub webhooks (push, check_run, pull_request) writing to the cache; configurable attention rules; notifications. Requires a public endpoint — settle hosting first.
5. **Phase 5, multi-account and orgs:** scope switching, consolidated view, per-org permissions.

## Validate before coding (open decisions from the plan, section 6)

1. OAuth App vs GitHub App — decide before writing authentication (OAuth App is enough for personal use; GitHub App gives granular permissions and better webhooks but harder installation).
2. REST vs GraphQL at real repo volume.
3. Token scope for changing branch protection on org repos (depends on the user's role per org).
4. Hosting for phase 4 webhooks (public URL or tunnel).
5. Archiving is reversible but makes the repo read-only for everyone — preview + confirmation stay mandatory; evaluate a local "paused" state.

## Conventions

- **Design:** paper background, dark ink, one accent color, serif headings, monospace data. No gradients, no generic rounded cards, no illustrations. A healthy repo makes no noise: empty attention cell; color only where a decision is needed.
- **Attention rules module:** pure and testable. Input: repo state (checks, protection, alerts). Output: list of human-readable reasons. Unit-test it in isolation.
- **Language:** all code, comments, docs and UI copy in English.
- **Safety:** read-only by default. Every write to GitHub (protection, archiving, tags) goes through a preview and an explicit user confirmation, one item at a time.
- **No email addresses** in any file; contact happens through the owner's GitHub profile.
- **Commits to `main` via pull request only.** The branch is protected: no direct pushes, no force pushes.

## Definition of done for MVP items 1–2

- User can sign in with GitHub and see all their personal + org repos in the table.
- Table data matches the GitHub API for a sample of repos (name, description, visibility, CI status, updated date).
- Visual output matches the slim mockup's layout and tone.
