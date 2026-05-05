---
title: Inline YouTube Video Embeds in Claude Code Section — Design
date: 2026-05-05
status: approved
target: 04-AI-Vibe-Coding/4.1 - Claude-Code/
related-spec: docs/superpowers/specs/2026-05-05-claude-code-roadmap-design.md
---

# Inline YouTube Video Embeds in Claude Code Section — Design

## Summary

Add inline rich YouTube embeds to topical files in `04-AI-Vibe-Coding/4.1 - Claude-Code/` so each video sits next to the prose it demonstrates. The plain-text reference index at `4.1.17 - Claude-Code-Reference-Links.md` stays unchanged.

## Context & Motivation

- The 18-file Claude Code section was built in earlier work (commits `f4cdd48`, `a34b65d`, `c27cebb`). Video URLs live as plain `[link](url)` Markdown links in the central reference file.
- The user wants topical files to render rich embedded YouTube cards (channel info, thumbnail, Subscribe button, Watch on YouTube) at the point where each topic is discussed.
- Obsidian renders YouTube iframes natively when the image-embed syntax is used: `![alt](https://www.youtube.com/watch?v=ID)`.

## Goals

- Place each video from the team's raw notes (`C:\Users\envnt\Desktop\RoadMap For Using Claude Code .txt`) inside the topical file that covers its subject, in the H2 section the video most directly demonstrates.
- Use Obsidian-native embed syntax — no plugin dependency.
- Preserve `4.1.17 - Claude-Code-Reference-Links.md` exactly as-is so it remains a flat plain-text URL catalogue.

## Non-Goals

- No edits to `4.1.17`. Plain links stay there as the catalogue view.
- No video embeds in `4.1.0 Map`, `4.1.3 Daily-Workflow`, `4.1.4 Planning-Mode`, `4.1.10 With-Superpowers`, `4.1.12 Code-Review-Workflow`, `4.1.16 Common-Mistakes`.
- Not embedding the 2.3 *Claude Code + n8n* video — no URL in source notes; the existing TODO marker in `4.1.17` stays.
- No captions, "Watch:" labels, or wrapper headers around embeds.
- No new sections (`## Watch`, `## Videos`) — embeds go inside the existing H2 sections.
- No GitHub repo previews, doc-link cards, or other inline media. Only YouTube embeds.

## Decisions

| # | Decision | Outcome |
|---|---|---|
| Q1 | Scope of embeds | Topical files only. Each video goes inline next to the prose it demonstrates. |
| Q2 | Section placement | Inline alongside the relevant section. Video sits at the **bottom of its H2 section**, after all prose and bullets, before any sub-headers or the next H2. |
| Q3 | `4.1.17` disposition | Keep as a flat plain-text URL index. No changes. |

## Architecture

### Embed Syntax

```markdown
![Video Title](https://www.youtube.com/watch?v=VIDEO_ID)
```

Leading `!` triggers Obsidian's iframe rendering for known video domains. Alt text inside `[...]` is metadata only — Obsidian shows YouTube's own thumbnail and channel info — but each embed includes an alt-text title that matches the title used in `4.1.17` for cross-reference clarity.

### Layout Within a Section

```markdown
## 🌊 The Wave-Based Workflow

The main session decomposes the task into waves of independent subtasks. Each wave dispatches several subagents in parallel...

- The main session decomposes the task into waves of independent subtasks.
- Each wave dispatches several subagents in parallel.
- The main session reads the summaries and dispatches the next wave.
- Humans review at wave boundaries.

![Subagents and Background Agents](https://www.youtube.com/watch?v=P60LqQg1RH8)
```

Blank line before and after the embed group. Multiple videos in the same section stack consecutively without blank lines between them.

## Per-File Mapping

| File | Section | Video(s) — Title (YouTube ID) |
|---|---|---|
| `4.1.1 Roadmap` | `## 🟢 Level 1 — Foundation` | *How to Use Claude Code 2.0* (`50tzzaOvcO0`); *What is Claude Code* (`eMZmDH3T2bY`); *What is Claude Code* (`H08HcWnvPDY`); *What is Claude Code* (`F2_mn5GXPIg`) |
| `4.1.2 Setup` | `## 💻 Installation Overview` | *Claude Code Beginner Tutorial — Getting Started* (`kddjxKEeCuM`) |
| `4.1.2 Setup` | `## 🔌 Connecting With Your Editor` | *Claude Code Web* (`loUxWmcKOt4`); *Claude Code + VPS* (`HIaRu-_Gmno`) |
| `4.1.2 Setup` | `## 📊 Statusline Idea` | *Customizing the Statusline* (`fiZfVTsPy-w`) |
| `4.1.2 Setup` | `## 🤖 Model and Provider Options` | *Cheaper providers (ZAI / GLM 4.7)* (`3uE33T0j1w8`) |
| `4.1.2 Setup` | `## 🏠 Local Model / Ollama Concept` | *Free with Ollama* (`3x2q6-5XbQ8`) |
| `4.1.5 Subagents` | `## 🌊 The Wave-Based Workflow` | *Subagents and Background Agents* (`P60LqQg1RH8`) |
| `4.1.6 Skills` | `## 🤔 What Claude Code Skills Are` | *Agent Skills (v1)* (`vIUJ4Hd7be0`); *Agent Skills v2* (`epZy_NajGnA`) |
| `4.1.7 Agent-Teams` | `## 🤔 What Agent Teams Are` | *Agent Teams (Opus 4.6 experimental)* (`KCJsdQpcfic`) |
| `4.1.8 MCP` | `## 🤔 What MCP Is — In Simple Terms` | *Meaning of MCP* (`RDJBfYPvGso`); *Meaning of MCP* (`wbHCWzc71Sk`) |
| `4.1.8 MCP` | `## 🧰 Example MCP Servers` | *Claude Code + Google Stitch* (`gfmbH7aU3TU`) |
| `4.1.9 With-Spec-Kit` | `## 🧩 Spec Kit's Role` | *SpecKit Crash Course* (`8jtIXRyGMQU`) |
| `4.1.11 Git-Worktrees` | `## 🤔 What Git Worktrees Are` | *Git Worktrees with Claude Code* (`6nFRJftouI0`) |
| `4.1.13 Long-Running-Agents` | `## 🤔 What Long-Running Agents Are` | *Autonomous Coding Agent* (`YW09hhnVqNM`) |
| `4.1.14 Architecture-Review` | `## 🔍 Reviewing an Existing Codebase` | Architecture video 1 (`P9LXcBEpD7w`); Architecture video 2 (`yt-GLqzthxY`); Architecture video 3 (`MXxFErrmIp0`); Architecture video 4 (`ksBrCmv9Bl4`) |
| `4.1.15 Best-Practices` | `## 🧰 The Practices` | *Tips From Day One* (`bL1PYhogwp0`) |

**Total:** 11 files modified, 25 video embeds added.

Per-file embed counts: `4.1.1` = 4 · `4.1.2` = 6 · `4.1.5` = 1 · `4.1.6` = 2 · `4.1.7` = 1 · `4.1.8` = 3 · `4.1.9` = 1 · `4.1.11` = 1 · `4.1.13` = 1 · `4.1.14` = 4 · `4.1.15` = 1.

## Conventions

- Image-embed syntax (`![title](url)`) is the only supported form. No `<iframe>` HTML; no link-preview plugins; no auto-card-link plugin syntax.
- Watch URLs (`https://www.youtube.com/watch?v=ID`), not embed URLs. Obsidian handles the conversion.
- Alt text matches the video title used in `4.1.17`. The four un-titled architecture videos use the placeholder titles "Architecture video 1" through "Architecture video 4" since the source notes give only URLs.
- One blank line before the first embed in a group; one blank line after the last; embeds within a group stack on consecutive lines.
- Embed group goes at the **bottom** of its H2 section, after all prose, lists, sub-headers, and tables that already exist in that section.

## Risks & Mitigations

| Risk | Mitigation |
|---|---|
| Iframes only render in Obsidian reading view, not in GitHub web view or external Markdown viewers | Vault is Obsidian-first; accepted. Source mode shows the markdown literal. |
| `4.1.2 Setup` will have 6 video embeds; `4.1.14` will have 4 stacked in one section | Page weight is real but manageable. YouTube iframes lazy-load. |
| YouTube serves third-party JS / cookies via iframes | Acceptable for an engineering vault; called out in non-goals as a deliberate trade-off. |
| If Obsidian ever deprecates the `![](youtube-url)` syntax | Single regex replacement fixes all embeds at once. |
| The four architecture videos in source notes have no titles | Use placeholder titles ("Architecture video 1"…) and add a `> TODO:` near them noting the team should provide proper titles before publishing externally. |

## Acceptance Criteria

- [ ] All 25 embeds added at the file/section pairs in the per-file mapping above.
- [ ] Every embed uses the `![title](https://www.youtube.com/watch?v=ID)` form (leading `!`).
- [ ] Verification grep across the 11 topical files only:
   `Grep pattern="^!\\[.*\\]\\(https://www\\.youtube\\.com" path="04-AI-Vibe-Coding/4.1 - Claude-Code/" output_mode=count`
   — total count should equal 25 (sum of per-file counts above).
- [ ] `4.1.17 - Claude-Code-Reference-Links.md` byte-identical to its prior committed state (no edits).
- [ ] No new H2 sections added in any file.
- [ ] Existing prose, bullets, tables, and `## 🔗 Related Notes` sections in each file untouched.
- [ ] `4.1.14` Architecture-Review gets a `> TODO:` note in the Reviewing an Existing Codebase section flagging the four placeholder video titles.
- [ ] Single commit covering all 11 file edits, with a clear message about the embed addition.

## Next Step

Invoke `superpowers:writing-plans` to produce the implementation plan. Auto mode is active; user has approved the design directly during brainstorming.
