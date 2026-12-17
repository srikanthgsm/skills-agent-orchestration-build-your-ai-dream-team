# Agent team

I am using GitHub Copilot CLI in a Codespace to orchestrate the custom agent team that will build Mona's Project Pulse dashboard.

- **Orchestrator** - Coordinates the Planner, Coder, and Designer, breaks the request into phases, assigns file scopes, manages dependencies, and verifies the integrated result. It does not implement the dashboard itself.
  - Target model: Claude Opus 5.5 (copilot)
  - Definition: `.github/agents/orchestrator.agent.md`
- **Planner** - Researches the repository and requirements, identifies edge cases and dependencies, and produces an implementation plan with file assignments and validation expectations.
  - Target model: Claude Opus 5.5 (copilot)
  - Definition: `.github/agents/planner.agent.md`
- **Designer** - Owns UI/UX, accessibility, visual hierarchy, responsive behavior, interaction flow, and the polished Project Pulse dashboard styling.
  - Target model: Gemini 3.7 Flash (copilot)
  - Definition: `.github/agents/designer.agent.md`
- **Coder** - Implements the dashboard code and assigned configuration, follows repository patterns, adds testable behavior, and validates the runnable result.
  - Target model: GPT-5.5 (copilot)
  - Definition: `.github/agents/coder.agent.md`

## How the team will build Project Pulse

1. The **Orchestrator** receives the dashboard requirements and delegates the initial repository and implementation research to the **Planner**.
2. The **Planner** produces the implementation strategy, file assignments, dependencies, parallel work, edge cases, and validation expectations.
3. The **Orchestrator** divides the plan into phases and assigns non-overlapping file scopes:
   - The **Designer** defines the dashboard's UI/UX, accessibility, responsive layout, visual hierarchy, status treatments, and CSS hooks.
   - The **Coder** implements the application behavior and files assigned to it, including the runnable launch configuration when needed.
4. The **Orchestrator** runs independent design and implementation tasks in parallel only when their file scopes do not overlap. Dependent or overlapping work is phased sequentially.
5. The **Coder** validates the integrated implementation, and the **Orchestrator** checks that the design, behavior, configuration, and Project Pulse requirements work together.
