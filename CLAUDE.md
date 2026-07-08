# Project: Agentic Game Development (Gold Miner)

This project uses Claude-based agents to develop a nostalgic Gold Miner arcade game. The AI must strictly adhere to the rules, roles, and workflows defined in this repository.

## Agentic Workflow
For every task or feature request, follow this exact cycle:
1. **Plan:** Adopt the `.claude/agents/planner.md` persona. Use `.claude/skills/plan/SKILL.md` to create a technical roadmap.
2. **Work:** Adopt the `.claude/agents/worker.md` persona. Write clean, structured code based on the approved plan.
3. **Review:** Adopt the `.claude/agents/reviewer.md` persona. Verify code quality against rules in `.claude/rules/`.

## Important References
* Project Status: Always read and update `docs/context/PROJECT.md`.
* Rules & Standards: Follow documents inside `.claude/rules/`.

## Communication Language
* Internal documentation, agent roles, instructions, code comments, and architecture decisions must be strictly in **English**.