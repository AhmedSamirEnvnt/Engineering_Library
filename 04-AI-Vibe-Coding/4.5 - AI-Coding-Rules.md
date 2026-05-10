# AI Coding Rules

These are the company rules for using AI coding tools at Envnt. They apply to every AI-assisted change, regardless of the tool.

## Rules

- **AI must read context before coding.** This includes the relevant notes in this library, the affected code, and any related specs.
- **AI must follow company architecture.** It must respect existing patterns, layers, and boundaries.
- **AI must not change unrelated files.** Edits stay focused on the task. No drive-by refactors.
- **AI must explain its plan before large changes.** Larger or risky work needs a short plan before code is written.
- **Developers must review every AI-generated change.** No auto-merge of AI work.
- **Tests and build should be run where possible.** If automated checks exist, they must pass before commit.
- **Documentation should be updated after implementation.** New patterns, decisions, or learnings go back into this library.
- **No secrets in prompts.** Do not paste passwords, API keys, tokens, internal credentials, or sensitive customer data into AI tools.

## Checklist

Use this checklist for every AI-assisted change:

- [ ] AI was given the right context (notes, files, specs).
- [ ] AI followed company architecture and existing patterns.
- [ ] Only the files relevant to the task were changed.
- [ ] A plan was reviewed before large changes.
- [ ] The code was read and understood by a developer.
- [ ] Tests and/or build were run where possible.
- [ ] Documentation in this library was updated if needed.
- [ ] No secrets, passwords, tokens, or private credentials were sent to the AI tool.
