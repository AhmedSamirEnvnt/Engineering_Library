---
title: React Native Learning Path — Vault Section Design
date: 2026-06-04
status: approved
target: 05-Learning-Paths/5.1 - React-Native/
related-source: C:\Users\envnt\Desktop\BaseProject
---

# React Native Learning Path — Vault Section Design

## Summary

Stand up the first real learning path in the Envnt Engineering Library: a `05-Learning-Paths/5.1 - React-Native/` section made of three markdown files — a **Map**, a **Roadmap** (5-level skill ladder with inline Arabic video embeds), and a **Resources** page (English reference docs + a pointer to the team's BaseProject as the capstone). The parent map at `5.0 - Learning-Paths-Map.md` is updated to list the new path.

The path takes a developer who already knows TypeScript and OOP (from the team's Angular/.NET work) but has never used React, and ladders them up to **contributing a real feature to the BaseProject** following its Clean Architecture / MVVM conventions.

## Context & Motivation

- `05-Learning-Paths` currently contains only its Map (`5.0`), which says _"No paths defined yet."_ This React Native path is the first concrete path.
- The team's other stacks are .NET and Angular. Learners therefore already know TypeScript, components, and OOP, but have **not** used React's component/hooks model. The path must bridge that specific gap rather than teach programming from scratch.
- The team has collected four Arabic-language YouTube courses (RN beginner overview, RN deep course, a design course, and a TypeScript course). These are the learning spine, but they need curation, ordering, and authoritative English reference docs alongside them.
- The team maintains a polished `BaseProject` (RN 0.85, React 19, TypeScript, React Navigation 7) built on Clean Architecture + MVVM with feature slices (`data/domain/presentation`), use cases, repositories, view models, `Result`/`AppError`, and providers. It already ships its own design specs and plans under `docs/superpowers/`. This codebase is the natural capstone — the path funnels toward understanding and extending it.
- Existing vault conventions (numbering, one-emoji-per-H1/H2, wikilink alias form, hub-and-spoke linking, simple professional English) must be respected so the section feels native to the library.

## Goals

- Produce three polished markdown files inside `5.1 - React-Native/`:
  - `5.1.0 - React-Native-Map.md` — purpose, who-should-read, reading order by level and by role, all-files index, related notes.
  - `5.1.1 - React-Native-Roadmap.md` — a 5-level skill ladder, each level with Goal / What to learn / What to practice / Expected output / Read next, plus the relevant Arabic video embedded inline.
  - `5.1.2 - React-Native-Resources.md` — grouped English reference links, the BaseProject pointer, and the optional Arabic TypeScript course.
- Update `5.0 - Learning-Paths-Map.md` to replace the "No paths defined yet" placeholder with a real link to the React Native path.
- Match vault conventions exactly so the section integrates with Obsidian graph view, backlinks, and reading order.
- Make the path usable by a real engineer onboarding onto real company mobile work — practical, not academic.

## Non-Goals

- **Not** creating per-topic notes (Setup, Navigation, Networking, Architecture-Deep-Dive as separate files). Approach A (Map + Roadmap + Resources) was chosen over the fuller multi-file section; the architecture detail lives in the Roadmap's capstone level and links out to the BaseProject's own docs.
- **Not** teaching TypeScript as a core requirement. The Arabic TS course is demoted to an optional reference for .NET-only developers; the path assumes TS familiarity.
- **Not** duplicating the BaseProject's architecture documentation into the vault. The capstone level **links to** the BaseProject's existing `docs/superpowers/specs` and `plans` rather than re-explaining them.
- **Not** rewriting or reordering the external video courses' internal content. The path curates which course serves which level; it does not annotate individual videos.
- **Not** touching other sections (`00-Start-Here`, `01`–`04`) beyond the cross-link from `5.0`.
- **Not** fabricating course titles, channel names, or video counts beyond what was verified. Unverified specifics are written generically (e.g. "the Arabic RN beginner course") with the playlist URL as the source of truth.

## Decisions

### Resource language policy
- **Arabic videos + English docs.** Arabic YouTube courses remain the learning spine (team's language); the authoritative reference is the official English documentation (react.dev, reactnative.dev, reactnavigation.org), which developers must read regardless.

### Audience and entry point
- Primary audience: **Angular/.NET developers new to React.** The first rung is a short "React mental model" bridge, not a JS/TS primer.
- Secondary audiences handled via the Map's "Reading Order by Role" table (Angular dev / .NET-only dev / developer new to mobile).

### The 5-level ladder
1. **🟢 React Mental Model** *(bridge)* — components, JSX, props vs state, hooks (`useState`/`useEffect`), one-way data flow, mapped onto Angular/TS concepts. Reference: react.dev "Learn React." Output: a small interactive component.
2. **🔵 React Native Core** — environment setup, Metro, core components (View, Text, ScrollView, FlatList, TextInput), flexbox styling with `StyleSheet`. Video: Arabic RN beginner course (`kX-54sA5Xjk`). Docs: reactnative.dev Environment Setup + Core Components. Output: BaseProject running on an emulator + one simple screen.
3. **🟡 Real Features — Navigation, Lists, Networking** — React Navigation (native-stack + bottom-tabs), data fetching, lists, forms, passing params between screens. Video: Arabic RN deep course (`OFAtqZ3_ijQ`). Docs: reactnavigation.org. Practice: trace the BaseProject `fetch-posts` feature (screen → view model → use case → repository). Output: a list-from-API feature with detail navigation.
4. **🟠 UI & Design** — flexbox mastery, theming, reusable components, basic transitions/animations. Video: Arabic design course (`OhCXgIunLb4`). Practice: study the BaseProject design features (`bottom-navigation`, `slide-menu`, `profile-form`, animation demo). Output: one well-styled feature matching BaseProject conventions.
5. **🔴 BaseProject Architecture (Capstone)** — Clean Architecture / MVVM: feature slices (`data/domain/presentation`), use cases, repositories + interfaces, `Result`/`AppError`, view models, `RootProviders`/navigation, env/config, logging. Read: the BaseProject's own `docs/superpowers/specs` and `plans`. Output: a new feature added the team way (dto → repository → use case → view model → screen) with a passing test — a contribution to the BaseProject.

### File and link conventions
- Numbering: `5.1.0`, `5.1.1`, `5.1.2` with `5.1 - React-Native/` folder prefix.
- Wikilinks use the alias form: `[[5.1.1 - React-Native-Roadmap|React-Native-Roadmap]]`.
- One emoji per H1/H2 heading only; no emojis on H3, bullets, or body.
- Hub-and-spoke linking: Roadmap and Resources link to the Map; the Map links up to `5.0 - Learning-Paths-Map`.
- Video embeds use the established inline form: `![Course title](https://www.youtube.com/watch?v=...)`.

## File-by-File Plan

### `5.0 - Learning-Paths-Map.md` (update)
Replace the `## 📚 Paths` placeholder body with a bullet linking to `[[5.1.0 - React-Native-Map|React-Native-Map]]` and a one-line description ("From React fundamentals to contributing to the BaseProject").

### `5.1.0 - React-Native-Map.md` (new)
H2 sections: Purpose · Who Should Read · Reading Order — by Level (mirrors the Roadmap, links each level) · Reading Order — by Role (table: Angular dev / .NET-only dev / new-to-mobile dev) · All Files (links to Roadmap + Resources) · Related Notes (`5.0 - Learning-Paths-Map`).

### `5.1.1 - React-Native-Roadmap.md` (new)
H1 + intro on how to use the ladder, then the five leveled H2 sections above, each with Goal / What to learn / What to practice / Expected output / Read next and the relevant inline Arabic video embed. Related Notes footer links to the Map and Resources.

### `5.1.2 - React-Native-Resources.md` (new)
Grouped reference links under H2s: React, React Native, Navigation, Architecture (Clean Architecture / MVVM), plus a BaseProject section (local path + its internal `docs/superpowers/` pointer) and an Optional section holding the Arabic TypeScript course (`OLa68pOFQJU`) for .NET-only developers. Related Notes footer links to the Map.

## Open Questions

- None. Course identities are pinned to their playlist URLs; any human-readable titles in the docs are written generically where unverified.
