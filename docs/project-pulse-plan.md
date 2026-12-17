# Project Pulse implementation plan

## Goal

Build a lightweight, polished static dashboard that helps Mona's contributors see which projects are active, who owns them, their status, recent activity, and priority or risk at a glance. Serve the dashboard from the `app/` directory and open the UI directly at `index.html`.

## Agent responsibilities

- **Orchestrator** coordinates the phases, assigns the file scopes below, manages dependencies, and verifies that the integrated dashboard meets the brief. Keep overlapping implementation work sequential.
- **Planner** confirms repository conventions, requirements, dependencies, edge cases, and validation before implementation.
- **Designer** defines and reviews the visual hierarchy, card layout, status and priority treatments, accessibility, responsive behavior, and spacing. Owns `app/styles.css` and reviews the integrated page for design and accessibility.
- **Coder** implements the data and page integration, launch configuration, and validation. Owns `app/project-data.json`, `app/index.html`, and `.vscode/launch.json`; integrates the Designer's agreed CSS hooks without changing the stylesheet unless assigned.

## Phases and file assignments

1. **Agree on the contract.** The Orchestrator confirms the stable data fields, CSS hooks, and app path before parallel implementation. Use a top-level `projects` array; each project has `name`, `owner`, `status`, `recentActivity`, and `priority`. The page uses a `.dashboard` container and `.project-card` for each project.
2. **Create independent foundations in parallel.**
   - **Designer — `app/styles.css`:** implement polished dashboard and project-card styling, clear status and priority treatments, readable spacing, accessible contrast, and responsive layout.
   - **Coder — `app/project-data.json`:** create representative project records that follow the agreed schema and include all required fields.
   - These tasks can run in parallel because the plan fixes both the JSON contract and CSS hooks in advance, and the files do not overlap.
3. **Integrate the dashboard.**
   - **Coder — `app/index.html`:** build semantic, accessible markup with the exact title “Project Pulse”; reference `styles.css` and load `project-data.json`; render a visible `.project-card` per project and show its name, owner, status, recent activity, and priority. Handle data-loading errors visibly.
   - This depends on the agreed data contract and CSS hooks from Phase 1; complete it after the parallel foundations are ready.
4. **Configure and verify the preview.**
   - **Coder — `.vscode/launch.json`:** add a strict JSON launch configuration named **Run Project Pulse Dashboard** that serves from `${workspaceFolder}/app` using `python3 -m http.server 5500` and opens `http://localhost:%s/index.html` through `serverReadyAction`.
   - This can be authored alongside `app/index.html` once the fixed app path, port, and URL are agreed; the smoke test depends on both files being integrated.
   - The **Designer** reviews the rendered page for visual hierarchy, responsive behavior, readability, and accessibility. The **Coder** addresses agreed fixes within the assigned file scopes, then the **Orchestrator** verifies the final result.

## Dependencies and parallel work decisions

- The data contract and class hooks must be fixed before the Designer and Coder work in parallel.
- `app/index.html` depends on the JSON field names and stylesheet hooks, so its integration follows the parallel data and CSS foundations.
- `.vscode/launch.json` depends on the agreed app directory, server command, port, and URL, but not on the page implementation details; it can be authored in parallel with the HTML after those launch values are fixed.
- End-to-end browser validation depends on all four files being present. Designer's final visual/accessibility review depends on the integrated page and styles.
- Keep file ownership explicit: Designer owns `app/styles.css`; Coder owns the HTML, JSON data, and launch configuration. Orchestrator approval is required before changing overlapping scopes.

## Validation expectations

- Parse `app/project-data.json` as JSON and confirm it contains a top-level `projects` array. Confirm every record has non-empty `name`, `owner`, `status`, `recentActivity`, and `priority` values.
- Inspect `app/index.html` for the exact “Project Pulse” title, references to `styles.css` and `project-data.json`, semantic page structure, and rendering of every required project field in visible cards.
- Confirm `app/styles.css` contains `.dashboard` and `.project-card` rules, polished `border-radius` and `box-shadow` treatments, and responsive behavior at narrow viewport widths.
- Parse `.vscode/launch.json` as strict JSON. Confirm the named launch configuration serves from `app/`, starts `python3 -m http.server 5500`, and opens `index.html` rather than the server directory listing.
- Run **Run Project Pulse Dashboard** and verify the browser opens the dashboard, displays multiple data-driven project cards, and has no missing assets or browser-console errors. Check keyboard navigation, contrast, text readability, and layout at desktop and mobile widths.
