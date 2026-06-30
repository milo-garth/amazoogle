# Filter Widget Redesign Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Stop the Amazon search-results filter widget from appearing on Prime Video (and any other non-search page), and replace its bulky white-card UI with a small collapsible chip that expands into a compact one-line icon row.

**Architecture:** Two surgical changes to the existing single-file content script (`content.js`) and its stylesheet (`styles.css`). No new files, no build step, no new permissions — this is a Manifest V3 Chrome extension with a single content script injected on `*://*.amazon.co.uk/*`.

**Tech Stack:** Vanilla JS (no framework, no bundler), vanilla CSS, Chrome Extension Manifest V3 APIs (`chrome.storage`, content scripts). No automated test framework exists in this repo (see `README.md` "Development" section) — verification is manual, via Chrome's "Load unpacked" extension flow and DevTools.

## Global Constraints

- No changes to `manifest.json` or `background.js` — the toolbar icon keeps its existing behavior (toggling the unrelated homepage-minimalist feature).
- Amazon UK's real search-results page is served at exactly the path `/s` (e.g. `/s?k=shoes`) — gating logic must use an exact match, not a substring match.
- New `localStorage` key `amazon-filters-collapsed` defaults to collapsed (`"true"`) when absent.
- Existing `localStorage` keys (`amazon-filters-enabled`, `amazon-hide-sponsored`, `amazon-min-rating`, `amazon-min-reviews`) keep their existing names and semantics — do not rename or change their meaning.
- The widget uses a single fixed dark-glass visual style on every page (no light/dark theme-detection logic) — see spec `docs/superpowers/specs/2026-06-30-filter-widget-redesign-design.md`.
- Icons: ⏷ (collapse), ⏻ (master on/off), 💲 (hide sponsored), ⭐ (min rating), 📝 (min reviews, not ✍️ — confirmed too hard to read at small size).

---

## Task 1: Fix the search-results page-matching bug

**Files:**
- Modify: `content.js` (the `applyFilters` gate, and the `handleSearchResultsPage` gate)

**Interfaces:**
- Produces: `isSearchResultsPage(): boolean` — a module-private arrow function (no params), returns `true` only when `window.location.pathname === '/s'`. Task 2 calls this function by name; it must exist with this exact name before Task 2 runs.

- [ ] **Step 1: Add the `isSearchResultsPage` helper and fix the `applyFilters` gate**

In `content.js`, find:

```js
  // Function to apply filters to search results
  const applyFilters = () => {
    if (!window.location.pathname.includes('/s')) return; // Only apply on search results pages
```

Replace with:

```js
  // Check if the current page is a real Amazon search-results page
  const isSearchResultsPage = () => window.location.pathname === '/s';

  // Function to apply filters to search results
  const applyFilters = () => {
    if (!isSearchResultsPage()) return; // Only apply on real search-results pages
```

- [ ] **Step 2: Fix the `handleSearchResultsPage` gate**

In `content.js`, find:

```js
  const handleSearchResultsPage = () => {
    if (window.location.pathname.includes('/s')) {
```

Replace with:

```js
  const handleSearchResultsPage = () => {
    if (isSearchResultsPage()) {
```

- [ ] **Step 3: Manually verify the fix**

There is no automated test suite in this repo; verify by loading the extension in Chrome:

1. Open `chrome://extensions`, enable "Developer mode" (top right) if not already on.
2. Click "Load unpacked" and select `/Users/ollie/Developer/extensions/amazoogle-filter-widget-redesign` (if the extension is already loaded from a different path, click its "Reload" button instead after re-pointing — but for a first run, load this worktree path directly so you're testing these exact changes).
3. Navigate to `https://www.amazon.co.uk/s?k=headphones`. Open DevTools → Console. Within ~2 seconds you should see the log line `Amazon filters: Added floating filter controls` and the existing filter card should appear top-right, unchanged in appearance (visual redesign is Task 2).
4. Navigate to `https://www.amazon.co.uk/streaming/test-path` (any path that starts with `/s` but isn't exactly `/s` — the page content itself doesn't matter, even a 404 is fine, since the content script runs regardless of route validity on the matched domain). Open DevTools → Console. Confirm the log line `Amazon filters: Added floating filter controls` does **not** appear, and no filter card is visible on the page, even after waiting 5+ seconds.
5. Expected: step 3 shows the widget, step 4 does not. If step 4 still shows the widget, re-check that both edits were applied (search the file for any remaining `.includes('/s')`).

- [ ] **Step 4: Commit**

```bash
git add content.js
git commit -m "fix: only show filter widget on real Amazon search-results pages"
```

---

## Task 2: Build the new collapsible filter widget

**Files:**
- Modify: `styles.css` (replace the old filter-card CSS with the new chip/icon-row CSS)
- Modify: `content.js` (remove `addFilterStatusIndicator` and `createSearchFilters`; add `createFilterWidget` and its helpers; update `handleSearchResultsPage`'s widget-creation block)

**Interfaces:**
- Consumes: `isSearchResultsPage(): boolean` and `applyFilters(): void` from Task 1 / the existing file (unchanged signature — call with no arguments to re-run filtering after any control change).
- Produces: `createFilterWidget(): HTMLElement` — builds and wires up the full widget (both the collapsed chip and the expanded row) and returns its root container element, ready to append to `document.body`. `handleSearchResultsPage` is the only caller.

- [ ] **Step 1: Replace the old filter CSS with the new widget CSS**

In `styles.css`, find everything from the `/* Filter controls */` comment to the end of the file:

```css
/* Filter controls */
#search-filters {
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 20px;
  margin-top: 15px;
  margin-bottom: 15px;
  width: 100%;
  max-width: 584px;
  font-size: 14px;
  flex-wrap: wrap;
}

.filter-toggle {
  display: flex;
  align-items: center;
  gap: 5px;
  cursor: pointer;
  color: #70757a;
  font-size: 14px;
}

.dark-mode .filter-toggle {
  color: #aaa;
}

.filter-toggle input[type="checkbox"] {
  margin: 0;
  cursor: pointer;
}

.filter-dropdown {
  display: flex;
  align-items: center;
  gap: 5px;
  color: #70757a;
  font-size: 14px;
}

.dark-mode .filter-dropdown {
  color: #aaa;
}

.filter-dropdown label {
  font-size: 14px;
  margin: 0;
}

.filter-dropdown select {
  padding: 2px 5px;
  border: 1px solid #dfe1e5;
  border-radius: 4px;
  background-color: white;
  color: #333;
  font-size: 14px;
  cursor: pointer;
}

.dark-mode .filter-dropdown select {
  background-color: #121212;
  color: #f1f1f1;
  border-color: #3d3d3d;
}

.filter-dropdown select:focus {
  outline: none;
  border-color: #1a73e8;
}

.dark-mode .filter-dropdown select:focus {
  border-color: #8ab4f8;
}

/* Search results page filters - floating design */
.search-results-filters {
  display: flex;
  flex-direction: column;
  gap: 12px;
  font-size: 14px;
}

/* Floating filter controls styling */
.search-results-filters .filter-toggle {
  display: flex;
  align-items: center;
  gap: 8px;
  cursor: pointer;
  color: #333;
  font-size: 13px;
  padding: 4px 0;
}

.search-results-filters .filter-toggle input[type="checkbox"] {
  margin: 0;
  cursor: pointer;
}

.search-results-filters .filter-input {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 8px;
  color: #333;
  font-size: 13px;
  padding: 4px 0;
}

.search-results-filters .filter-input label {
  font-size: 13px;
  margin: 0;
  white-space: nowrap;
}

.search-results-filters .filter-input input[type="number"] {
  padding: 4px 6px;
  border: 1px solid #ddd;
  border-radius: 4px;
  background-color: white;
  color: #333;
  font-size: 12px;
  width: 60px;
  text-align: center;
}

.search-results-filters .filter-input input[type="number"]:focus {
  outline: none;
  border-color: #1a73e8;
  box-shadow: 0 0 0 1px rgba(26, 115, 232, 0.3);
}

/* Hide number input spinners for cleaner look */
.search-results-filters .filter-input input[type="number"]::-webkit-outer-spin-button,
.search-results-filters .filter-input input[type="number"]::-webkit-inner-spin-button {
  -webkit-appearance: none;
  margin: 0;
}

.search-results-filters .filter-input input[type="number"] {
  -moz-appearance: textfield;
}

/* Responsive adjustments */
@media (max-width: 600px) {
  #search-filters {
    flex-direction: column;
    gap: 10px;
  }
  
  .filter-dropdown, .filter-toggle {
    font-size: 13px;
  }
  
  .search-results-filters {
    flex-direction: column;
    gap: 12px;
    padding: 12px;
  }
  
  .search-results-filters .filter-input,
  .search-results-filters .filter-toggle {
    font-size: 13px;
  }
}
```

Replace with:

```css
/* Filter widget — collapsible chip + icon row, shown on real search-results pages */
#amazon-filter-widget {
  position: fixed;
  top: 10px;
  right: 10px;
  z-index: 10000;
  font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Arial, sans-serif;
}

.filter-widget-chip,
.filter-widget-row {
  background: rgba(30, 30, 34, 0.72);
  -webkit-backdrop-filter: blur(16px);
  backdrop-filter: blur(16px);
  border: 1px solid rgba(255, 255, 255, 0.12);
  box-shadow: 0 8px 24px rgba(0, 0, 0, 0.35);
  color: #eee;
}

.filter-widget-chip {
  display: none;
  border-radius: 16px;
  padding: 6px 14px;
  font-size: 12.5px;
  cursor: pointer;
}

#amazon-filter-widget.collapsed .filter-widget-chip {
  display: block;
}

#amazon-filter-widget.collapsed .filter-widget-row {
  display: none;
}

.filter-widget-row {
  display: flex;
  align-items: center;
  border-radius: 20px;
  padding: 7px 10px;
  font-size: 13px;
  transition: opacity 0.2s ease;
}

.filter-widget-row.filters-disabled {
  opacity: 0.45;
}

.filter-widget-icon {
  background: none;
  border: none;
  color: inherit;
  cursor: pointer;
  font-size: 13px;
  padding: 0 9px;
  opacity: 0.65;
  transition: opacity 0.15s ease;
}

.filter-widget-icon:hover {
  opacity: 1;
}

.filter-widget-icon.active {
  color: #34c759;
  opacity: 1;
}

.filter-widget-divider {
  width: 1px;
  height: 16px;
  background: rgba(255, 255, 255, 0.15);
  display: inline-block;
}

.filter-widget-value-group {
  display: flex;
  align-items: center;
  gap: 3px;
  padding: 0 9px;
  cursor: pointer;
}

.filter-widget-icon-label {
  font-size: 12px;
}

.filter-widget-value {
  color: #bbb;
  font-size: 12px;
}

.filter-widget-edit-input {
  width: 38px;
  background: rgba(255, 255, 255, 0.15);
  border: 1px solid #34c759;
  border-radius: 4px;
  color: #fff;
  font-size: 12px;
  padding: 1px 4px;
}

.filter-widget-edit-input::-webkit-outer-spin-button,
.filter-widget-edit-input::-webkit-inner-spin-button {
  -webkit-appearance: none;
  margin: 0;
}

@media (max-width: 600px) {
  .filter-widget-row {
    font-size: 12px;
  }

  .filter-widget-icon,
  .filter-widget-value-group {
    padding: 0 6px;
  }
}
```

- [ ] **Step 2: Remove the `addFilterStatusIndicator` call inside the disabled-filters branch**

In `content.js`, find:

```js
    if (!filtersEnabled) {
      const allProducts = document.querySelectorAll('[data-filtered="true"]');
      allProducts.forEach(product => {
        product.style.display = '';
        product.removeAttribute('data-filtered');
      });
      addFilterStatusIndicator(false, 0, 0);
      return;
    }
```

Replace with:

```js
    if (!filtersEnabled) {
      const allProducts = document.querySelectorAll('[data-filtered="true"]');
      allProducts.forEach(product => {
        product.style.display = '';
        product.removeAttribute('data-filtered');
      });
      return;
    }
```

- [ ] **Step 3: Remove `addFilterStatusIndicator` and `createSearchFilters`, add the new widget functions**

In `content.js`, find (this spans from the trailing status-indicator call at the end of `applyFilters`, through the entire `addFilterStatusIndicator` function, through the entire `createSearchFilters` function):

```js
    // Add filter status indicator
    addFilterStatusIndicator(hideSponsored, minRating, minReviews);
  };

  // Add filter status indicator to search results page
  const addFilterStatusIndicator = (hideSponsored, minRating, minReviews) => {
    let indicator = document.getElementById('filter-status-indicator');
    if (!indicator) {
      indicator = document.createElement('div');
      indicator.id = 'filter-status-indicator';
      indicator.style.cssText = `
        position: fixed;
        top: 10px;
        right: 10px;
        background: rgba(0,0,0,0.8);
        color: white;
        padding: 10px;
        border-radius: 5px;
        font-size: 12px;
        z-index: 9999;
        max-width: 250px;
      `;
      document.body.appendChild(indicator);
    }
    
    const filters = [];
    if (hideSponsored) filters.push('Hide Sponsored');
    if (minRating > 0) filters.push(`Min Rating: ${minRating}+`);
    if (minReviews > 0) filters.push(`Min Reviews: ${minReviews}+`);
    
    if (filters.length > 0) {
      indicator.innerHTML = `Active Filters:<br>${filters.join('<br>')}`;
      indicator.style.display = 'block';
    } else {
      indicator.style.display = 'none';
    }
  };

  // Create filter controls for search results pages
  const createSearchFilters = () => {
    // Create filter controls container
    const filterContainer = document.createElement('div');
    filterContainer.id = 'search-results-filters';
    filterContainer.className = 'search-results-filters';
    
    // Master toggle for all filters
    const masterToggle = document.createElement('label');
    masterToggle.className = 'filter-toggle';
    masterToggle.style.fontWeight = 'bold';
    masterToggle.style.borderBottom = '1px solid #ddd';
    masterToggle.style.paddingBottom = '8px';
    masterToggle.style.marginBottom = '8px';
    const masterCheckbox = document.createElement('input');
    masterCheckbox.type = 'checkbox';
    masterCheckbox.id = 'filters-master-toggle';
    masterCheckbox.checked = localStorage.getItem('amazon-filters-enabled') !== 'false'; // Default to enabled
    const masterLabel = document.createElement('span');
    masterLabel.textContent = 'Enable Filters';
    masterToggle.appendChild(masterCheckbox);
    masterToggle.appendChild(masterLabel);

    // Sponsored products toggle
    const sponsoredToggle = document.createElement('label');
    sponsoredToggle.className = 'filter-toggle';
    const sponsoredCheckbox = document.createElement('input');
    sponsoredCheckbox.type = 'checkbox';
    sponsoredCheckbox.id = 'hide-sponsored-results';
    sponsoredCheckbox.checked = localStorage.getItem('amazon-hide-sponsored') === 'true';
    const sponsoredLabel = document.createElement('span');
    sponsoredLabel.textContent = 'Hide Sponsored';
    sponsoredToggle.appendChild(sponsoredCheckbox);
    sponsoredToggle.appendChild(sponsoredLabel);

    // Rating filter with numeric input
    const ratingFilter = document.createElement('div');
    ratingFilter.className = 'filter-input';
    const ratingLabel = document.createElement('label');
    ratingLabel.textContent = 'Min Rating:';
    ratingLabel.htmlFor = 'rating-filter-results';
    const ratingInput = document.createElement('input');
    ratingInput.type = 'number';
    ratingInput.id = 'rating-filter-results';
    ratingInput.min = '0';
    ratingInput.max = '5';
    ratingInput.step = '0.1';
    ratingInput.placeholder = '0';
    ratingInput.value = localStorage.getItem('amazon-min-rating') || '';
    ratingFilter.appendChild(ratingLabel);
    ratingFilter.appendChild(ratingInput);

    // Review count filter with numeric input
    const reviewCountFilter = document.createElement('div');
    reviewCountFilter.className = 'filter-input';
    const reviewCountLabel = document.createElement('label');
    reviewCountLabel.textContent = 'Min Reviews:';
    reviewCountLabel.htmlFor = 'review-count-filter-results';
    const reviewCountInput = document.createElement('input');
    reviewCountInput.type = 'number';
    reviewCountInput.id = 'review-count-filter-results';
    reviewCountInput.min = '0';
    reviewCountInput.step = '1';
    reviewCountInput.placeholder = '0';
    reviewCountInput.value = localStorage.getItem('amazon-min-reviews') || '';
    reviewCountFilter.appendChild(reviewCountLabel);
    reviewCountFilter.appendChild(reviewCountInput);

    // Save filter settings when changed
    masterCheckbox.addEventListener('change', () => {
      localStorage.setItem('amazon-filters-enabled', masterCheckbox.checked);
      
      // Enable/disable other filter controls
      const controls = [sponsoredCheckbox, ratingInput, reviewCountInput];
      controls.forEach(control => {
        control.disabled = !masterCheckbox.checked;
        control.style.opacity = masterCheckbox.checked ? '1' : '0.5';
      });
      
      // Update labels opacity too
      const labels = [sponsoredToggle, ratingFilter, reviewCountFilter];
      labels.forEach(label => {
        label.style.opacity = masterCheckbox.checked ? '1' : '0.5';
      });
      
      applyFilters();
    });
    
    sponsoredCheckbox.addEventListener('change', () => {
      localStorage.setItem('amazon-hide-sponsored', sponsoredCheckbox.checked);
      applyFilters();
    });
    
    ratingInput.addEventListener('input', () => {
      const value = parseFloat(ratingInput.value) || 0;
      localStorage.setItem('amazon-min-rating', value.toString());
      applyFilters();
    });
    
    reviewCountInput.addEventListener('input', () => {
      const value = parseInt(reviewCountInput.value) || 0;
      localStorage.setItem('amazon-min-reviews', value.toString());
      applyFilters();
    });

    // Initialize the state of other controls based on master toggle
    const filtersEnabled = masterCheckbox.checked;
    const controls = [sponsoredCheckbox, ratingInput, reviewCountInput];
    controls.forEach(control => {
      control.disabled = !filtersEnabled;
      control.style.opacity = filtersEnabled ? '1' : '0.5';
    });
    
    const labels = [sponsoredToggle, ratingFilter, reviewCountFilter];
    labels.forEach(label => {
      label.style.opacity = filtersEnabled ? '1' : '0.5';
    });

    filterContainer.appendChild(masterToggle);
    filterContainer.appendChild(sponsoredToggle);
    filterContainer.appendChild(ratingFilter);
    filterContainer.appendChild(reviewCountFilter);

    return filterContainer;
  };
```

Replace with:

```js
  };

  // Create the collapsible filter widget for search results pages
  const createFilterWidget = () => {
    const widget = document.createElement('div');
    widget.id = 'amazon-filter-widget';

    const isCollapsed = localStorage.getItem('amazon-filters-collapsed') !== 'false'; // Default to collapsed
    widget.className = isCollapsed ? 'collapsed' : '';

    // Collapsed chip
    const chip = document.createElement('button');
    chip.type = 'button';
    chip.className = 'filter-widget-chip';
    chip.textContent = '▾ Filters';
    chip.addEventListener('click', () => setWidgetCollapsed(widget, false));

    // Expanded row
    const row = document.createElement('div');
    row.className = 'filter-widget-row';

    const collapseBtn = document.createElement('button');
    collapseBtn.type = 'button';
    collapseBtn.className = 'filter-widget-icon filter-widget-collapse';
    collapseBtn.title = 'Collapse filters';
    collapseBtn.textContent = '⏷';
    collapseBtn.addEventListener('click', () => setWidgetCollapsed(widget, true));

    const masterBtn = document.createElement('button');
    masterBtn.type = 'button';
    masterBtn.className = 'filter-widget-icon filter-widget-master';
    masterBtn.textContent = '⏻';

    const sponsoredBtn = document.createElement('button');
    sponsoredBtn.type = 'button';
    sponsoredBtn.className = 'filter-widget-icon filter-widget-sponsored';
    sponsoredBtn.textContent = '💲';

    const ratingGroup = createEditableFilterValue('⭐', 'rating', 'amazon-min-rating');
    const reviewsGroup = createEditableFilterValue('📝', 'reviews', 'amazon-min-reviews');

    row.appendChild(collapseBtn);
    row.appendChild(createDivider());
    row.appendChild(masterBtn);
    row.appendChild(createDivider());
    row.appendChild(sponsoredBtn);
    row.appendChild(ratingGroup);
    row.appendChild(reviewsGroup);

    widget.appendChild(chip);
    widget.appendChild(row);

    // Initialize control states from storage
    const filtersEnabled = localStorage.getItem('amazon-filters-enabled') !== 'false'; // Default to enabled
    const hideSponsored = localStorage.getItem('amazon-hide-sponsored') === 'true';

    setMasterState(masterBtn, row, filtersEnabled);
    setSponsoredState(sponsoredBtn, hideSponsored);

    masterBtn.addEventListener('click', () => {
      const nowEnabled = !(localStorage.getItem('amazon-filters-enabled') !== 'false');
      localStorage.setItem('amazon-filters-enabled', nowEnabled.toString());
      setMasterState(masterBtn, row, nowEnabled);
      applyFilters();
    });

    sponsoredBtn.addEventListener('click', () => {
      const nowHidden = localStorage.getItem('amazon-hide-sponsored') !== 'true';
      localStorage.setItem('amazon-hide-sponsored', nowHidden.toString());
      setSponsoredState(sponsoredBtn, nowHidden);
      applyFilters();
    });

    return widget;
  };

  // Toggle the widget between its collapsed chip and expanded row
  const setWidgetCollapsed = (widget, collapsed) => {
    widget.classList.toggle('collapsed', collapsed);
    localStorage.setItem('amazon-filters-collapsed', collapsed.toString());
  };

  // Visually reflect the master enable/disable state
  const setMasterState = (masterBtn, row, enabled) => {
    masterBtn.classList.toggle('active', enabled);
    masterBtn.title = enabled ? 'Disable filters' : 'Enable filters';
    row.classList.toggle('filters-disabled', !enabled);
  };

  // Visually reflect the hide-sponsored state
  const setSponsoredState = (sponsoredBtn, hidden) => {
    sponsoredBtn.classList.toggle('active', hidden);
    sponsoredBtn.title = hidden ? 'Showing sponsored: click to hide' : 'Hide sponsored';
  };

  const createDivider = () => {
    const divider = document.createElement('span');
    divider.className = 'filter-widget-divider';
    return divider;
  };

  // Build a click-to-edit numeric value control (used for rating + reviews)
  const createEditableFilterValue = (icon, filterKey, storageKey) => {
    const group = document.createElement('span');
    group.className = 'filter-widget-value-group';

    const iconLabel = document.createElement('span');
    iconLabel.className = 'filter-widget-icon-label';
    iconLabel.textContent = icon;

    const value = document.createElement('span');
    value.className = 'filter-widget-value';
    value.dataset.filter = filterKey;
    value.textContent = localStorage.getItem(storageKey) || '0';

    const startEdit = () => {
      const originalValue = value.textContent;
      const input = document.createElement('input');
      input.type = 'number';
      input.className = 'filter-widget-edit-input';
      input.min = '0';
      input.step = filterKey === 'rating' ? '0.1' : '1';
      if (filterKey === 'rating') input.max = '5';
      input.value = originalValue;

      const commit = () => {
        const parsed = filterKey === 'rating' ? parseFloat(input.value) : parseInt(input.value, 10);
        const finalValue = isNaN(parsed) ? 0 : parsed;
        localStorage.setItem(storageKey, finalValue.toString());
        value.textContent = finalValue.toString();
        input.replaceWith(value);
        applyFilters();
      };

      const cancel = () => {
        input.removeEventListener('blur', commit);
        value.textContent = originalValue;
        input.replaceWith(value);
      };

      input.addEventListener('input', () => {
        const parsed = filterKey === 'rating' ? parseFloat(input.value) : parseInt(input.value, 10);
        localStorage.setItem(storageKey, (isNaN(parsed) ? 0 : parsed).toString());
        applyFilters();
      });

      input.addEventListener('blur', commit);
      input.addEventListener('keydown', (e) => {
        if (e.key === 'Enter') {
          e.preventDefault();
          input.blur();
        } else if (e.key === 'Escape') {
          e.preventDefault();
          cancel();
        }
      });

      value.replaceWith(input);
      input.focus();
      input.select();
    };

    value.addEventListener('click', startEdit);

    group.appendChild(iconLabel);
    group.appendChild(value);
    return group;
  };
```

Note: the replacement keeps the closing `};` of `applyFilters` as the first line — only the body *after* that closing brace changes.

- [ ] **Step 4: Update `handleSearchResultsPage` to use the new widget**

In `content.js`, find:

```js
  // Check if we're on a search results page and apply filters
  const handleSearchResultsPage = () => {
    if (isSearchResultsPage()) {
      // Add filter controls to the search results page with a simple, safe approach
      setTimeout(() => {
        if (!document.getElementById('search-results-filters')) {
          const searchFilters = createSearchFilters();
          
          // Use a simple, safe floating approach that won't break Amazon's layout
          const floatingContainer = document.createElement('div');
          floatingContainer.id = 'amazon-filters-float';
          floatingContainer.style.cssText = `
            position: fixed;
            top: 10px;
            right: 10px;
            z-index: 10000;
            background: rgba(248, 249, 250, 0.95);
            border: 1px solid #ddd;
            border-radius: 8px;
            padding: 10px;
            box-shadow: 0 4px 12px rgba(0,0,0,0.15);
            backdrop-filter: blur(5px);
            max-width: 400px;
          `;
          
          // Dark mode support
          if (document.body.classList.contains('dark-mode')) {
            floatingContainer.style.background = 'rgba(42, 42, 42, 0.95)';
            floatingContainer.style.borderColor = '#555';
          }
          
          floatingContainer.appendChild(searchFilters);
          document.body.appendChild(floatingContainer);
          
          console.log('Amazon filters: Added floating filter controls');
        }
      }, 2000); // Give Amazon time to fully load
```

Replace with:

```js
  // Check if we're on a search results page and apply filters
  const handleSearchResultsPage = () => {
    if (isSearchResultsPage()) {
      // Add the filter widget to the search results page with a simple, safe approach
      setTimeout(() => {
        if (!document.getElementById('amazon-filter-widget')) {
          document.body.appendChild(createFilterWidget());
          console.log('Amazon filters: Added filter widget');
        }
      }, 2000); // Give Amazon time to fully load
```

- [ ] **Step 5: Manually verify the new widget end-to-end**

1. In `chrome://extensions`, click "Reload" on the extension (loaded from `/Users/ollie/Developer/extensions/amazoogle-filter-widget-redesign`).
2. Navigate to `https://www.amazon.co.uk/s?k=headphones`.
3. Confirm a small pill chip reading `▾ Filters` appears top-right within ~2 seconds — **not** the old large white card.
4. Click the chip — confirm it expands into a single-line row: `⏷ ⏻ 💲 ⭐<value> 📝<value>`.
5. Click `⏻` (master) — confirm the row dims to roughly half-strength and all previously-filtered products reappear; click it again — confirm dimming clears and filtering resumes.
6. Click `💲` (hide sponsored) — confirm the icon turns green/active and sponsored listings disappear from the page; click again to restore them.
7. Click the `⭐` value — confirm it turns into an editable number input; type a new value and press Enter — confirm the displayed value updates and the product list re-filters; click the value again, type a different number, and press Escape — confirm it reverts to the previously-committed value without re-filtering to the cancelled number.
8. Repeat step 7 for the `📝` (reviews) value.
9. Click `⏷` — confirm the row collapses back to the `▾ Filters` chip.
10. Reload the page (`Cmd+R`) — confirm the widget reappears already collapsed (state persisted via `localStorage`).
11. Open DevTools → Elements, search for `filter-status-indicator` and `search-results-filters` — confirm neither exists anywhere in the DOM.
12. Navigate to `https://www.amazon.co.uk/streaming/test-path` again (from Task 1) — confirm the widget still does not appear.

- [ ] **Step 6: Commit**

```bash
git add content.js styles.css
git commit -m "redesign: collapsible icon-row filter widget, drop redundant status box"
```

---

## After both tasks

Push the branch and open a PR against `master` on `https://github.com/OlliePage/amazoogle` (use the `superpowers:finishing-a-development-branch` skill, or `git push -u origin feature/filter-widget-redesign` followed by `gh pr create`).
