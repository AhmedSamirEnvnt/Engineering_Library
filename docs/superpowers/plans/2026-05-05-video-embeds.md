# Inline YouTube Video Embeds Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add 25 inline rich YouTube video embeds across 11 topical files in `04-AI-Vibe-Coding/4.1 - Claude-Code/`, placing each embed at the bottom of the H2 section it most directly demonstrates.

**Architecture:** Pure Markdown edits in an Obsidian vault. Each embed uses Obsidian's image-embed syntax with a YouTube watch URL, which Obsidian renders as a rich iframe card. No code, no plugins, no settings changes. One commit covers all edits.

**Tech Stack:** Markdown · Obsidian's native YouTube iframe rendering (`![title](watch-url)`) · git for version control · Grep for verification.

**Reference docs:**
- Spec: `docs/superpowers/specs/2026-05-05-video-embeds-design.md`
- Source raw notes (URL inventory): `C:\Users\envnt\Desktop\RoadMap For Using Claude Code .txt`

**Out of scope (do NOT touch):**
- `4.0 - AI-Vibe-Coding-Map.md`
- `4.1.0 - Claude-Code-Map.md`
- `4.1.3 - Claude-Code-Daily-Workflow.md`
- `4.1.4 - Claude-Code-Planning-Mode.md`
- `4.1.10 - Claude-Code-With-Superpowers.md`
- `4.1.12 - Claude-Code-Code-Review-Workflow.md`
- `4.1.16 - Claude-Code-Common-Mistakes.md`
- `4.1.17 - Claude-Code-Reference-Links.md` ← **MUST stay byte-identical to current committed state.**
- Any file in `00-Start-Here/`, `02-Architecture/`, `03-Stack/`, or `05-Learning-Paths/`.

---

## Hard rules

1. **Embed syntax (the only supported form):**
   ```markdown
   ![Video Title](https://www.youtube.com/watch?v=VIDEO_ID)
   ```
   Leading `!`. Watch URL (not embed URL). Title text inside `[...]` provided per task.

2. **Placement rule:** Each embed group goes at the **bottom** of its target H2 section — after all prose, bullets, tables, code blocks, and any sub-content already present in that section. The next thing after the embed group is either the next `## ` H2 heading or the end of file. Insert with a blank line **before** the embed group and a blank line **after** (before whatever follows).

3. **Multi-embed groups stack on consecutive lines** with NO blank lines between them. Only one blank line above the first embed and one below the last.

4. **No new H2 sections.** Do not add `## Watch`, `## Videos`, etc. The embeds live inside the existing H2 sections defined by the section-name in each task.

5. **No edits outside the embed insertion** — leave existing prose, bullets, tables, and `## 🔗 Related Notes` sections untouched.

6. **Do NOT commit per task.** All 11 file edits go into one consolidated commit at the end (Task 12).

## Standard Edit pattern (use for every task)

For each target section in each task:

1. `Read` the file to locate:
   - The H2 section heading you're targeting (e.g. `## 🌊 The Wave-Based Workflow`).
   - The line that immediately follows that section — typically the **next H2 heading** in the file (e.g. `## 🧪 Example Team Workflow`). For a section that's the last embed-bearing section before `## 🔗 Related Notes`, the line that follows is the Related Notes heading.

2. Use the `Edit` tool to insert the embed group right before that following line. The `old_string` should be:
   ```
   <last existing line of the target section, often a blank line followed by the next H2>
   ```
   The `new_string` should be the same with the embed group inserted before the next H2:
   ```
   <last existing line>
   <blank line>
   ![Title 1](url1)
   ![Title 2](url2)
   <blank line>
   <next H2 heading>
   ```

3. **If the target section is the very last H2 in the file** (rare — only when `## 🔗 Related Notes` is the very last and there's nothing after), insert at end of file.

4. Repeat for each target section in the task.

## Standard verification steps (every task references these)

After all edits in a task:

```
# 1. Confirm the expected embed count for this file.
Grep pattern="^!\[.*\]\(https://www\.youtube\.com" path="<file>" output_mode=count
# Expected: matches the count given in the task.

# 2. Confirm no existing H2 was duplicated, broken, or removed.
Grep pattern="^## " path="<file>" output_mode=count
# Expected: same count as before this task.

# 3. Confirm wikilinks still alias-form everywhere.
Grep pattern='\[\[[^|\]]*\]\]' path="<file>" output_mode=count
# Expected: 0 (no bare wikilinks).
```

If any check fails: fix inline before reporting DONE.

---

## Task 1: Add 4 embeds to `4.1.1 - Claude-Code-Roadmap.md`

**Files:**
- Modify: `04-AI-Vibe-Coding/4.1 - Claude-Code/4.1.1 - Claude-Code-Roadmap.md`

**Target section:** `## 🟢 Level 1 — Foundation` (the next H2 after it is `## 🔵 Level 2 — Professional Daily Usage`).

- [ ] **Step 1: Read the file** to confirm the current end-of-section state for Level 1.

- [ ] **Step 2: Insert this embed group** at the bottom of the `## 🟢 Level 1 — Foundation` section, right before `## 🔵 Level 2 — Professional Daily Usage`. Surround with one blank line above and one below.

```
![How to Use Claude Code 2.0](https://www.youtube.com/watch?v=50tzzaOvcO0)
![What is Claude Code (intro 1)](https://www.youtube.com/watch?v=eMZmDH3T2bY)
![What is Claude Code (intro 2)](https://www.youtube.com/watch?v=H08HcWnvPDY)
![What is Claude Code (intro 3)](https://www.youtube.com/watch?v=F2_mn5GXPIg)
```

- [ ] **Step 3: Verify**

Standard verification — embed count expected to be **4** for this file.

---

## Task 2: Add 6 embeds to `4.1.2 - Claude-Code-Setup.md`

**Files:**
- Modify: `04-AI-Vibe-Coding/4.1 - Claude-Code/4.1.2 - Claude-Code-Setup.md`

**Five target sections** (in order they appear in the file):

| Target H2 | Next H2 after it | Embeds to insert |
|---|---|---|
| `## 💻 Installation Overview` | `## ⚙️ Basic Configuration` | `![Claude Code Beginner Tutorial — Getting Started](https://www.youtube.com/watch?v=kddjxKEeCuM)` |
| `## 🔌 Connecting With Your Editor` | `## 📊 Statusline Idea` | `![Claude Code Web](https://www.youtube.com/watch?v=loUxWmcKOt4)`<br>`![Claude Code + VPS](https://www.youtube.com/watch?v=HIaRu-_Gmno)` |
| `## 📊 Statusline Idea` | `## 🤖 Model and Provider Options` | `![Customizing the Statusline](https://www.youtube.com/watch?v=fiZfVTsPy-w)` |
| `## 🤖 Model and Provider Options` | `## 🏠 Local Model / Ollama Concept` | `![Cheaper providers (ZAI / GLM 4.7)](https://www.youtube.com/watch?v=3uE33T0j1w8)` |
| `## 🏠 Local Model / Ollama Concept` | `## 🔒 Security Notes` | `![Free with Ollama](https://www.youtube.com/watch?v=3x2q6-5XbQ8)` |

- [ ] **Step 1: Read the file** end-to-end to identify all five insertion points.

- [ ] **Step 2: Edit each insertion point in turn.** Five `Edit` tool calls, one per row in the table above. Each insertion is a blank line + the embed line(s) + a blank line, placed right before the "Next H2 after it" heading.

- [ ] **Step 3: Verify**

Standard verification — embed count expected to be **6** for this file.

---

## Task 3: Add 1 embed to `4.1.5 - Claude-Code-Subagents.md`

**Files:**
- Modify: `04-AI-Vibe-Coding/4.1 - Claude-Code/4.1.5 - Claude-Code-Subagents.md`

**Target section:** `## 🌊 The Wave-Based Workflow` (next H2 after it is `## 🧪 Example Team Workflow`).

- [ ] **Step 1: Read the file** to locate the section boundary.

- [ ] **Step 2: Insert this embed** at the bottom of the Wave-Based Workflow section, right before `## 🧪 Example Team Workflow`. Blank line above and below.

```
![Subagents and Background Agents](https://www.youtube.com/watch?v=P60LqQg1RH8)
```

- [ ] **Step 3: Verify**

Standard verification — embed count expected to be **1** for this file.

---

## Task 4: Add 2 embeds to `4.1.6 - Claude-Code-Skills.md`

**Files:**
- Modify: `04-AI-Vibe-Coding/4.1 - Claude-Code/4.1.6 - Claude-Code-Skills.md`

**Target section:** `## 🤔 What Claude Code Skills Are` (next H2 after it is `## 🔄 Skills vs Prompts vs MCP vs Subagents`).

- [ ] **Step 1: Read the file**.

- [ ] **Step 2: Insert this embed group** at the bottom of the What Claude Code Skills Are section, right before the next H2.

```
![Agent Skills (v1)](https://www.youtube.com/watch?v=vIUJ4Hd7be0)
![Agent Skills v2](https://www.youtube.com/watch?v=epZy_NajGnA)
```

- [ ] **Step 3: Verify**

Standard verification — embed count expected to be **2** for this file.

---

## Task 5: Add 1 embed to `4.1.7 - Claude-Code-Agent-Teams.md`

**Files:**
- Modify: `04-AI-Vibe-Coding/4.1 - Claude-Code/4.1.7 - Claude-Code-Agent-Teams.md`

**Target section:** `## 🤔 What Agent Teams Are` (next H2 after it is `## 🔄 Agent Teams vs Subagents`).

- [ ] **Step 1: Read the file**.

- [ ] **Step 2: Insert this embed** at the bottom of the What Agent Teams Are section, right before the next H2.

```
![Agent Teams (Opus 4.6 experimental)](https://www.youtube.com/watch?v=KCJsdQpcfic)
```

- [ ] **Step 3: Verify**

Standard verification — embed count expected to be **1** for this file.

---

## Task 6: Add 3 embeds to `4.1.8 - Claude-Code-MCP.md`

**Files:**
- Modify: `04-AI-Vibe-Coding/4.1 - Claude-Code/4.1.8 - Claude-Code-MCP.md`

**Two target sections:**

| Target H2 | Next H2 after it | Embeds to insert |
|---|---|---|
| `## 🤔 What MCP Is — In Simple Terms` | `## ✅ Why It's Useful With Claude Code` | `![Meaning of MCP (1)](https://www.youtube.com/watch?v=RDJBfYPvGso)`<br>`![Meaning of MCP (2)](https://www.youtube.com/watch?v=wbHCWzc71Sk)` |
| `## 🧰 Example MCP Servers` | `## 🏢 Company Rules for MCP Use` | `![Claude Code + Google Stitch](https://www.youtube.com/watch?v=gfmbH7aU3TU)` |

- [ ] **Step 1: Read the file**.

- [ ] **Step 2: Edit each insertion point.** Two `Edit` tool calls.

- [ ] **Step 3: Verify**

Standard verification — embed count expected to be **3** for this file.

---

## Task 7: Add 1 embed to `4.1.9 - Claude-Code-With-Spec-Kit.md`

**Files:**
- Modify: `04-AI-Vibe-Coding/4.1 - Claude-Code/4.1.9 - Claude-Code-With-Spec-Kit.md`

**Target section:** `## 🧩 Spec Kit's Role` (next H2 after it is `## 🤖 Claude Code's Role`).

- [ ] **Step 1: Read the file**.

- [ ] **Step 2: Insert this embed** at the bottom of the Spec Kit's Role section, right before the next H2.

```
![SpecKit Crash Course](https://www.youtube.com/watch?v=8jtIXRyGMQU)
```

- [ ] **Step 3: Verify**

Standard verification — embed count expected to be **1** for this file.

---

## Task 8: Add 1 embed to `4.1.11 - Claude-Code-Git-Worktrees.md`

**Files:**
- Modify: `04-AI-Vibe-Coding/4.1 - Claude-Code/4.1.11 - Claude-Code-Git-Worktrees.md`

**Target section:** `## 🤔 What Git Worktrees Are` (next H2 after it is `## ✅ Why They Help With Multiple Claude Code Agents`).

- [ ] **Step 1: Read the file**.

- [ ] **Step 2: Insert this embed** at the bottom of the What Git Worktrees Are section, right before the next H2.

```
![Git Worktrees with Claude Code](https://www.youtube.com/watch?v=6nFRJftouI0)
```

- [ ] **Step 3: Verify**

Standard verification — embed count expected to be **1** for this file.

---

## Task 9: Add 1 embed to `4.1.13 - Claude-Code-Long-Running-Agents.md`

**Files:**
- Modify: `04-AI-Vibe-Coding/4.1 - Claude-Code/4.1.13 - Claude-Code-Long-Running-Agents.md`

**Target section:** `## 🤔 What Long-Running Agents Are` (next H2 after it is `## ✅ When to Use`).

- [ ] **Step 1: Read the file**.

- [ ] **Step 2: Insert this embed** at the bottom of the What Long-Running Agents Are section, right before the next H2.

```
![Autonomous Coding Agent](https://www.youtube.com/watch?v=YW09hhnVqNM)
```

- [ ] **Step 3: Verify**

Standard verification — embed count expected to be **1** for this file.

---

## Task 10: Add 4 embeds + TODO to `4.1.14 - Claude-Code-Architecture-Review.md`

**Files:**
- Modify: `04-AI-Vibe-Coding/4.1 - Claude-Code/4.1.14 - Claude-Code-Architecture-Review.md`

**Target section:** `## 🔍 Reviewing an Existing Codebase` (next H2 after it is `## 🧱 Creating a Reusable Architecture Baseline`).

The four architecture videos in the source notes have no titles. Use placeholder titles "Architecture video 1" through "Architecture video 4" and add a `> TODO:` block-quote noting the placeholders.

- [ ] **Step 1: Read the file**.

- [ ] **Step 2: Insert this group** at the bottom of the Reviewing an Existing Codebase section, right before the next H2:

```
![Architecture video 1](https://www.youtube.com/watch?v=P9LXcBEpD7w)
![Architecture video 2](https://www.youtube.com/watch?v=yt-GLqzthxY)
![Architecture video 3](https://www.youtube.com/watch?v=MXxFErrmIp0)
![Architecture video 4](https://www.youtube.com/watch?v=ksBrCmv9Bl4)

> TODO: source notes did not include titles for these four architecture videos. Replace the placeholder titles with the real video titles before publishing externally.
```

The `> TODO:` block-quote sits **after** the four embed lines, before the blank line that precedes the next H2. So the resulting layout is: blank line → 4 embeds → blank line → TODO → blank line → next H2.

- [ ] **Step 3: Verify**

Standard verification — embed count expected to be **4** for this file.

Plus:

```
Grep pattern="^> TODO:" path="04-AI-Vibe-Coding/4.1 - Claude-Code/4.1.14 - Claude-Code-Architecture-Review.md" output_mode=count
```
Expected: count goes from 1 (the existing TODO about the 02-Architecture link) to **2**.

---

## Task 11: Add 1 embed to `4.1.15 - Claude-Code-Best-Practices.md`

**Files:**
- Modify: `04-AI-Vibe-Coding/4.1 - Claude-Code/4.1.15 - Claude-Code-Best-Practices.md`

**Target section:** `## 🧰 The Practices` (next H2 after it is `## 🔗 Related Notes`).

The Practices section contains 10 H3 numbered items (`### 1.` through `### 10.`). The embed group goes at the **bottom** of the H2 section — after H3 #10 ("Never Paste Secrets"), right before `## 🔗 Related Notes`.

- [ ] **Step 1: Read the file**.

- [ ] **Step 2: Insert this embed** at the bottom of The Practices section, right before `## 🔗 Related Notes`.

```
![Tips From Day One](https://www.youtube.com/watch?v=bL1PYhogwp0)
```

- [ ] **Step 3: Verify**

Standard verification — embed count expected to be **1** for this file.

---

## Task 12: Final verification + commit

**Files:**
- Stage: 11 modified files in `04-AI-Vibe-Coding/4.1 - Claude-Code/`.

- [ ] **Step 1: Run cross-file count check**

```
Grep pattern="^!\[.*\]\(https://www\.youtube\.com" path="04-AI-Vibe-Coding/4.1 - Claude-Code/" output_mode=count
```

Expected total across the section: **25** matches.

Per-file breakdown (sum to 25):
- `4.1.1 Roadmap` — 4
- `4.1.2 Setup` — 6
- `4.1.5 Subagents` — 1
- `4.1.6 Skills` — 2
- `4.1.7 Agent-Teams` — 1
- `4.1.8 MCP` — 3
- `4.1.9 With-Spec-Kit` — 1
- `4.1.11 Git-Worktrees` — 1
- `4.1.13 Long-Running-Agents` — 1
- `4.1.14 Architecture-Review` — 4
- `4.1.15 Best-Practices` — 1

- [ ] **Step 2: Confirm `4.1.17` is byte-identical to the prior committed version**

```bash
git diff -- "04-AI-Vibe-Coding/4.1 - Claude-Code/4.1.17 - Claude-Code-Reference-Links.md"
```

Expected: empty output (no diff). If the file shows changes, revert it before committing.

- [ ] **Step 3: Confirm no other unintended files were touched**

```bash
git status --short -- "04-AI-Vibe-Coding/"
```

Expected: only the 11 files in the per-file breakdown above show as `M`. The `4.0` map and `4.1.17` should not show up.

- [ ] **Step 4: Confirm wikilinks still alias-form across the section**

```
Grep pattern='\[\[[^|\]]*\]\]' path="04-AI-Vibe-Coding/4.1 - Claude-Code/" output_mode=count
```

Expected: 0.

- [ ] **Step 5: Stage and commit**

```bash
git add "04-AI-Vibe-Coding/4.1 - Claude-Code/"
```

Then:

```bash
git commit -m "$(cat <<'EOF'
docs(claude-code): inline youtube embeds in topical sections

Add 25 rich Obsidian YouTube embeds across 11 topical files,
placed at the bottom of each video's most relevant H2 section:

- 4.1.1  Roadmap (4 embeds in Level 1 Foundation)
- 4.1.2  Setup (6 embeds across 5 sections)
- 4.1.5  Subagents (1 in Wave-Based Workflow)
- 4.1.6  Skills (2 in What Claude Code Skills Are)
- 4.1.7  Agent-Teams (1 in What Agent Teams Are)
- 4.1.8  MCP (3 across 2 sections)
- 4.1.9  With-Spec-Kit (1 in Spec Kit's Role)
- 4.1.11 Git-Worktrees (1 in What Git Worktrees Are)
- 4.1.13 Long-Running-Agents (1 in What Long-Running Agents Are)
- 4.1.14 Architecture-Review (4 in Reviewing an Existing Codebase)
- 4.1.15 Best-Practices (1 in The Practices)

Architecture-Review's 4 videos have placeholder titles; a new TODO
flags this until real titles are sourced.

4.1.17 Reference-Links stays byte-identical as the plain-text URL index.

Co-Authored-By: Claude Opus 4.7 (1M context) <noreply@anthropic.com>
EOF
)"
```

- [ ] **Step 6: Verify the commit**

```bash
git log -1 --stat | head -20
```

Expected: 11 files changed, ~75 insertions (3-line blocks per embed group + the TODO line in 4.1.14).

- [ ] **Step 7: Print final summary**

Print to user: commit SHA, the per-file count breakdown, and a reminder that the 4 architecture video titles in 4.1.14 are placeholders awaiting source.

---

## Self-Review Notes (for the executing agent)

Before Task 12 commits, run these once across the section:

- [ ] All 11 files have new embed lines (and only those files).
- [ ] No file has duplicate embed lines (a sign of a re-run gone wrong).
- [ ] Existing prose, bullets, tables, H2/H3 headings, and Related Notes sections are unchanged in every modified file.
- [ ] `4.1.17` truly has no diff.
- [ ] The new TODO in `4.1.14` is correctly placed inside the Reviewing an Existing Codebase section (between the embeds and the next H2), not at the top of file or end of file.
