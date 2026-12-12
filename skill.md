# Reusable Site UI/UX Deconstruction Skill

Use this guide when planning a new website from an existing codebase. Extract reusable interaction and implementation patterns; do **not** copy the reference site's identity, content, assets, or exact visual composition.

## Mission

Turn a codebase inspection into a project-agnostic UI plan and implementation skeleton that another model can apply to a different product. Explain what is observed, what is inferred, and what remains unknown. Prioritize user tasks and constraints over visual imitation.

## Working agreement

- Inspect the repository before proposing a layout. Read its build scripts, entry points, routes, shared components, styles, and existing tests.
- Trace visible controls to their event handlers and state. A label or button is not proof that its behavior works.
- Keep reference-specific names, copy, colors, domain data, and assets out of the new site's skeleton. Generalize them to roles such as `ProductName`, `PrimaryAction`, `Workspace`, and `Navigation`.
- Do not silently rewrite unrelated code. For each confirmed bug or material performance/accessibility issue, report the evidence, user impact, and a bounded fix, then ask whether to implement it.
- If an issue is only a risk or the relevant code could not be inspected, label it **needs verification**, not a confirmed defect.
- Ask the user a short planning quiz before locking consequential design decisions. If the user does not answer, state your reasonable assumptions and proceed only where safe.
- Do not claim a site is accessible, responsive, or optimized based only on appearance or a successful build.

## Inspection workflow

### 1. Establish the project shape

Inspect the package scripts and dependency manifest, app entry point, routing, page/component tree, styling system, assets, and test/build configuration. Record:

- framework, build tool, route/page structure, and where global state lives;
- whether the UI is component-rendered, template/static markup, or a mixture;
- how external libraries, fonts, icons, and large assets enter the bundle;
- available checks and their current baseline.

Run the smallest useful build or test command. Preserve pre-existing worktree changes. Never infer that a successful build means runtime interactions are correct.

### 2. Map tasks, regions, and controls

For each page, start from user goals and map the layout into functional regions:

| Region | Questions |
| --- | --- |
| Global shell | What identifies the product? Where are primary navigation and global actions? |
| Main workspace | What is the primary task surface, and what inputs/outputs does it own? |
| Supporting panels | What secondary tools, filters, details, or collections help the main task? |
| Contextual controls | Which actions apply to the selected item, current mode, or current view? |
| Feedback | Where do status, progress, errors, empty states, and undo/redo appear? |

Build a control inventory with each control's purpose, trigger, state change, feedback, keyboard/touch behavior, and disabled/error behavior. Group controls by task and frequency; avoid presenting every capability with equal visual weight.

### 3. Check layout behavior across sizes

Describe the actual arrangement at wide, medium, and narrow widths. Note ordering, wrapping, hidden labels, drawers, overflow, fixed/sticky positioning, and which actions remain reachable. Test real content and narrow viewports rather than assuming breakpoints are correct.

Treat responsive design as adaptation of tasks and hierarchy, not just shrinking desktop controls. Verify safe areas, viewport height, touch target size, scrolling, focus visibility, and that overlays do not cover essential content.

### 4. Trace behavior and risks

Follow controls from markup through handlers into state/model updates and rendering. Check keyboard shortcuts against visible labels; ensure pointer/touch and keyboard paths stay consistent. For tabs, drawers, dialogs, toggles, and menus, inspect semantics, focus management, ARIA state, Escape/close behavior, and focus restoration as appropriate.

Look specifically for:

- event listeners, timers, animation loops, observers, sockets, and imperative DOM/canvas/library initialization without matching cleanup;
- stale state, duplicated listeners, non-idempotent initialization, hidden state that disagrees with visible controls, and invalid undo/redo boundaries;
- untrusted values inserted as HTML, missing error reporting, and actions that look successful when they failed;
- oversized bundles, heavy dependencies, repeated expensive rendering, large images, and visual effects that may be costly on mobile;
- global CSS that disables selection, focus indication, scrolling, or motion without a task-specific reason;
- controls with no accessible name, icon-only actions with no tooltip/label, and information conveyed by color alone.

Separate **confirmed** issues from **risks to verify**. For each confirmed issue, include file/line evidence, impact, a minimal fix, and ask whether to address it now. Do not prescribe code splitting or a library replacement based only on a generic warning; inspect what contributes to the cost first.

### 5. Produce a portable implementation skeleton

Prefer semantic, composable boundaries rather than one giant template or a one-off copy of the reference:

```text
App
├── SiteShell
│   ├── Header (identity, primary actions, utilities)
│   ├── PrimaryNavigation
│   ├── MainWorkspace
│   ├── ContextPanel (optional; collapsible on small screens)
│   └── Status/Feedback
└── Route or feature views
    ├── Feature controls
    ├── Content states (loading, empty, error, ready)
    └── Reusable data-driven items
```

```jsx
function SiteShell() {
  return (
    <div className="app-shell">
      <Header />
      <PrimaryNavigation />
      <main className="workspace-layout">
        <MainWorkspace />
        <ContextPanel />
      </main>
      <StatusFeedback />
    </div>
  );
}
```

Treat this as a starting point, not a required component tree. Add only regions justified by the new product's tasks. Keep domain data out of presentation markup, use stable identifiers, derive visual state from a clear source of truth, and make destructive/reset actions explicit.

## Planning quiz to ask the user

Ask a concise set of questions before finalizing a new site's structure:

1. What is the one primary task a first-time visitor must complete?
2. Is the experience mainly **browse/read**, **create/edit**, **monitor/control**, or a mix?
3. Which secondary tasks must be visible immediately, and which can live in a panel/menu?
4. Which devices and input methods are essential (phone, tablet, desktop; touch, keyboard, pointer)?
5. What existing stack, data/API constraints, and accessibility requirements must be preserved?
6. Should confirmed optimization/bug findings be fixed now, or documented for a separate pass?

If requirements conflict, explain the tradeoff and ask the user to choose instead of guessing.

## Deliverable format

Return:

1. **Observed architecture** — concise facts with file references.
2. **Task and control map** — grouped by user goal, including responsive behavior.
3. **Reusable patterns** — abstract principles and a clean, project-agnostic skeleton.
4. **Risks and lessons** — confirmed issue vs. needs verification, evidence, impact, suggested fix, and a prompt for the user's decision.
5. **Validation** — exact build/test commands run and any warnings or gaps.
6. **Planning quiz** — the unanswered decisions needed to tailor the next site.

## Reference inspection: this repository (evidence, not a template)

The current app is a React/Vite entry point (`src/main.jsx`, `src/App.jsx`) that imports a large HTML fragment as raw text and injects it into a wrapper. An imperative planner initializer is called from a mount effect. The markup (`src/markup/plannerMarkup.html`) layers a full-screen interactive viewport and pin layer under a floating header and a left-side panel.

The header groups product identity on the left, mode/history/rotation controls centrally, and presentation, visibility, theme, reset, and export utilities on the right. The side panel groups a palette and planned-content views, with category filters and a close affordance. Labels and responsive utility classes reduce or hide secondary text at narrower widths; CSS adds a mobile-specific panel arrangement. The stylesheet uses CSS variables for themes and shared translucent panel/button treatments.

These are useful **roles** to investigate on another site—workspace, mode controls, history, filters, contextual panel, view utilities—not a layout to copy. Confirm the full-size behavior, control handlers, keyboard/touch support, and exact breakpoints in the engine and styles before making detailed claims.

### Findings to discuss before a code-fix pass

- **Fixed persistence bug:** `src/engine/initPlanner.js` previously restored only when `parsed.items.length > 0`, so deleting the last feature caused baseline items to reappear after reload. Restore now accepts any valid saved item array, including an empty one; `src/engine/savedPlannerState.test.js` covers empty, invalid, and malformed saved data.
- **Confirmed storage error-handling gap:** local-storage read/write failures are caught and ignored. A failed write can make edits look saved when they are not. Surface a clear non-blocking warning and preserve the in-memory state; do not silently claim persistence.
- **Confirmed teardown gap; remount impact is conditional:** `initPlanner` sets a module-level `_initialized` flag, installs global listeners and a resize listener, starts a perpetual animation frame, creates a WebGL renderer, and returns no cleanup. No matching listener removal, animation cancellation, or renderer disposal was found. The current top-level app may mount once, but a real unmount/remount can leave stale resources and the flag can prevent a new DOM tree from initializing. Provide a teardown path and test remount behavior.
- **Confirmed build concern and composition:** the production build succeeded with one JavaScript chunk of **1,381,214 bytes minified / about 294 KB gzip**. A temporary Rollup module report attributed roughly **968 KB rendered** to Three.js, **200 KB** to `initPlanner.js`, **133 KB** to React DOM, and **25 KB** to the raw markup. The app's primary route is the planner, so arbitrary vendor splitting would not reduce total transfer; profile what can be deferred or removed before changing chunks. Ask: *Should I profile the planner's initial-load cost and implement a measured reduction?*
- **Confirmed continuous rendering cost:** the animation loop renders the scene and refreshes projected zone pins every frame, even when the document is hidden or the scene is otherwise idle. Keep frames for active animation, but consider pausing while hidden and rendering on demand when idle; measure first because this is an interactive 3D planner.
- **Markup injection boundary:** raw imported, repository-owned HTML is not by itself evidence of an exploitable injection. Keep it static/trusted; if data ever flows into this markup, use safe rendering and review the trust boundary.
- **Rendering cost to measure:** translucent blurred panels and full-screen overlays can be expensive on constrained devices. Profile actual target devices before reducing effects; preserve contrast and hierarchy if simplifying.

## Research references

- W3C WAI-ARIA Authoring Practices, [Tabs Pattern](https://www.w3.org/WAI/ARIA/apg/patterns/tabs/) — tab roles, selected state, focus, and arrow-key behavior.
- React, [`<StrictMode>`](https://react.dev/reference/react/StrictMode) and [`useEffect`](https://react.dev/reference/react/useEffect) — development effect re-runs and setup/cleanup lifecycle.
- MDN, [Responsive web design](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/CSS_layout/Responsive_Design) — flexible, device-aware layout and usability.
- MDN, [`backdrop-filter`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/backdrop-filter) — backdrop effect behavior and browser support considerations.
