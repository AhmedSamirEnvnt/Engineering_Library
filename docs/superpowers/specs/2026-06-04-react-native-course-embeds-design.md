---
title: React Native Resources — Course Embeds & Udemy Cards
date: 2026-06-04
status: approved
target: 05-Learning-Paths/5.1 - React-Native/5.1.2 - React-Native-Resources.md
related-source: docs/superpowers/specs/2026-06-04-react-native-english-udemy-courses-design.md
---

# React Native Resources — Course Embeds & Udemy Cards

## Summary

Make every course on `5.1.2 - React-Native-Resources.md` display visually, like the existing embedded videos. The two English YouTube courses currently shown as plain links (PedroTech, Code with Beto) become video-player embeds alongside the already-embedded JavaScript Mastery course. The two Udemy courses — which cannot embed as players — become clickable thumbnail cards using their cover images. This is a single-file edit; the Roadmap and all other sections stay untouched.

## Context & Motivation

- The Resources page just gained English Video Courses and Udemy Courses sections. The English section embedded one course and linked two; the Udemy section used plain text links.
- The team wants visual consistency: every course should look like the embedded YouTube videos already used elsewhere in the vault.
- The vault is Obsidian core-only (no community plugins; `webviewer` core plugin is off). Obsidian core renders `![](youtube-url)` as a video player, so YouTube courses can all be embedded the same way. Udemy course pages are not videos and have no native embed, so they need a different visual treatment.
- Udemy cover images are publicly hotlinkable from `img-c.udemycdn.com` (verified HTTP 200, `image/jpeg`), so a clickable cover-image card is feasible and renders without a plugin.

## Goals

- Convert the PedroTech and Code with Beto courses from markdown links to `![Title](youtube-url)` video embeds, so all three English courses embed identically.
- Give each English embed a one-line plain-text description on the line above it (including JavaScript Mastery, which currently has none), so the section stays scannable.
- Keep the Expo-vs-bare-CLI caveat sentence in the English section intro.
- Convert the two Udemy courses to clickable thumbnail cards: `[![Title](cover-image-url)](course-url)`, each followed by a caption line with instructor, a one-line "why", and the `(paid)` tag.
- Leave every other part of the page unchanged (page intro, docs sections, Optional TypeScript Refresher, Related Notes) and leave the Roadmap unchanged.

## Non-Goals

- **Not** adding any caveat note about hotlinked Udemy images (explicit user decision — keep it clean).
- **Not** downloading Udemy images locally or adding files to `Screenshots/`; the cards hotlink the CDN images directly.
- **Not** changing which courses are listed, their order, or their descriptions' substance.
- **Not** touching the Roadmap or any file other than `5.1.2 - React-Native-Resources.md`.
- **Not** embedding Udemy as players (impossible without a plugin) — cards are the chosen treatment.

## Decisions

### English Video Courses — all embeds
The section keeps its intro paragraph (with the Expo caveat). The body becomes three description-line + embed pairs, in this order:

1. JavaScript Mastery — `https://www.youtube.com/watch?v=f8Z9JyB2EIE`
2. PedroTech — `https://www.youtube.com/watch?v=J50gwzwLvAk`
3. Code with Beto — `https://www.youtube.com/watch?v=BUXnASp_WyQ`

Each embed is preceded by a single plain-text description line (no emoji, no bullet).

### Udemy Courses — clickable thumbnail cards
The section keeps its intro paragraph. Each course becomes a clickable cover-image card followed by a caption paragraph:

1. React Native – The Practical Guide — Maximilian Schwarzmüller
   - Image: `https://img-c.udemycdn.com/course/480x270/1436092_2024_4.jpg`
   - Link: `https://www.udemy.com/course/react-native-the-practical-guide/`
   - Caption: broad, production-focused; covers React Navigation and both CLI and Expo. Best single paid starting point. (paid)
2. The Complete React Native + Hooks Course — Stephen Grider
   - Image: `https://img-c.udemycdn.com/course/480x270/959700_8bd2_12.jpg`
   - Link: `https://www.udemy.com/course/the-complete-react-native-and-redux-course/`
   - Caption: strongest for absolute beginners who want the "why". (paid)

### Convention compliance
- One emoji per H1/H2 only; description lines, captions, and cards carry no emoji.
- YouTube embeds use `![Title](url)`; Udemy cards use `[![Title](image-url)](course-url)`.
- Verified image URLs are pinned exactly as above.

## Expected Result (target section bodies)

```markdown
## 🎬 English Video Courses

Free English courses for engineers who prefer English over the Arabic spine in the roadmap. Note: most modern English courses teach Expo and Expo Router, while the BaseProject uses bare React Native CLI with React Navigation — use them to learn concepts, but expect setup and navigation to differ from the team's project.

JavaScript Mastery — full-stack build; the most polished modern pick.

![React Native Course for Beginners 2026 — JavaScript Mastery](https://www.youtube.com/watch?v=f8Z9JyB2EIE)

PedroTech — fast, project-driven, four-hour run-through.

![React Native Full Course 2025 — PedroTech](https://www.youtube.com/watch?v=J50gwzwLvAk)

Code with Beto — gentle beginner crash course.

![React Native for Dummies 2026 — Code with Beto](https://www.youtube.com/watch?v=BUXnASp_WyQ)

## 💳 Udemy Courses

Paid, structured courses for engineers who want a guided end-to-end path.

[![React Native – The Practical Guide](https://img-c.udemycdn.com/course/480x270/1436092_2024_4.jpg)](https://www.udemy.com/course/react-native-the-practical-guide/)

React Native – The Practical Guide — Maximilian Schwarzmüller. Broad, production-focused; covers React Navigation and both CLI and Expo. Best single paid starting point. (paid)

[![The Complete React Native + Hooks Course](https://img-c.udemycdn.com/course/480x270/959700_8bd2_12.jpg)](https://www.udemy.com/course/the-complete-react-native-and-redux-course/)

The Complete React Native + Hooks Course — Stephen Grider. Strongest for absolute beginners who want the "why". (paid)
```

## File-by-File Plan

### `5.1.2 - React-Native-Resources.md` (modify)
Replace the bodies of the `## 🎬 English Video Courses` and `## 💳 Udemy Courses` sections with the content above. Leave the page intro, all docs sections, the Optional TypeScript Refresher section, and Related Notes untouched.

## Open Questions

- None. Image URLs verified hotlinkable; the no-caveat-note and card-treatment decisions are confirmed.
