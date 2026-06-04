# React Native English & Udemy Courses Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add English Video Courses and Udemy Courses sections to `5.1.2 - React-Native-Resources.md`.

**Architecture:** A single-file edit. Update the page intro to mention the new course options, then insert two new H2 sections (`🎬 English Video Courses`, `💳 Udemy Courses`) immediately before the existing `🧩 Optional — TypeScript Refresher` section. One English course is embedded; the rest are markdown links. No other files change.

**Tech Stack:** Markdown, Obsidian. Verification is convention compliance (one emoji per H1/H2, embed form `![Title](url)`, markdown links).

**Conventions:**
- Exactly one emoji per H1/H2 heading; no emoji on bullets or body.
- Video embed form: `![Title](https://www.youtube.com/watch?v=...)`.
- Non-embedded resources are standard markdown links `[Text](url)`.

**Spec:** `docs/superpowers/specs/2026-06-04-react-native-english-udemy-courses-design.md`

---

### Task 1: Update the page intro line

**Files:**
- Modify: `05-Learning-Paths/5.1 - React-Native/5.1.2 - React-Native-Resources.md`

- [ ] **Step 1: Read the file** to confirm current content.

- [ ] **Step 2: Replace the intro sentence (line 3)**

Find this exact line:

```markdown
Authoritative reference docs and supporting material for the [[5.1.1 - React-Native-Roadmap|React-Native-Roadmap]]. The Arabic video courses live in the roadmap itself; this page holds the English references every React Native developer needs, plus the BaseProject pointer.
```

Replace it with:

```markdown
Authoritative reference docs and supporting material for the [[5.1.1 - React-Native-Roadmap|React-Native-Roadmap]]. The Arabic video courses live in the roadmap itself; this page holds the English reference docs, English and Udemy course options, and the BaseProject pointer.
```

- [ ] **Step 3: Commit**

```bash
git add "05-Learning-Paths/5.1 - React-Native/5.1.2 - React-Native-Resources.md"
git commit -m "docs(learning-paths): note course options in resources intro"
```

---

### Task 2: Insert the English Video Courses and Udemy Courses sections

**Files:**
- Modify: `05-Learning-Paths/5.1 - React-Native/5.1.2 - React-Native-Resources.md`

- [ ] **Step 1: Insert two new sections before the Optional TypeScript section**

Find this exact block (the start of the Optional section):

```markdown
## 🧩 Optional — TypeScript Refresher
```

Insert the following content immediately BEFORE that line (so the two new H2 sections come first, then a blank line, then the unchanged `## 🧩 Optional — TypeScript Refresher` heading):

```markdown
## 🎬 English Video Courses

Free English courses for engineers who prefer English over the Arabic spine in the roadmap. Note: most modern English courses teach Expo and Expo Router, while the BaseProject uses bare React Native CLI with React Navigation — use them to learn concepts, but expect setup and navigation to differ from the team's project.

![React Native Course for Beginners 2026 — JavaScript Mastery](https://www.youtube.com/watch?v=f8Z9JyB2EIE)

- [React Native Full Course 2025 — PedroTech](https://www.youtube.com/watch?v=J50gwzwLvAk) — fast, project-driven, four-hour run-through.
- [React Native for Dummies 2026 — Code with Beto](https://www.youtube.com/watch?v=BUXnASp_WyQ) — gentle beginner crash course.

## 💳 Udemy Courses

Paid, structured courses for engineers who want a guided end-to-end path.

- [React Native – The Practical Guide — Maximilian Schwarzmüller](https://www.udemy.com/course/react-native-the-practical-guide/) — broad and production-focused; covers React Navigation and both CLI and Expo. Best single paid starting point. (paid)
- [The Complete React Native + Hooks Course — Stephen Grider](https://www.udemy.com/course/the-complete-react-native-and-redux-course/) — strongest for absolute beginners who want the "why". (paid)

```

- [ ] **Step 2: Verify convention compliance**

Confirm: the file now has, in order, `## 🎬 English Video Courses`, then `## 💳 Udemy Courses`, then `## 🧩 Optional — TypeScript Refresher`, then `## 🔗 Related Notes`. Each H2 has exactly one emoji. The English section has exactly one `![...](...)` embed; PedroTech, Code with Beto, and both Udemy entries are plain `[text](url)` markdown links (NOT embeds). No emoji on any bullet or body text.

- [ ] **Step 3: Commit**

```bash
git add "05-Learning-Paths/5.1 - React-Native/5.1.2 - React-Native-Resources.md"
git commit -m "docs(learning-paths): add English and Udemy courses to resources"
```

---

### Task 3: Final verification

**Files:** (read-only)

- [ ] **Step 1: Confirm section order and link integrity**

Read `5.1.2 - React-Native-Resources.md` top to bottom. Confirm:
- Intro line mentions English and Udemy course options.
- Section order: React → React Native → Navigation → Architecture → BaseProject → 🎬 English Video Courses → 💳 Udemy Courses → 🧩 Optional — TypeScript Refresher → 🔗 Related Notes.
- Exactly two video embeds with `![...](...)` exist on the page total: the new JavaScript Mastery embed and the pre-existing TypeScript embed. (PedroTech, Code with Beto, and Udemy links are NOT embeds.)
- The `[[5.1.0 - React-Native-Map|React-Native-Map]]` Related Notes wikilink is intact.

- [ ] **Step 2: Confirm clean working tree for the path**

```bash
git status --short
```
Expected: no uncommitted changes under `05-Learning-Paths/` (pre-existing `.obsidian/graph.json` and `Screenshots/` may remain).
