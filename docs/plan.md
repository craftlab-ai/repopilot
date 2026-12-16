# RepoPilot: project plan and architecture

Planning document for the GitHub repository manager, aligned with the slim mockup ([design/repopilot-slim.png](design/repopilot-slim.png)). Status: concept validated as an image; no line of code authorized yet.

## 1. What the product is

A single dashboard to see and act on all of your GitHub repositories: what needs attention, what is healthy, and batch actions without opening repo by repo. The list shows only what helps you decide; details appear on demand in a side panel, without leaving the list or losing your filters.

Interface principle: identity comes from typography, density and behavior, not decoration. Paper background, dark ink, a single accent, serif for headings and mono for data. No gradients, no generic rounded cards, no illustrations.

## 2. Where each capability lives in the slim design

Nothing was removed. What left the initial view is still one click or gesture away:

| Capability | Where it is in the slim design |
| --- | --- |
| Global search | Top bar, with ⌘K shortcut |
| Filters (active, public, with alerts) | Compact segments on top; become a menu when the window narrows |
| Sorting | "Sort" selector on top |
| Create repository | Dark button in the top-right corner |
| Collections and favorites | Text sidebar, collapsible sections (Accounts starts collapsed) |
| "Needs attention" queue | Sidebar item with a counter in the accent color; the alert reason goes in the table row itself |
| CI status | "CI / checks" column: healthy in discreet text, failures in accent |
| Repo details (checks, PRs, protection) | Right side panel, opened by clicking a row, without losing the list |
| Batch actions | Selection bar appears only when items are checked, with a per-repo preview of what changes before confirming |
| Health summary | One-line footer |
| Drag to collection | Drag gesture over the selection (hinted in the bar text) |

Golden rule of the design: a healthy repo makes no noise — its attention cell is empty. Color appears only where there is a decision to make.

## 3. MVP (phase 1)

Minimum scope that already delivers daily value:

1. Sign in with GitHub (OAuth) and list all repos of the account and the user's orgs.
2. Main table with name, description, visibility, CI status (last check of the default branch) and last-updated date.
3. Attention rule: CI failing, default branch unprotected, vulnerable dependency (Dependabot). Explicit reason in the "Attention" column.
4. Side panel with the last check (link to logs), open PRs and branch protection state.
5. Top search and filters (name, description, language).
6. Individual action: enable protection of the default branch from the panel.

Explicitly out of the MVP: batch actions, collections, favorites, archiving, repo creation, drag-and-drop.

## 4. Later phases

- **Phase 2, organization:** local collections, favorites, collapsible sections, sidebar counters, multi-select with the action bar.
- **Phase 3, batch actions with preview:** protect main, add tag, archive, move to collection. Every destructive action goes through an item-by-item preview before confirming (as in the mockup).
- **Phase 4, real time and automation:** GitHub webhooks to update CI/PRs without reloading, configurable attention rules, notifications.
- **Phase 5, multi-account and orgs:** switch scopes, consolidated view, per-org permissions.

## 5. Proposed architecture

```
┌─────────────┐     ┌──────────────────┐     ┌──────────────┐
│  Front end  │────▶│  RepoPilot API   │────▶│  GitHub API  │
│ SvelteKit/TS│◀────│   (TypeScript)   │◀────│ REST + GraphQL│
└─────────────┘     └────────┬─────────┘     └──────────────┘
                             │
                    ┌────────▼─────────┐
                    │ Database (local  │
                    │ state: collections│
                    │ status cache)    │
                    └──────────────────┘
```

- **Front end:** SvelteKit + TypeScript, table and side-panel components, selection and filter state on the client. Mockup aesthetic: paper/ink theme in custom CSS, no generic UI framework.
- **Own API (TypeScript, Node):** thin layer between the front and the GitHub API. Responsibilities: authentication, CI/PR status cache, attention rules, collections and favorites (local data, does not exist on GitHub).
- **Sync:** in the MVP, on-demand polling when the user opens the dashboard + manual refresh; in phase 4, webhooks (push, check_run, pull_request) writing to the cache.
- **Attention rules:** a pure, testable module. Input: repo state (checks, protection, alerts); output: a list of reasons in text, ready for the "Attention" column.
- **Database:** starts with SQLite (single file, zero operations); migrate to Postgres only if multi-account/webhooks demand concurrency.

## 6. Decisions that still need validation

1. **OAuth App vs GitHub App:** a GitHub App gives granular permissions and better webhooks, but complicates installation for other users. For personal use, an OAuth App is enough; decide before writing the authentication.
2. **Request limits:** with ~24 repos, plain REST is enough; with hundreds, the GraphQL API may be needed (one query aggregates checks + PRs + protection). Validate against real volume.
3. **Branch protection via API:** confirm the user token has scope to change branch protection on org repos (depends on the user's role in each org).
4. **Webhooks require a public endpoint:** phase 4 depends on hosting with a public URL or a tunnel; decide hosting (own VPS vs managed) before promising real time.
5. **Archiving requires confirmation even though it is reversible:** on GitHub, archiving can be undone (unarchive), but while archived the repo is read-only for everyone, including integrations. That is why the item-by-item preview and confirmation stay mandatory, and a local "paused" state that does not touch GitHub is worth evaluating.

## 7. Suggested next step

If the design and the plan are approved: create the repository and implement items 1 and 2 of the MVP (login + table), which already validate authentication and the shape of real GitHub data.
