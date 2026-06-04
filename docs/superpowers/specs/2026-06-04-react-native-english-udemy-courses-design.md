---
title: React Native Resources — English & Udemy Courses Addition
date: 2026-06-04
status: approved
target: 05-Learning-Paths/5.1 - React-Native/5.1.2 - React-Native-Resources.md
related-source: docs/superpowers/specs/2026-06-04-react-native-learning-path-design.md
---

# React Native Resources — English & Udemy Courses Addition

## Summary

Extend the existing `5.1.2 - React-Native-Resources.md` page with two new sections — **English Video Courses** (free, YouTube) and **Udemy Courses** (paid) — so the Resources page becomes the single course hub alongside the official docs. The Roadmap stays Arabic-spined and untouched. One English course is embedded (matching the page's existing embed style); the remaining courses are markdown links.

## Context & Motivation

- The React Native learning path was just stood up. Its Roadmap uses Arabic video courses as the learning spine, and the Resources page (`5.1.2`) holds English reference docs plus an optional Arabic TypeScript course.
- The team asked to add **English video courses** and **Udemy courses** so learners who prefer English, or who want a paid structured course, have curated options.
- Placement decision (already made during brainstorming): these go as **new H2 sections in the Resources page**, not inline in the Roadmap. This keeps the Roadmap Arabic-spined and makes Resources the one-stop course+docs hub.
- A real compatibility gap matters: most modern English RN courses teach **Expo / Expo Router**, while the team's **BaseProject is bare React Native CLI + React Navigation**. Learners must be warned so they don't follow Expo-specific setup/navigation expecting it to match the BaseProject.

## Goals

- Add a `## 🎬 English Video Courses` section: a short intro carrying the Expo-vs-bare-CLI caveat, one embedded top-pick course, and two alternative courses as markdown links — each with a one-line note.
- Add a `## 💳 Udemy Courses` section: a short intro noting the courses are paid, then two flagship courses as markdown links, each with instructor and a one-line "why", tagged "(paid)".
- Update the page's intro sentence so it reflects that the page now also holds English and Udemy course options (not only docs + BaseProject pointer).
- Keep the Roadmap (`5.1.1`) and all other files unchanged.
- Respect vault conventions: one emoji per H1/H2, no emoji elsewhere, video embed form `![Title](url)`, markdown links for non-embedded resources.

## Non-Goals

- **Not** embedding more than one English course. One embed + links for the rest (explicit user decision).
- **Not** embedding Udemy courses (Udemy cannot be embedded; links only).
- **Not** touching the Roadmap or adding per-level English alternatives.
- **Not** removing or reordering existing Resources sections, beyond inserting the two new sections and lightly updating the intro line.
- **Not** recommending paid courses beyond the two flagship picks (YAGNI — a curated short list, not an exhaustive catalogue).

## Decisions

### Section placement and order
Insert the two new sections **before** `## 🧩 Optional — TypeScript Refresher`, so the final section order is:

1. React, React Native, Navigation, Architecture, BaseProject (unchanged)
2. **🎬 English Video Courses** (new)
3. **💳 Udemy Courses** (new)
4. 🧩 Optional — TypeScript Refresher (unchanged)
5. 🔗 Related Notes (unchanged)

Rationale: the two new sections are mainstream course options and belong with the primary material; the TypeScript refresher remains the trailing "optional" note.

### English course picks (verified June 2026)
- **Embedded top pick:** JavaScript Mastery — "React Native Course for Beginners 2026" — `https://www.youtube.com/watch?v=f8Z9JyB2EIE` (full-stack build, most polished modern pick).
- **Link:** PedroTech — "React Native Full Course 2025 — Pro in 4 Hours" — `https://www.youtube.com/watch?v=J50gwzwLvAk`.
- **Link:** Code with Beto — "React Native for Dummies 2026" — `https://www.youtube.com/watch?v=BUXnASp_WyQ`.

### Udemy course picks (verified June 2026)
- **React Native – The Practical Guide** — Maximilian Schwarzmüller (Academind) — `https://www.udemy.com/course/react-native-the-practical-guide/` — broad, production-focused, covers React Navigation and both CLI & Expo. Best single paid starting point.
- **The Complete React Native + Hooks Course** — Stephen Grider — `https://www.udemy.com/course/the-complete-react-native-and-redux-course/` — strongest for absolute beginners who want the "why".

### The Expo caveat (wording intent)
A single sentence in the English Video Courses intro: most of these courses teach Expo / Expo Router, whereas the BaseProject uses bare React Native CLI with React Navigation — so use them to learn concepts, but expect setup and navigation to differ from the team's project.

## File-by-File Plan

### `5.1.2 - React-Native-Resources.md` (modify)
1. Update the intro sentence (line 3) to mention English and Udemy course options alongside the docs and BaseProject pointer.
2. Insert `## 🎬 English Video Courses` and `## 💳 Udemy Courses` immediately before `## 🧩 Optional — TypeScript Refresher`.
3. Leave every other section, including Related Notes, unchanged.

No other files change.

## Open Questions

- None. Course URLs are pinned and verified; the single-embed and link-the-rest decisions are confirmed.
