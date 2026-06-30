# Filter widget redesign + collapse control

Date: 2026-06-30
Status: Approved

## Problem

The search-results filter widget (`createSearchFilters()` in `content.js`, styled via `.search-results-filters` in `styles.css`) renders as a large white card pinned top-right on every page whose `pathname` contains `/s`. Because that check is a substring match, it also matches paths like `/streaming`, which Prime Video uses on the `amazon.co.uk` domain — so the widget incorrectly appears over the video player with no way to dismiss it. Separately, a second floating element (`addFilterStatusIndicator()`, `#filter-status-indicator`) is pinned at the exact same `top: 10px; right: 10px` position, creating a redundant overlapping indicator whenever filters are active.

## Goals

1. Stop the widget from appearing on non-search pages (Prime Video in particular).
2. Give the widget its own always-available collapse/expand control, independent of the toolbar icon (which already toggles the unrelated homepage-minimalist feature — see "Out of scope" below).
3. Redesign the widget to be visually modern, minimal, and unobtrusive — both collapsed and expanded.

## Out of scope

- The toolbar icon (`chrome.action.onClicked` in `background.js`) keeps its current behavior (toggling the homepage-minimalist redesign). It is not repurposed and not touched by this change.
- No changes to `manifest.json` or `background.js`.
- No new permissions, no changes to which domains the extension runs on.

## Root-cause fix

In `content.js`, both gating checks change from a substring match to an exact match against Amazon's real search-results path:

- `applyFilters()`: `if (!window.location.pathname.includes('/s')) return;` → `if (window.location.pathname !== '/s') return;`
- `handleSearchResultsPage()`: `if (window.location.pathname.includes('/s'))` → `if (window.location.pathname === '/s')`

Amazon's UK search-results page is always served at exactly `/s` with query parameters (e.g. `/s?k=shoes`), so this is a precise match with no loss of legitimate functionality.

## Widget redesign

Replaces `createSearchFilters()` plus the inline `floatingContainer` styling block in `handleSearchResultsPage()`, and removes `addFilterStatusIndicator()` / `#filter-status-indicator` entirely (its job — showing which filters are active — is now conveyed by the icon row's own visual state, so the second overlapping box is redundant).

### States

**Collapsed (default on first showing of the widget):** a small pill chip, top-right (same corner the widget occupies today), reading `▾ Filters`. Clicking it expands the widget in place.

**Expanded (click the chip, or persisted from a prior expand):** a single-line row of controls, in this order:

```
⏷   ⏻   💲   ⭐ 4.7   📝 100
```

- `⏷` — collapse back to the chip.
- `⏻` — master on/off (maps to existing `amazon-filters-enabled`). When off, the rest of the row dims to ~40% opacity (mirrors today's disabled-control behavior) but stays visible and interactive.
- `💲` — hide-sponsored toggle (maps to existing `amazon-hide-sponsored`); click toggles, bright when on, dim when off.
- `⭐ 4.7` — min rating (maps to existing `amazon-min-rating`). Click the number to edit: it's replaced by a small auto-focused `<input type="number">` in place; Enter or blur commits and re-runs `applyFilters()`, Escape cancels without saving.
- `📝 100` — min reviews (maps to existing `amazon-min-reviews`), same click-to-edit behavior as rating.

### Visual style

Single style used everywhere (no separate light/dark theming needed): semi-transparent dark glass — `rgba(30,30,34,0.72)` background, `backdrop-filter: blur(16px)`, `1px solid rgba(255,255,255,0.12)` border, ~14-16px border radius, soft drop shadow, light (`#eee`) text. This reads cleanly both on Amazon's white search-results background and on dark video backdrops, so the widget needs no page-theme detection.

### Persistence

New `localStorage` key `amazon-filters-collapsed` (default `"true"` — collapsed by default). Set on every collapse/expand click; read on widget creation to pick the initial state. Existing keys (`amazon-filters-enabled`, `amazon-hide-sponsored`, `amazon-min-rating`, `amazon-min-reviews`) are unchanged.

## File-level changes

- `content.js`: the two pathname checks above; replace `createSearchFilters()` + the `floatingContainer` block with a new widget builder implementing the collapsed/expanded states and click-to-edit inputs; remove `addFilterStatusIndicator()` and its call site in `applyFilters()`.
- `styles.css`: remove `.search-results-filters` and related rules (`#search-filters`, `.filter-dropdown`, etc. — the old card styling) and the related `@media (max-width: 600px)` block for the old layout; add styles for the new chip and icon-row states.
- No changes to `manifest.json` or `background.js`.

## Testing

Manual, by loading the unpacked extension in Chrome and exercising:

1. Navigate to `amazon.co.uk/s?k=<anything>` — chip appears collapsed, top-right.
2. Click the chip — expands to the icon row; toggle `⏻` and `💲`, edit `⭐`/`📝` values, confirm filtering behavior on the page matches before (sponsored items hidden, low-rating/low-review items hidden).
3. Click `⏷` — collapses back to the chip; reload the page — stays collapsed (persistence).
4. Navigate to a non-search Amazon UK path whose pathname contains `/s` as a substring but isn't `/s` itself (e.g. simulate via `/streaming`-style URL or by checking the dev console with `location.pathname`) — confirm the widget does not appear at all.
5. Confirm the old `#filter-status-indicator` box no longer appears anywhere.
