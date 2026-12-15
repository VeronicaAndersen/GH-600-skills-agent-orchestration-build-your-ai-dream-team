# Project Pulse Implementation Plan

## Summary

Build a lightweight, contributor-friendly Project Pulse dashboard for Mona's team. The final static app will show active projects, owners, status, recent activity, priority or risk, and short summaries in a polished, responsive interface.

The implementation is limited to these four required files:

- `app/index.html` — dashboard markup, title, data loading, and project-card rendering.
- `app/styles.css` — visual hierarchy, status and priority treatments, card styling, accessibility, and responsive layout.
- `app/project-data.json` — the dashboard's project data using a top-level `projects` array.
- `.vscode/launch.json` — the VS Code launch configuration for a local preview.

No other application files are required. The Plan, Orchestrator, Designer, and Coder should keep their work coordinated and within these file assignments.

## Agent responsibilities

### Planner

- Read `.github/project-pulse-brief.md`.
- Define the implementation phases, dependencies, file ownership, parallel work opportunities, and validation expectations in this plan.

### Orchestrator

- Coordinate the team and resolve dependency or integration questions.
- Delegate visual and accessibility decisions to the Designer.
- Delegate implementation and file edits to the Coder.
- Verify that the integrated result matches this plan before handoff.

### Designer

- Define the dashboard layout and information hierarchy.
- Specify polished project cards, status badges, priority treatments, readable spacing, border radius, box shadows, and a responsive layout.
- Account for keyboard use, semantic structure, readable contrast, and clear labels.
- Own `app/styles.css` and implement the visual and accessibility direction, including `.dashboard` and `.project-card`.
- Agree the shared DOM hooks and markup contract with the Coder before CSS and HTML implementation proceed in parallel.
- Do not edit `app/index.html`, `app/project-data.json`, `.vscode/launch.json`, or any extra implementation files outside the assigned scope.

### Coder

- Own `app/index.html`, `app/project-data.json`, and `.vscode/launch.json`.
- In `app/index.html`, use the exact title "Project Pulse", reference `styles.css`, load or reference `project-data.json`, and render visible elements with the `project-card` class.
- Agree the shared DOM hooks and markup contract with the Designer before HTML and CSS implementation proceed in parallel.
- In `app/project-data.json`, use a top-level `projects` array and include `name`, `owner`, `status`, `recentActivity`, `priority`, and `summary` for every project.
- Create strict, valid JSON in `.vscode/launch.json`, with no comments.
- Do not edit `app/styles.css`.

## Ordered steps and dependencies

1. **Create the project data — Coder**
   - Create `app/project-data.json` independently from the visual implementation.
   - Dependency: brief requirements; no file prerequisite.

2. **Agree the shared markup and hooks contract — Designer and Coder**
   - The Designer selects the layout, information hierarchy, card structure, status and priority treatments, and responsive behavior.
   - The Coder and Designer agree the HTML structure, element roles, and CSS selectors/hooks before implementation starts.
   - Dependencies: read the brief and use the `projects` data fields as the content contract.

3. **Implement HTML and CSS in parallel — Coder and Designer**
   - **Coder:** Create `app/index.html` after the shared contract is agreed. Reference `styles.css` and `project-data.json`, and render all required project fields, including `summary`, in the UI.
   - **Designer:** Create `app/styles.css` after the shared contract is agreed, implementing the approved layout and styling against those stable hooks.
   - Dependencies: step 2; step 1 can be completed independently or while this contract is prepared.

4. **Configure the preview — Coder**
   - Create `.vscode/launch.json` with the configuration name "Run Project Pulse Dashboard".
   - Serve the `app/` directory using `python3 -m http.server 5500`, set `cwd` to `${workspaceFolder}/app`, and open `index.html`.
   - Set `serverReadyAction` with uriFormat `http://localhost:%s/index.html` so the HTTP server port is substituted and the browser opens the dashboard rather than a directory listing.
   - Dependency: `app/index.html` must exist.

5. **Integrate and validate — Orchestrator**
   - Review all four files and confirm that markup, styles, data, and launch behavior work together.
   - Dependencies: steps 1–4 complete.

## Parallel and sequential decisions

- **Independent:** the Coder may create `app/project-data.json` before or alongside the design and markup-contract work because JSON creation does not depend on HTML or CSS.
- **Required gate:** Designer and Coder must agree the shared DOM structure, markup hooks, and CSS selectors before parallel HTML and CSS implementation begins.
- **Parallel:** after that contract is agreed, the Coder implements `app/index.html` and the Designer implements `app/styles.css`.
- **Sequential:** `app/project-data.json` is created independently and is then consumed by data rendering in `app/index.html`.
- **Sequential:** `.vscode/launch.json` may be prepared only after `app/index.html` exists so the launch configuration points to the completed app entry point.
- **Sequential:** `.vscode/launch.json` depends on the completed `app/index.html`.
- **Sequential:** the Orchestrator performs the final validation only after all implementation files exist.

## Edge cases

- If project data is changed, ensure every card still has a name, owner, status, recent activity, priority, and summary.
- Missing or malformed JSON must be corrected; no fallback or extra file should be used to hide data errors.
- Long project names or activity text should remain readable without hiding status or priority.
- Responsive layouts must remain usable on narrow screens, including wrapping or stacking project cards.
- Status and priority treatments must not rely on color alone; include text labels and sufficient contrast.
- The launch configuration must open `http://localhost:%s/index.html`, with `cwd` set to `${workspaceFolder}/app`, rather than serving or opening a repository directory listing.
- Preserve strict JSON syntax in `.vscode/launch.json`; do not add comments or trailing commas.

## Validation expectations

### File validation

- Confirm `app/index.html`, `app/styles.css`, `app/project-data.json`, and `.vscode/launch.json` exist at the assigned paths.
- Confirm `app/index.html` contains the exact title "Project Pulse", links to `styles.css`, loads or references `project-data.json`, and renders elements with the `project-card` class.
- Confirm each rendered card exposes project status, recentActivity, priority, and summary.
- Confirm `app/styles.css` contains `.dashboard` and `.project-card`, plus polished border radius, box-shadow, and responsive layout rules.
- Parse `app/project-data.json` and confirm it has a top-level `projects` array; every project must include `name`, `owner`, `status`, `recentActivity`, `priority`, and `summary`.
- Parse `.vscode/launch.json` as strict JSON and confirm its name is "Run Project Pulse Dashboard", its command is `python3 -m http.server 5500`, and it serves from `app/`.

### Runtime validation

- Start "Run Project Pulse Dashboard" from VS Code.
- Confirm the server is ready and that `serverReadyAction` opens `http://localhost:%s/index.html`.
- Confirm the browser shows the Project Pulse dashboard frontend, not a server directory listing.
- Confirm project cards and all required project fields are visible.
- Check the layout at desktop and narrow viewport widths.
- Stop the preview server after validation.
