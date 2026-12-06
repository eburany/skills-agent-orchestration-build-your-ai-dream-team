# Agent team

I am using GitHub Copilot CLI in a Codespace to orchestrate this custom agent team to build Mona's Project Pulse dashboard.

| Agent | Target model | Responsibility | Agent definition |
| --- | --- | --- | --- |
| Orchestrator | Claude Opus 5.5 (copilot) | Coordinates the specialists without implementing code itself: obtains a plan, assigns explicit file scopes, sequences dependent work, parallelizes independent work, and verifies the integrated result. | [`.github/agents/orchestrator.agent.md`](../.github/agents/orchestrator.agent.md) |
| Planner | Claude Opus 5.5 (copilot) | Researches the repository and dependencies, then produces an ordered implementation plan with file assignments, edge cases, risks, and validation expectations. Does not write code. | [`.github/agents/planner.agent.md`](../.github/agents/planner.agent.md) |
| Coder | GPT-5.5 (copilot) | Implements dashboard logic and fixes within assigned files, keeps behavior deterministic and testable, and validates changes. Creates runnable-app support such as `.vscode/launch.json` when assigned. | [`.github/agents/coder.agent.md`](../.github/agents/coder.agent.md) |
| Designer | Gemini 3.7 Flash (copilot) | Creates a polished, accessible, responsive dashboard with clear information hierarchy, project cards, status badges, priority treatment, and consistent styling, including `.dashboard` and `.project-card` CSS hooks. | [`.github/agents/designer.agent.md`](../.github/agents/designer.agent.md) |

The Orchestrator starts with the Planner's plan, then delegates implementation and design to the Coder and Designer. Work runs in parallel only when file scopes do not overlap and there are no data dependencies; otherwise, it runs sequentially. The learner controls staging, commits, and pushes through Copilot CLI prompts.
