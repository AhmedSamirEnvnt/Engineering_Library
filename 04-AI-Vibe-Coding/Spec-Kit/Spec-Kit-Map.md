# 🧰 Spec Kit

Spec Kit is a structured workflow for driving AI implementation from a written specification. At Envnt, we use it to keep AI-generated work clean, scoped, and reviewable.

## 📚 Notes

- [[AI-Frontend-Workflow]] — generate an Angular frontend using Claude Code + Magic Patterns MCP + Spec Kit (demo/mock data).

_More notes will be added over time as we standardize prompts, constitutions, and templates._

## 🧭 Typical Spec Kit Flow

1. `/speckit.constitution` — set the engineering rules.
2. `/speckit.specify` — describe the feature.
3. `/speckit.clarify` — answer the AI's questions to refine scope.
4. `/speckit.plan` — generate the architecture and folder plan.
5. `/speckit.tasks` — break the plan into ordered tasks.
6. `/speckit.implement <phase>` — implement phase by phase.

Use `/clear` between phases to keep context clean.

## 🔗 Related

- [[AI-Vibe-Coding-Map]]
- [[AI-Coding-Rules]]
- [[00-Library-Map]]
