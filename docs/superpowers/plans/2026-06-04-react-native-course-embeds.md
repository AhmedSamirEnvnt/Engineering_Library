# React Native Course Embeds & Udemy Cards Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Make every course on `5.1.2 - React-Native-Resources.md` display visually — all three English courses as video embeds, both Udemy courses as clickable thumbnail cards.

**Architecture:** A single-file edit. Replace the bodies of the `🎬 English Video Courses` and `💳 Udemy Courses` sections. YouTube courses use `![Title](youtube-url)` embeds (Obsidian core renders these as players); Udemy courses use `[![Title](cover-image-url)](course-url)` clickable image cards (cover URLs verified hotlinkable, HTTP 200). No other section and no other file changes.

**Tech Stack:** Markdown, Obsidian core. Verification is convention compliance and structural correctness.

**Conventions:**
- One emoji per H1/H2 heading; none on description lines, captions, or cards.
- YouTube embed: `![Title](https://www.youtube.com/watch?v=...)`.
- Udemy card: `[![Title](image-url)](course-url)` followed by a caption paragraph.

**Spec:** `docs/superpowers/specs/2026-06-04-react-native-course-embeds-design.md`

---

### Task 1: Convert the English Video Courses section to all-embeds

**Files:**
- Modify: `05-Learning-Paths/5.1 - React-Native/5.1.2 - React-Native-Resources.md`

- [ ] **Step 1: Read the file** to confirm the current English section content.

- [ ] **Step 2: Replace the English section body**

Find this exact block (intro + one embed + two link bullets):

```markdown
## 🎬 English Video Courses

Free English courses for engineers who prefer English over the Arabic spine in the roadmap. Note: most modern English courses teach Expo and Expo Router, while the BaseProject uses bare React Native CLI with React Navigation — use them to learn concepts, but expect setup and navigation to differ from the team's project.

![React Native Course for Beginners 2026 — JavaScript Mastery](https://www.youtube.com/watch?v=f8Z9JyB2EIE)

- [React Native Full Course 2025 — PedroTech](https://www.youtube.com/watch?v=J50gwzwLvAk) — fast, project-driven, four-hour run-through.
- [React Native for Dummies 2026 — Code with Beto](https://www.youtube.com/watch?v=BUXnASp_WyQ) — gentle beginner crash course.
```

Replace it with:

```markdown
## 🎬 English Video Courses

Free English courses for engineers who prefer English over the Arabic spine in the roadmap. Note: most modern English courses teach Expo and Expo Router, while the BaseProject uses bare React Native CLI with React Navigation — use them to learn concepts, but expect setup and navigation to differ from the team's project.

JavaScript Mastery — full-stack build; the most polished modern pick.

![React Native Course for Beginners 2026 — JavaScript Mastery](https://www.youtube.com/watch?v=f8Z9JyB2EIE)

PedroTech — fast, project-driven, four-hour run-through.

![React Native Full Course 2025 — PedroTech](https://www.youtube.com/watch?v=J50gwzwLvAk)

Code with Beto — gentle beginner crash course.

![React Native for Dummies 2026 — Code with Beto](https://www.youtube.com/watch?v=BUXnASp_WyQ)
```

- [ ] **Step 3: Verify**

Confirm the English section now has exactly three `![...](...)` YouTube embeds (ids `f8Z9JyB2EIE`, `J50gwzwLvAk`, `BUXnASp_WyQ`), no remaining `- [text](url)` link bullets, each embed preceded by a one-line description, and the Expo caveat intact.

- [ ] **Step 4: Commit**

```bash
git add "05-Learning-Paths/5.1 - React-Native/5.1.2 - React-Native-Resources.md"
git commit -m "docs(learning-paths): embed all English course videos in resources"
```

---

### Task 2: Convert the Udemy Courses section to thumbnail cards

**Files:**
- Modify: `05-Learning-Paths/5.1 - React-Native/5.1.2 - React-Native-Resources.md`

- [ ] **Step 1: Replace the Udemy section body**

Find this exact block (intro + two link bullets):

```markdown
## 💳 Udemy Courses

Paid, structured courses for engineers who want a guided end-to-end path.

- [React Native – The Practical Guide — Maximilian Schwarzmüller](https://www.udemy.com/course/react-native-the-practical-guide/) — broad and production-focused; covers React Navigation and both CLI and Expo. Best single paid starting point. (paid)
- [The Complete React Native + Hooks Course — Stephen Grider](https://www.udemy.com/course/the-complete-react-native-and-redux-course/) — strongest for absolute beginners who want the "why". (paid)
```

Replace it with:

```markdown
## 💳 Udemy Courses

Paid, structured courses for engineers who want a guided end-to-end path.

[![React Native – The Practical Guide](https://img-c.udemycdn.com/course/480x270/1436092_2024_4.jpg)](https://www.udemy.com/course/react-native-the-practical-guide/)

React Native – The Practical Guide — Maximilian Schwarzmüller. Broad, production-focused; covers React Navigation and both CLI and Expo. Best single paid starting point. (paid)

[![The Complete React Native + Hooks Course](https://img-c.udemycdn.com/course/480x270/959700_8bd2_12.jpg)](https://www.udemy.com/course/the-complete-react-native-and-redux-course/)

The Complete React Native + Hooks Course — Stephen Grider. Strongest for absolute beginners who want the "why". (paid)
```

- [ ] **Step 2: Verify**

Confirm the Udemy section now has exactly two clickable image cards in the form `[![title](https://img-c.udemycdn.com/...jpg)](https://www.udemy.com/course/.../)`, each followed by a caption line ending in `(paid)`, no remaining `- [text](url)` link bullets, and no caveat note about hotlinked images.

- [ ] **Step 3: Commit**

```bash
git add "05-Learning-Paths/5.1 - React-Native/5.1.2 - React-Native-Resources.md"
git commit -m "docs(learning-paths): show Udemy courses as thumbnail cards"
```

---

### Task 3: Final verification

**Files:** (read-only)

- [ ] **Step 1: Confirm structure and untouched sections**

Read `5.1.2 - React-Native-Resources.md` top to bottom. Confirm:
- Section order unchanged: React → React Native → Navigation → Architecture → BaseProject → 🎬 English Video Courses → 💳 Udemy Courses → 🧩 Optional — TypeScript Refresher → 🔗 Related Notes.
- The page contains exactly four `![...](...)` YouTube video embeds total: JavaScript Mastery (`f8Z9JyB2EIE`), PedroTech (`J50gwzwLvAk`), Code with Beto (`BUXnASp_WyQ`), and the pre-existing TypeScript course (`OLa68pOFQJU`).
- The page contains exactly two `[![...](...img-c.udemycdn.com...)](...udemy.com...)` clickable image cards.
- The page intro line, the Optional TypeScript section, and the `[[5.1.0 - React-Native-Map|React-Native-Map]]` Related Notes wikilink are unchanged.
- Every H1/H2 has exactly one emoji; no emoji on body, descriptions, captions, or cards.

- [ ] **Step 2: Confirm clean working tree for the path**

```bash
git status --short
```
Expected: no uncommitted changes under `05-Learning-Paths/` (pre-existing `.obsidian/graph.json` and `Screenshots/` may remain).
