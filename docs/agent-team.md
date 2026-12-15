# Agent team

I am using GitHub Copilot CLI in a Codespace to orchestrate Mona's Project Pulse dashboard.

| Agent | Target model | Responsibility | Definition |
| --- | --- | --- | --- |
| Orchestrator | Claude Opus 5.5 (copilot) | Coordinates the Planner, Coder, and Designer, assigns file scopes, sequences phases, resolves dependencies, and verifies the integrated result. | `.github/agents/orchestrator.agent.md` |
| Planner | Claude Opus 5.5 (copilot) | Researches the repository and requirements, identifies risks and edge cases, and produces an ordered implementation plan with file assignments and dependencies. | `.github/agents/planner.agent.md` |
| Designer | Gemini 3.7 Flash (copilot) | Designs the dashboard UI/UX, accessibility, responsive layout, visual hierarchy, project cards, status badges, and priority treatments. | `.github/agents/designer.agent.md` |
| Coder | GPT-5.5 (copilot) | Implements the planned application code and configuration, follows repository patterns, and validates that the dashboard works as expected. | `.github/agents/coder.agent.md` |
