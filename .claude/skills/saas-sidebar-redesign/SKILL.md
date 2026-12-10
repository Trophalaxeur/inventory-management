---
name: saas-sidebar-redesign
description: Redesign this repo's Vue client into a SaaS-style shell, with a dark vertical sidebar replacing the top nav, unified cards, design tokens and consistent spacing. Use when asked to modernize, restyle or polish the UI, move navigation to a sidebar, clean up card layouts, or make the app look like a professional SaaS dashboard.
---

# SaaS sidebar redesign

Turns the client's top-nav layout into a SaaS **shell**: a dark sidebar on the left, a light content column on the right, one card look and one spacing scale shared by every page. The data logic stays as it is: composables, `api.js`, view scripts and the tasks/profile behavior in `App.vue` keep working unchanged. What changes is markup, styles and three locale keys.

`.vue` edits follow the project rule in `CLAUDE.md`: from the main session, hand them to the `vue-expert` subagent with this file's path so it works from the same spec; when you are already running as a subagent, edit directly.

## Steps

### 1. Map the current shell

Read `client/src/App.vue`, `client/src/main.js`, `components/FilterBar.vue`, `components/ProfileMenu.vue`, `components/LanguageSwitcher.vue` and the `nav` block of `locales/en.js` and `locales/ja.js`.

Done when you hold the list of nav entries and it matches the `routes` array in `main.js` one to one (path, label key).

### 2. Add the tokens

Put the [tokens](#tokens) in a `:root` block at the top of the global `<style>` in `App.vue`. Every later step reads from them.

### 3. Build the shell

Replace the `<header class="top-nav">` with the [sidebar](#sidebar) and the [layout](#layout) below. Move `LanguageSwitcher` and `ProfileMenu` into the sidebar footer, keeping their props and events. Add three keys to the `nav` block of both locales and use them: `reports` (`Reports` / `レポート`) for the Reports link, `expandSidebar` (`Expand sidebar` / `サイドバーを展開`) and `collapseSidebar` (`Collapse sidebar` / `サイドバーを折りたたむ`) for the collapse toggle's `aria-label`.

Done when the app renders with the sidebar, the `top-nav` and `nav-tabs` classes are gone from `client/src`, and the [gotchas](#gotchas) are each handled.

### 4. Unify the cards

Give the shared `.card` and `.stat-card` rules in `App.vue` the [card spec](#cards), then bring every view's look-alike onto them, using the [known strays](#known-strays) as the starting list. A view keeps the rules that lay out a card's inside (icons, accent borders, value sizes); the box itself (background, border, radius, padding, shadow) comes from the shared class.

Done when every KPI tile in the six routed views carries the `stat-card` class, every content panel carries `card`, and no scoped rule in a view sets background, border, radius, padding or shadow on either.

### 5. Spacing pass

Bring layout spacing onto the scale: padding, margin and gap on page containers, headers, grids, cards and tables. Start with the shared global classes in `App.vue` (`.main-content`, `.page-header`, `.stats-grid`, `.card`, `.card-header`, table cells), since every view inherits them, then each routed view's scoped layout rules, including the [known strays](#known-strays). One role, one value: 24px (`--space-6`) between sections, cards and grid cells, 16px (`--space-4`) inside card headers. Round any other value to the nearest step. Chart geometry (SVG coordinates), font sizes and modal internals keep their values.

Done when the layout-level padding, margin and gap in `App.vue` and every routed view read `var(--space-*)`, and no card inside a grid adds a margin on top of the grid's gap.

### 6. Responsive

The sidebar is collapsible to an icons-only [rail](#rail), and the rail is the default below desktop width:

- **1280px and wider:** full sidebar, with a collapse toggle at the bottom of the nav zone. Collapsing switches to the rail and the content column widens. The choice persists in `localStorage` (`sidebar-collapsed`).
- **Below 1280px, phones included:** the rail, always visible. The same toggle expands the full sidebar as an overlay above the content (the content does not reflow), closing on outside click, Escape and route change (`watch` the route).
- The toggle carries `aria-expanded` and its label from `nav.expandSidebar` / `nav.collapseSidebar`.
- The width change animates (`transition` on `grid-template-columns` or the sidebar width, 200ms), off under `prefers-reduced-motion`.

At `max-width: 767px` every multi-column grid in the views collapses to one column and the filter bar wraps instead of overflowing.

### 7. Verify

Run every check; the redesign is done when all of them pass.

1. `npm run build` in `client/` exits 0.
2. Each path in the `main.js` routes has exactly one `router-link` in the sidebar, and the active item follows the current route.
3. With both dev servers running (`/start`), capture every route at 1440x900, 1024x768 and 390x844. Use the Playwright MCP tools when connected; otherwise headless Chrome or Edge:
   `chrome --headless=new --hide-scrollbars --window-size=1440,900 --virtual-time-budget=5000 --screenshot=<file>.png http://localhost:3000/<route>`
   Look at each image: full sidebar with its toggle at 1440, icons-only rail at 1024 and 390, active item correct, content fully beside (not under) the sidebar, every card with the same border, radius and shadow, no horizontal page scroll, filter bar intact.
4. Layering: the profile and language dropdowns open fully on screen from the sidebar footer, and the Dashboard detail modals cover the sidebar. With Playwright, click through them; without it, confirm from the CSS against the z-index ladder below.

## Reference

### Tokens

```css
:root {
  --space-1: 4px;  --space-2: 8px;   --space-3: 12px; --space-4: 16px;
  --space-5: 20px; --space-6: 24px;  --space-8: 32px; --space-10: 40px; --space-12: 48px;

  --radius-sm: 6px; --radius-md: 10px; --radius-card: 12px;

  --canvas: #f8fafc;  --surface: #ffffff; --border: #e2e8f0;
  --text: #0f172a;    --text-muted: #64748b;
  --accent: #2563eb;  --accent-soft: #eff6ff;

  --sidebar-bg: #0f172a;        --sidebar-hover: #1e293b;   --sidebar-border: #1e293b;
  --sidebar-text: #94a3b8;      --sidebar-text-strong: #f8fafc;
  --sidebar-active-bg: rgba(59, 130, 246, 0.16); --sidebar-active-bar: #3b82f6;

  --shadow-card: 0 1px 2px rgba(15, 23, 42, 0.06);
  --shadow-card-hover: 0 4px 12px rgba(15, 23, 42, 0.08);

  --sidebar-width: 248px;
  --sidebar-rail-width: 64px;
}
```

### Layout

- `.app` is a CSS grid: `grid-template-columns: var(--sidebar-width) minmax(0, 1fr)`.
- The sidebar `<aside>` is `position: sticky; top: 0; height: 100vh` and a flex column. Only its nav zone scrolls (`overflow-y: auto; flex: 1`).
- The content column holds `FilterBar` (sticky at `top: 0` within the column) and `<main>` with `padding: var(--space-8)` and content `max-width: 1440px`.

### Sidebar

Three zones in a flex column, the nav taking the free height:

- **Brand**, 64px tall: company name (`nav.companyName`, 16px, weight 700, `--sidebar-text-strong`) over the subtitle (12px, `--sidebar-text`).
- **Nav**: one item per route, 40px tall, `padding: 0 var(--space-3)`, `gap: var(--space-3)`, `border-radius: var(--radius-sm)`, 14px weight 500. Each item carries an icon: inline SVG, `viewBox="0 0 24 24"`, 18px, `stroke="currentColor"`, `stroke-width="1.75"`, `fill="none"`, one simple glyph per section (grid, box, receipt, wallet, trending line, document). Hover: `--sidebar-hover` background and `--sidebar-text-strong` text. Active: `--sidebar-active-bg` background, `--sidebar-text-strong` text, and a 3px `--sidebar-active-bar` bar on the left edge.
- **Footer**, separated by a `--sidebar-border` top border: language switcher, then the profile button, both restyled for the dark background.

### Rail

The collapsed sidebar, `--sidebar-rail-width` wide, same zones:

- **Brand:** the company initials (derived from `nav.companyName`) in a 32px rounded square.
- **Nav:** icons centered, the active bar kept. Labels stay in the DOM but visually hidden (a `.sr-only` class), and each link gets a `title` with its label as tooltip.
- **Footer:** the globe icon and the avatar only. Their dropdowns open to the right of the rail (`left: calc(100% + var(--space-2)); bottom: 0`), since a 64px column cannot hold them.
- **Toggle:** a chevron button at the bottom of the nav zone, pointing left when expanded and right when collapsed.

### Cards

Both card kinds share one box: `background: var(--surface); border: 1px solid var(--border); border-radius: var(--radius-card); box-shadow: var(--shadow-card); padding: var(--space-6)`.

- `.card` (content panels: charts, tables, lists): `.card-header` separated by a 1px `--border` bottom line, `padding-bottom` and `margin-bottom` `var(--space-4)`; `.card-title` 16px weight 600.
- `.stat-card` (KPI tiles): `--shadow-card-hover` on hover. Uppercase 12px muted label, value 28px weight 700.
- Colored left accent borders on tiles stay, since they carry meaning (revenue, cost, trend direction).

### Known strays

Found in the current views; each is a duplicate of a shared class or a spacing bug:

| Where | What | Fix |
|---|---|---|
| `Dashboard.vue` `.kpi-card` | Copy of the tile with its own padding | Add `stat-card` in the template, drop its box properties |
| `Demand.vue` `.trend-card` | Copy of the tile with its own padding and hover | Same |
| `Reports.vue` scoped `.stat-card`, `.card`, `.card-header`, `.card-title`, `.badge`, `.loading`, `.error`, `.stats-grid` | Redefine the shared classes, on top of `App.vue`'s border | Delete the scoped copies so the shared ones apply |
| `Dashboard.vue`, `Inventory.vue` `.page-header` | Override the shared margin | Delete the overrides |
| `Inventory.vue` `.card-header` | Pads the header again inside a padded card | Drop the padding |
| `Dashboard.vue` `.charts-grid`, `Spending.vue` `.chart-card` | Cards keep `margin-bottom` on top of the grid gap | Zero card margins inside grids |
| Tile grids in `Dashboard.vue`, `Spending.vue`, `Demand.vue`, `Reports.vue` | Five different gaps | Keep each `minmax` width, set `gap: var(--space-6)` |
| `Dashboard.vue` `.charts-grid` (`repeat(2, 1fr)`), `Spending.vue` `.two-column-grid` (`minmax(450px, 1fr)`) | Overflow a 390px screen | One column below 768px |

### z-index ladder

| Layer | z-index |
|---|---|
| Filter bar (sticky, content column) | 90 |
| Sidebar | 100 |
| Backdrop / sidebar expanded over content (below 1280px) | 150 / 160 |
| Dropdown menus | 1000 (existing) |
| Modals | 2000 (existing) |

### Gotchas

- `FilterBar.vue` sticks at `top: 70px`, the old header height; it becomes `top: 0` at every width, and its `max-width: 1600px` container goes so it fills the content column.
- The grid's content column needs `minmax(0, 1fr)` (or `min-width: 0`): without it, wide tables in Orders and Spending stretch the page sideways instead of scrolling inside `.table-container`.
- A scrolling box clips in both directions: `overflow-y: auto` on the whole `<aside>` would cut the 280px profile dropdown at the 248px sidebar edge. That is why only the nav zone scrolls.
- The `.dropdown-menu` in `ProfileMenu.vue` and `LanguageSwitcher.vue` opens downward and right-aligned (`top: calc(100% + 0.5rem); right: 0`), which from a left-sidebar footer pushes it off-screen. Open it upward and left-aligned: `bottom: calc(100% + var(--space-2)); left: 0; top: auto; right: auto`.
- Both of those components style their trigger buttons for a white bar; switch their text, border and hover colors to the sidebar tokens.
- The global classes (`.page-header`, `.card`, `.stat-card`, `.stats-grid`, `table`, `.badge`) are unscoped in `App.vue` and shared by every view: change them there once.
- Icons are inline SVG because the client ships no icon library; the dependency list stays as it is.
