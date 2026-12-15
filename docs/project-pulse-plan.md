# Project Pulse Dashboard – Implementation Plan

## 1. Overview and goals
Project Pulse is a lightweight static dashboard that lets Mona's team see at a glance:
- which projects are active, who owns each one, and its current status
- recent activity and priority/risk level
- a short contributor-friendly summary
- a polished layout: project cards, status badges, priority cues, readable spacing, responsive grid

Deliverables (static, no build step, no frameworks):
`app/index.html`, `app/styles.css`, `app/project-data.json`, and `.vscode/launch.json`
(launch name **Run Project Pulse Dashboard**, served from `app/`, opening `index.html`).

Roles: the Orchestrator coordinates, the Planner wrote this plan, the Designer owns the visual and
accessibility work, and the Coder owns the markup, data, rendering logic and launch config.

## 2. File assignments

| File | Owner | Contents |
| --- | --- | --- |
| `app/project-data.json` | Coder | Strict JSON with a top-level `"projects"` array of 4–6 projects. Each project has `name`, `owner`, `status`, `recentActivity`, `priority` (plus optional `summary`). `status` values come from: `On track`, `At risk`, `Blocked`, `Done`. `priority` values come from: `High`, `Medium`, `Low`. |
| `app/index.html` | Coder | `<title>Project Pulse</title>` and an `<h1>` "Project Pulse". `<link rel="stylesheet" href="styles.css">`. A `<main class="dashboard">` with a summary/header area and a `<section class="project-grid" aria-live="polite">`. An inline `<script>` that runs `fetch("project-data.json")` and renders one `<article class="project-card">` per project, showing name, owner, `status` (badge), `recentActivity` and `priority`. The script must use `textContent` (no `innerHTML` with data). It must show a visible error message if loading fails and an empty-state message if `projects` is empty or missing. |
| `app/styles.css` | Designer | Includes `.dashboard`, `.project-card`, `border-radius`, `box-shadow`. CSS custom properties for colors and spacing. A responsive grid (`repeat(auto-fill, minmax(…))`, one column on narrow screens). Status badge and priority classes (see contract). Visible `:focus-visible` styles, WCAG AA contrast, `prefers-reduced-motion` respected, and color never the only signal (badges show text). |
| `.vscode/launch.json` | Coder | Strict JSON with no comments. One configuration: `"name": "Run Project Pulse Dashboard"`, `"type": "node-terminal"`, `"request": "launch"`, `"command": "python3 -m http.server 5500"`, `"cwd": "${workspaceFolder}/app"`, `serverReadyAction` with `"action": "openExternally"`, `"pattern": "Serving HTTP on .* port ([0-9]+)"`, `"uriFormat": "http://localhost:%s/index.html"`. |

Not touched: `docs/agent-team.md`, `.vscode/tasks.json`, `.github/**`.

### Shared contract (agreed before parallel work)
- Layout classes: `.dashboard`, `.dashboard-header`, `.project-grid`, `.project-card`, `.project-card__title`, `.project-card__owner`, `.project-card__activity`, `.project-card__meta`
- Status badge: `.status-badge` plus a modifier `.status--on-track | .status--at-risk | .status--blocked | .status--done`
- Priority: `.priority` plus a modifier `.priority--high | .priority--medium | .priority--low`
- Feedback messages: `.message`, `.message--error`, `.message--empty`
- Modifiers come from the data values: lowercase them and replace spaces with hyphens. Unknown values fall back to the base class with no modifier.

## 3. Responsibilities

**Designer (only `app/styles.css`)**
- Sets the design direction: information hierarchy (name → status → priority → activity → owner), the color tokens, typography and spacing.
- Implements every class in the shared contract, the responsive behavior and the accessibility styling.
- Reports any markup needs (for example, an extra wrapper) to the Orchestrator rather than editing HTML.

**Coder (`app/index.html`, `app/project-data.json`, `.vscode/launch.json`)**
- Writes the sample data, semantic markup (`header`, `main`, `article`, headings in order, `lang="en"`, viewport meta), the rendering script, and the error and empty states.
- Uses only the class names in the contract, and doesn't change design-only files.
- Writes the launch config.

## 4. Dependencies
1. The shared contract (class names and data fields) must be settled before the Designer or Coder starts. The Orchestrator confirms it, using this plan as the default.
2. The data schema (`app/project-data.json`) must exist before the rendering logic in `app/index.html` can be checked. Both belong to the Coder, so the Coder handles them in order.
3. The design direction comes before the styles, and both sit inside the Designer's task.
4. `.vscode/launch.json` depends only on `app/index.html` existing at run time, not when it's written.
5. Integrated validation (Phase 3) depends on all four files being finished.

## 5. Parallel work decisions
- **Phase 1 (sequential, Orchestrator):** lock the shared contract.
- **Phase 2 (parallel):** the Designer works on `app/styles.css` while the Coder works on `app/project-data.json`, then `app/index.html`, then `.vscode/launch.json`.
  - This is safe because the two agents edit separate files and share only the class-name contract, which is fixed in Phase 1.
- **Inside the Coder's work (sequential):** data, then HTML and script, then launch config. The script follows the data schema, and keeping one agent on these files avoids conflicts.
- **Phase 3 (sequential):** the Orchestrator runs validation. Fixes go back to whichever agent owns the file.

## 6. Validation expectations
- **JSON:** `python3 -m json.tool app/project-data.json` and `python3 -m json.tool .vscode/launch.json` both succeed. Every project has all five required fields.
- **Keywords the Step 3 check looks for:**
  - `app/index.html` contains `Project Pulse`, `styles.css`, `project-data.json`, `project-card`, `status`, `recentActivity`, `priority`.
  - `app/styles.css` contains `.dashboard`, `.project-card`, `border-radius`, `box-shadow`.
  - `.vscode/launch.json` contains `Run Project Pulse Dashboard` and `index.html`.
- **Run:** Run and Debug → **Run Project Pulse Dashboard** → the browser opens `http://localhost:5500/index.html` and shows the dashboard, not a directory listing. If the browser doesn't open, check the Ports tab in the Codespace.
- **Rendering:** one `.project-card` per project. Status badges and priority labels show as text. There are no console errors and no 404s for `styles.css` or `project-data.json`.
- **Error states:** temporarily rename the data file and confirm the error message appears. Use an empty `projects` array and confirm the empty-state message appears. Restore both afterwards.
- **Accessibility and responsive layout:** headings in order, `lang` set, keyboard focus visible, text contrast at least 4.5:1, and the layout works at about 375px, 768px and 1280px with no horizontal scrolling.

## Edge cases and risks
- **Opening the file directly:** `file://` blocks `fetch()`, so the dashboard must be served over HTTP through the launch config.
- **Port in use:** if 5500 is taken, the server fails to start. Stop the earlier server and run again.
- **Bad field values:** if a field is missing or a status/priority value is unknown, show "—" or the base style. The page must not crash.
- **Long text:** long names or activity text must wrap, not overflow.

## Open questions
- Is `summary` required, or optional? The brief lists it as a goal but not as a required field. The plan treats it as optional.
- Should the dashboard show aggregate counts (for example, number of projects at risk) in the header? It's a nice-to-have and not checked.
