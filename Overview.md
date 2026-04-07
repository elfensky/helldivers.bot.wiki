# Technical Documentation

Deep technical reference for helldivers.bot internals. For conventions and working style, see [CLAUDE.md](https://github.com/elfensky/helldivers.bot/blob/main/CLAUDE.md).

## Documents

| Document                                               | Description                                                                                                   |
| ------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------- |
| [[Infrastructure]]           | Docker build strategy, CI/CD pipelines, initialization flow, Sentry/GlitchTip, environment variables          |
| [[Authentication]]           | BetterAuth OAuth architecture, session handling, auth guard patterns, role system, API key auth               |
| [[Database-Schema]]         | Prisma 7 config, driver adapter, all models, relationships, indexes, and constraints with ERD                 |
| [[Data-Flow]]                     | Update pipeline from official API through validation to database, worker thread lifecycle, two-table strategy |
| [[API-Reference]]             | Every API endpoint: request format, response shapes, error codes, authentication                              |
| [[Utilities-Reference]] | Shared utilities and Zod validation schemas — signatures, behavior, usage patterns                            |
| [[Real-Time]]                       | SSE live streaming, toast/web/push notifications, service worker, PWA update lifecycle, caching, offline      |
| [[Testing]]                         | Vitest + Playwright setup, test conventions, mock factories, API route testing patterns                       |

## Design System (Phase 5)

Visual identity defined by CSS custom properties in [`src/styles/tokens.css`](https://github.com/elfensky/helldivers.bot/blob/develop/src/styles/tokens.css), integrated into Tailwind v4 via the `@theme` block in [`src/app/layout.css`](https://github.com/elfensky/helldivers.bot/blob/develop/src/app/layout.css). Tokens cover colors (primary yellow, danger red, 5-level surface tonal layering, game-canonical faction colors), typography (Insignia for titles, Inter for body, Space Mono for data), spacing scale, and 0px border radius enforcement.

The `/brandkit` page is the living visual reference — palette swatches, type scale, spacing, and component demos all reading from CSS custom properties.

## Frontend Components (Phase 6–7)

Mobile-first single-column layout (Phase 6), with tablet responsive breakpoints (Phase 7).

| Component         | Path                               | Purpose                                                                            |
| ----------------- | ---------------------------------- | ---------------------------------------------------------------------------------- |
| `BottomNav`       | [`src/components/layout/BottomNav/`](https://github.com/elfensky/helldivers.bot/blob/develop/src/components/layout/BottomNav/) | Fixed bottom tab bar (Live/History/About). Hidden at `lg:` (1024px)                |
| `HeaderNav`       | [`src/components/layout/Navigation/`](https://github.com/elfensky/helldivers.bot/blob/develop/src/components/layout/Navigation/) | Page links in header at `lg:+` (Live with red pulse, History, About). Replaces BottomNav |
| `FactionTabs`     | [`src/components/h1/FactionTabs/`](https://github.com/elfensky/helldivers.bot/blob/develop/src/components/h1/FactionTabs/)   | Faction switcher with icons. Icon-only on mobile, icon+text at `sm:+`, icon-only in sidebar at `lg:` |
| `StatGrid`        | [`src/components/h1/StatGrid/`](https://github.com/elfensky/helldivers.bot/blob/develop/src/components/h1/StatGrid/)      | Data card grid: 2 cols mobile, 4 cols at `md:`, 2 cols in sidebar at `lg:`         |
| `DashboardClient` | [`src/components/h1/Dashboard/`](https://github.com/elfensky/helldivers.bot/blob/develop/src/components/h1/Dashboard/)     | Client wrapper: single column → map+sidebar at `lg:`. Composes Alerts, Galaxy, EventCards, FactionTabs, StatGrid, Events |
| `EventCard`       | [`src/components/h1/Galaxy/`](https://github.com/elfensky/helldivers.bot/blob/develop/src/components/h1/Galaxy/)        | Per-faction sector progress card (CAPTURING/DEFENDING/ATTACKING)                   |
| `Galaxy`          | [`src/components/h1/Galaxy/`](https://github.com/elfensky/helldivers.bot/blob/develop/src/components/h1/Galaxy/)        | Map wrapper. Max-width constrained at `md:`, fills left column at `lg:`            |
| `Event`           | [`src/components/h1/Event/`](https://github.com/elfensky/helldivers.bot/blob/develop/src/components/h1/Event/)         | Timeline data card with right-side accent, status-based tinting                    |
| `TimelineSection` | [`src/components/h1/Timeline/`](https://github.com/elfensky/helldivers.bot/blob/develop/src/components/h1/Timeline/)    | Event log with date grouping, W/L summaries, and vertical rail (desktop)           |
| `Alerts`          | [`src/components/h1/Alerts/`](https://github.com/elfensky/helldivers.bot/blob/develop/src/components/h1/Alerts/)        | Alert banners. Vertical stack on mobile, horizontal scroll at `md:+`               |

Data cards use CSS Grid with a right-side accent line (4-6px). Event cards tint backgrounds by status (green=success, red=fail, yellow border=active). Grid columns use `minmax(0, 1fr)` (not bare `1fr`) to prevent content overflow. Shared utilities: `formatNumber` (compact numbers) and `formatTimeAgo` (relative timestamps) in [`src/utils/`](https://github.com/elfensky/helldivers.bot/blob/develop/src/utils/).

### Responsive Breakpoints (Phase 7)

Two tablet tiers based on usage mode:

| Breakpoint | Width | Layout | Navigation | Rationale |
| ---------- | ----- | ------ | ---------- | --------- |
| default | <640px | Single column | BottomNav | Mobile, single-thumb PWA mode |
| `sm:` | 640px | Single column | BottomNav | Large phone |
| `md:` | 768px | Enhanced column (alerts horizontal, StatGrid 4-col, map centered) | BottomNav | Portrait tablet |
| `lg:` | 1024px | Map + sidebar (260px) | Header nav links | Landscape tablet, dual-hand website mode |
| `xl:`+ | 1280px+ | Wider card grids (4-col timeline) | Header nav links | Desktop/ultrawide |

**Sidebar layout at `lg:`:** Galaxy map fills the left column, sidebar on the right (`minmax(260px, 1fr)`) contains FactionTabs (icon-only) → StatGrid (2 columns) → EventCards (stacked). Timeline stays full-width below the map+sidebar row.

**Timeline rail (desktop `md:+`):** Each day in the Event Log has a vertical rail column (18px) with a ghost-bordered circle (aligned to the day header text via CSS grid) and colored dots positioned proportionally by time-of-day. Dots are 8px circles colored by event status (green=success, red=fail, yellow=active). Non-consecutive days are separated by horizontal tick marks on the rail line. A continuous 2px vertical line runs behind all rail elements.

**BottomNav ↔ HeaderNav transition:** Below `lg:`, BottomNav provides page navigation (bottom tab bar, thumb-reachable). At `lg:+`, BottomNav hides and HeaderNav appears in the header with the same destinations plus a pulsing red "Live" indicator. This reflects the shift from single-thumb app mode to dual-hand website mode.

## Conventions

- File paths are relative to the repository root unless noted otherwise
- Response examples are abbreviated — see source code for complete shapes
- Mermaid diagrams render on GitHub and in most Markdown viewers
