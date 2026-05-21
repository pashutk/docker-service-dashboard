# Search Implementation Plan

> **For Hermes:** Use subagent-driven-development skill to implement this plan task-by-task.

**Goal:** Add a client-side search input to the dashboard that filters services by name, description, host, port, or protocol in real time.

**Architecture:** Pure client-side filtering in `index.html`. No backend changes needed — the existing `/services.json` endpoint already returns all services. Search uses `input` event listeners for instant filtering as the user types.

**Tech Stack:** Static HTML, inline CSS, inline JavaScript, no dependencies

---

### Task 1: Add search input UI

**Objective:** Insert a search input field into the hero section, styled consistently with the existing design system.

**Files:**
- Modify: `index.html`

**Step 1: Add the search input markup**

Insert a search input inside the hero section, between the eyebrow/stats area and the heading. It should live inside a new container (e.g., `<div class="search-row">`) placed after `.hero-top` and before the `<h1>`.

Expected direction:
```html
<div class="search-row">
  <input
    type="search"
    id="search-input"
    class="search-input"
    placeholder="Search services…"
    autocomplete="off"
  />
  <button type="button" id="search-clear" class="search-clear" aria-label="Clear search"></button>
</div>
```

- The clear button is hidden by default and shown when there's an active search query.
- Use `type="search"` for native mobile keyboard behavior and clear affordance.

**Step 2: Add CSS for the search input**

Add styles in the `<style>` block following the existing design tokens. Key properties:

- `.search-row` — flex container with gap, aligns input and clear button
- `.search-input` — full-width input with matching border-radius (`--radius-sm`), background (`--surface-strong`), border (`--line`), text color (`--text`), placeholder (`--muted`), padding, and focus ring using `--brand`
- `.search-clear` — small circular button to clear the search, visible only when `display: none` is toggled via JS or a `:has()` selector / JS class

Expected direction:
```css
.search-row {
  display: flex;
  align-items: center;
  gap: 8px;
  margin-bottom: 14px;
}

.search-input {
  flex: 1;
  min-width: 0;
  padding: 10px 14px;
  border: 1px solid var(--line);
  border-radius: var(--radius-sm);
  background: var(--surface-strong);
  color: var(--text);
  font: inherit;
  font-size: 0.95rem;
  outline: none;
  transition: border-color 120ms ease, box-shadow 120ms ease;
}

.search-input::placeholder {
  color: var(--muted);
}

.search-input:focus {
  border-color: var(--brand);
  box-shadow: 0 0 0 3px rgba(28, 107, 74, 0.15);
}

.search-clear {
  /* circular icon button, hidden by default */
  display: none;
  width: 32px;
  height: 32px;
  border: 1px solid var(--line);
  border-radius: 999px;
  background: var(--surface-strong);
  color: var(--muted);
  cursor: pointer;
  font-size: 1rem;
  align-items: center;
  justify-content: center;
}

.search-clear:hover {
  background: var(--pill-bg);
}

.search-clear.visible {
  display: inline-flex;
}
```

**Step 3: Verify visual placement**

Run the service locally:
```bash
cd ~/projects/docker-service-dashboard && python3 app.py
```

Expected: the search input appears in the hero section, below the eyebrow/stats row and above the heading. It should look consistent with the existing glass/surface aesthetic.

---

### Task 2: Implement client-side filtering logic

**Objective:** Filter the rendered service cards based on the search query, matching against name, description, host, port, and protocol.

**Files:**
- Modify: `index.html`

**Step 1: Store services data for filtering**

Modify the `renderServices` function to store the services array on a variable accessible to the search handler. Add a module-level variable to hold the current config:

```js
let currentConfig = null;
```

In `renderServices`, assign:
```js
currentConfig = config;
```

**Step 2: Write the filter function**

Add a `filterServices` function that takes the services array and a query string, returning a filtered subset:

```js
function filterServices(services, query) {
  if (!query) return services;
  const q = query.toLowerCase().trim();
  if (!q) return services;
  return services.filter((service) => {
    const fields = [
      service.name,
      service.description,
      service.host,
      service.protocol,
      String(service.port),
    ];
    return fields.some((field) =>
      String(field).toLowerCase().includes(q)
    );
  });
}
```

**Step 3: Write the render filtered function**

Add a `renderFilteredServices` function that re-renders the grid with the filtered services. It should:

1. Get the current query from the search input
2. Call `filterServices` with the query
3. If the filtered list is empty and a query exists, show a "no results" message
4. Otherwise, render the filtered cards using the existing card template logic

Expected direction:
```js
function renderFilteredServices(query) {
  const services = currentConfig.services || [];
  const filtered = filterServices(services, query);
  const clearBtn = document.getElementById("search-clear");

  // Toggle clear button visibility
  if (clearBtn) {
    clearBtn.classList.toggle("visible", query.length > 0);
  }

  // Update stats to reflect filtered count
  renderStats(filtered, currentConfig.defaultHost);

  if (!filtered.length && query) {
    servicesRoot.innerHTML =
      `<div class="empty">No services match "${escapeHtml(query)}".</div>`;
    return;
  }

  // Re-render with filtered data
  renderFilteredCards(filtered, currentConfig);
}
```

**Step 4: Extract card rendering into a reusable function**

Refactor the card HTML generation out of `renderServices` into a separate `renderFilteredCards` function so both the initial render and filtered render use the same template logic.

**Step 5: Add HTML escaping utility**

Add a simple HTML escape function to safely render the search query in the "no results" message:

```js
function escapeHtml(text) {
  const div = document.createElement("div");
  div.textContent = text;
  return div.innerHTML;
}
```

**Step 6: Wire up event listeners**

In the `loadServices` success path (after `renderServices` is called), attach event listeners:

```js
const searchInput = document.getElementById("search-input");
const searchClear = document.getElementById("search-clear");

if (searchInput) {
  searchInput.addEventListener("input", () => {
    renderFilteredServices(searchInput.value);
  });
}

if (searchClear) {
  searchClear.addEventListener("click", () => {
    searchInput.value = "";
    searchInput.focus();
    renderFilteredServices("");
  });
}
```

Also handle the case where `loadServices` is called from file preview mode — attach the listeners there too.

**Step 7: Update stats on filter**

When filtering, the stats should reflect the filtered count, not the total count. The `renderStats` call inside `renderFilteredServices` handles this.

**Verification:**

Run the service and test:
- Type "port" → should show services with "port" in name/description
- Type "9443" → should match by port number
- Type "m920q" → should match by host
- Type "xyz123" → should show "No services match…"
- Click the clear button → should reset to full list
- Stats pill should update to show filtered count

---

### Task 3: Handle edge cases and polish

**Objective:** Ensure search behaves correctly in all scenarios and feels responsive.

**Files:**
- Modify: `index.html`

**Step 1: Debounce rapid input (optional but recommended)**

For large service lists, add a simple debounce to avoid re-rendering on every keystroke:

```js
function debounce(fn, delay) {
  let timer;
  return (...args) => {
    clearTimeout(timer);
    timer = setTimeout(() => fn(...args), delay);
  };
}
```

Use with a 150–200ms delay on the `input` event handler. For small lists (<50 services), this is optional.

**Step 2: Preserve scroll position on filter**

When filtering, avoid jumping to the top. The current grid-based layout should handle this naturally since we're replacing innerHTML of the same container.

**Step 3: Keyboard accessibility**

Verify:
- Search input is focusable with Tab
- Clear button is keyboard-accessible
- Search input works with Enter key (no special action needed, just filter)
- The search input has appropriate ARIA attributes (`role="search"` on the container, or `type="search"` on the input)

**Step 4: Mobile responsiveness**

Verify the search input looks good on narrow screens:
- Input should span full width on mobile
- Clear button should not push layout
- Test at 375px and 640px viewport widths

**Step 5: Empty state messaging**

When no results match, show a clear message:
```html
<div class="empty">No services match "your query".</div>
```

This reuses the existing `.empty` CSS class.

---

### Task 4: End-to-end verification

**Objective:** Confirm search works correctly with both live data and file preview demo data.

**Files:**
- Verify: `index.html`

**Step 1: Test with live Docker services**

```bash
cd ~/projects/docker-service-dashboard && python3 app.py
```

Open the dashboard and:
- Search by service name (e.g., "port", "file", "head")
- Search by port number (e.g., "9443", "8080")
- Search by host (e.g., "m920q")
- Search by protocol (e.g., "https", "http")
- Search for a non-matching query
- Clear the search and verify full list returns

**Step 2: Test with file preview**

Open `index.html` directly in the browser and repeat the same tests with the demo data.

**Step 3: Test dark mode**

Toggle system dark mode and verify the search input, clear button, and "no results" message all look correct with dark theme tokens.

**Step 4: Regression check**

Verify the dashboard still works correctly without any search query — the default state should be identical to the current behavior (all services shown).

---

## Notes

- Keep search entirely client-side. No backend changes needed.
- Match is case-insensitive substring (not regex, not fuzzy).
- Search across: `name`, `description`, `host`, `protocol`, `port`.
- The clear button should be a simple "×" or "✕" character, not an SVG.
- Stats should reflect the filtered count, not the total count.
- No external dependencies — inline JS only.
- Since this repo has no front-end test harness, verification is manual.
