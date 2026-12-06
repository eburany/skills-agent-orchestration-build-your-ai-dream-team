# Project Pulse implementation plan

## 1. Summary

Project Pulse is a small static dashboard for Mona's team. It shows each project as a card with its name, owner, status badge, priority treatment, recent activity, progress, due date and a short summary. It is built from four files:

- `app/index.html`: page structure plus an inline script that loads and displays the data
- `app/styles.css`: the visual design
- `app/project-data.json`: the data, under a top-level `projects` array
- `.vscode/launch.json`: a **Run Project Pulse Dashboard** launch configuration that serves `app/` over HTTP and opens `index.html`

The Orchestrator coordinates. The Coder owns the data, the markup and loading logic, and the launch config. The Designer owns all styling. Both agree on the shared contract in section 5 before starting, so they can build in parallel without touching the same files.

These requirements come from `.github/project-pulse-brief.md`, `.github/steps/3-step.md` and `.github/workflows/3-step.yml`:

- `app/index.html` must literally contain: `Project Pulse`, `styles.css`, `project-data.json`, `project-card`, `status`, `recentActivity`, `priority`.
  - **So the rendering JavaScript goes inline in `app/index.html`.** A separate `app.js` would move those words out of the checked file, and it isn't in the approved file list.
- `app/styles.css` must contain: `.dashboard`, `.project-card`, `border-radius`, `box-shadow`.
- `app/project-data.json` must pass `python3 -m json.tool` and contain `projects`, `name`, `owner`, `status`, `recentActivity`, `priority`.
- `.vscode/launch.json` must pass `python3 -m json.tool` and contain `Run Project Pulse Dashboard` and `index.html`.

## 2. File assignments

| File | Owner | Purpose | Why this owner |
| --- | --- | --- | --- |
| `app/index.html` | **Coder** | Page structure (header, summary bar, card grid, loading/error/empty states). Inline `<script>` that fetches `project-data.json`, checks it, sorts it and builds the cards using the shared class names. Links `styles.css`. | Mostly logic: fetching, checking, error handling, safe rendering. The Designer shapes the markup through the shared contract (section 5), not by editing the file. |
| `app/styles.css` | **Designer** | All visual design: layout, cards, badges, priority treatment, typography, color contrast, responsive grid, focus states, reduced motion. | Purely visual and accessibility work, which is the Designer's area. |
| `app/project-data.json` | **Coder** | Sample data that follows the schema in section 4. | Data shape is a code contract that the inline script depends on. |
| `.vscode/launch.json` | **Coder** | The **Run Project Pulse Dashboard** config: strict JSON, `cwd` = `${workspaceFolder}/app`, runs `python3 -m http.server 5500`, opens `http://localhost:%s/index.html`. | `coder.agent.md` explicitly gives runnable-app support to the Coder. |

Scope rules:
- In any phase, the Designer edits only `app/styles.css`. The Coder edits only `app/index.html`, `app/project-data.json` and `.vscode/launch.json`.
- Nobody edits `.vscode/tasks.json`, `.devcontainer/*`, `.github/*`, `README.md` or `docs/agent-team.md`.
- `docs/final-handoff.md` belongs to Step 4 and is out of scope here.
- No agent stages, commits or pushes. The learner controls git.

## 3. Designer responsibilities (`app/styles.css` only)

1. **Dashboard shell**
   - `.dashboard`: centered, max-width ~1200px, generous padding, a calm neutral page background.
   - `.dashboard__header`: the "Project Pulse" title has the strongest type weight and a one-line subtitle in muted text.
2. **Summary bar**
   - `.pulse-summary` / `.pulse-summary__item`: small stat tiles (Total, Active, At risk, Blocked) shown as a row of rounded chips or tiles.
3. **Card grid**
   - `.project-grid`: `display: grid; grid-template-columns: repeat(auto-fill, minmax(280px, 1fr)); gap`. One column on phones, two to four on wider screens.
4. **Project cards**
   - `.project-card`: white or raised surface, `border-radius` (~12px), a soft layered `box-shadow`, internal padding, `display: flex; flex-direction: column`.
   - Optional slight lift on hover, disabled under `prefers-reduced-motion`.
   - Long names wrap (`overflow-wrap: anywhere`).
5. **Status badges** (`.status-badge` plus one modifier)
   - Pill shape, with a distinct color for each of `--on-track`, `--at-risk`, `--blocked`, `--completed`, and a neutral `--unknown`.
   - The text label is always visible, so status never relies on color alone.
   - Text/background contrast of at least 4.5:1.
6. **Priority treatment** (`.project-card--priority-high|medium|low` plus `.priority-tag`)
   - High priority: a colored left border or top accent on the card and a bold tag.
   - Medium: a subtler accent.
   - Low: neutral.
   - The priority is still spelled out in text.
7. **Card details**
   - `.project-card__meta` (owner, due date): a small, muted, readable definition list.
   - `.project-card__activity`: a "Recent activity" label with the text below it.
   - `.project-card__summary`: body text.
   - `.progress` / `.progress__bar`: a rounded track with the fill set from `--progress`, which the Coder sets inline.
8. **States**
   - `.state-message` with `--loading`, `--error` and `--empty` variants.
   - These are clearly visible boxes, and the error variant is clearly distinguished.
9. **Accessibility and polish**
   - System font stack, base size 16px, line-height around 1.5.
   - Visible `:focus-visible` outlines.
   - A `.visually-hidden` utility.
   - Optional `prefers-color-scheme: dark` support, only if contrast still passes.
10. **Report back** with design decisions, tradeoffs and any markup changes the Designer wants. Those go back to the Coder as a later sequential task; the Designer does not edit HTML.

## 4. Coder responsibilities

### 4a. `app/project-data.json` schema

```json
{
  "projects": [
    {
      "id": "pulse-001",
      "name": "Contributor Onboarding Revamp",
      "owner": "Mona",
      "status": "on-track",
      "priority": "high",
      "progress": 72,
      "dueDate": "2027-01-15",
      "recentActivity": "Merged the new first-issue guide on Dec 3.",
      "summary": "Make it easier for first-time contributors to land a pull request."
    }
  ]
}
```

| Field | Type | Required | Rules |
| --- | --- | --- | --- |
| `id` | string | yes | Unique; used for `data-project-id` |
| `name` | string | yes | Card heading |
| `owner` | string | yes | Display name |
| `status` | string | yes | One of `on-track`, `at-risk`, `blocked`, `completed` |
| `priority` | string | yes | One of `high`, `medium`, `low` |
| `recentActivity` | string | yes | One short sentence |
| `progress` | number | no | Integer 0–100 |
| `dueDate` | string | no | ISO `YYYY-MM-DD` |
| `summary` | string | no | Contributor-friendly sentence (from the brief) |

- Provide 5–6 projects.
- Together they should cover every status and every priority value, at least one `completed` project, and at least one with a long name.
- Strict JSON: no comments and no trailing commas.

### 4b. `app/index.html` structure and behavior

**Head**
- `<!DOCTYPE html>`, `lang="en"`, the viewport meta tag, `<title>Project Pulse</title>`, and `<link rel="stylesheet" href="styles.css">`.

**Body skeleton** (see section 5): `main.dashboard` → header with `<h1>Project Pulse</h1>`, then `section.pulse-summary`, then the status region, then `section.project-grid`.

**Inline `<script>`** (plain JavaScript, no dependencies, no build step):
1. `const DATA_URL = "project-data.json";` then `fetch(DATA_URL, { cache: "no-store" })`.
2. If `!response.ok`, throw an error that includes the HTTP status.
3. Parse the JSON. If that fails, show the error state.
4. Check the structure:
   - `data.projects` must be an array; otherwise show the error state with message "project-data.json must contain a top-level projects array".
   - For each project:
     - Missing required text fields display as "Not set".
     - An unknown `status` becomes `unknown`.
     - An unknown `priority` becomes `low`, and a `console.warn` names the project.
     - Clamp `progress` to 0–100.
     - If `dueDate` is invalid, show "No due date".
5. Sort the cards in a fixed order: priority (high → medium → low), then `name` alphabetically.
6. Build each card with `document.createElement` and `textContent`, never `innerHTML` with data, so data can't inject HTML.
7. Fill in the summary counts. "Active" means any status other than `completed`.
8. States:
   - **Loading** is shown first.
   - **Empty** (`projects: []`): "No projects to show yet."
   - **Error**: a friendly message. If `location.protocol === "file:"`, add: "Open this dashboard with the Run Project Pulse Dashboard launch configuration; browsers block loading JSON from file://."
   - The status region uses `role="status"` with `aria-live="polite"`; the error state uses `role="alert"`.
9. No console errors on the happy path.

**Why HTTP is required:** `fetch()` of a local JSON file is blocked under `file://` in most browsers. That's why the launch config must serve `app/` over HTTP.

### 4c. `.vscode/launch.json`

Reference shape:

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Run Project Pulse Dashboard",
      "type": "node",
      "request": "launch",
      "cwd": "${workspaceFolder}/app",
      "runtimeExecutable": "python3",
      "runtimeArgs": ["-m", "http.server", "5500"],
      "env": { "PYTHONUNBUFFERED": "1" },
      "serverReadyAction": {
        "action": "openExternally",
        "pattern": "Serving HTTP on .* port ([0-9]+)",
        "uriFormat": "http://localhost:%s/index.html"
      }
    }
  ]
}
```

- Strict JSON, no comments. Fixed name, port 5500, `cwd` and URL.
- `PYTHONUNBUFFERED=1` makes Python print its "Serving HTTP…" line right away so `serverReadyAction` can detect it. The visible command stays exactly `python3 -m http.server 5500`.
- `uriFormat` ends in `/index.html`, so the dashboard opens instead of a directory listing.
- Report what changed, what was validated and any remaining risk.

## 5. Shared contract (Coder ↔ Designer)

Both agents treat this as fixed during Phase 1. Changes go through the Orchestrator.

### Markup the Coder will produce

```html
<main class="dashboard">
  <header class="dashboard__header">
    <h1 class="dashboard__title">Project Pulse</h1>
    <p class="dashboard__subtitle">…</p>
  </header>

  <section class="pulse-summary" aria-label="Project summary">
    <div class="pulse-summary__item">
      <span class="pulse-summary__value">6</span>
      <span class="pulse-summary__label">Total</span>
    </div>
    <!-- also: Active, At risk, Blocked -->
  </section>

  <div class="state-message state-message--loading" role="status" aria-live="polite">Loading projects…</div>

  <section class="project-grid" aria-label="Projects">
    <article class="project-card project-card--priority-high" data-project-id="pulse-001">
      <header class="project-card__header">
        <h2 class="project-card__name">…</h2>
        <span class="status-badge status-badge--on-track">On track</span>
      </header>
      <p class="project-card__summary">…</p>
      <dl class="project-card__meta">
        <div><dt>Owner</dt><dd class="project-card__owner">…</dd></div>
        <div><dt>Due</dt><dd class="project-card__due">…</dd></div>
        <div><dt>Priority</dt><dd><span class="priority-tag priority-tag--high">High priority</span></dd></div>
      </dl>
      <div class="progress" role="progressbar" aria-valuemin="0" aria-valuemax="100" aria-valuenow="72" aria-label="Progress" style="--progress: 72%">
        <div class="progress__bar"></div>
      </div>
      <div class="project-card__activity">
        <h3 class="project-card__label">Recent activity</h3>
        <p>…</p>
      </div>
    </article>
  </section>
</main>
```

### Allowed values

| Data value | CSS modifier | Visible label |
| --- | --- | --- |
| status `on-track` | `status-badge--on-track` | On track |
| status `at-risk` | `status-badge--at-risk` | At risk |
| status `blocked` | `status-badge--blocked` | Blocked |
| status `completed` | `status-badge--completed` | Completed |
| invalid/missing status | `status-badge--unknown` | Unknown |
| priority `high`/`medium`/`low` | `project-card--priority-{value}` and `priority-tag--{value}` | High/Medium/Low priority |

- State variants: `state-message--loading`, `state-message--error`, `state-message--empty`.
- Utility class: `.visually-hidden`.
- Custom property: `--progress`, set inline as a percentage.
- The Coder hides unused state elements with the `hidden` attribute, so the Designer doesn't need `display` rules for hiding them.

## 6. Ordered phases and dependencies

| Phase | Work | Owner(s) | Files | Depends on |
| --- | --- | --- | --- | --- |
| 0 | Confirm this plan and the section 5 contract | Orchestrator | none (read only) | none |
| 1A | Data, markup/inline script, and launch config | Coder | `app/project-data.json`, `app/index.html`, `.vscode/launch.json` | Phase 0 |
| 1B | Full stylesheet | Designer | `app/styles.css` | Phase 0 |
| 2 | Integration check: serve `app/`, confirm cards render, run section 9 checks, list issues | Orchestrator (Coder runs the commands, since the Orchestrator has no execute tool) | none (read and run only) | 1A and 1B |
| 3 | Visual and accessibility review of the rendered page; adjust styling | Designer | `app/styles.css` | Phase 2 |
| 4 | Apply markup or logic fixes requested in Phases 2–3 (if any) | Coder | `app/index.html` (and `app/project-data.json` if needed) | Phase 3 |
| 5 | Final validation pass and summary to the learner (no git actions) | Orchestrator | none | Phase 4 |

Dependencies:
- `app/index.html` rendering depends on the `app/project-data.json` schema. Both belong to the Coder in the same phase, so there's no cross-agent wait.
- `app/styles.css` depends on the class names, which are fixed in section 5, not on the HTML file existing.
- `.vscode/launch.json` depends only on the `app/` path and the `index.html` filename.
- Real visual review (Phase 3) depends on all files existing and being served (Phase 2).

## 7. Parallel work decisions

**Run in parallel: Phase 1A (Coder) and Phase 1B (Designer).**
- Their file scopes don't overlap: the Coder has three files and the Designer has one.
- The only cross-agent dependency, class names and markup structure, is settled ahead of time by section 5.

**Run in sequence:**
- **Phase 0 before 1.** The contract must be agreed first or class names will drift.
- **Phase 2 after both parts of Phase 1.** Integration needs all four files.
- **Phase 3 after 2.** The Designer reviews the real rendered output, not guesses.
- **Phase 4 after 3.** The Designer's markup requests reach the Coder as a separate task. If both worked on overlapping concerns at once, they could disagree, and keeping `app/index.html` to one owner per phase avoids that.
- **Phase 5 last.** It's the final verification before handing control back to the learner.

**Not parallelized within the Coder.** Splitting `app/project-data.json`, `app/index.html` and `.vscode/launch.json` across several Coder instances would add coordination overhead for no real gain on three small files.

## 8. Edge cases

**Loading problems**
- **Opened via `file://`:** fetch fails, and the error state explains how to use the launch configuration.
- **Request fails** (404, 500, network): the error state shows the HTTP status; no unhandled promise rejection.
- **Invalid JSON:** the parse error is caught and the error state shown.
- **`projects` missing or not an array:** an explicit error message.
- **`projects: []`:** the empty state with a friendly message; summary counts show 0.

**Bad or messy data**
- **Missing optional fields:** "No due date" is shown and the progress bar is hidden.
- **Missing required fields:** show "Not set" rather than crashing.
- **Unknown status or priority:** neutral `unknown` badge or `low` priority, plus a `console.warn` (a warning, not an error).
- **Progress outside 0–100 or not a number:** clamp it, or hide the bar if it isn't a number.
- **Status capitalization or spaces** (e.g. `"At Risk"`): convert to lowercase and replace spaces with hyphens before matching.
- **Long names or activity text:** wrap without breaking the layout; no horizontal scroll at 320px wide.
- **HTML in data fields:** displayed as plain text via `textContent`.

**Environment and launch**
- **Port 5500 already in use:** the server fails to start. Fix by stopping the previous preview. The port stays fixed on purpose so the setup is repeatable.
- **Stale data while editing:** avoided with `cache: "no-store"`.
- **Codespaces:** `localhost:5500` must be port-forwarded. VS Code normally does this automatically when `openExternally` targets localhost.

**Accessibility preferences**
- **Reduced motion:** turn off hover and transition effects.
- **Color-blind users:** status and priority are always spelled out in text.

## 9. Validation expectations

**`app/project-data.json`**
- `python3 -m json.tool app/project-data.json` succeeds.
- It contains a top-level `projects` array.
- Every project has `name`, `owner`, `status`, `recentActivity` and `priority`.
- Every status and priority comes from the allowed sets.
- `id` values are unique.

**`.vscode/launch.json`**
- `python3 -m json.tool .vscode/launch.json` succeeds, which also proves it has no comments or trailing commas.
- It contains `Run Project Pulse Dashboard`, `"cwd": "${workspaceFolder}/app"`, `python3`, `http.server`, `5500` and `http://localhost:%s/index.html`.

**`app/index.html`**
- Contains `Project Pulse`, `styles.css`, `project-data.json`, `project-card`, `status`, `recentActivity` and `priority`.
- Has `lang="en"`, the viewport meta tag, and exactly one `<h1>`.
- No `innerHTML` with data values.

**`app/styles.css`**
- Contains `.dashboard`, `.project-card`, `border-radius`, `box-shadow`, `.status-badge`, a responsive grid (`minmax`/`auto-fill` or a media query), `:focus-visible` and `prefers-reduced-motion`.

**Integrated check over HTTP**
1. Run `python3 -m http.server 5500 --directory app`.
2. `curl -s http://localhost:5500/index.html` returns HTML containing "Project Pulse".
3. `curl -s http://localhost:5500/project-data.json` returns valid JSON.

**Manual browser checks**
- **Run Project Pulse Dashboard** in Run and Debug opens `/index.html`, not a directory listing.
- One `.project-card` appears for each project, sorted by priority.
- Summary counts are correct.
- No console errors.
- Temporarily renaming the JSON file shows the error state; restore it afterwards.
- `"projects": []` shows the empty state.

**Accessibility and responsive checks**
- Keyboard focus is visible.
- Badge and text contrast is at least 4.5:1.
- Layout works at about 320px, 768px and 1280px wide with no horizontal scroll.
- Status is understandable without color.

**Exercise check**
- Every keyword check in `.github/workflows/3-step.yml` (listed in section 1) is satisfied.
- Don't use `scripts/validate-exercise.sh` as pass/fail. It's a template-maintainer script that **expects learner files not to be tracked yet**, so it will fail once the learner commits.

## 10. Open questions

1. **Launch type.** The plan uses `"type": "node"` with `runtimeExecutable: "python3"` because the JavaScript debugger is built into VS Code, while the `debugpy` type needs the Python extension, which isn't in `devcontainer.json`. This is **unverified in this Codespace**. If it fails, fall back to `"type": "node-terminal"` with `"command": "python3 -m http.server 5500"`, but `serverReadyAction` behavior with terminal output there is also unconfirmed. Needs a manual test.
2. **`serverReadyAction` detection.** It depends on Python's startup line matching `Serving HTTP on .* port ([0-9]+)` and not being held in a buffer. `PYTHONUNBUFFERED=1` should handle the buffering; confirm during Phase 2.
3. **Fallback data for `file://`.** Should `app/index.html` embed a copy of the data for when opened via `file://`? The plan says **no**: keeping one data source and showing a clear error is simpler and stays predictable.
4. **Extra fields.** `id`, `progress`, `dueDate` and `summary` go beyond the brief's required five. They're harmless for the checks, but the learner may prefer a minimal schema.
5. **Dark mode.** Optional for the Designer; include it only if contrast is verified in both themes.
6. **Status vocabulary.** `on-track`, `at-risk`, `blocked` and `completed` are a Planner choice; the brief doesn't define them. Confirm or replace them before Phase 1 because they're part of the shared contract.
