# Mona's Project Pulse agent team

I will use GitHub Copilot CLI in a Codespace to orchestrate four custom agents from
`.github/agents/`:

| Agent | Model | Responsibility | Definition |
| --- | --- | --- | --- |
| **Orchestrator** | Claude Opus 5.5 | Coordinates the team, breaks the dashboard work into phases, delegates tasks, manages dependencies, and validates the integrated result. | `.github/agents/orchestrator.agent.md` |
| **Planner** | Claude Opus 5.5 | Researches the repository and Project Pulse requirements, then creates the implementation plan, file assignments, dependencies, risks, and validation expectations. | `.github/agents/planner.agent.md` |
| **Designer** | Gemini 3.7 Flash | Guides the dashboard's information hierarchy, accessibility, responsive behavior, interaction flow, and polished visual design. | `.github/agents/designer.agent.md` |
| **Coder** | GPT-5.5 | Implements the assigned static dashboard files with clear, deterministic, testable code and validates the result. | `.github/agents/coder.agent.md` |

The Orchestrator will ask the Planner to define the work first, then coordinate the
Designer and Coder on the Project Pulse dashboard. The Designer will shape the
project-card experience and visual system while the Coder builds the HTML, CSS, and
JSON files. The Orchestrator will integrate their work and confirm that the
dashboard runs correctly before handing it off.
