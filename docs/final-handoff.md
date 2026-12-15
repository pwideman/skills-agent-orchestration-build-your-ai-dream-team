# Project Pulse – Final handoff

Project Pulse is a static dashboard for Mona's team. It shows each active project's owner, status, recent activity and priority. It has no build step and no frameworks.

## Agent team and what each agent did

| Agent | Role in this project |
| --- | --- |
| Orchestrator | Coordinated the phases: fixed the shared class/data contract, then ran the Designer and Coder in parallel on separate file scopes, then checked that the pieces worked together. Git operations were done only when the learner asked for them. |
| Planner | Wrote `docs/project-pulse-plan.md`, which covers goals, file ownership, the shared class contract, dependencies, parallel work decisions, validation expectations, edge cases and open questions. |
| Designer | Owned `app/styles.css`: design tokens, card and badge styling, the responsive grid, focus styles, reduced motion and forced-colors support. |
| Coder | Owned `app/index.html`, `app/project-data.json` and `.vscode/launch.json`: markup, sample data, the rendering script with error and empty states, and the launch configuration. |

## Files

- `app/index.html`: Page markup (`<title>Project Pulse</title>`, `lang="en"`, viewport meta) and an inline script. The script fetches `project-data.json` and renders one `.project-card` per project using `textContent` only. It also shows a status-count summary line plus error and empty-state messages.
- `app/styles.css`: Design tokens, `.dashboard` layout, `.project-card` styling, status badges and priority cues. The cues use shapes and text as well as color. Includes a responsive `auto-fill`/`minmax` grid with media queries, `:focus-visible`, `prefers-reduced-motion` and `forced-colors` support.
- `app/project-data.json`: Strict JSON with a top-level `projects` array of 5 sample projects (`name`, `owner`, `status`, `recentActivity`, `priority`, and an optional `summary`).
- `.vscode/launch.json`: A single strict-JSON configuration, **Run Project Pulse Dashboard**. It runs `python3 -m http.server 5500` from `${workspaceFolder}/app` and opens `index.html` once the server is ready.

## How to run

1. Open **Run and Debug** in VS Code.
2. Select **Run Project Pulse Dashboard** and start it.
3. The browser opens `http://localhost:5500/index.html` and shows the dashboard.
4. If no browser opens, check the Codespace **Ports** tab and open port 5500 from there.
5. Port 5500 must be free. Stop any earlier server before launching again.

Don't open `index.html` directly from disk: `file://` blocks `fetch()`.

## Dashboard validation results

These checks were run on 2026-12-15 against the current working tree.

| Check | Result |
| --- | --- |
| `python3 -m json.tool app/project-data.json` | Pass |
| `python3 -m json.tool .vscode/launch.json` | Pass |
| Data schema: top-level `projects` array, 5 projects, all have non-empty `name`/`owner`/`status`/`recentActivity`/`priority`, and status and priority values are within the plan's allowed sets | Pass |
| `app/index.html` contains exact `<title>Project Pulse</title>` and references `styles.css` and `project-data.json` | Pass |
| `app/index.html` uses `project-card` and renders `status`, `recentActivity` and `priority` | Pass |
| `app/index.html` doesn't use `innerHTML` | Pass |
| `app/index.html` has error and empty states (`message--error` and `message--empty`, built as `"message message--" + kind`) | Pass |
| `app/styles.css` contains `.dashboard`, `.project-card`, `border-radius` and `box-shadow` | Pass |
| `app/styles.css` has a responsive layout (`repeat(auto-fill, minmax(min(100%, 18rem), 1fr))` plus `@media` at 48rem and 30rem) | Pass |
| `.vscode/launch.json`: no comments; name `Run Project Pulse Dashboard`; cwd `${workspaceFolder}/app`; command `python3 -m http.server 5500`; uriFormat `http://localhost:%s/index.html` | Pass |
| Class-name consistency: every class in the markup and script has a matching rule in `styles.css` (including the modifiers and `project-card__summary`/`dashboard-summary`) | Pass |
| HTTP serve from `app/`: `/`, `/index.html`, `/styles.css` and `/project-data.json` all return 200 with the correct content types, and `/` returns the dashboard HTML, not a directory listing | Pass (tested on port **5501**, because 5500 was already in use by an existing `python3 -m http.server 5500` running from `app/`) |
| Node v22 syntax check of the inline script | Pass |
| Script run against a minimal DOM stub (no packages installed; jsdom isn't available) | Pass: 5 cards for 5 projects; summary "5 projects: 2 On track, 1 At risk, 1 Blocked, 1 Done"; `{projects: []}` and `{}` show the empty state; HTTP 404 and network failure show the error state; unknown or null values render without crashing |

No defects were found.

## Team handoff notes

### Known limitations
- The DOM-stub run checks logic only. It doesn't check real layout, CSS or browser APIs.
- The summary line doesn't handle plurals ("1 projects") and lists unknown status values as they appear in the data (for example "1 —"). This is cosmetic and doesn't crash.
- The status accent strip at the top of each card uses `:has()`. Older browsers fall back to a neutral strip.
- Port 5500 was already held by a running server during validation. The launch config fails if 5500 is busy, so stop that server first.

### Manual checks remaining
- A visual check in a browser using the launch config, with no console errors or 404s in DevTools.
- Keyboard focus visibility.
- Layout at about 375px, 768px and 1280px with no horizontal scrolling.
- Error state in a real browser: temporarily rename `app/project-data.json`, reload, then restore it.
- Empty state in a real browser: temporarily set `"projects": []`, reload, then restore it.
- Contrast spot-check with a tool (the token comments claim AA but weren't measured).

### Open questions from the plan
- **Is `summary` required?** It's treated as optional. Cards show it when it's present, and all sample projects include one.
- **Header aggregate counts?** Implemented as a status-count summary line in the header (`.dashboard-summary`).

### Suggested next steps
- Run the manual checks above and record the results.
- Fix the plural in the summary line and decide how unknown status values should be counted.
- Optionally, add an automated browser test (for example Playwright) for card count and the error and empty states.
