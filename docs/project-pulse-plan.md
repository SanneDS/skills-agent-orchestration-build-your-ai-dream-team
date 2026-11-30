# Project Pulse implementation plan

## Summary

This plan covers how to build **Project Pulse**, a small static dashboard with no build step. It shows contributors which of Mona's team projects are active, who owns each one, its status, recent activity and priority. There are four deliverables. **Designer** owns `app/styles.css`. **Coder** owns `app/index.html`, `app/project-data.json` and `.vscode/launch.json`. The Orchestrator coordinates the work and runs final validation. No agent stages, commits or pushes; the learner handles all git operations through Copilot CLI.

I checked the requirements against these files:
- `.github/steps/2-step.md`, `3-step.md` and `4-step.md`
- `.github/workflows/2-step.yml` and `3-step.yml`
- `.github/agents/*.agent.md`
- `docs/agent-team.md`
- `.github/project-pulse-brief.md`
- `scripts/validate-exercise.sh`

`app/` is currently empty, `.vscode/launch.json` does not exist, and the dev container has no Python extension installed.

## Goal

Deliver a polished, accessible **Project Pulse** dashboard. It shows a clear "Project Pulse" title and one project card per entry in `app/project-data.json`. Each card shows the project's name, owner, status badge, recent activity, priority and a short summary. The app runs from the VS Code **Run Project Pulse Dashboard** launch configuration, which serves `app/` and opens `index.html`, not a directory listing.

## Implementation phases (ordered)

| Phase | Name | Agent(s) | Output | Runs |
|---|---|---|---|---|
| 0 | Agree the contracts | Orchestrator, using this plan | Fixed data schema and CSS class contract (sections below) | Sequential; blocks everything else |
| 1 | Build the parts | Designer, Coder | Designer: `app/styles.css`. Coder: `app/project-data.json`, `app/index.html`, `.vscode/launch.json` | In parallel (file scopes don't overlap) |
| 2 | Design and accessibility review | Designer (read-only on `app/index.html`) | List of markup and ARIA fixes for Coder | Sequential; needs Phase 1 |
| 3 | Apply review fixes | Coder (`app/index.html`), Designer (`app/styles.css`) | Final files | Sequential after Phase 2; the two edits can run in parallel |
| 4 | Integration validation | Orchestrator, delegating command runs to Coder | Pass/fail report against the checklist below | Sequential; runs last |
| 5 | Git | Learner | Commit "Build the Project Pulse dashboard" | Learner only |

## File assignments

| File | Owner | Contents |
|---|---|---|
| `app/index.html` | **Coder** | Page skeleton, exact `<title>Project Pulse</title>` and visible `<h1>Project Pulse</h1>`, a `<link rel="stylesheet" href="styles.css">`, and an **inline** `<script>` that calls `fetch("project-data.json")` and renders `.project-card` elements. Card text is set with `textContent`, never `innerHTML`. |
| `app/styles.css` | **Designer** | `.dashboard`, `.project-card` and every other class in the contract. Must use `border-radius`, `box-shadow`, a responsive grid, badges, focus styles and reduced-motion handling. |
| `app/project-data.json` | **Coder** | Strict JSON with a top-level `"projects"` array (schema below). |
| `.vscode/launch.json` | **Coder** | Strict JSON with no comments. Contains the "Run Project Pulse Dashboard" configuration (spec below). |

Keep the JavaScript inside `app/index.html`. Do not add `app/app.js`. The exact four-file scope must hold, and the step 3 checks look for `status`, `recentActivity` and `priority` inside `app/index.html`.

## Designer responsibilities

- Own `app/styles.css` and make it a polished frontend dashboard, not a plain page. It needs:
  - a header band and a responsive card grid (`grid-template-columns: repeat(auto-fill, minmax(280px, 1fr))` or similar)
  - `border-radius` and `box-shadow` on `.project-card`
  - clear hierarchy, with the name as the most prominent text, then the status badge, the priority, and the activity text
- Use the class contract exactly. If a new class is needed, ask the Orchestrator so Coder can add it too.
- Style status and priority badges with WCAG AA contrast of at least 4.5:1. Colour must never be the only signal, because the badge text always shows the value.
- Provide a visible `:focus-visible` style, a `prefers-reduced-motion` guard on any hover lift, readable base font size and line length, and a mobile layout down to about 320px wide.
- Style the empty, error and loading states (`.dashboard-message`, `.dashboard-message--error`).
- In Phase 2, review `app/index.html` for landmarks, heading order, list semantics and live-region use. Send findings to Coder; do not edit `app/index.html`.
- Report design decisions and tradeoffs.

## Coder responsibilities

- Write `app/project-data.json` to match the schema exactly, and check it with `python3 -m json.tool`.
- Build `app/index.html`:
  - semantic structure: `<main class="dashboard">`, a header with `<h1>Project Pulse</h1>`, and an intro line for contributors
  - a summary of counts by status (optional but recommended)
  - a `<ul class="project-grid">` of `<li><article class="project-card">…</article></li>` items
  - fetch the data, check `response.ok`, check that `data.projects` is an array, then render
  - convert status and priority values to class modifiers, and use a fallback class for unknown values
  - show clear messages for empty data, fetch failure and missing fields
- Create `.vscode/launch.json` as strict JSON with no comments (spec below).
- Run the validation commands and report the results and any remaining risk.

## Shared contracts (agree in Phase 0)

### Data schema: `app/project-data.json`

```
{ "projects": [ Project, ... ] }
```

| Field | Type | Required | Allowed values / notes |
|---|---|---|---|
| `id` | string | yes | Unique slug, e.g. `"docs-refresh"`. Used for `aria-labelledby` ids. |
| `name` | string | yes | Project name |
| `owner` | string | yes | Person or team, e.g. `"@mona"` |
| `status` | string | yes | `"on-track"`, `"at-risk"`, `"blocked"` or `"completed"` |
| `recentActivity` | string | yes | One-sentence latest update |
| `priority` | string | yes | `"high"`, `"medium"` or `"low"`. This field also stands in for risk. |
| `summary` | string | yes | Short contributor-friendly description (required by the brief) |
| `lastUpdated` | string | optional | ISO date `YYYY-MM-DD`, shown in a `<time>` element |

- **Sample count:** 6 projects. Together they must use every status value at least once and every priority value at least once.
- Keep all keys in exactly this camelCase spelling. The checks look for `recentActivity`.

### CSS class contract (shared by `app/index.html` and `app/styles.css`)

| Class | Used on |
|---|---|
| `.dashboard` | The `<main>` wrapper |
| `.dashboard-header` | The header with the title and intro |
| `.dashboard-summary` | The status counts strip (optional) |
| `.project-grid` | The `<ul>` card container |
| `.project-card` | The `<article>` for each project |
| `.project-card__header`, `.project-card__name`, `.project-card__owner`, `.project-card__summary`, `.project-card__activity`, `.project-card__meta` | Parts of a card |
| `.badge` | Base class for all badges |
| `.badge--status-on-track`, `.badge--status-at-risk`, `.badge--status-blocked`, `.badge--status-completed`, `.badge--status-unknown` | Status badges |
| `.badge--priority-high`, `.badge--priority-medium`, `.badge--priority-low`, `.badge--priority-unknown` | Priority badges |
| `.dashboard-message`, `.dashboard-message--error` | Loading, empty and error states |
| `.visually-hidden` | Screen-reader-only labels |

### Launch spec: `.vscode/launch.json`

- `"version": "0.2.0"`, with one entry in `configurations`:
  - `"name": "Run Project Pulse Dashboard"`
  - `"type": "node-terminal"`, `"request": "launch"`. This debugger is built into VS Code, so no Python extension is needed; the dev container doesn't install one.
  - `"command": "python3 -m http.server 5500"`
  - `"cwd": "${workspaceFolder}/app"`
  - `"env": { "PYTHONUNBUFFERED": "1" }`, so the "Serving HTTP" line reaches the terminal immediately and the browser opens on time
  - `"serverReadyAction"`:
    - `"pattern": "Serving HTTP on .* port (\\d+)"`, with the backslash escaped for JSON
    - `"uriFormat": "http://localhost:%s/index.html"`
    - `"action": "openExternally"`
- The URL must end in `/index.html` so the browser opens the dashboard, not a directory listing.

## Dependencies between files

- **Data schema → `app/index.html` rendering.** The render code reads `name`, `owner`, `status`, `recentActivity`, `priority`, `summary` and `id`. Renaming any key breaks rendering.
- **Class contract → `app/index.html` and `app/styles.css`.** Both files must use the same class names. Coder writes the markup and Designer writes the selectors, so drift means cards with no styling.
- **Status and priority values → badge modifier classes.** The allowed values in the data map directly to `.badge--status-*` and `.badge--priority-*`.
- **`app/index.html` → `app/styles.css` and `app/project-data.json`.** The page uses relative paths, so all three files must stay together in `app/`.
- **`.vscode/launch.json` → location of `app/index.html`.** `cwd` must be `${workspaceFolder}/app` and the URL must end in `/index.html`. Moving the app breaks the launch.
- **Step 4 handoff → all of the above.** `docs/final-handoff.md` will cite these exact paths and the launch name.

## Parallel work decisions

- **Sequential first (Phase 0):** fix the data schema and the CSS class contract before anyone writes code. This plan already defines both, so Phase 0 means the Orchestrator confirms them and includes them in each delegation. Without this step, parallel work drifts on class names and field names.
- **In parallel (Phase 1):**
  - Designer works on `app/styles.css`.
  - Coder works on `app/project-data.json`, `app/index.html` and `.vscode/launch.json`.

  This is safe because no file is shared and both agents build against the same contract.
- **Sequential within Coder:** write `app/project-data.json` before `app/index.html`, so the render code can be checked against real data. `.vscode/launch.json` doesn't depend on either file and can be written at any point.
- **Sequential (Phases 2–3):** Designer reviews `app/index.html` only after Coder finishes it. Coder then applies the markup fixes. Only Coder edits `app/index.html`, so there are no conflicting edits.
- **Sequential (Phase 4):** integration validation runs only after every file is final.

## Edge cases to handle

- **Empty data** (`"projects": []`): show "No projects yet" in `.dashboard-message` and hide the grid.
- **Malformed JSON, a missing `projects` key, or a non-array value:** show an error message and log the details to the console. Don't fail silently.
- **Fetch failure when opened via `file://`:** browsers block `fetch` on `file://`. Catch the error and show `.dashboard-message--error` with this text: "Open this dashboard with the Run Project Pulse Dashboard launch configuration (python3 -m http.server 5500)." Detect `location.protocol === "file:"` to make the message specific. Also handle HTTP 404 and other non-OK responses.
- **Unknown status or priority values:** show the raw text and apply `.badge--status-unknown` or `.badge--priority-unknown`. Normalise case and spaces before mapping, e.g. `"At Risk"` becomes `at-risk`.
- **Missing optional or required fields:** show "Not provided" instead of `undefined`. Skip the `<time>` element if `lastUpdated` is missing or invalid.
- **Injection or odd characters in data:** render with `textContent` only.
- **Long names or activity text:** wrap with `overflow-wrap: anywhere`; don't break the layout.
- **Accessibility:**
  - Use one `<h1>`, then an `<h2>` per card, with `aria-labelledby` pointing to that heading.
  - Mark up the grid as a list.
  - Give status a visible text label, e.g. "Status: At risk", not colour alone.
  - Put `aria-live="polite"` on the message region.
  - Set `lang="en"` and a viewport meta tag.
  - Meet AA contrast, show visible focus styles, and respect reduced motion.
- **Port 5500 already in use:** the server fails to start and the browser doesn't open. Document this in the handoff (stop the earlier server first).

## Validation expectations

The Orchestrator runs this validation in Phase 4, delegating command runs to Coder. Every item must pass:

1. All four files exist: `app/index.html`, `app/styles.css`, `app/project-data.json` and `.vscode/launch.json`.
2. `python3 -m json.tool app/project-data.json` and `python3 -m json.tool .vscode/launch.json` both exit 0, which means no comments and no trailing commas.
3. `app/project-data.json` has a top-level `projects` array with 6 entries. Each entry has `name`, `owner`, `status`, `recentActivity` and `priority`, plus `summary`.
4. `app/index.html` has `<title>Project Pulse</title>` with exactly that text, and contains `styles.css`, `project-data.json`, `project-card`, `status`, `recentActivity` and `priority`.
5. `app/styles.css` contains `.dashboard`, `.project-card`, `border-radius` and `box-shadow`, plus a media query or responsive grid.
6. `.vscode/launch.json` contains:
   - `"Run Project Pulse Dashboard"`
   - `python3 -m http.server 5500`
   - `${workspaceFolder}/app`
   - `serverReadyAction` with `http://localhost:%s/index.html`
7. Check the running app, either manually or with `cd app && python3 -m http.server 5500` and `curl localhost:5500/index.html` / `curl localhost:5500/project-data.json`. Then run **Run Project Pulse Dashboard** from Run and Debug and confirm:
   - the browser opens `/index.html` (not a directory listing)
   - 6 styled cards appear with no console errors
   - the layout works at mobile width
8. Edge-case spot checks:
   - opening the page via `file://` shows the friendly error
   - temporarily renaming the data file shows the error state
   - an unknown status value renders the unknown badge

   Revert every temporary change afterwards.
9. `scripts/validate-exercise.sh` checks the template's integrity, not the dashboard. Run it only if it's useful. Its "Learner answer files are not tracked in the template" check is expected to **fail** once the learner commits files like `app/*` or `docs/*.md`. Treat that check as not applicable; it doesn't count against Project Pulse. The script also needs `ruby` to be installed.
10. Confirm the git state: no agent has staged, committed or pushed anything.

## Open questions

1. **`file://` fallback:** should `app/index.html` also embed a copy of the data inline so it works without a server? I recommend not doing this, because it duplicates data and could drift; showing the error message is enough.
2. **Priority vs. risk:** should `risk` be its own field, or does `priority` cover it? This plan uses `priority` only.
3. **Launch `type`:** `node-terminal` avoids needing the Python extension. If the team prefers `debugpy` with `module: http.server`, the Python extension must be added to `.devcontainer/devcontainer.json`, which is outside the four-file scope.
4. **Browser in Codespaces:** `openExternally` relies on Codespaces port forwarding for 5500. Should the handoff mention the manual fallback of using the Ports tab and opening `/index.html`?
5. **Saving this plan:** the Planner writes no files. Saved to `docs/project-pulse-plan.md` by Coder on the Orchestrator's behalf.
6. **Optional extras:** should the status counts strip (`.dashboard-summary`) and the `lastUpdated` dates be included, or left out to keep scope minimal?
