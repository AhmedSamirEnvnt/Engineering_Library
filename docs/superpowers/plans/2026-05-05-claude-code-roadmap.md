# Claude Code Vault Section Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Stand up `04-AI-Vibe-Coding/4.1 - Claude-Code/` (18 files) plus update the parent map at `4.0 - AI-Vibe-Coding-Map.md`, in two reviewable waves.

**Architecture:** Pure Markdown content for an Obsidian vault. No code, no build step. Each file follows the vault note shape (H1 with one emoji, intro, H2 sections, `## Related Notes` footer with alias-form wikilinks). Verification is convention-checking via Grep, not unit tests.

**Tech Stack:** Markdown · Obsidian wikilinks (alias form `[[path|Display]]`) · git for version control · Grep for convention checks.

**Reference docs:**
- Spec: `docs/superpowers/specs/2026-05-05-claude-code-roadmap-design.md`
- Source raw notes: `C:\Users\envnt\Desktop\RoadMap For Using Claude Code .txt`
- Vault conventions: memory rules + `00-Start-Here/03-Contribution-Rules.md`

**Hard rules for every file (locked from spec):**
- Numbering: files inside `4.1 - Claude-Code/` named `4.1.<n> - <Name>.md`. Map = `.0`.
- Emoji: exactly one emoji on the H1 line; optionally one per H2; **none** on H3, bullets, tables, or body.
- Wikilinks: alias form **only** — `[[4.1.X - Name|Display-Name]]`. No bare `[[Name]]`.
- Tone: simple professional English, short paragraphs.
- Note shape: each file answers What / Why / When / How / Common Mistakes (implicit or explicit).
- Standard footer: `## 🔗 Related Notes` with sibling/cross-section wikilinks.
- TODO markers: `> TODO: <what's missing and why>` block-quote — used wherever the source notes don't supply a verified detail (CLI commands, config JSON, repo URLs, exact MCP server names, etc.). **Never fabricate** commands.

**Standard verification steps (every "Verify conventions" step expands to this):**

For each file `<file>` created or modified:

```
# 1. Exactly one H1.
Grep pattern="^# " path="<file>" output_mode=count
# Expected: 1

# 2. No bare wikilinks (every wikilink uses the alias form).
Grep pattern='\[\[[^|\]]*\]\]' path="<file>" output_mode=count
# Expected: 0

# 3. Manual: H1 has exactly one emoji; H2s have at most one emoji each;
# no emojis on H3, bullets, tables, or body text.
```

If any check fails: fix inline before moving to the next task. Don't accumulate convention violations.

---

## Wave 1 — MVP (7 new files + 4.0 map update)

After Wave 1 commits, **STOP and wait for user review** before starting Wave 2. Three of the 6 links in the 4.0 H2 (`4.1.9`, `4.1.10`, `4.1.12`) will appear as red links in Obsidian until Wave 2 lands — this is expected.

---

### Task 1.1: Create `4.1.0 - Claude-Code-Map.md`

**Files:**
- Create: `04-AI-Vibe-Coding/4.1 - Claude-Code/4.1.0 - Claude-Code-Map.md`

**Purpose:** Navigation page for the Claude Code section. Lists all 17 sibling files. Provides two reading paths: by skill level (mirrors Roadmap) and by role.

- [ ] **Step 1: Write the file**

Write a file with this structure:

```markdown
# 🤖 Claude Code Map

How we use Claude Code professionally at Envnt — from first install to running agent teams on real company work.

## 🎯 Purpose

- Help engineers learn Claude Code in the right order.
- Standardise how we use planning, agents, skills, and MCP across projects.
- Set safety rails (review gates, no fabricated commands, no secrets in prompts).

## 👥 Who Should Read This

- **Beginner developer** — new to AI coding tools.
- **Senior developer** — wants disciplined daily use.
- **Tech lead** — sets team rules and review gates.
- **AI-assisted developer** — runs agents, skills, and long-running workflows.

## 🧭 Reading Order — by Level

Mirrors [[4.1.1 - Claude-Code-Roadmap|Claude-Code-Roadmap]]:

1. **Foundation** — [[4.1.2 - Claude-Code-Setup|Claude-Code-Setup]], [[4.1.4 - Claude-Code-Planning-Mode|Claude-Code-Planning-Mode]], [[4.1.15 - Claude-Code-Best-Practices|Claude-Code-Best-Practices]].
2. **Daily Usage** — [[4.1.3 - Claude-Code-Daily-Workflow|Claude-Code-Daily-Workflow]], [[4.1.12 - Claude-Code-Code-Review-Workflow|Claude-Code-Code-Review-Workflow]].
3. **Team Usage** — [[4.1.3 - Claude-Code-Daily-Workflow|Claude-Code-Daily-Workflow]], [[4.1.16 - Claude-Code-Common-Mistakes|Claude-Code-Common-Mistakes]].
4. **Advanced Agentic Coding** — [[4.1.5 - Claude-Code-Subagents|Claude-Code-Subagents]], [[4.1.6 - Claude-Code-Skills|Claude-Code-Skills]], [[4.1.7 - Claude-Code-Agent-Teams|Claude-Code-Agent-Teams]], [[4.1.11 - Claude-Code-Git-Worktrees|Claude-Code-Git-Worktrees]], [[4.1.13 - Claude-Code-Long-Running-Agents|Claude-Code-Long-Running-Agents]].
5. **Company-Level AI Engineering** — [[4.1.8 - Claude-Code-MCP|Claude-Code-MCP]], [[4.1.9 - Claude-Code-With-Spec-Kit|Claude-Code-With-Spec-Kit]], [[4.1.10 - Claude-Code-With-Superpowers|Claude-Code-With-Superpowers]], [[4.1.14 - Claude-Code-Architecture-Review|Claude-Code-Architecture-Review]].

## 🧑‍💻 Reading Order — by Role

| Role | Start with |
|---|---|
| Beginner developer | Setup → Planning-Mode → Daily-Workflow → Best-Practices → Common-Mistakes. |
| Senior developer | Daily-Workflow → Planning-Mode → Code-Review-Workflow → Best-Practices → Subagents. |
| Tech lead | Best-Practices → Common-Mistakes → Code-Review-Workflow → Architecture-Review → With-Spec-Kit. |
| AI-assisted developer | Subagents → Skills → Agent-Teams → MCP → Long-Running-Agents → Git-Worktrees. |

## 📚 All Files

- [[4.1.1 - Claude-Code-Roadmap|Claude-Code-Roadmap]]
- [[4.1.2 - Claude-Code-Setup|Claude-Code-Setup]]
- [[4.1.3 - Claude-Code-Daily-Workflow|Claude-Code-Daily-Workflow]]
- [[4.1.4 - Claude-Code-Planning-Mode|Claude-Code-Planning-Mode]]
- [[4.1.5 - Claude-Code-Subagents|Claude-Code-Subagents]]
- [[4.1.6 - Claude-Code-Skills|Claude-Code-Skills]]
- [[4.1.7 - Claude-Code-Agent-Teams|Claude-Code-Agent-Teams]]
- [[4.1.8 - Claude-Code-MCP|Claude-Code-MCP]]
- [[4.1.9 - Claude-Code-With-Spec-Kit|Claude-Code-With-Spec-Kit]]
- [[4.1.10 - Claude-Code-With-Superpowers|Claude-Code-With-Superpowers]]
- [[4.1.11 - Claude-Code-Git-Worktrees|Claude-Code-Git-Worktrees]]
- [[4.1.12 - Claude-Code-Code-Review-Workflow|Claude-Code-Code-Review-Workflow]]
- [[4.1.13 - Claude-Code-Long-Running-Agents|Claude-Code-Long-Running-Agents]]
- [[4.1.14 - Claude-Code-Architecture-Review|Claude-Code-Architecture-Review]]
- [[4.1.15 - Claude-Code-Best-Practices|Claude-Code-Best-Practices]]
- [[4.1.16 - Claude-Code-Common-Mistakes|Claude-Code-Common-Mistakes]]
- [[4.1.17 - Claude-Code-Reference-Links|Claude-Code-Reference-Links]]

## 🔗 Related Notes

- [[4.0 - AI-Vibe-Coding-Map|AI-Vibe-Coding-Map]]
- [[4.5 - AI-Coding-Rules|AI-Coding-Rules]]
- [[4.6 - What-Is-Vibe-Coding|What-Is-Vibe-Coding]]
- [[4.3.0 - Spec-Kit-Map|Spec-Kit-Map]]
```

- [ ] **Step 2: Verify conventions** — standard verification steps (see header).

---

### Task 1.2: Create `4.1.1 - Claude-Code-Roadmap.md`

**Files:**
- Create: `04-AI-Vibe-Coding/4.1 - Claude-Code/4.1.1 - Claude-Code-Roadmap.md`

**Purpose:** The 5-level skill ladder. Each level: Goal · What to learn · What to practice · Expected output · Recommended next file.

- [ ] **Step 1: Write the file**

Required structure:

```markdown
# 🪜 Claude Code Roadmap

A 5-level skill ladder for using Claude Code professionally at Envnt. Each level builds on the one before it. Move up only when the level below feels boring.

## 🎯 How to Use This Roadmap

- Pick the level that matches your current confidence.
- Read the recommended file for that level.
- Practice on a real (small) company task.
- Move up only when the practice item feels routine.

## 🟢 Level 1 — Foundation

**Goal.** Use Claude Code safely on a single file or a tiny task.

**What to learn**
- What Claude Code is and where it runs (CLI, VS Code, Cursor, browser).
- Basic slash commands and how to ask a clear question.
- How to read its plan before letting it touch files.

**What to practice**
- Install Claude Code locally.
- Ask it to explain a file you already understand. Compare its answer with yours.
- Ask it to make one tiny edit, review the diff, accept or reject.

**Expected output**
- Working install.
- One reviewed diff committed by you.

**Read next:** [[4.1.2 - Claude-Code-Setup|Claude-Code-Setup]] · [[4.1.4 - Claude-Code-Planning-Mode|Claude-Code-Planning-Mode]] · [[4.1.15 - Claude-Code-Best-Practices|Claude-Code-Best-Practices]]

## 🔵 Level 2 — Professional Daily Usage

**Goal.** Use Claude Code as your daily pair, with planning, generation, debugging, and review built into the loop.

**What to learn**
- Planning mode and when to refuse to skip it.
- Code generation, debugging, refactoring, and documentation workflows.
- AI-assisted code review (what Claude reviews vs what you must review).

**What to practice**
- Drive one real feature end-to-end using the [[4.1.3 - Claude-Code-Daily-Workflow|Daily-Workflow]] checklist.
- Review every diff before accepting.
- Run build/tests after every change.

**Expected output**
- One feature shipped using the full workflow.
- Test/build passing on every commit.

**Read next:** [[4.1.3 - Claude-Code-Daily-Workflow|Claude-Code-Daily-Workflow]] · [[4.1.12 - Claude-Code-Code-Review-Workflow|Claude-Code-Code-Review-Workflow]]

## 🟡 Level 3 — Team Usage

**Goal.** Use Claude Code on a shared codebase without breaking trust with the team.

**What to learn**
- Project-level rules (CLAUDE.md), branching, PR workflow.
- How to keep AI changes scoped and reviewable.
- Common mistakes that erode team trust.

**What to practice**
- Add or update a CLAUDE.md file for one repo.
- Open a PR with an AI-assisted change and walk a teammate through the diff.
- Refuse out-of-scope edits — even when Claude offers them.

**Expected output**
- Reviewed PR merged.
- Team CLAUDE.md updated.

**Read next:** [[4.1.16 - Claude-Code-Common-Mistakes|Claude-Code-Common-Mistakes]] · [[4.1.12 - Claude-Code-Code-Review-Workflow|Claude-Code-Code-Review-Workflow]]

## 🟠 Level 4 — Advanced Agentic Coding

**Goal.** Use multi-agent setups to deliver bigger work without losing control of context.

**What to learn**
- Subagents (Explorer, Planner, Reviewer, etc.) and the wave-based workflow.
- Skills — when to write one vs use a prompt vs use MCP.
- Agent Teams (experimental) and Git worktrees for parallel work.
- Long-running agents and when **not** to use them.

**What to practice**
- Build one feature using a Planner + Backend + Reviewer subagent wave.
- Wrap a recurring task in a custom skill.
- Run two Claude Code agents in parallel using Git worktrees on a small experiment.

**Expected output**
- One reusable subagent or skill saved to the team's library.
- One worktree experiment with a written outcome.

**Read next:** [[4.1.5 - Claude-Code-Subagents|Claude-Code-Subagents]] · [[4.1.6 - Claude-Code-Skills|Claude-Code-Skills]] · [[4.1.11 - Claude-Code-Git-Worktrees|Claude-Code-Git-Worktrees]] · [[4.1.13 - Claude-Code-Long-Running-Agents|Claude-Code-Long-Running-Agents]]

## 🔴 Level 5 — Company-Level AI Engineering

**Goal.** Make Claude Code part of how Envnt designs and ships software, not just one developer's tool.

**What to learn**
- Claude Code + Spec Kit for spec-driven implementation.
- Claude Code + Superpowers for disciplined brainstorm → plan → execute.
- MCP servers as an integration layer (design tools, GitHub, DB, browser).
- Architecture review and a reusable architecture baseline.
- An internal prompt library and shared coding standards.

**What to practice**
- Drive one feature through Spec Kit phases with Claude Code.
- Use Superpowers brainstorming + writing-plans on one real initiative.
- Add one approved MCP server to the team toolkit and document it.

**Expected output**
- Documented spec → plan → implementation cycle.
- One reusable architecture baseline note.
- Updated [[4.1.17 - Claude-Code-Reference-Links|Reference-Links]] with what worked.

**Read next:** [[4.1.9 - Claude-Code-With-Spec-Kit|Claude-Code-With-Spec-Kit]] · [[4.1.10 - Claude-Code-With-Superpowers|Claude-Code-With-Superpowers]] · [[4.1.8 - Claude-Code-MCP|Claude-Code-MCP]] · [[4.1.14 - Claude-Code-Architecture-Review|Claude-Code-Architecture-Review]]

## 🔗 Related Notes

- [[4.1.0 - Claude-Code-Map|Claude-Code-Map]]
- [[4.5 - AI-Coding-Rules|AI-Coding-Rules]]
- [[4.6 - What-Is-Vibe-Coding|What-Is-Vibe-Coding]]
```

- [ ] **Step 2: Verify conventions** — standard verification steps (see header).

---

### Task 1.3: Create `4.1.3 - Claude-Code-Daily-Workflow.md`

**Files:**
- Create: `04-AI-Vibe-Coding/4.1 - Claude-Code/4.1.3 - Claude-Code-Daily-Workflow.md`

**Purpose:** The 10-step daily flow from the user spec. Includes a copy-paste checklist.

- [ ] **Step 1: Write the file**

Required structure:

```markdown
# 🔁 Claude Code — Daily Workflow

How an Envnt engineer uses Claude Code on real work, every day. This flow keeps AI-generated changes small, reviewable, and tested before they touch main.

## 🎯 Why This Flow Exists

- Stops Claude from making sweeping changes without context.
- Forces a plan before code so we catch bad assumptions cheaply.
- Keeps the human in the diff and in the build.

## 🪜 The 10-Step Flow

### 1. Read project / context docs

Open the repo's `README`, `CLAUDE.md`, and any architecture notes (e.g. [[4.6 - What-Is-Vibe-Coding|What-Is-Vibe-Coding]] or section [[4.5 - AI-Coding-Rules|AI-Coding-Rules]]). Skim recent commits.

### 2. Ask Claude to summarize understanding

Prompt: *"Summarise this repo's purpose, main modules, and how this feature fits in. Quote file paths."*
You verify the summary before continuing. If anything is wrong, correct it before any code is written.

### 3. Ask Claude to create a plan

Use planning mode (see [[4.1.4 - Claude-Code-Planning-Mode|Claude-Code-Planning-Mode]]). Plan must list: files to touch, sequence, tests to add, risks.

### 4. Review the plan

You read the plan line by line. Push back on:
- Out-of-scope edits.
- Unsupported assumptions.
- Missing tests.
- Files Claude shouldn't touch.

### 5. Allow implementation

Only after the plan is approved. Implementation should be incremental — small steps Claude can show you.

### 6. Review the diff

Read every changed line. Reject anything you didn't ask for. Reject anything you don't understand — ask Claude to explain or simplify.

### 7. Run build / tests

Don't trust "looks right". Run the actual build and the test suite locally.

### 8. Ask Claude to fix issues

If the build or tests fail, share the **exact** error output. Let Claude propose a fix. Loop back to step 6.

### 9. Update documentation

If the change adds or removes behaviour, update the relevant note in this vault and any in-repo docs (`README`, `CLAUDE.md`, ADRs). Ask Claude to draft, you edit.

### 10. Create PR summary

Ask Claude to draft a PR description: what changed, why, test evidence, screenshots if UI. You edit and post.

## ✅ Daily Checklist

- [ ] Read context docs.
- [ ] Got a verified summary from Claude.
- [ ] Got a written plan and reviewed it.
- [ ] Approved the plan before any code change.
- [ ] Reviewed every diff line.
- [ ] Ran build and tests locally.
- [ ] Updated docs for any behaviour change.
- [ ] PR description drafted by Claude, edited by me, posted.

## 🔗 Related Notes

- [[4.1.4 - Claude-Code-Planning-Mode|Claude-Code-Planning-Mode]]
- [[4.1.12 - Claude-Code-Code-Review-Workflow|Claude-Code-Code-Review-Workflow]]
- [[4.1.15 - Claude-Code-Best-Practices|Claude-Code-Best-Practices]]
- [[4.1.16 - Claude-Code-Common-Mistakes|Claude-Code-Common-Mistakes]]
- [[4.5 - AI-Coding-Rules|AI-Coding-Rules]]
```

- [ ] **Step 2: Verify conventions** — standard verification steps (see header).

---

### Task 1.4: Create `4.1.4 - Claude-Code-Planning-Mode.md`

**Files:**
- Create: `04-AI-Vibe-Coding/4.1 - Claude-Code/4.1.4 - Claude-Code-Planning-Mode.md`

**Purpose:** Define planning mode. Why we never start coding without it. Example prompt. Pre-implementation checklist.

- [ ] **Step 1: Write the file**

Required structure:

```markdown
# 🗺️ Claude Code — Planning Mode

A planning step where Claude writes the plan first and you review it **before** any file is changed. We use it on every non-trivial task.

## 🎯 What Planning Mode Is

Claude reads context, asks the questions it needs, and produces a written plan: files to touch, order of changes, tests, risks. No edits happen until you approve.

## 🤔 Why We Don't Start Coding Immediately

- Bad plans are cheaper to fix than bad commits.
- Forces Claude to admit gaps in its context (you'd rather hear them now).
- Catches out-of-scope edits before they pollute the diff.
- Aligns you and Claude on the **same** problem.

## ✅ When to Use It

Use planning mode for:
- Any change spanning more than one file.
- Any change touching shared code, public APIs, or infrastructure.
- Any refactor.
- Any new feature.

You can skip it only for:
- Single-line fixes you already understand.
- Pure formatting or doc-only edits where the diff is trivial.

## 📋 Example Planning Prompt

```text
Don't write any code yet. I want a plan first.

Goal: <one sentence>.
Constraints: <files we must not touch / patterns we must follow>.

In your plan, list:
1. Files you will create or modify (exact paths).
2. The order of changes and why.
3. New tests to add (with the behaviour each test pins down).
4. Risks or unknowns that could break the plan.
5. Anything outside scope you want to flag.
```

## ✅ Pre-Implementation Checklist

- [ ] Goal and constraints written down.
- [ ] Plan lists exact file paths.
- [ ] Plan lists the test additions.
- [ ] Risks and unknowns are explicit.
- [ ] No out-of-scope edits sneaked in.
- [ ] You said "yes" before any code change.

## 🚫 Common Pitfalls

- Approving a plan you didn't really read. → Read it line by line.
- Letting Claude "just start" because the task feels small. → Small tasks become big tasks.
- Plans that say "and similar changes elsewhere". → Force exact paths.

## 🔗 Related Notes

- [[4.1.3 - Claude-Code-Daily-Workflow|Claude-Code-Daily-Workflow]]
- [[4.1.15 - Claude-Code-Best-Practices|Claude-Code-Best-Practices]]
- [[4.1.16 - Claude-Code-Common-Mistakes|Claude-Code-Common-Mistakes]]
```

- [ ] **Step 2: Verify conventions** — standard verification steps (see header).

---

### Task 1.5: Create `4.1.15 - Claude-Code-Best-Practices.md`

**Files:**
- Create: `04-AI-Vibe-Coding/4.1 - Claude-Code/4.1.15 - Claude-Code-Best-Practices.md`

**Purpose:** Practical best practices, the 10 items from the user spec, each with a short paragraph.

- [ ] **Step 1: Write the file**

Required structure (the 10 H3 items must use exactly these titles in this order; each gets one short paragraph or one example):

```markdown
# 💎 Claude Code — Best Practices

Practical habits that keep AI-assisted work fast, safe, and reviewable. Use these on every task.

## 🧰 The Practices

### 1. Always Provide Context

Open the right files, point Claude at the relevant docs (e.g. [[4.5 - AI-Coding-Rules|AI-Coding-Rules]]), and quote the part of the codebase that matters. Claude is only as good as the context you give it.

### 2. Always Ask for a Plan First

Use [[4.1.4 - Claude-Code-Planning-Mode|Claude-Code-Planning-Mode]]. No plan, no edits.

### 3. Keep Tasks Small

If you can't describe the task in two sentences, split it. Big tasks produce big diffs you can't review properly.

### 4. Review Every Diff

Read every changed line. If you don't understand it, ask Claude to explain or simplify. Never accept code you can't defend in review.

### 5. Use Git Checkpoints

Commit after each green step. If a Claude action breaks something, you want to roll back one change, not a day.

### 6. Use Documentation as Context

Point Claude at this vault, the repo's `CLAUDE.md`, and any ADRs. Documented standards beat re-explained ones.

### 7. Avoid Changing Unrelated Files

If Claude offers "while I'm here" edits, decline. Out-of-scope changes belong in their own task with their own review.

### 8. Run Tests and Build

Run them locally before committing. "Looks right" is not a test.

### 9. Update Docs

If behaviour changed, update the note that describes it. Ask Claude to draft; you edit.

### 10. Never Paste Secrets

No API keys, no tokens, no production credentials in prompts. See [[4.1.2 - Claude-Code-Setup|Claude-Code-Setup]] for safer patterns.

## 🔗 Related Notes

- [[4.1.3 - Claude-Code-Daily-Workflow|Claude-Code-Daily-Workflow]]
- [[4.1.4 - Claude-Code-Planning-Mode|Claude-Code-Planning-Mode]]
- [[4.1.12 - Claude-Code-Code-Review-Workflow|Claude-Code-Code-Review-Workflow]]
- [[4.1.16 - Claude-Code-Common-Mistakes|Claude-Code-Common-Mistakes]]
- [[4.5 - AI-Coding-Rules|AI-Coding-Rules]]
```

- [ ] **Step 2: Verify conventions** — standard verification steps (see header).

---

### Task 1.6: Create `4.1.16 - Claude-Code-Common-Mistakes.md`

**Files:**
- Create: `04-AI-Vibe-Coding/4.1 - Claude-Code/4.1.16 - Claude-Code-Common-Mistakes.md`

**Purpose:** Common mistakes table per spec — exact 3-column format `| Mistake | Why It Is Bad | Correct Practice |`.

- [ ] **Step 1: Write the file**

Required structure:

```markdown
# 🚧 Claude Code — Common Mistakes

The mistakes that turn AI-assisted coding into AI-broken codebases. Each one has a cheap fix.

## 🛑 Mistakes and Fixes

| Mistake | Why It Is Bad | Correct Practice |
|---|---|---|
| Starting without context. | Claude guesses the codebase and produces plausible-but-wrong code. | Open the right files first; point Claude at the relevant note ([[4.5 - AI-Coding-Rules|AI-Coding-Rules]], CLAUDE.md). |
| Asking Claude to implement a huge feature in one shot. | Big diffs hide bugs and are unreviewable. | Split the work; use [[4.1.4 - Claude-Code-Planning-Mode|Planning-Mode]] to scope each step. |
| Not reviewing the code Claude wrote. | You inherit every bug Claude makes. | Read every line of every diff. Reject what you can't defend. |
| Not running tests / build. | "Looks right" hides broken behaviour. | Run the actual test suite and build before committing. |
| Ignoring the existing architecture. | Out-of-pattern code becomes the next refactor. | Reference [[4.1.14 - Claude-Code-Architecture-Review|Architecture-Review]] and the repo's existing patterns. |
| Allowing unrelated changes. | "While I'm here" edits balloon the diff and break review. | Decline out-of-scope edits; open a separate task if they matter. |
| Not updating docs. | Code and docs drift; the next reader is misled. | If behaviour changed, update the relevant note. Ask Claude to draft. |
| Blind copy-paste. | Code you didn't think about is code you can't maintain. | Read it, run it, simplify it before committing. |
| Using AI instead of understanding the solution. | You lose the ability to debug or extend the code. | Treat Claude as a pair, not an oracle. Ask "why" until you understand. |
| Pasting secrets into prompts. | Secrets land in logs, history, and providers. | Use env vars and config files; see [[4.1.2 - Claude-Code-Setup|Setup]] for safe patterns. |

## 🔗 Related Notes

- [[4.1.3 - Claude-Code-Daily-Workflow|Claude-Code-Daily-Workflow]]
- [[4.1.4 - Claude-Code-Planning-Mode|Claude-Code-Planning-Mode]]
- [[4.1.12 - Claude-Code-Code-Review-Workflow|Claude-Code-Code-Review-Workflow]]
- [[4.1.15 - Claude-Code-Best-Practices|Claude-Code-Best-Practices]]
```

- [ ] **Step 2: Verify conventions** — standard verification steps (see header).

---

### Task 1.7: Create `4.1.17 - Claude-Code-Reference-Links.md`

**Files:**
- Create: `04-AI-Vibe-Coding/4.1 - Claude-Code/4.1.17 - Claude-Code-Reference-Links.md`

**Purpose:** Every external link from the source notes, regrouped by topic. **Do not remove links.** Dedup obvious duplicates only. Each link gets a 1-line description from the source paragraph.

- [ ] **Step 1: Open and re-read source notes**

Read: `C:\Users\envnt\Desktop\RoadMap For Using Claude Code .txt`. Build the link inventory.

- [ ] **Step 2: Write the file**

Required structure (preserve every URL from the source; one-line description from the source paragraph):

```markdown
# 🔗 Claude Code — Reference Links

External videos, docs, and repos referenced across the Claude Code section. Sourced from the team's raw notes; descriptions are one-liners pulled from each item's summary.

## 🟢 Beginner Tutorials

- **Claude Code Beginner Tutorial — Getting Started** — install on Windows / macOS / Linux, connect to VS Code or Cursor, basics of slash commands and planning mode. [link](https://www.youtube.com/watch?v=kddjxKEeCuM)

## 🧰 Claude Code Basics

- **Customizing the Statusline** — turn the Claude Code terminal into a dashboard (token usage, model, git branch, project folder). [link](https://www.youtube.com/watch?v=fiZfVTsPy-w)
- **Tips From Day One** — proven tips after 6 months of daily Claude Code use; Opus / Sonnet / Haiku model selection, planning mode, thinking mode, skills, token saving. [link](https://www.youtube.com/watch?v=bL1PYhogwp0)
- **How to Use Claude Code 2.0** — comprehensive crash course on Claude Code 2.0 + Sonnet 4.5; setup through advanced features. [link](https://www.youtube.com/watch?v=50tzzaOvcO0)
- **How to Use Claude Code Web** — browser-based Claude Code with GitHub integration, automated branch creation, PR generation, code review. [link](https://www.youtube.com/watch?v=loUxWmcKOt4)
- **Claude Code + n8n** — convert n8n workflows into Next.js apps; expose n8n as MCP servers; real-time notifications when Claude Code finishes tasks.
  > TODO: URL not in source notes (section 2.3); confirm before publishing.
- **Claude Code + VPS** — run Claude Code on a remote VPS via SSH from the desktop client. [link](https://www.youtube.com/watch?v=HIaRu-_Gmno)
- **What is Claude Code (intros)** — three short intro videos. [link 1](https://www.youtube.com/watch?v=eMZmDH3T2bY) · [link 2](https://www.youtube.com/watch?v=H08HcWnvPDY) · [link 3](https://www.youtube.com/watch?v=F2_mn5GXPIg)

## 🤖 Subagents

- **Subagents and Background Agents** — built-in Explorer, Planning, Bash agents; custom specialised agents for coding, UI design, code review; wave-based parallel workflow. [link](https://www.youtube.com/watch?v=P60LqQg1RH8)
- **Subagents tutorial repo** — companion code for the tutorial above. [link](https://github.com/leonvanzyl/claude-code-subagents-tutorial)

## 🧠 Skills

- **Agent Skills (v1)** — what skills are vs MCP / custom commands; install from skills.sh; create your own with the Skill Creator. [link](https://www.youtube.com/watch?v=vIUJ4Hd7be0)
- **Agent Skills v2** — install from official marketplace; forked context for large skills; subagents in background mode; pre-processing commands; AB benchmark evals. [link](https://www.youtube.com/watch?v=epZy_NajGnA)
- **skills.sh** — public skill marketplace. [link](https://skills.sh/)
- **Anthropic Skills docs** — official documentation. [link](https://code.claude.com/docs/en/skills)
- **Anthropic Claude Code repo** — official source for the CLI. [link](https://github.com/anthropics/claude-code)
- **Anthropic plugins repo** — official plugins / skills. [link](https://github.com/anthropics/claude-plugins-official)

## 👥 Agent Teams

- **Agent Teams (Opus 4.6 experimental)** — multiple specialised agents working together: UX/UI designer, backend dev, technical architect, database expert, devil's advocate. Delegation mode, human-in-the-loop, peer-to-peer messaging. [link](https://www.youtube.com/watch?v=KCJsdQpcfic)
- **Anthropic Agent Teams docs** — official documentation. [link](https://code.claude.com/docs/en/agent-teams)

## 🌳 Git Worktrees

- **Git Worktrees with Claude Code** — independent project copies for parallel agents on the same project. [link](https://www.youtube.com/watch?v=6nFRJftouI0)

## 📐 Spec Kit

- **SpecKit Crash Course** — getting started with Spec Kit. [link](https://www.youtube.com/watch?v=8jtIXRyGMQU)
- **Spec Kit repo** — official GitHub project. [link](https://github.com/github/spec-kit)
- **uv installer** — Spec Kit's recommended Python tooling. [link](https://docs.astral.sh/uv/getting-started/installation/)

## ⏳ Long-Running Agents

- **Autonomous Coding Agent** — Claude website clone with 200+ features using long-running agents; auto-implement, test, commit, clear context; n8n + Telegram for progress notifications. [link](https://www.youtube.com/watch?v=YW09hhnVqNM)
- **Autonomous coding repo** — companion code. [link](https://github.com/leonvanzyl/autonomous-coding)
- **Anthropic — effective harnesses for long-running agents** — methodology behind autonomous workflows. [link](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents)

## 🔌 MCP

- **Meaning of MCP** — two short explainers. [link 1](https://www.youtube.com/watch?v=RDJBfYPvGso) · [link 2](https://www.youtube.com/watch?v=wbHCWzc71Sk)

## 🎨 UI / Design

- **Claude Code + Google Stitch** — set up the Stitch MCP server; generate designs from the terminal; pull a reusable design system; UI review subagent for design consistency. [link](https://www.youtube.com/watch?v=gfmbH7aU3TU)
- **Google Stitch** — free AI UI design tool from Google (Gemini-based). [link](https://stitch.withgoogle.com/)

## 🧱 Architecture Review

- **Architecture review and reusable baseline** — four reference videos collected by the team; the goal is a lightweight generic baseline packaged as a repeatable formula. [link 1](https://www.youtube.com/watch?v=P9LXcBEpD7w) · [link 2](https://www.youtube.com/watch?v=yt-GLqzthxY) · [link 3](https://www.youtube.com/watch?v=MXxFErrmIp0) · [link 4](https://www.youtube.com/watch?v=ksBrCmv9Bl4)

## 💸 Local / Cheaper Providers

- **Cheaper providers (ZAI / GLM 4.7)** — replace Sonnet/Opus with ZAI's GLM 4.7 via `settings.json`; keep subagents, MCP, custom commands. [link](https://www.youtube.com/watch?v=3uE33T0j1w8)
- **ZAI subscription** — provider link from the source. [link](https://z.ai/subscribe?ic=FAOW6XG5LH)
- **Free with Ollama** — local models like Qwen3-Coder, GPT-OSS, GLM 4.7 Flash via Ollama; offline coding with full Claude Code features. [link](https://www.youtube.com/watch?v=3x2q6-5XbQ8)
- **Ollama × Claude Code docs** — official integration guide. [link](https://docs.ollama.com/integrations/claude-code)

## 🔗 Related Notes

- [[4.1.0 - Claude-Code-Map|Claude-Code-Map]]
- [[4.1.1 - Claude-Code-Roadmap|Claude-Code-Roadmap]]
```

> **Note for the executor:** the 2.3 (Claude Code + n8n) entry has no URL in the source notes. Keep the `> TODO:` marker in the description until the user confirms the URL.

- [ ] **Step 3: Verify conventions**

Standard verification steps (see header). Plus:
- Manual check: every URL from `C:\Users\envnt\Desktop\RoadMap For Using Claude Code .txt` appears at least once in this file (or is explicitly marked TODO if missing in source).

---

### Task 1.8: Update `4.0 - AI-Vibe-Coding-Map.md`

**Files:**
- Modify: `04-AI-Vibe-Coding/4.0 - AI-Vibe-Coding-Map.md`

**Purpose:** Remove the `**Claude Code** — … _(notes coming)_.` placeholder bullet from `## 🗂️ Sub-Sections`. Insert a new `## 🤖 Claude Code` H2 above `## 💡 Principle`.

- [ ] **Step 1: Read the current map**

Run: `Read file_path="04-AI-Vibe-Coding/4.0 - AI-Vibe-Coding-Map.md"` — confirm the placeholder bullet still reads exactly:
```
- **Claude Code** — usage, configuration, hooks, agents, and workflows _(notes coming)_.
```

- [ ] **Step 2: Remove the placeholder bullet**

Edit, removing exactly that line. Leave the `Spec-Kit-Map`, `Superpowers`, and `Prompt Library` bullets untouched.

- [ ] **Step 3: Insert the new H2 section above `## 💡 Principle`**

Insert this block immediately above the existing `## 💡 Principle` heading:

```markdown
## 🤖 Claude Code

How we use Claude Code professionally at Envnt — setup, daily workflow, agents, skills, and review gates.

- [[4.1.0 - Claude-Code-Map|Claude-Code-Map]] — start here.
- [[4.1.1 - Claude-Code-Roadmap|Claude-Code-Roadmap]] — 5-level skill ladder.
- [[4.1.3 - Claude-Code-Daily-Workflow|Claude-Code-Daily-Workflow]] — the 10-step flow.
- [[4.1.9 - Claude-Code-With-Spec-Kit|Claude-Code-With-Spec-Kit]] — Spec Kit handoffs.
- [[4.1.10 - Claude-Code-With-Superpowers|Claude-Code-With-Superpowers]] — the brainstorm-to-implement workflow.
- [[4.1.12 - Claude-Code-Code-Review-Workflow|Claude-Code-Code-Review-Workflow]] — AI-assisted review gate.

```

> **Expected red links:** `4.1.9`, `4.1.10`, `4.1.12` will be red links in Obsidian until Wave 2 lands. Do not stub these in Wave 1.

- [ ] **Step 4: Verify**

Run: `Grep pattern="^## 🤖 Claude Code$" path="04-AI-Vibe-Coding/4.0 - AI-Vibe-Coding-Map.md" -n=true output_mode=content` — expect one match.
Run: `Grep pattern="notes coming" path="04-AI-Vibe-Coding/4.0 - AI-Vibe-Coding-Map.md" output_mode=content` — expect the line for **Superpowers** and **Prompt Library** but **no** Claude Code line.

---

### Task 1.9: Wave 1 commit

**Files:**
- Stage: 7 new files in `04-AI-Vibe-Coding/4.1 - Claude-Code/` plus `04-AI-Vibe-Coding/4.0 - AI-Vibe-Coding-Map.md`.

- [ ] **Step 1: Inspect the staged set**

```bash
git status -- "04-AI-Vibe-Coding/"
git diff -- "04-AI-Vibe-Coding/4.0 - AI-Vibe-Coding-Map.md"
```

Expected:
- 7 untracked files in `04-AI-Vibe-Coding/4.1 - Claude-Code/`.
- 1 modified file: `04-AI-Vibe-Coding/4.0 - AI-Vibe-Coding-Map.md`.

- [ ] **Step 2: Stage and commit**

```bash
git add "04-AI-Vibe-Coding/4.1 - Claude-Code/" "04-AI-Vibe-Coding/4.0 - AI-Vibe-Coding-Map.md"
```

Then commit with this message (HEREDOC form to preserve formatting):

```bash
git commit -m "$(cat <<'EOF'
docs(claude-code): wave 1 — MVP roadmap, daily workflow, best practices

Stand up 4.1 - Claude-Code/ with the seven highest-leverage files:
- 4.1.0 Map (navigation, by-level + by-role reading paths)
- 4.1.1 Roadmap (5-level skill ladder)
- 4.1.3 Daily-Workflow (10-step flow + checklist)
- 4.1.4 Planning-Mode (gates implementation)
- 4.1.15 Best-Practices (10 practices)
- 4.1.16 Common-Mistakes (3-column table)
- 4.1.17 Reference-Links (every link from raw notes, regrouped)

Update 4.0 map: remove the Claude Code _(notes coming)_ placeholder,
add a real ## Claude Code H2 with six entry-point links. Three of
those links (4.1.9, 4.1.10, 4.1.12) will be red in Obsidian until
wave 2 lands — expected.

Co-Authored-By: Claude Opus 4.7 (1M context) <noreply@anthropic.com>
EOF
)"
```

- [ ] **Step 3: Verify the commit**

```bash
git log -1 --stat
```

Expected: 8 files changed, ~600-900 insertions, 1 deletion (the placeholder bullet).

---

### Task 1.10: 🛑 Wave 1 user review gate

**STOP.** Tell the user wave 1 is committed and ready for review. Do **not** start Wave 2 until they explicitly approve.

Suggested message:

> Wave 1 committed as `<sha>`. 7 new files in `4.1 - Claude-Code/` plus the 4.0 map update. Three of the 4.0 links (`4.1.9`, `4.1.10`, `4.1.12`) will show as red in Obsidian until wave 2 — that's expected.
>
> Please review (Obsidian + `git diff HEAD~1`) and let me know:
> - Tone and depth feel right?
> - Wikilink format correct?
> - Anything to change before wave 2?

Wait for explicit "approved" / "go ahead" / "wave 2" before Task 2.1.

---

## Wave 2 — Remaining 11 files

After Wave 1 approval. Each task creates one file using the same pattern as Wave 1: write file → verify conventions. Final task commits all 11 in one commit.

---

### Task 2.1: Create `4.1.2 - Claude-Code-Setup.md`

**Files:**
- Create: `04-AI-Vibe-Coding/4.1 - Claude-Code/4.1.2 - Claude-Code-Setup.md`

**Purpose:** Setup concepts only. Mark exact commands as `> TODO:`. Sections required by user spec: purpose, install overview, basic config, editor connection, statusline idea, model/provider options, local model / Ollama concept, security notes, checklist.

- [ ] **Step 1: Write the file**

Required H2 sections (in this order): `## 🎯 Purpose` · `## 💻 Installation Overview` · `## ⚙️ Basic Configuration` · `## 🔌 Connecting With Your Editor` · `## 📊 Statusline Idea` · `## 🤖 Model and Provider Options` · `## 🏠 Local Model / Ollama Concept` · `## 🔒 Security Notes` · `## ✅ Setup Checklist` · `## 🔗 Related Notes`.

Content directives:
- **Installation Overview**: explain Claude Code runs as a CLI on Windows/macOS/Linux/WSL plus a VS Code extension and a web browser version. Do **not** print the install command. Add: `> TODO: confirm the exact install command for our supported OSes (Windows + macOS) before publishing.`
- **Basic Configuration**: explain Claude Code reads a `settings.json` and a per-project `CLAUDE.md`. Do not invent paths beyond that. `> TODO: paste the settings.json keys we standardise on (model, statusline, default tools).`
- **Editor Connection**: VS Code and Cursor are the supported editors at Envnt. Mention the desktop client. `> TODO: link to the internal "editor setup" runbook once written.`
- **Statusline Idea**: explain the statusline shows context token usage, current model, git branch, project folder. Useful for power users running multiple sessions. Reference: [link](https://www.youtube.com/watch?v=fiZfVTsPy-w). `> TODO: paste the team's standard statusline JSON.`
- **Model and Provider Options**: Anthropic models (Opus / Sonnet / Haiku) and how to switch with `/model`. Concept-level only.
- **Local / Ollama Concept**: explain you can run free local models via Ollama (Qwen3-Coder, GPT-OSS, GLM 4.7 Flash). Trade-off: cheaper / private; weaker than hosted Sonnet/Opus. `> TODO: confirm which local model the team has actually validated.`
- **Security Notes**: never paste secrets in prompts; never let Claude push to main without review; project `.env` files belong in `.gitignore`; review tool permissions before allowing them.
- **Setup Checklist**: 6-item checklist covering install, settings.json, editor connection, statusline, model selection, safety review.
- **Related Notes**: links to `4.1.0 Map`, `4.1.1 Roadmap`, `4.1.15 Best-Practices`, `4.5 AI-Coding-Rules`.

- [ ] **Step 2: Verify conventions** — standard verification steps (see header). Plus:
- `Grep pattern="^> TODO:" path="04-AI-Vibe-Coding/4.1 - Claude-Code/4.1.2 - Claude-Code-Setup.md" output_mode=count` — expect at least 5 TODO markers (per directives above).

---

### Task 2.2: Create `4.1.5 - Claude-Code-Subagents.md`

**Files:**
- Create: `04-AI-Vibe-Coding/4.1 - Claude-Code/4.1.5 - Claude-Code-Subagents.md`

**Purpose:** What subagents are, why useful, when to use. Concrete role examples. Wave-based workflow. Example team workflow.

- [ ] **Step 1: Write the file**

Required H2s: `## 🤔 What Subagents Are` · `## ✅ Why They Are Useful` · `## ⏰ When to Use Them` · `## 🧑‍🔧 Example Subagent Roles` · `## 🌊 The Wave-Based Workflow` · `## 🧪 Example Team Workflow` · `## 🚫 When Not to Use Them` · `## 🔗 Related Notes`.

Content directives:
- **What**: subagents are scoped Claude instances spawned by the main session for a specific task; they do their work in a child context and return a summary, keeping the main session lean.
- **Why useful**: protect main context window; parallelise independent tasks; keep concerns separated; reduce token cost of long tasks.
- **When to use**: 2+ independent tasks; long research/exploration; risky changes you want isolated.
- **Roles** — bullet list with one sentence each: Explorer agent (codebase recon), Planner agent (writes the plan, doesn't touch code), Backend agent (server/api work), Frontend agent (UI work), Reviewer agent (reads diffs, flags issues), UI reviewer agent (design / a11y / responsive).
- **Wave-based workflow**: lift wording from source note 1.3 — main session decomposes the task into waves; each wave dispatches several subagents in parallel; main session reads the summaries and dispatches the next wave; humans review at wave boundaries.
- **Example team workflow** (numbered): 1. Planner produces plan. 2. Wave A: Explorer + Backend + Frontend in parallel. 3. Reviewer reads diffs. 4. UI reviewer reads frontend output. 5. Main session integrates feedback. 6. Commit. 7. Repeat per task.
- **When not to use**: single small task; tasks that share state; tasks that depend on each other sequentially.
- **Related Notes**: 4.1.6 Skills, 4.1.7 Agent-Teams, 4.1.11 Git-Worktrees, 4.1.13 Long-Running-Agents, 4.1.0 Map.

- [ ] **Step 2: Verify conventions** — standard verification steps (see header).

---

### Task 2.3: Create `4.1.6 - Claude-Code-Skills.md`

**Files:**
- Create: `04-AI-Vibe-Coding/4.1 - Claude-Code/4.1.6 - Claude-Code-Skills.md`

**Purpose:** What skills are, comparison with prompts/MCP/subagents, when to write a skill, examples, creation checklist.

- [ ] **Step 1: Write the file**

Required H2s: `## 🤔 What Claude Code Skills Are` · `## 🔄 Skills vs Prompts vs MCP vs Subagents` · `## ⏰ When to Create a Skill` · `## 🧪 Example Skills` · `## ✅ Skill Creation Checklist` · `## 🔗 Related Notes`.

Content directives:
- **What**: a skill is a Markdown file with frontmatter that teaches Claude Code how to do a specific task. Loaded on demand. Can be installed from skills.sh or written locally.
- **Comparison table** (4 rows): Prompts (one-shot text instructions, lowest commitment) · Skills (reusable, versioned, shared across team) · MCP (external tool integration over a protocol) · Subagents (scoped Claude instances for parallel work). Columns: What it is · Best for · Lifetime · Sharing.
- **When**: a recurring task, a precise procedure with steps, or a workflow that needs to behave the same across team members.
- **Example skills**: Code review skill, Documentation skill, UI review skill, Architecture review skill — one bullet of "what it does" each.
- **Creation checklist**: 6-item list (clear name + description, one purpose only, list trigger conditions, written steps, examples, verify on a real task).
- **Related Notes**: 4.1.5 Subagents, 4.1.7 Agent-Teams, 4.1.8 MCP, 4.1.10 With-Superpowers, 4.1.0 Map. External link to skills.sh in body.

- [ ] **Step 2: Verify conventions** — standard verification steps (see header).

---

### Task 2.4: Create `4.1.7 - Claude-Code-Agent-Teams.md`

**Files:**
- Create: `04-AI-Vibe-Coding/4.1 - Claude-Code/4.1.7 - Claude-Code-Agent-Teams.md`

**Purpose:** Agent Teams (experimental, Opus 4.6+). Difference vs subagents. Example team. When (and when not) to use.

- [ ] **Step 1: Write the file**

Required H2s: `## 🤔 What Agent Teams Are` · `## 🔄 Agent Teams vs Subagents` · `## 👥 Example Company Agent Team` · `## ⏰ When to Use` · `## 🚫 When Not to Use` · `## 🔗 Related Notes`.

Content directives:
- **What**: experimental Claude Code feature (Opus 4.6+) where multiple specialised agents collaborate with delegation, peer-to-peer messaging, and human-in-the-loop. Configured in `settings.json`.
- **Comparison table** (Subagents vs Agent Teams): orchestration (parent-child vs peer), state (isolated vs shared messaging), human-in-the-loop (per-wave vs first-class), maturity (stable vs experimental), best for (parallel scoped work vs end-to-end product builds).
- **Example team** (six roles, one sentence each): Technical architect, Backend developer, Frontend developer, Database expert, Code reviewer, Devil's advocate.
- **When**: building an end-to-end feature that benefits from sustained collaboration; experimentation; demos.
- **When not**: a small or single-domain task; you need predictability; production-critical paths.
- **Related Notes**: 4.1.5 Subagents, 4.1.6 Skills, 4.1.0 Map.

> Add a single block-quote near the top: `> Agent Teams is experimental (Opus 4.6+). Treat its output like any other AI output — review every change.`

- [ ] **Step 2: Verify conventions** — standard verification steps (see header).

---

### Task 2.5: Create `4.1.8 - Claude-Code-MCP.md`

**Files:**
- Create: `04-AI-Vibe-Coding/4.1 - Claude-Code/4.1.8 - Claude-Code-MCP.md`

**Purpose:** MCP for Claude Code. Brief definition + Claude-specific patterns. Examples. Company rules. Security notes.

- [ ] **Step 1: Write the file**

Required H2s: `## 🤔 What MCP Is — In Simple Terms` · `## ✅ Why It's Useful With Claude Code` · `## 🧰 Example MCP Servers` · `## 🏢 Company Rules for MCP Use` · `## 🔒 Security Notes` · `## 🔗 Related Notes`.

Content directives:
- Top callout: `> MCP doesn't have a canonical section in this vault yet. This page covers MCP from the Claude Code perspective. When the canonical MCP section lands, it takes over the basics; this file stays focused on Claude Code integration patterns.`
- **What**: MCP (Model Context Protocol) is an open protocol that lets Claude Code talk to external tools — design tools, GitHub, databases, browsers, custom services — using a standard server interface.
- **Why useful**: extends Claude beyond the editor; reusable across projects; shared by the team once configured.
- **Examples**: Design tools (Google Stitch), GitHub, Database tools, Browser automation, Adobe XD prototype generation. One sentence per example.
- **Company rules**:
  - Approve every new MCP server in a team review before use on a real project.
  - Pin server versions; track updates.
  - No production credentials in MCP configs — use env vars.
  - Document each approved MCP in this file or a follow-up note.
  - `> TODO: link to the team's approved-MCP-server registry once it exists.`
- **Security**: MCP servers can read files, hit network endpoints, and execute commands. Treat their permissions as you would a CI service account.
- **Related Notes**: 4.1.6 Skills, 4.1.5 Subagents, 4.1.10 With-Superpowers, 4.3.0 Spec-Kit-Map, 4.1.0 Map.

- [ ] **Step 2: Verify conventions** — standard verification steps (see header).

---

### Task 2.6: Create `4.1.9 - Claude-Code-With-Spec-Kit.md`

**Files:**
- Create: `04-AI-Vibe-Coding/4.1 - Claude-Code/4.1.9 - Claude-Code-With-Spec-Kit.md`

**Purpose:** Cross-section file. Claude Code's role in the Spec Kit workflow. Top callout pointing to canonical Spec Kit section.

- [ ] **Step 1: Write the file**

Required H2s: `## 🎯 Purpose of This Note` · `## 🧩 Spec Kit's Role` · `## 🤖 Claude Code's Role` · `## 🔁 Recommended Workflow` · `## ✅ Per-Phase Checklist` · `## 🔗 Related Notes`.

Content directives:
- Top callout (block-quote, very first thing under H1): `> See [[4.3.0 - Spec-Kit-Map|Spec-Kit-Map]] for what Spec Kit is. This page only covers how Claude Code interacts with it.`
- **Spec Kit's role** (bullet list): `/speckit.constitution` → engineering rules, `/speckit.specify` → describe feature, `/speckit.clarify` → refine scope, `/speckit.plan` → architecture, `/speckit.tasks` → break into ordered tasks, `/speckit.implement <phase>` → implement per phase.
- **Claude Code's role** (bullet list): understand specs (by reading them, not summarising); implement tasks one by one; review the code (its own and human's); update related docs.
- **Recommended workflow** (numbered): 1. Run `/speckit.constitution`. 2. `/speckit.specify` then human review. 3. `/speckit.clarify` to fill gaps. 4. `/speckit.plan` then human review. 5. `/speckit.tasks`. 6. For each phase: `/clear` → `/speckit.implement <phase>` → review diff → run tests → commit. 7. After all phases: open PR via [[4.1.12 - Claude-Code-Code-Review-Workflow|Code-Review-Workflow]].
- **Per-phase checklist**: 6 items (cleared context, plan reviewed, tests written, diff reviewed, build/tests passing, docs updated).
- **Related Notes**: 4.3.0 Spec-Kit-Map, 4.3.1 AI-Frontend-Workflow, 4.1.4 Planning-Mode, 4.1.10 With-Superpowers, 4.1.0 Map.

- [ ] **Step 2: Verify conventions** — standard verification steps (see header).

---

### Task 2.7: Create `4.1.10 - Claude-Code-With-Superpowers.md`

**Files:**
- Create: `04-AI-Vibe-Coding/4.1 - Claude-Code/4.1.10 - Claude-Code-With-Superpowers.md`

**Purpose:** Cross-section file. Claude Code's role in the Superpowers workflow. Top callout pointing out that Superpowers section is not yet stood up.

- [ ] **Step 1: Write the file**

Required H2s: `## 🎯 Purpose of This Note` · `## 🧩 Superpowers' Role` · `## 🤖 Claude Code's Role` · `## 🔁 Recommended Workflow` · `## ✅ Phase Gates` · `## 🔗 Related Notes`.

Content directives:
- Top callout: `> Superpowers section is _(notes coming)_; this page covers the workflow we use today. When the canonical Superpowers section lands, this file pivots to integration-only content.`
- **Superpowers' role** (bullet list, one sentence each): brainstorming (turn ideas into specs), writing-plans (turn specs into bite-sized plans), executing-plans (run plans with checkpoints), receiving-code-review and requesting-code-review (review discipline).
- **Claude Code's role** (bullet list): implementation, refactoring, testing, documentation. Drives plan execution task-by-task.
- **Recommended workflow** (numbered): 1. Brainstorm with Superpowers — produce a spec. 2. Convert decisions into committed docs in this vault. 3. (Optional) drive Spec Kit via [[4.1.9 - Claude-Code-With-Spec-Kit|With-Spec-Kit]] for prescriptive specs. 4. Use Superpowers `writing-plans` to produce the plan. 5. Implement plan task-by-task with Claude Code. 6. Review and document. 7. Open PR via [[4.1.12 - Claude-Code-Code-Review-Workflow|Code-Review-Workflow]].
- **Phase gates** (6 items): brainstorm approved, spec committed, plan committed, tasks executed in order, every diff reviewed, docs updated.
- **Related Notes**: 4.1.9 With-Spec-Kit, 4.1.4 Planning-Mode, 4.1.12 Code-Review-Workflow, 4.1.0 Map.

- [ ] **Step 2: Verify conventions** — standard verification steps (see header).

---

### Task 2.8: Create `4.1.11 - Claude-Code-Git-Worktrees.md`

**Files:**
- Create: `04-AI-Vibe-Coding/4.1 - Claude-Code/4.1.11 - Claude-Code-Git-Worktrees.md`

**Purpose:** Git worktrees with Claude Code. Use cases. Safety rules. Mark exact commands as TODO unless universally stable.

- [ ] **Step 1: Write the file**

Required H2s: `## 🤔 What Git Worktrees Are` · `## ✅ Why They Help With Multiple Claude Code Agents` · `## 🧪 Use Cases` · `## ⚠️ Safety Rules` · `## 🛠️ Commands` · `## 🔗 Related Notes`.

Content directives:
- **What**: a git worktree is an additional working directory linked to the same repository, on a separate branch, with its own checkout. Multiple worktrees share the same `.git` directory.
- **Why useful**: lets you run separate Claude Code agents in parallel on the same project without lock conflicts; each agent has an isolated workspace.
- **Use cases** (bullet list, one sentence each): Parallel experiments (try two solutions, keep the winner) · Multiple feature attempts · Safe refactoring (parent branch stays clean) · Comparing solutions (review diffs side by side).
- **Safety rules** (bullet list):
  - Don't share artifacts (build output, `node_modules`) between worktrees that target different branches.
  - Push experimental worktree branches with names like `experiment/<topic>` so they're easy to clean up.
  - Delete the worktree before deleting the branch.
  - Don't run two Claude Code sessions on the **same** worktree at the same time.
- **Commands**: list the high-level commands (`git worktree add`, `git worktree list`, `git worktree remove`) at concept level. `> TODO: paste the team's standard worktree directory layout (e.g. ~/work/<repo>-<branch>/) before publishing.`
- **Related Notes**: 4.1.5 Subagents, 4.1.13 Long-Running-Agents, 4.1.0 Map.

- [ ] **Step 2: Verify conventions** — standard verification steps (see header).

---

### Task 2.9: Create `4.1.12 - Claude-Code-Code-Review-Workflow.md`

**Files:**
- Create: `04-AI-Vibe-Coding/4.1 - Claude-Code/4.1.12 - Claude-Code-Code-Review-Workflow.md`

**Purpose:** Professional AI-assisted code review workflow. Split table (Claude vs human). PR checklist. Example review prompt.

- [ ] **Step 1: Write the file**

Required H2s: `## 🎯 Purpose` · `## 🧑‍⚖️ What Claude Reviews vs What Humans Review` · `## 🔒 Security Review` · `## 🧱 Architecture Review` · `## ⚡ Performance Review` · `## 🧪 Testing Review` · `## 📚 Documentation Review` · `## ✅ PR Checklist` · `## 💬 Example Review Prompt` · `## 🔗 Related Notes`.

Content directives:
- **Split table** (Claude reviews / Humans review):
  - Style and lint compliance / Final approval and merge.
  - Obvious null-safety / type errors / Sensitive change in shared code.
  - Test coverage of changed lines / Architectural fit and trade-offs.
  - Inline doc / comment quality / Security risk for our specific threat model.
  - Code smell suggestions / Customer-facing impact.
- **Security review**: inputs validated, secrets not leaked, auth boundaries respected, dangerous patterns flagged.
- **Architecture review**: matches existing patterns, doesn't break module boundaries, doesn't leak responsibilities.
- **Performance review**: no obvious O(n²) on hot paths, caching where stated, no synchronous I/O in async paths.
- **Testing review**: unit tests for changed behaviour, integration test if cross-module, manual test plan if UI.
- **Documentation review**: behaviour docs updated, ADR added if architectural change, related notes updated.
- **PR checklist** (8 items, copy-pasteable).
- **Example review prompt** (code block):

```text
Review this PR. For each file:
1. Summarise what changed.
2. Flag anything risky (security, perf, correctness).
3. Flag anything out of scope.
4. List tests you would add.
5. Give one-line verdict: approve / request-changes / block.
Quote file paths and line numbers.
```

- **Related Notes**: 4.1.3 Daily-Workflow, 4.1.4 Planning-Mode, 4.1.14 Architecture-Review, 4.1.15 Best-Practices, 4.1.16 Common-Mistakes, 4.1.0 Map.

- [ ] **Step 2: Verify conventions** — standard verification steps (see header).

---

### Task 2.10: Create `4.1.13 - Claude-Code-Long-Running-Agents.md`

**Files:**
- Create: `04-AI-Vibe-Coding/4.1 - Claude-Code/4.1.13 - Claude-Code-Long-Running-Agents.md`

**Purpose:** Long-running agents. When to use (and when not). Breaking large tasks into smaller steps. Tests and checkpoints. Notifications. Risk checklist.

- [ ] **Step 1: Write the file**

Required H2s: `## 🤔 What Long-Running Agents Are` · `## ✅ When to Use` · `## 🚫 When Not to Use` · `## 🪜 Breaking Large Tasks Into Smaller Steps` · `## ✅ Why Tests and Checkpoints Matter` · `## 🔔 Notifications` · `## ⚠️ Risk Checklist` · `## 🔗 Related Notes`.

Content directives:
- **What**: Claude Code agents that run for hours, working through a backlog of tasks autonomously. Each task includes its own tests; the agent commits between tasks; context is cleared between tasks to stay under window limits. Source: Anthropic's "effective harnesses for long-running agents" methodology.
- **When to use**: large feature backlogs with clear acceptance criteria; mass refactors with strong test coverage; experiments where the cost of wrong output is contained.
- **When not to use**: tasks without tests; production-critical paths; security-sensitive code; tasks where you can't articulate "done".
- **Breaking tasks down**: each task should be small enough to (a) write a test for, (b) implement, (c) commit, (d) clear context — ideally < 30 minutes of agent work.
- **Tests and checkpoints**: tests are the contract that says "this task is done"; commits are the rollback points if a later task corrupts state.
- **Notifications**: it's worth wiring a notification (e.g. Telegram via n8n) so a human knows when the agent finishes a wave or gets stuck — long-running ≠ unattended.
- **Risk checklist** (8 items): tests defined, commit cadence per task, context cleared between tasks, branch isolated (worktree), no production credentials accessible, watchdog for stuck loops, notification on completion or failure, human review at every wave boundary.
- **Related Notes**: 4.1.5 Subagents, 4.1.11 Git-Worktrees, 4.1.17 Reference-Links (Anthropic harness link), 4.1.0 Map.

- [ ] **Step 2: Verify conventions** — standard verification steps (see header).

---

### Task 2.11: Create `4.1.14 - Claude-Code-Architecture-Review.md`

**Files:**
- Create: `04-AI-Vibe-Coding/4.1 - Claude-Code/4.1.14 - Claude-Code-Architecture-Review.md`

**Purpose:** How to use Claude Code for architecture review. Reusable architecture baseline. Repeatable formula.

- [ ] **Step 1: Write the file**

Required H2s: `## 🎯 Purpose` · `## 🔍 Reviewing an Existing Codebase` · `## 🧱 Creating a Reusable Architecture Baseline` · `## 📝 Documenting Architecture Decisions` · `## 🧪 Packaging the Company Architecture as a Repeatable Formula` · `## ✅ Architecture Review Checklist` · `## 🔗 Related Notes`.

Content directives:
- **Reviewing an existing codebase** (numbered): 1. Ask Claude to map the modules and their responsibilities. 2. Ask for boundary violations. 3. Ask for hidden coupling (shared state, implicit ordering). 4. Ask for the smallest change that improves the worst pain point.
- **Reusable baseline**: define a lightweight generic shape (e.g. layered architecture or hexagonal) that every greenfield project starts from. Document conventions, entry points, test setup. Source: notes section 7.
- **Documenting decisions**: ADRs (Architecture Decision Records) live in the repo; link them from the relevant note here. Each ADR: context, decision, consequences.
- **Repeatable formula**: package the baseline as a reusable agent/skill: when a new project starts, the agent generates the standard folders, configs, test setup, and CI scaffolding. The baseline is the "formula" we apply to every greenfield repo.
- **Checklist** (8 items): module map produced, boundaries clear, dependencies single-direction, tests at the boundary, ADR for each non-trivial decision, repeatable scaffolding referenced, security boundaries documented, performance hot-paths identified.
- **Related Notes**: 4.1.12 Code-Review-Workflow, 4.1.10 With-Superpowers, 4.1.5 Subagents, 4.1.0 Map. `> TODO: link to 02-Architecture section once it has notes.`

- [ ] **Step 2: Verify conventions** — standard verification steps (see header).

---

### Task 2.12: Wave 2 commit

**Files:**
- Stage: 11 new files in `04-AI-Vibe-Coding/4.1 - Claude-Code/`.

- [ ] **Step 1: Verify all 11 files exist**

Run: `Glob pattern="04-AI-Vibe-Coding/4.1 - Claude-Code/*.md"` — expect 18 files total (7 from wave 1 + 11 from wave 2).

- [ ] **Step 2: Run final wikilink and emoji checks**

```
Grep pattern='\[\[[^|]*\]\]' path="04-AI-Vibe-Coding/4.1 - Claude-Code/" -r
```
Expected: zero matches (all links must be alias form).

```
Grep pattern='^# ' path="04-AI-Vibe-Coding/4.1 - Claude-Code/" -r output_mode=content
```
Expected: 18 lines, each starting with `# ` followed by exactly one emoji + space + title.

- [ ] **Step 3: Stage and commit**

```bash
git add "04-AI-Vibe-Coding/4.1 - Claude-Code/"
```

Then commit:

```bash
git commit -m "$(cat <<'EOF'
docs(claude-code): wave 2 — setup, agents, integrations, review, architecture

Complete the 4.1 - Claude-Code/ section with the remaining 11 files:
- 4.1.2  Setup (concepts only; exact commands marked TODO)
- 4.1.5  Subagents (roles, wave-based workflow, team example)
- 4.1.6  Skills (vs prompts/MCP/subagents comparison)
- 4.1.7  Agent-Teams (experimental, Opus 4.6+)
- 4.1.8  MCP (Claude Code's view, until canonical section exists)
- 4.1.9  With-Spec-Kit (handoff, links to 4.3 Spec-Kit)
- 4.1.10 With-Superpowers (brainstorm-to-implement workflow)
- 4.1.11 Git-Worktrees (parallel agents, safety rules)
- 4.1.12 Code-Review-Workflow (Claude vs human split, PR checklist)
- 4.1.13 Long-Running-Agents (when-to / when-not-to, risk checklist)
- 4.1.14 Architecture-Review (reusable baseline, ADRs, formula)

All cross-section pointers in 4.1.8 / 4.1.9 / 4.1.10 use the
alias-form wikilinks established in wave 1. The three formerly-red
links from the 4.0 H2 (4.1.9, 4.1.10, 4.1.12) now resolve.

Co-Authored-By: Claude Opus 4.7 (1M context) <noreply@anthropic.com>
EOF
)"
```

- [ ] **Step 4: Verify the commit**

```bash
git log -1 --stat
```

Expected: 11 files changed, ~1500-2200 insertions.

- [ ] **Step 5: Print the final tree, summary, and follow-ups**

Tell the user:

```
04-AI-Vibe-Coding/
├── 4.0 - AI-Vibe-Coding-Map.md          (updated)
└── 4.1 - Claude-Code/                    (new, 18 files)
    ├── 4.1.0  - Claude-Code-Map.md
    ├── 4.1.1  - Claude-Code-Roadmap.md
    ├── 4.1.2  - Claude-Code-Setup.md
    ├── 4.1.3  - Claude-Code-Daily-Workflow.md
    ├── 4.1.4  - Claude-Code-Planning-Mode.md
    ├── 4.1.5  - Claude-Code-Subagents.md
    ├── 4.1.6  - Claude-Code-Skills.md
    ├── 4.1.7  - Claude-Code-Agent-Teams.md
    ├── 4.1.8  - Claude-Code-MCP.md
    ├── 4.1.9  - Claude-Code-With-Spec-Kit.md
    ├── 4.1.10 - Claude-Code-With-Superpowers.md
    ├── 4.1.11 - Claude-Code-Git-Worktrees.md
    ├── 4.1.12 - Claude-Code-Code-Review-Workflow.md
    ├── 4.1.13 - Claude-Code-Long-Running-Agents.md
    ├── 4.1.14 - Claude-Code-Architecture-Review.md
    ├── 4.1.15 - Claude-Code-Best-Practices.md
    ├── 4.1.16 - Claude-Code-Common-Mistakes.md
    └── 4.1.17 - Claude-Code-Reference-Links.md
```

Summary: 18 new files + 1 updated map. Two commits (wave 1, wave 2).

Skipped (out of scope per spec): no edits to 4.5 / 4.6 / 00-Start-Here / 02-Architecture / 03-Stack.

Suggested follow-ups (next session, separate plans):
- Stand up `4.2 - Superpowers/` so `4.1.10` callout can be retired.
- Create a canonical `4.X - MCP/` section so `4.1.8` can shed its top callout.
- Resolve every remaining `> TODO:` block (Setup commands, statusline JSON, MCP registry link, Architecture link to `02-Architecture`).
- Update the (planned) Prompt Library bullet in `4.0` once that section is real.

---

## Self-Review Notes (for the executing agent)

After Task 1.9 commit, before starting Task 1.10's review gate, run a quick consistency pass:

- [ ] All 7 wave-1 files use `# <emoji> <title>` H1.
- [ ] No bare wikilinks in any wave-1 file.
- [ ] `4.0 - AI-Vibe-Coding-Map.md` has `## 🤖 Claude Code` exactly once.
- [ ] `4.0 - AI-Vibe-Coding-Map.md` no longer contains the Claude Code `_(notes coming)_` line.

Same set of checks before Task 2.12 commit, applied to the full 18-file set.
