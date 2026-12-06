# Project Pulse final handoff

## Summary

Project Pulse is a small static dashboard for Mona's team. It shows each project as a card with its name, owner, status badge, priority, progress, due date, summary, and recent activity, along with summary tiles for Total, Active, At risk, and Blocked. It was built with GitHub Copilot CLI in a Codespace by a custom agent team (see `docs/agent-team.md`). The team followed the plan in `docs/project-pulse-plan.md`.

## Agent contributions

| Agent | Model | Contribution |
| --- | --- | --- |
| Orchestrator | Claude Opus 5.5 (copilot) | Coordinated the phases, assigned file scopes that did not overlap, ran Coder and Designer work in parallel against a shared markup contract, and approved deviations from the plan. |
| Planner | Claude Opus 5.5 (copilot) | Produced `docs/project-pulse-plan.md`, which covers file assignments, the data schema, the Coder ↔ Designer contract, edge cases, and validation expectations. |
| Designer | Gemini 3.7 Flash (copilot) | Owned `app/styles.css`: layout, cards, status badges, priority treatment, state messages, responsive grid, focus styles, and reduced-motion support. |
| Coder | GPT-5.5 (copilot) | Owned `app/index.html`, `app/project-data.json`, and `.vscode/launch.json`. Also ran validation and, when asked, the git operations. |

Agent names and models match `.github/agents/*.agent.md`.

## Deliverables

- `app/index.html`: page structure plus an inline script. The script fetches `project-data.json`, cleans up and sorts the data (by priority, then name), and builds the cards with `textContent` only. It also handles the loading, empty, and error states.
- `app/styles.css`: all visual design, including `.dashboard`, `.project-card`, `.status-badge` modifiers, priority accents, the responsive `auto-fill`/`minmax` grid, `:focus-visible`, and `prefers-reduced-motion`.
- `app/project-data.json`: 6 sample projects under a top-level `projects` array.
- `.vscode/launch.json`: the **Run Project Pulse Dashboard** launch configuration.

## How to run

1. Open **Run and Debug** in VS Code and choose **Run Project Pulse Dashboard** (defined in `.vscode/launch.json`).
2. It runs `python3 -m http.server 5500` with `cwd` set to `${workspaceFolder}/app`. When the server's "Serving HTTP" line appears, `serverReadyAction` opens `http://localhost:5500/index.html`.
3. To run it manually instead: `cd app && python3 -m http.server 5500`, then open `http://localhost:5500/index.html`.

You must serve the dashboard over HTTP. If you open `index.html` straight from disk (a `file://` address), the browser blocks loading the JSON file. The page then shows an error that points to the launch configuration.

## Dashboard validation results

| Check | Result |
| --- | --- |
| `python3 -m json.tool app/project-data.json` | Pass |
| `python3 -m json.tool .vscode/launch.json` | Pass |
| Step 3 keyphrases in `app/index.html` (`Project Pulse`, `styles.css`, `project-data.json`, `project-card`, `status`, `recentActivity`, `priority`) | Pass (7/7) |
| Step 3 keyphrases in `app/styles.css` (`.dashboard`, `.project-card`, `border-radius`, `box-shadow`) | Pass (4/4) |
| Step 3 keyphrases in `app/project-data.json` (`projects`, `name`, `owner`, `status`, `recentActivity`, `priority`) | Pass (6/6) |
| Step 3 keyphrases in `.vscode/launch.json` (`Run Project Pulse Dashboard`, `index.html`) | Pass (2/2) |
| Data sanity: 6 projects, all 5 required fields present, statuses and priorities within the allowed sets, all values covered, unique `id`s | Pass |
| Plan extras: one `<h1>`, `lang="en"`, viewport meta, no `innerHTML`; CSS has `.status-badge`, `auto-fill`/`minmax`, `:focus-visible`, `prefers-reduced-motion`, `.visually-hidden`, `[hidden]` override | Pass |
| HTTP (`python3 -m http.server 5500` in `app/`): `/index.html`, `/styles.css`, `/project-data.json` | Pass (200 for all three; served JSON is valid) |
| jsdom render smoke test (temporary folder outside the repo, since deleted) | Pass: 6 `.project-card` elements (= project count); status, priority, and "Recent activity" text visible on every card; sorted high → medium → low, then by name; summary shows total 6, active 5, at risk 2, blocked 1; loading, empty, and error states hidden; 0 console errors and 0 warnings |
| Agent team consistency (`docs/agent-team.md` vs `.github/agents/*.agent.md`) | Pass |
| Implementation matches the plan's file assignments and shared contract | Pass, with one approved deviation (below) |

**Approved deviation:** `.vscode/launch.json` uses `"type": "node-terminal"` with `"command": "python3 -m http.server 5500"` instead of the plan's `"type": "node"`. This is the fallback the plan itself names in section 10.

**Smoke test limit:** jsdom has no built-in `fetch`, so the test supplied Node's `fetch`. It confirms rendering logic and the DOM output, not real browser layout.

## Known limitations and manual checks

- **Launch configuration not yet clicked in VS Code.** Its JSON and contents are verified, but it has not been run from VS Code. In particular, `node-terminal` with `serverReadyAction` opening the browser is unconfirmed, as is Codespaces forwarding port 5500.
- **Real-browser review is still needed:**
  - visual and accessibility pass at about 320px, 768px, and 1280px (no horizontal scroll)
  - contrast check with a tool (target at least 4.5:1 for badges and text)
  - keyboard focus visibility
- **Hidden state messages:** jsdom confirmed the `hidden` attribute is set on the loading, empty, and error messages. Confirm in a browser that they are actually not displayed. `app/styles.css` includes a `[hidden] { display: none !important; }` rule for this.
- **Error and empty states:** not tested in this pass (renaming the JSON file; `"projects": []`). They are recommended as manual browser checks.
- **Port 5500 already in use:** the server will fail to start. Stop the earlier preview first.
- **Issues found:** none in the app files during this validation.

## Final handoff notes

- **Status:** all four deliverables exist, pass every Step 3 workflow check, and render correctly in the smoke test. Project Pulse is ready for the learner's manual browser review.
- **Git:** no agent staged, committed, or pushed this handoff file. The learner controls all git operations through Copilot CLI prompts.
- **Suggested next steps:**
  1. Run **Run Project Pulse Dashboard** once in VS Code and confirm it opens `/index.html`.
  2. Do the real-browser accessibility and responsive checks listed above.
  3. Optionally add accent modifiers to the summary tiles (for example `pulse-summary__item--at-risk` and `--blocked`). This needs the Coder (markup in `app/index.html`) and the Designer (`app/styles.css`).
  4. `app/styles.css` includes a `prefers-color-scheme: dark` block. Check contrast in dark mode too.
