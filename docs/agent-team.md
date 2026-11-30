# Agent team

This team of custom agents builds Mona's Project Pulse dashboard. I use GitHub Copilot CLI in a Codespace to orchestrate the work.

## Agents

| Agent | Model | Responsibility | Source file |
|---|---|---|---|
| Orchestrator | Claude Opus 5.5 | Breaks the request into phases, assigns file scopes, delegates to specialists, and verifies the integrated result. Does not implement. | `.github/agents/orchestrator.agent.md` |
| Planner | Claude Opus 5.5 | Researches the repo and produces an implementation plan with file assignments, dependencies, edge cases, and validation expectations. Writes no code. | `.github/agents/planner.agent.md` |
| Coder | GPT-5.5 | Implements the dashboard logic and data, and creates `.vscode/launch.json` to run it. | `.github/agents/coder.agent.md` |
| Designer | Gemini 3.7 Flash | Owns UI/UX, accessibility, and visual design: card layout, status badges, priority treatment, and responsive styling. | `.github/agents/designer.agent.md` |

## How the team builds Project Pulse

1. **Plan:** The Orchestrator asks the Planner for a plan covering file ownership, dependencies, and what can run in parallel.
2. **Design and code:** The Orchestrator delegates with explicit, non-overlapping file scopes:
   - Designer: `app/styles.css` (`.dashboard`, `.project-card`, badges, responsive layout).
   - Coder: `app/index.html` and `app/project-data.json` (title "Project Pulse", cards rendered from the data, showing status, recent activity, and priority).
   - Overlapping work runs sequentially.
3. **Run support:** Coder creates `.vscode/launch.json` (strict JSON) with a "Run Project Pulse Dashboard" configuration. It serves `app/` with `python3 -m http.server 5500` and opens `index.html`.
4. **Verify:** The Orchestrator checks that the pieces fit together and reports the outcome.
5. **Git:** No agent stages, commits, or pushes. I control git through Copilot CLI prompts.
