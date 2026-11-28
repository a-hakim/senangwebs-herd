---
name: senangwebs-herd
description: Single-page tabbed interface managing multiple HTML files via lazy-loaded iframes with state persistence.
version: 1.1.0
package: senangwebs-herd
---

# SenangWebs Herd (SWH)

## Quick Reference

- **Purpose**: Dashboard/admin panel tab manager with lazy iframes and localStorage persistence
- **Entry**: `src/js/swh.js` → `dist/swh.min.js` (main), `dist/swh.js`, `dist/swh.css`, `dist/swh.min.css`
- **Global**: `SWH`
- **Dependencies**: none
- **Scripts**: `npm run build`, `npm run build:dev`, `npm run watch`, `npm run dev`

## Workflow

Work from the repository root. Read `README.md`, `package.json`, and the source files you will touch before editing. Match existing patterns and the `swh-` CSS prefix.

## HTML Data Attributes

| Attribute | Description |
|---|---|
| `data-swh` | Container flag for HTML attribute initialization |
| `data-swh-storage-key` | localStorage key (derived keys `swh-tabs`, `swh-tabs-2`, ... when omitted) |
| `data-swh-default-tab` | Tab ID to activate when no stored state exists |
| `data-swh-allow-close` | Flag; allow closing tabs |
| `data-swh-max-tabs` | Maximum number of open tabs |
| `data-swh-sandbox` | Iframe sandbox: no value for full sandboxing, or a value with sandbox tokens |
| `data-swh-tabs-label` | Accessible label for the tab list |
| `data-swh-tabs` | Tab list container |
| `data-swh-tab` | Tab button; value is the tab ID |
| `data-swh-content` | Iframe panel container |
| `data-swh-iframe` | Iframe for a tab ID; its `data-url` is loaded on first activation |

## JavaScript API

```js
const herd = new SWH({
  container,
  tabsContainer,
  contentContainer,
  presetTabs: [{ id, title, url }],
  storageKey: 'swh-state',
  defaultTab: 'tab-id',
  allowClose: true,
  maxTabs: 10,
  sandbox: false,       // true = full sandbox, string = sandbox tokens
  tabsLabel: 'Tabs'
})
```

### Methods
```
herd.openTab(id, title, url)
herd.closeTab(id)
herd.switchTab(id)
herd.getOpenTabs()
herd.getActiveTab()
herd.clearTabs()
herd.reloadTab(id)
herd.persistState()
herd.restoreState()
herd.destroy()
herd.on(event, callback)
herd.off(event, callback)
```

### Events
`tabOpened`, `tabClosed`, `tabSwitched`, `tabLoaded`, `maxTabsReached`

### Behavior Notes

- `closeTab` refuses to close the last remaining tab; `clearTabs` closes all tabs (including the last) and removes the stored state.
- `restoreState` falls back to `defaultTab`, then the first open tab, when the stored active tab no longer exists.
- Multiple instances sharing the same `storageKey` warn about state collisions; HTML containers without `data-swh-storage-key` get derived keys (`swh-tabs`, `swh-tabs-2`, ...).
- State persistence is debounced (~150 ms) and flushed on `pagehide`, so a reload never loses the latest state.
- `sandbox` applies the iframe `sandbox` attribute (`true` = all restrictions, string = tokens); `data-swh-sandbox` is the HTML-attribute equivalent.
- The tab list gets `aria-label` from `tabsLabel` (default `"Tabs"`) only when no label exists; `destroy()` removes it again.
- The `.loading` class is applied to iframes while content loads and removed on the `load` event.

### Accessibility

- Tabs use `tablist`, `tab`, and `tabpanel` semantics with linked ARIA attributes.
- `ArrowLeft`/`ArrowRight` wrap through tabs; `Home`/`End` jump to the edges.
- `Delete` closes the focused tab when `allowClose` is enabled.
- Keep visible focus styles and synchronize `aria-selected` and `tabindex` when changing tab behavior.

## Focus Areas

- Tab lifecycle: create → render iframe (lazy) → activate → close → destroy iframe
- Lazy loading: iframe `src` set only on first activation, cached thereafter
- localStorage state: open tabs and active tab
- Cross-origin postMessage communication patterns
- Tab limits: `maxTabs` enforcement, event when limit reached
- Iframe sizing and responsive behavior
- State restoration on page reload

## Implementation Guidance

- Preserve backward compatibility for all method signatures and event names
- Keep the UMD default export working alongside the `window.SWH` global
- Keep the `@version` comments in `src/js/swh.js` and `src/css/swh.css` in sync with `package.json`
- Test with cross-origin iframes (postMessage security)
- Verify lazy load doesn't re-fetch iframe on tab re-activation
- Handle iframe load errors gracefully

## Validation

```bash
npm run build
npm run dev      # webpack serve for manual testing
```

There is no unit test script yet.

Ask the user before running any unit tests, including scripts that run them, unless they have already allowed it in this session.
