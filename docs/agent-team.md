# Agent team

I'm using GitHub Copilot CLI in a Codespace to orchestrate the custom agent team building Mona's Project Pulse dashboard.

| Agent | Target model | Responsibility | Definition |
| --- | --- | --- | --- |
| Orchestrator | Claude Opus 5.5 (copilot) | Gets the plan from Planner, assigns file scopes, runs independent work in parallel and dependent work in sequence, and verifies the integrated dashboard without implementing it. | [`.github/agents/orchestrator.agent.md`](../.github/agents/orchestrator.agent.md) |
| Planner | Claude Opus 5.5 (copilot) | Researches the repository and produces an implementation plan with phases, file ownership, dependencies, edge cases, and validation expectations. | [`.github/agents/planner.agent.md`](../.github/agents/planner.agent.md) |
| Designer | Gemini 3.7 Flash (copilot) | Shapes the dashboard's accessible, responsive layout and information hierarchy, including project cards, status badges, and clear priority cues. | [`.github/agents/designer.agent.md`](../.github/agents/designer.agent.md) |
| Coder | GPT-5.5 (copilot) | Implements and validates the assigned static dashboard files and, when assigned, configures VS Code to serve from `app/` and open `index.html`. | [`.github/agents/coder.agent.md`](../.github/agents/coder.agent.md) |
