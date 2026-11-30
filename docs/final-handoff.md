# Project Pulse final handoff

Project Pulse is a static dashboard that shows contributors which of Mona's team projects are active, who owns each one, how it is going, what happened most recently and how high its priority is. It is complete and committed on `main`.

## Agents that took part

| Agent | Contribution |
|---|---|
| **Orchestrator** | Broke the work into phases, gave each specialist a file scope that didn't overlap with the others, ran Designer and Coder in parallel, and ran the final integration validation. Implemented nothing itself. |
| **Planner** | Wrote `docs/project-pulse-plan.md`, covering the phases, which agent owns which file, dependencies, which work could run in parallel, the data format, the CSS class names, the launch settings, edge cases and validation expectations. |
| **Designer** | Built `app/styles.css`, then reviewed `app/index.html` for accessibility without editing it. It reported no required fixes and two optional improvements. |
| **Coder** | Built `app/project-data.json`, `app/index.html` and `.vscode/launch.json`, applied the Designer's optional improvements, and ran the validation commands. |

## How the plan was used

1. **Phase 0, agree the contracts:** the Orchestrator confirmed the plan's data format and CSS class names and included them in every delegation.
2. **Phase 1, build in parallel:** Designer built `app/styles.css` while Coder built `app/project-data.json`, `app/index.html` and `.vscode/launch.json`. No file was shared between them.
3. **Phase 2, design review:** Designer checked `app/index.html` against the stylesheet and the plan. Every class the page uses is styled, and every class the stylesheet defines is used.
4. **Phase 3, apply review fixes:** Coder added a visible "Status summary" heading. The message area is now never hidden; its text is cleared instead, so screen readers keep announcing changes to it.
5. **Phase 4, integration validation:** see the validation section below.

Decisions on the plan's open questions:
- The launch uses the built-in `node-terminal` type, so no Python extension is needed.
- The status summary strip and the `lastUpdated` dates are included.
- `priority` also stands in for risk; there is no separate risk field.
- There is no inline copy of the data. Opening the page as a `file://` URL shows a message pointing to the launch configuration instead.

## Final result

| File | Owner | What it does |
|---|---|---|
| `app/index.html` | Coder | Title "Project Pulse". Links `styles.css`, loads `project-data.json` and renders one `.project-card` per project. Each card shows its name, owner, summary, status badge, `recentActivity`, priority badge and last-updated date. Handles empty data, load errors, the `file://` case and unknown values. Data is only ever inserted as text. |
| `app/styles.css` | Designer | A card dashboard with a header band, a responsive grid that works down to 320px wide, `.dashboard` and `.project-card` styles, `border-radius`, `box-shadow`, and status and priority badges. Badges differ by shape as well as colour, and text meets the WCAG AA contrast minimum. Includes visible focus outlines and support for reduced motion, Windows High Contrast mode and printing. |
| `app/project-data.json` | Coder | A top-level `projects` array with 6 projects, each with `name`, `owner`, `status`, `recentActivity`, `priority`, `summary` and `lastUpdated`. Every status and every priority value is used at least once. |
| `.vscode/launch.json` | Coder | The "Run Project Pulse Dashboard" configuration. It runs `python3 -m http.server 5500` from `${workspaceFolder}/app` and uses `serverReadyAction` to open `http://localhost:%s/index.html`, so you see the dashboard instead of a directory listing. |

## Dashboard validation results

| Check | Result |
|---|---|
| All four files exist | Pass |
| `python3 -m json.tool` passes on `app/project-data.json` and `.vscode/launch.json` | Pass |
| `projects` has 6 entries, each with all the required fields | Pass |
| `app/index.html` has the exact `Project Pulse` title and references `styles.css`, `project-data.json`, `project-card`, `status`, `recentActivity` and `priority` | Pass |
| `app/styles.css` has `.dashboard`, `.project-card`, `border-radius`, `box-shadow`, a responsive grid and media queries | Pass |
| Every class in the class contract is used in the HTML and styled in the CSS | Pass |
| `.vscode/launch.json` has the launch name, command, `cwd`, and the `serverReadyAction` URL ending in `index.html` | Pass |
| Served on port 5500: `/index.html`, `/styles.css` and `/project-data.json` return 200 | Pass |
| The inline script passes `node --check` | Pass |
| Render test in a small fake page, not a real browser: 6 cards, no errors, badges labelled "Status: …" and "Priority: …" | Pass |
| Edge cases, simulated: `file://`, HTTP 404, bad JSON, empty list, unknown status or priority, missing fields, markup in data | Pass |
| Running the launch configuration in a real browser | Not yet done; needs a person |

## Handoff and next steps

**How to run it**
1. Open **Run and Debug** with `Ctrl+Shift+D`.
2. Select **Run Project Pulse Dashboard** and press ▶ or `F5`.
3. The browser opens `/index.html` with 6 project cards.
4. Stop it with `Shift+F5`.

**Limitations**
- The page hasn't yet been checked visually in a real browser.
- In Codespaces, the browser opening automatically depends on port forwarding. If nothing opens, use the **Ports** tab for 5500 and add `/index.html` to the URL.
- Port 5500 must be free. Stop any earlier server first, for example with `pkill -f "http.server 5500"`.
- The page needs a local server. Opening `app/index.html` directly as a `file://` URL shows a message instead of the cards.
- The coloured stripe at the top of each card uses CSS `:has()`. Older browsers show a neutral grey stripe instead.

**Suggested next steps**
- Run the launch configuration and check the page at 320px, 768px and 1280px wide, using keyboard navigation and with reduced motion turned on.
- Replace the sample data in `app/project-data.json` with Mona's real projects, keeping the same field names.
- Consider adding filtering or sorting by status or priority, and a dark theme with its own contrast checks.
