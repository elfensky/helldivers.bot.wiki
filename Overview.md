# Technical Documentation

Deep technical reference for helldivers.bot internals. For conventions and working style, see [CLAUDE.md](https://github.com/elfensky/helldivers.bot/blob/main/CLAUDE.md).

## Documents

| Document                                               | Description                                                                                                   |
| ------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------- |
| [[Infrastructure]]           | Docker build strategy, CI/CD pipelines, initialization flow, Sentry/Bugsink, environment variables            |
| [[Database-Schema]]         | Prisma 7 config, driver adapter, all models, relationships, indexes, and constraints with ERD                 |
| [[Data-Flow]]                     | Update pipeline from official API through validation to database, worker thread lifecycle, two-table strategy |
| [[API-Reference]]             | Every API endpoint: request format, response shapes, error codes, authentication                              |
| [[Utilities-Reference]] | Shared utilities and Zod validation schemas — signatures, behavior, usage patterns                            |
| [[Testing]]                         | Vitest + Playwright setup, test conventions, mock factories, API route testing patterns                       |

## Design System (Phase 5)

Visual identity defined by CSS custom properties in [`src/styles/tokens.css`](https://github.com/elfensky/helldivers.bot/blob/develop/src/styles/tokens.css), integrated into Tailwind v4 via the `@theme` block in [`src/app/layout.css`](https://github.com/elfensky/helldivers.bot/blob/develop/src/app/layout.css). Tokens cover colors (primary yellow, danger red, 5-level surface tonal layering, game-canonical faction colors), typography (Insignia for titles, Inter for body, Space Mono for data), spacing scale, and 0px border radius enforcement.

The `/brandkit` page is the living visual reference — palette swatches, type scale, spacing, and component demos all reading from CSS custom properties.

## Frontend Components (Phase 6)

Mobile-first single-column layout. Key components:

| Component         | Path                               | Purpose                                                                            |
| ----------------- | ---------------------------------- | ---------------------------------------------------------------------------------- |
| `BottomNav`       | [`src/components/layout/BottomNav/`](https://github.com/elfensky/helldivers.bot/blob/develop/src/components/layout/BottomNav/) | Fixed bottom tab bar (Live/History/About)                                          |
| `FactionTabs`     | [`src/components/h1/FactionTabs/`](https://github.com/elfensky/helldivers.bot/blob/develop/src/components/h1/FactionTabs/)   | Client-side faction switcher (Global/Bugs/Cyborgs/Illuminate)                      |
| `StatGrid`        | [`src/components/h1/StatGrid/`](https://github.com/elfensky/helldivers.bot/blob/develop/src/components/h1/StatGrid/)      | 2×2 data card grid, accepts faction filter                                         |
| `DashboardClient` | [`src/components/h1/Dashboard/`](https://github.com/elfensky/helldivers.bot/blob/develop/src/components/h1/Dashboard/)     | Client wrapper composing Alerts, Galaxy, EventCards, FactionTabs, StatGrid, Events |
| `EventCard`       | [`src/components/h1/Galaxy/`](https://github.com/elfensky/helldivers.bot/blob/develop/src/components/h1/Galaxy/)        | Per-faction sector progress card (CAPTURING/DEFENDING/ATTACKING)                   |
| `Galaxy`          | [`src/components/h1/Galaxy/`](https://github.com/elfensky/helldivers.bot/blob/develop/src/components/h1/Galaxy/)        | Map wrapper with "Updated Xs ago" timestamp and hover tooltip                      |
| `Event`           | [`src/components/h1/Event/`](https://github.com/elfensky/helldivers.bot/blob/develop/src/components/h1/Event/)         | Timeline data card with right-side accent, status-based tinting                    |
| `Alerts`          | [`src/components/h1/Alerts/`](https://github.com/elfensky/helldivers.bot/blob/develop/src/components/h1/Alerts/)        | Full-width stacked alert banners for active events                                 |

Data cards use CSS Grid with a right-side accent line (4-6px). Event cards tint backgrounds by status (green=success, red=fail, yellow border=active). Shared utilities: `formatNumber` (compact numbers) and `formatTimeAgo` (relative timestamps) in [`src/utils/`](https://github.com/elfensky/helldivers.bot/blob/develop/src/utils/).

## Conventions

- File paths are relative to the repository root unless noted otherwise
- Response examples are abbreviated — see source code for complete shapes
- Mermaid diagrams render on GitHub and in most Markdown viewers
