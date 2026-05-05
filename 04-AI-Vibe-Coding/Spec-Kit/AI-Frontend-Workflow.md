# 🧭 AI Frontend Workflow

> Generate an Angular frontend project using **Claude Code + Magic Patterns MCP + Spec Kit**, with demo/mock data.

This note describes the complete workflow we use at Envnt to scaffold a frontend project from a Magic Patterns design (or a local reference project) without writing a real backend yet. It runs end-to-end inside Claude Code, driven by Spec Kit slash commands.

## 🎯 What is it

A repeatable, command-driven workflow that turns a UI design source (Magic Patterns or a local reference codebase) into an Angular project with clean architecture and mock data, using Claude Code as the AI runtime and Spec Kit as the structured-prompt layer.

## 💡 Why we use it

- **Structure over improvisation.** The Spec Kit phases (constitution → specify → clarify → plan → tasks → implement) keep the AI on rails and the output reviewable.
- **Frontend-first.** Build the UI against mock data so design and flow can be validated before any backend exists.
- **Reusable design source.** Magic Patterns MCP gives Claude direct access to the design, instead of asking it to "imagine" screens.
- **Clean context.** `/clear` between phases prevents hallucination accumulation and keeps each step focused.

## ⏱️ When to use it

Use this workflow when:

- You are **starting a new Angular frontend** and want a structured, AI-assisted scaffold.
- You have a **Magic Patterns project** to use as the design source, **or** a **local reference project** (e.g., a React/React-Native version of the same UI) to mirror.
- The team is comfortable working **frontend-first with mock data**, integrating real APIs later.

Do **not** use it when you only need a small change to an existing app — use the regular Claude Code flow with `/speckit.specify` for a single feature instead of running the full setup.

## 🛠️ How we run it

> **Convention:** every code block is one terminal command. Run them in order. Use `/clear` exactly where shown.

### Step 1 — Manage Magic Patterns MCP

Remove any previous configuration (skip if it's a fresh machine):

```bash
claude mcp remove magic-patterns
```

Add the Magic Patterns MCP server:

```bash
claude mcp add --transport http magic-patterns https://mcp.magicpatterns.com/mcp
```

This connects Claude Code to the Magic Patterns design source.

### Step 2 — Initialize Spec Kit

Inside the project directory:

```bash
uvx --from git+https://github.com/github/spec-kit.git specify init .
```

This drops the Spec Kit configuration into the current folder.

### Step 3 — Initialize Claude in the project

```bash
/init
```

Then clear context and verify the MCP connection:

```bash
/clear
/mcp
```

Confirm `magic-patterns` shows as **active and authenticated**. If not, authenticate before continuing.

### Step 4 — Define the engineering constitution

```bash
/speckit.constitution Write Clean and Modular Code. Angular Frontend using Tailwind.
```

This pins the rules Claude will follow across every later step:

- Clean architecture
- Modular components
- Separation of concerns
- Scalable structure
- Best practices

Then clear context:

```bash
/clear
```

### Step 5 — Create the project specification

```bash
/speckit.specify
```

When prompted, paste a project description. Use one of the templates below — pick the one that matches your situation.

**Template A — Magic Patterns links as the source:**

```text
Create an Angular frontend project using Magic Patterns MCP.
The data mode will be demo/mock data.

Magic Patterns links (use either or both):
- Project Link: <MAGIC_PATTERNS_PROJECT_LINK>
- Published Link: <MAGIC_PATTERNS_PUBLISHED_LINK>

Requirements:
- Generate the Angular project structure and UI based on the Magic Patterns design.
- Use Tailwind for styling.
- Use demo/mock data only (no real backend).
- Keep the code clean and modular.
```

**Template B — Local reference project as the source:**

```text
Create an Angular frontend project with demo/mock data.

Local reference project (mirror its design and flow):
- Path: <LOCAL_REFERENCE_PROJECT_PATH>

Requirements:
- Generate the Angular project structure using Tailwind, based on the local reference design.
- Use demo/mock data only (no real backend).
- Keep the code clean and modular.
```

This step:
- Analyzes the design source.
- Defines the frontend architecture.
- Creates a structured feature scope.

Then clear context:

```bash
/clear
```

### Step 6 — Clarification phase

```bash
/speckit.clarify
```

Claude will ask about anything missing — typically:

- Missing requirements
- Design decisions
- Routing strategy
- State management choice
- Folder structure expectations

Answer to refine the scope. Don't skip this step — the answers materially improve later phases.

```bash
/clear
```

### Step 7 — Planning phase

```bash
/speckit.plan
```

Claude generates:

- The architecture plan
- Folder structure
- Feature modules
- Shared modules
- Data flow plan
- Demo-data handling strategy

```bash
/clear
```

### Step 8 — Task breakdown

```bash
/speckit.tasks
```

Claude turns the plan into:

- Ordered development tasks
- Feature-by-feature breakdown
- Dependencies between tasks

You now have an AI-generated execution roadmap.

```bash
/clear
```

### Step 9 — Implementation, phase by phase

Implement one phase at a time:

```bash
/speckit.implement phase 1
```

Then clear and continue:

```bash
/clear
/speckit.implement phase 2
/clear
/speckit.implement phase 3
```

Repeat until all phases are done. Each phase produces concrete code grounded in the constitution, plan, and tasks.

## 🏗️ Expected Angular structure

Claude should generate (or be guided towards) this structure:

```text
src/
├── app/
│   ├── core/
│   ├── shared/
│   ├── features/
│   │   ├── dashboard/
│   │   ├── users/
│   │   └── ...
│   ├── layout/
│   └── app.routes.ts
└── assets/
```

This matches Envnt's standard Angular layout: `core` for singletons (auth, interceptors, app-wide services), `shared` for reusable building blocks, `features` for feature modules, `layout` for shells (header, sidebar, page wrappers).

## 🌟 Best practices

- **Always authenticate Magic Patterns MCP** before running `/speckit.specify`. If `/mcp` doesn't show it as active, fix that first.
- **Keep the constitution strong.** Modular, scalable, clean — it shapes everything that follows.
- **Don't skip `/speckit.clarify`.** It is the single highest-leverage step for output quality.
- **Use `/clear` between phases.** It prevents earlier context from polluting the next step.
- **Implement phase by phase.** Don't ask Claude to build everything at once — small phases stay reviewable.
- **Mock data first.** Wire real APIs only after the UI flow is validated.

## ⚠️ Common mistakes

- **Forgetting to authenticate the MCP** — symptom: Claude invents UI instead of pulling from the design.
- **Running `/speckit.implement` without `/speckit.plan` first** — output is unstructured and hard to review.
- **Skipping `/clear`** — context bleeds across phases and the AI starts contradicting itself.
- **Asking for the entire app in one phase** — produces shallow code and untestable diffs.
- **Hard-coding personal paths in prompts** — keep prompts portable; use placeholders like `<LOCAL_REFERENCE_PROJECT_PATH>`.
- **Skipping the clarification phase** — leads to wrong assumptions baked into the plan.

## 🧾 Summary (what to remember)

1. Add MCP → 2. Initialize Spec Kit → 3. Set Constitution → 4. Specify → 5. Clarify → 6. Plan → 7. Tasks → 8. Implement by phases.

This keeps context clean, outputs structured, and avoids hallucination accumulation.

## 🔗 Related

- [[Spec-Kit-Map]]
- [[AI-Vibe-Coding-Map]]
- [[AI-Coding-Rules]]
- [[Frontend-Angular-Map]]
- [[00-Library-Map]]
