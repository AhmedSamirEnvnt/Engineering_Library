---
title: Claude Code Roadmap — Vault Section Design
date: 2026-05-05
status: approved
target: 04-AI-Vibe-Coding/4.1 - Claude-Code/
related-source: C:\Users\envnt\Desktop\RoadMap For Using Claude Code .txt
---

# Claude Code Roadmap — Vault Section Design

## Summary

Stand up a complete `04-AI-Vibe-Coding/4.1 - Claude-Code/` section in the Envnt Engineering Library: 18 markdown files organised into a 5-level skill ladder (Foundation → Daily Usage → Team Usage → Advanced Agentic Coding → Company-Level AI Engineering), plus an update to the parent map at `4.0 - AI-Vibe-Coding-Map.md`.

The section converts a raw notes file (`RoadMap For Using Claude Code .txt`, mostly a video index with paragraph summaries) into professional, practical, internal company documentation suited for new developers, seniors, tech leads, and AI-assisted developers.

## Context & Motivation

- The Envnt Engineering Library currently lists Claude Code as a planned sub-section of `04-AI-Vibe-Coding` with a `_(notes coming)_` placeholder.
- The team has accumulated raw video notes and topic ideas that need to be turned into reviewable, scannable internal docs.
- Existing vault conventions (numbering, emoji discipline, wikilink alias form, simple professional English) must be respected so the new section feels native to the library, not bolted on.
- Spec Kit is already documented at `4.3 - Spec-Kit/`. Superpowers and MCP do not yet have homes. The Claude Code section should integrate with these without duplicating their canonical content.

## Goals

- Produce 18 polished markdown files inside `4.1 - Claude-Code/` covering setup, daily workflow, planning mode, subagents, skills, agent teams, MCP, Spec Kit and Superpowers integrations, Git worktrees, code review, long-running agents, architecture review, best practices, common mistakes, and reference links.
- Update `4.0 - AI-Vibe-Coding-Map.md` with a real `## Claude Code` H2 section (replacing the current placeholder bullet) so navigation lands.
- Match the established vault conventions exactly so the section integrates with Obsidian graph view, backlinks, and reading order.
- Make the documentation usable by real engineers on real work — not academic, not theoretical.

## Non-Goals

- **Not** creating or renaming a Superpowers section. `4.1.10 - Claude-Code-With-Superpowers` will reference Superpowers as `_(notes coming)_` until that section is stood up separately.
- **Not** promoting MCP into its own top-level section. `4.1.8 - Claude-Code-MCP` is the de-facto MCP doc until that decision is made elsewhere.
- **Not** editing `4.5 - AI-Coding-Rules` or `4.6 - What-Is-Vibe-Coding` (they have uncommitted user changes — out of scope).
- **Not** touching `00-Start-Here/`, `02-Architecture/`, or `03-Stack/`.
- **Not** fabricating CLI commands, repo URLs, CI links, or provider settings the user hasn't confirmed. Anything otherwise invented goes to a `> TODO:` block-quote.

## Decisions

These were locked in brainstorming Q&A before the design was written:

| # | Decision | Outcome |
|---|---|---|
| Q1 | Numbering & folder placement | Follow vault convention. Place Claude Code at `4.1`. Folder = `4.1 - Claude-Code/`, files = `4.1.0 - Claude-Code-Map.md` … `4.1.17 - Claude-Code-Reference-Links.md`. |
| Q2 | Scope of first pass | Full 18-file coverage at company-doc quality, but staged in two waves. Wave 1 = 7 MVP files + map update; user reviews; Wave 2 = remaining 11. No permanent stubs. |
| Q3 | Cross-section overlap (Spec-Kit, Superpowers, MCP) | "Claude Code's role" companion pages. Tool basics live in their canonical section (`4.3 - Spec-Kit/`); integration patterns and handoffs live under `4.1`. Each cross-section file gets a top callout pointing to the canonical home. |
| Q4 | Spec doc location | `docs/superpowers/specs/2026-05-05-claude-code-roadmap-design.md` (this file). Outside the vault hierarchy — process artefact, not company knowledge. |

## Architecture

### File Tree

```
04-AI-Vibe-Coding/
├── 4.0 - AI-Vibe-Coding-Map.md          (UPDATED)
└── 4.1 - Claude-Code/                    (NEW)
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

### Reading Order

The 5-level skill ladder from the user's spec maps to file groupings:

- **Level 1 — Foundation:** `4.1.2` Setup, `4.1.4` Planning-Mode, `4.1.15` Best-Practices.
- **Level 2 — Daily Usage:** `4.1.3` Daily-Workflow, `4.1.4` Planning-Mode, `4.1.12` Code-Review-Workflow.
- **Level 3 — Team Usage:** `4.1.3` Daily-Workflow, `4.1.12` Code-Review-Workflow, `4.1.16` Common-Mistakes.
- **Level 4 — Advanced Agentic Coding:** `4.1.5` Subagents, `4.1.6` Skills, `4.1.7` Agent-Teams, `4.1.11` Git-Worktrees, `4.1.13` Long-Running-Agents.
- **Level 5 — Company-Level AI Engineering:** `4.1.8` MCP, `4.1.9` With-Spec-Kit, `4.1.10` With-Superpowers, `4.1.14` Architecture-Review.

`4.1.1 - Claude-Code-Roadmap` is the index of this ladder. `4.1.0 - Claude-Code-Map` is the navigation page (links to all 17 siblings, plus role-based reading paths for Beginner / Senior / Tech-Lead / AI-assisted).

`4.1.17 - Claude-Code-Reference-Links` is a pure index of every external link from the source notes, regrouped by topic.

## Wave Plan

### Wave 1 — MVP, full quality

Single PR containing 7 files plus the map update:

1. `4.1.0 - Claude-Code-Map`
2. `4.1.1 - Claude-Code-Roadmap`
3. `4.1.3 - Claude-Code-Daily-Workflow`
4. `4.1.4 - Claude-Code-Planning-Mode`
5. `4.1.15 - Claude-Code-Best-Practices`
6. `4.1.16 - Claude-Code-Common-Mistakes`
7. `4.1.17 - Claude-Code-Reference-Links`
8. `4.0 - AI-Vibe-Coding-Map.md` (updated)

**Gate:** user reviews wave 1 in Obsidian and via `git diff`. Feedback gets baked into wave 2 conventions.

### Wave 2 — Remaining 11

Single PR containing the rest:

- `4.1.2 - Claude-Code-Setup`
- `4.1.5 - Claude-Code-Subagents`
- `4.1.6 - Claude-Code-Skills`
- `4.1.7 - Claude-Code-Agent-Teams`
- `4.1.8 - Claude-Code-MCP`
- `4.1.9 - Claude-Code-With-Spec-Kit`
- `4.1.10 - Claude-Code-With-Superpowers`
- `4.1.11 - Claude-Code-Git-Worktrees`
- `4.1.12 - Claude-Code-Code-Review-Workflow`
- `4.1.13 - Claude-Code-Long-Running-Agents`
- `4.1.14 - Claude-Code-Architecture-Review`

No permanent stubs — every file in wave 2 is full quality.

## Conventions

### Numbering

- Files inside `4.1 - Claude-Code/` use `4.1.<n> - <Name>.md`.
- Map gets `.0` suffix.
- No zero-padding; numbers go up to `4.1.17`.

### Wikilinks

- Alias form **always**: `[[4.1.X - Name|Display-Name]]`.
- No bare `[[Name]]` shortcuts. Display text is human-readable; path is canonical.

### Emoji discipline (per memory rule)

- One emoji on the H1 line.
- Optionally one emoji per H2.
- **No emojis** on H3, H4, bullets, table cells, or body text.

### Note shape (per `00-Start-Here/03-Contribution-Rules.md`)

Every note answers — sometimes implicitly:

- **What is it?**
- **Why do we use it?**
- **When should we use it?**
- **How do we apply it in our company?**
- **What are common mistakes?**

### Standard sections

- H1 with one emoji.
- 1–2 sentence intro paragraph.
- Body in H2 sections; bullets, tables, and checklists where they add clarity.
- `## Related Notes` at the bottom with cross-section wikilinks.

### TODO markers

- Format: `> TODO: <what's missing and why>` as a markdown block-quote.
- Used wherever I would otherwise be inventing details (exact CLI install command, statusline JSON, ZAI/Ollama API setup, the team's specific repos, CI URLs, exact MCP server commands, etc.).
- Concentrated in `4.1.2 - Claude-Code-Setup`, `4.1.8 - Claude-Code-MCP`, and `4.1.11 - Claude-Code-Git-Worktrees`.

### Tone

- Simple professional English. Short paragraphs.
- No academic preambles. Each file gets to the point in the first paragraph.
- Tables and checklists preferred over long prose lists.

## Per-File Content Notes

Only deviations and clarifications beyond the user's spec.

| File | Note |
|---|---|
| `4.1.0` Map | Two reading paths: by level (mirrors Roadmap) and by role (Beginner / Senior / Tech-Lead / AI-assisted developer). Links to all 17 siblings. |
| `4.1.1` Roadmap | The 5-level ladder. Each level lists Goal · What to learn · What to practice · Expected output · Recommended next file. Single scannable page. |
| `4.1.2` Setup | Concepts only (CLI install, editor connection, statusline purpose, model/provider switching, local-model option, security notes). Exact commands marked as `> TODO:`. |
| `4.1.3` Daily-Workflow | The 10-step flow from the user spec, presented with a per-step checklist at the bottom. |
| `4.1.4` Planning-Mode | What it is, when to use, why we don't start coding, an example planning prompt, pre-implementation checklist. |
| `4.1.5` Subagents | Concrete role examples (Explorer / Planner / Backend / Frontend / Reviewer / UI-reviewer). Wave-based workflow from source note 1.3. Built-in vs custom distinction. |
| `4.1.6` Skills | Comparison table: Skills vs Prompts vs MCP vs Subagents (when each fits). Examples + creation checklist. |
| `4.1.7` Agent-Teams | Tagged as "experimental, Opus 4.6+" per source note 1.8. Comparison row: Agent Teams vs Subagents. |
| `4.1.8` MCP | **Cross-section file (per Q3-B).** Defines MCP briefly; covers Claude Code-specific patterns. Examples list (design tools, GitHub, DB, browser, Adobe XD prototype) + company rules + security notes. Will link out to a future canonical MCP section once one exists. |
| `4.1.9` With-Spec-Kit | **Cross-section file.** Top callout: `> See [[4.3.0 - Spec-Kit-Map\|Spec-Kit-Map]] for what Spec Kit is.` Body covers only the handoff: which Spec Kit phase Claude Code drives, prompts to use, when to `/clear`, review gates. |
| `4.1.10` With-Superpowers | **Cross-section file.** Top callout: `> Superpowers section is _(notes coming)_; this page covers the workflow we use today.` Brainstorm → spec → plan → implement → review flow. Stable: only the callout changes when Superpowers gets its own folder. |
| `4.1.11` Git-Worktrees | Use cases (parallel experiments, multiple feature attempts, safe refactoring, comparing solutions) + safety rules. Exact commands `> TODO:` unless stable across all platforms. |
| `4.1.12` Code-Review-Workflow | What Claude reviews vs what humans review (split table). Security / architecture / performance / testing / docs reviews. PR checklist + an example review prompt. |
| `4.1.13` Long-Running-Agents | When-to-use vs when-not-to. Anthropic harness link from source note 6.1. Risk checklist. Notifications mentioned as concept. |
| `4.1.14` Architecture-Review | Reusable architecture baseline framing from source note 7. Architecture review checklist. Will link to a planned `02-Architecture` section. |
| `4.1.15` Best-Practices | The 10 items from user spec, each with one short paragraph or example. |
| `4.1.16` Common-Mistakes | Strict 3-column table: `\| Mistake \| Why It Is Bad \| Correct Practice \|`. |
| `4.1.17` Reference-Links | Every link from the source notes preserved (user's "do not remove" rule). Regrouped under the 12 categories from the user spec (Beginner / Basics / Subagents / Skills / Agent Teams / Worktrees / Spec Kit / Long-running / MCP / UI-design / Architecture / Local-cheaper). Obvious duplicates removed; each link gets a 1-line description from the source paragraph. |

## Cross-link Strategy

- Each `4.1.X` file has a `## Related Notes` section linking to closely related siblings — not all 17.
- The Map (`4.1.0`) is the only place that links to all 17 siblings.
- Cross-section pointers always use the alias form: `[[4.3.0 - Spec-Kit-Map|Spec-Kit-Map]]`, `[[4.5 - AI-Coding-Rules|AI-Coding-Rules]]`, `[[4.6 - What-Is-Vibe-Coding|What-Is-Vibe-Coding]]`.
- Inbound link from the parent: `4.0 - AI-Vibe-Coding-Map.md` gets a new `## Claude Code` H2 (see below).

## Map Update — `4.0 - AI-Vibe-Coding-Map.md`

### Current state

```markdown
## 🗂️ Sub-Sections

- [[4.3.0 - Spec-Kit-Map|Spec-Kit-Map]] — how we write specifications that drive AI implementation.
- **Claude Code** — usage, configuration, hooks, agents, and workflows _(notes coming)_.
- **Superpowers** — skills and workflows that extend our AI coding agents _(notes coming)_.
- **Prompt Library** — reusable, reviewed prompts for common engineering tasks _(notes coming)_.
```

### Target state

1. Remove the `**Claude Code** — … _(notes coming)_.` placeholder bullet from `## 🗂️ Sub-Sections`.
2. Insert a new `## 🤖 Claude Code` H2 section above `## 💡 Principle` with the 6 entry-point links the user specified, mapped to the new numbering:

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

The `4.6` and `4.5` links and the existing `## 💡 Principle` paragraph stay untouched. Superpowers and Prompt-Library bullets in `## 🗂️ Sub-Sections` stay untouched.

## Risks & Mitigations

| Risk | Mitigation |
|---|---|
| Source notes are thin in places (Long-running Agents, Architecture Review, MCP) | Mark gaps with `> TODO:` block-quotes; lean on the user-spec'd file outline for structure; never invent commands or specifics. |
| 18 files (~3000 lines total) cause review fatigue | Wave plan: 7 MVP files in wave 1, user review gate, then wave 2. |
| Wikilink rot if file naming changes later | Alias form (`[[path|Display]]`) means displayed text stays stable; only path edits needed if files move. |
| Map drift between `4.0` and `4.1.0` | `4.0` lists 6 entry points only (per user spec). `4.1.0` is the full 17-file index. Single source of truth per scope. |
| Cross-section duplication of Spec-Kit / Superpowers / MCP content | "Claude Code's role" pattern (Q3-B): canonical content stays in the partner section; `4.1.X` files only document handoffs and integration patterns. Top callout in each cross-section file points to the canonical home. |
| Obsidian overwriting committed config files (e.g. `.obsidian/graph.json`) during this work | Out of scope for this design; addressed earlier in the session. |

## Source Notes Inventory

All link extraction will pull from `C:\Users\envnt\Desktop\RoadMap For Using Claude Code .txt`. Mapping from source-note section to target file:

| Source section | Target file(s) |
|---|---|
| 1.1 Getting Started | `4.1.2` Setup, `4.1.17` Reference-Links (Beginner) |
| 1.2 Customizing the Statusline | `4.1.2` Setup, `4.1.17` (Basics) |
| 1.3 Subagents | `4.1.5` Subagents, `4.1.17` (Subagents) |
| 1.4 Cheaper Providers (ZAI / GLM) | `4.1.2` Setup, `4.1.17` (Local-cheaper) |
| 1.5 Ollama (free local) | `4.1.2` Setup, `4.1.17` (Local-cheaper) |
| 1.6 Tips From Day One | `4.1.15` Best-Practices, `4.1.17` (Basics) |
| 1.7 Agent Skills | `4.1.6` Skills, `4.1.17` (Skills) |
| 1.8 Agent Teams | `4.1.7` Agent-Teams, `4.1.17` (Agent Teams) |
| 2.1 Agent Skills v2 | `4.1.6` Skills, `4.1.17` (Skills) |
| 2.2 Git Worktrees | `4.1.11` Git-Worktrees, `4.1.17` (Worktrees) |
| 2.3 Claude Code + n8n | `4.1.17` (Basics) — cross-tool, not core |
| 2.4 Claude Code + VPS | `4.1.2` Setup, `4.1.17` (Basics) |
| 3.1 Claude Code + Google Stitch | `4.1.8` MCP, `4.1.17` (UI/design) |
| 4.1 How to Use Claude Code 2.0 | `4.1.1` Roadmap, `4.1.17` (Basics) |
| 4.2 Claude Code Web | `4.1.2` Setup, `4.1.17` (Basics) |
| 5.1 SpecKit Crash Course | `4.1.9` With-Spec-Kit, `4.1.17` (Spec Kit) |
| 6.1 Autonomous Coding Agent | `4.1.13` Long-Running-Agents, `4.1.17` (Long-running) |
| 7 Architecture Review | `4.1.14` Architecture-Review, `4.1.17` (Architecture) |
| 9.1 Meaning of MCP | `4.1.8` MCP, `4.1.17` (MCP) |
| 9.2 What is Claude Code | `4.1.1` Roadmap, `4.1.17` (Basics) |

## Acceptance Criteria

For wave 1:

- [ ] All 7 MVP files created at `4.1 - Claude-Code/4.1.X - <Name>.md` paths.
- [ ] `4.0 - AI-Vibe-Coding-Map.md` updated with the new `## Claude Code` H2 and the placeholder bullet removed.
- [ ] No file overwrites existing non-empty content elsewhere.
- [ ] Every wikilink uses the alias form.
- [ ] Emoji rule respected on every file.
- [ ] Each file answers What / Why / When / How / Common Mistakes (implicit or explicit).
- [ ] No fabricated CLI commands; gaps marked with `> TODO:`.
- [ ] Single PR with a descriptive commit message.
- [ ] User reviews wave 1 before wave 2 begins.

For wave 2:

- [ ] All 11 remaining files created at full quality.
- [ ] Cross-section callouts (`4.1.8`, `4.1.9`, `4.1.10`) point to canonical homes correctly.
- [ ] All sibling cross-links resolve in Obsidian (no red links).
- [ ] Reference-Links file (`4.1.17`) preserves every link from the source notes; obvious duplicates removed.

## Next Step

After user approval of this spec, invoke the `superpowers:writing-plans` skill to produce a detailed, step-by-step implementation plan covering both waves.
