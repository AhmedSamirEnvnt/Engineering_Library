# React Native Learning Path Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Stand up the `05-Learning-Paths/5.1 - React-Native/` section (Map + Roadmap + Resources) and link it from the parent Learning-Paths map.

**Architecture:** Three new markdown files mirroring the existing `4.1 - Claude-Code` template — a Map (navigation), a Roadmap (5-level skill ladder with inline Arabic video embeds), and a Resources page (English reference docs + BaseProject capstone pointer) — plus a one-bullet update to `5.0 - Learning-Paths-Map.md`.

**Tech Stack:** Markdown, Obsidian wikilinks (alias form), YouTube inline embeds. No code, no test runner — verification is convention compliance (one emoji per H1/H2, alias wikilinks, resolving links).

**Conventions (apply to every file):**
- Numbering prefix on files: `5.1.0`, `5.1.1`, `5.1.2`.
- Wikilinks use alias form: `[[5.1.1 - React-Native-Roadmap|React-Native-Roadmap]]`.
- Exactly one emoji per H1/H2 heading; no emojis on H3, bullets, or body text.
- Video embeds: `![Title](https://www.youtube.com/watch?v=...&list=...)`.
- Hub-and-spoke linking: Roadmap and Resources link to the Map; the Map links up to `5.0 - Learning-Paths-Map`.

**Spec:** `docs/superpowers/specs/2026-06-04-react-native-learning-path-design.md`

---

### Task 1: Create the React Native Map

**Files:**
- Create: `05-Learning-Paths/5.1 - React-Native/5.1.0 - React-Native-Map.md`

- [ ] **Step 1: Write the Map file with this exact content**

```markdown
# 📱 React Native Map

How we learn React Native at Envnt — from React fundamentals to contributing real features to the BaseProject.

## 🎯 Purpose

- Take a developer who already knows TypeScript and OOP (from Angular/.NET) and bring them to productive React Native work.
- Curate the team's Arabic video courses into the right order, backed by the official English reference docs.
- Funnel learning toward the team's real standard: the Clean Architecture / MVVM BaseProject.

## 👥 Who Should Read This

- **Angular developer** — knows TypeScript, components, and DI; new to React's model.
- **.NET developer** — knows OOP and C#; may want a TypeScript refresher first.
- **Developer new to mobile** — comfortable with web/React, new to native concepts.

## 🧭 Reading Order — by Level

Mirrors [[5.1.1 - React-Native-Roadmap|React-Native-Roadmap]]:

1. **React Mental Model** — the bridge from Angular/TypeScript to React components and hooks.
2. **React Native Core** — environment setup, core components, styling, first running screen.
3. **Real Features** — navigation, lists, and networking; trace the BaseProject API feature.
4. **UI & Design** — layout, theming, reusable components, and animation.
5. **BaseProject Architecture** — Clean Architecture / MVVM, ending in a real feature contribution.

## 🧑‍💻 Reading Order — by Role

| Role                    | Start with                                                                                              |
| ----------------------- | ------------------------------------------------------------------------------------------------------- |
| Angular developer       | React Mental Model → React Native Core → Real Features → UI & Design → BaseProject Architecture.         |
| .NET developer          | (Optional) TypeScript course in [[5.1.2 - React-Native-Resources|Resources]] → React Mental Model → React Native Core → …  |
| Developer new to mobile | React Native Core → Real Features → UI & Design → BaseProject Architecture.                              |

## 📚 All Files

- [[5.1.1 - React-Native-Roadmap|React-Native-Roadmap]]
- [[5.1.2 - React-Native-Resources|React-Native-Resources]]

## 🔗 Related Notes

- [[5.0 - Learning-Paths-Map|Learning-Paths-Map]]
```

- [ ] **Step 2: Verify convention compliance**

Confirm: every `#`/`##` heading has exactly one emoji; no emoji on bullets or body; all wikilinks use the `[[path|Display]]` alias form.

- [ ] **Step 3: Commit**

```bash
git add "05-Learning-Paths/5.1 - React-Native/5.1.0 - React-Native-Map.md"
git commit -m "docs(learning-paths): add React Native map"
```

---

### Task 2: Create the React Native Roadmap

**Files:**
- Create: `05-Learning-Paths/5.1 - React-Native/5.1.1 - React-Native-Roadmap.md`

- [ ] **Step 1: Write the Roadmap file with this exact content**

```markdown
# 🪜 React Native Roadmap

A 5-level skill ladder for learning React Native at Envnt. Each level builds on the one before it. The ladder assumes you already know TypeScript and OOP from Angular or .NET work — it bridges what is new (React, then React Native) and ends with a real contribution to the BaseProject.

## 🎯 How to Use This Roadmap

- Start at the level that matches your confidence; most Angular/.NET developers start at Level 1.
- Watch the Arabic course for the level, then confirm concepts against the English docs in [[5.1.2 - React-Native-Resources|React-Native-Resources]].
- Practice each level on the BaseProject, not a throwaway app.
- Move up only when the practice item feels routine.

## 🟢 Level 1 — React Mental Model

**Goal.** Map what you already know (Angular components, TypeScript, services) onto React's component and hooks model.

**What to learn**
- Components as functions that return JSX; props vs state.
- Hooks: `useState` for state, `useEffect` for side effects.
- One-way data flow and lifting state up.
- Why React has no DI container or templates — composition instead.

**What to practice**
- Read react.dev "Learn React" (Describing the UI, Adding Interactivity).
- Build a small counter and a list-rendering component in a sandbox.

**Expected output**
- One interactive React component you wrote and understand.

**Read next:** react.dev "Learn React" in [[5.1.2 - React-Native-Resources|React-Native-Resources]].

## 🔵 Level 2 — React Native Core

**Goal.** Get an app running on a device or emulator and know the core building blocks.

**What to learn**
- Environment setup (Node, Android Studio / Xcode) and the Metro bundler.
- Core components: View, Text, ScrollView, FlatList, TextInput, Image.
- Styling with StyleSheet and flexbox.
- The difference between React DOM elements and React Native core components.

**What to practice**
- Clone and run the BaseProject on an emulator (`npm install`, then `npm run android` or `npm run ios`).
- Build one simple screen with a few core components and styles.

**Expected output**
- BaseProject running on your machine.
- One screen you built with core components.

**Read next:** [[5.1.2 - React-Native-Resources|React-Native-Resources]] — React Native Environment Setup and Core Components.

![React Native — Arabic Course for Beginners (2024-2025)](https://www.youtube.com/watch?v=kX-54sA5Xjk&list=PLE-RRPPf3IM47sQNEgVFURcOkDconhXbv)

## 🟡 Level 3 — Real Features: Navigation, Lists, Networking

**Goal.** Build a feature that fetches data, shows it in a list, and navigates between screens.

**What to learn**
- React Navigation: native-stack and bottom-tabs navigators.
- Passing params between screens and typing them.
- Data fetching and rendering lists with FlatList.
- Loading, empty, and error states.

**What to practice**
- Trace the BaseProject `fetch-posts` feature end to end: screen → view model → use case → repository → DTO.
- Add a small feature that lists items from an API and navigates to a detail screen.

**Expected output**
- One feature that loads data from an API and navigates to a detail screen.

**Read next:** [[5.1.2 - React-Native-Resources|React-Native-Resources]] — React Navigation docs.

![React Native — Arabic Course (in depth)](https://www.youtube.com/watch?v=OFAtqZ3_ijQ&list=PLVcFHLLqtJ-HvRs1g1md6cefMp26OSHeT)

## 🟠 Level 4 — UI & Design

**Goal.** Build polished, styled screens with reusable components and basic animation.

**What to learn**
- Flexbox layout in depth; responsive spacing.
- Theming and a shared style system.
- Reusable components (buttons, fields, cards) and form UX.
- Basic transitions and animation.

**What to practice**
- Study the BaseProject design features: bottom-navigation, slide-menu, profile-form, and the animation demo.
- Restyle or replicate one of them to match the BaseProject look.

**Expected output**
- One well-styled feature consistent with the BaseProject design conventions.

**Read next:** [[5.1.2 - React-Native-Resources|React-Native-Resources]] — React Native styling and animation.

![React Native — UI & Design (Arabic)](https://www.youtube.com/watch?v=OhCXgIunLb4&list=PLVcFHLLqtJ-HvRs1g1md6cefMp26OSHeT)

## 🔴 Level 5 — BaseProject Architecture (Capstone)

**Goal.** Understand and extend the team's Clean Architecture / MVVM standard.

**What to learn**
- Feature slices: data / domain / presentation layers.
- Use cases, repositories and their interfaces, and the Result / AppError types.
- View models and how screens consume them.
- RootProviders, navigation wiring, env/config, and logging.

**What to practice**
- Read the BaseProject's own design docs under `docs/superpowers/specs` and `docs/superpowers/plans`.
- Add a complete new feature the team way: DTO → repository → use case → view model → screen, with a test.

**Expected output**
- A new BaseProject feature following the architecture, with passing lint and tests — a real contribution.

**Read next:** [[5.1.2 - React-Native-Resources|React-Native-Resources]] — Clean Architecture / MVVM references and the BaseProject pointer.

## 🔗 Related Notes

- [[5.1.0 - React-Native-Map|React-Native-Map]]
- [[5.1.2 - React-Native-Resources|React-Native-Resources]]
```

- [ ] **Step 2: Verify convention compliance**

Confirm: every `#`/`##` heading has exactly one emoji; the three video embeds use the `![Title](url)` form with the correct `v=` and `list=` IDs; bold inline labels (`**Goal.**`, `**What to learn**`) carry no emoji; all wikilinks use alias form.

- [ ] **Step 3: Commit**

```bash
git add "05-Learning-Paths/5.1 - React-Native/5.1.1 - React-Native-Roadmap.md"
git commit -m "docs(learning-paths): add React Native roadmap"
```

---

### Task 3: Create the React Native Resources page

**Files:**
- Create: `05-Learning-Paths/5.1 - React-Native/5.1.2 - React-Native-Resources.md`

- [ ] **Step 1: Write the Resources file with this exact content**

```markdown
# 📚 React Native Resources

Authoritative reference docs and supporting material for the [[5.1.1 - React-Native-Roadmap|React-Native-Roadmap]]. The Arabic video courses live in the roadmap itself; this page holds the English references every React Native developer needs, plus the BaseProject pointer.

## ⚛️ React

- [Learn React](https://react.dev/learn) — the official React tutorial; the authoritative reference for Level 1.
- [Describing the UI](https://react.dev/learn/describing-the-ui)
- [Adding Interactivity](https://react.dev/learn/adding-interactivity)
- [Thinking in React](https://react.dev/learn/thinking-in-react)

## 📱 React Native

- [Set Up Your Environment](https://reactnative.dev/docs/set-up-your-environment)
- [Core Components and APIs](https://reactnative.dev/docs/components-and-apis)
- [Using TypeScript](https://reactnative.dev/docs/typescript)
- [Networking](https://reactnative.dev/docs/network)
- [Style](https://reactnative.dev/docs/style) and [Flexbox](https://reactnative.dev/docs/flexbox)

## 🧭 Navigation

- [React Navigation — Getting Started](https://reactnavigation.org/docs/getting-started)
- [Native Stack Navigator](https://reactnavigation.org/docs/native-stack-navigator)
- [Bottom Tabs Navigator](https://reactnavigation.org/docs/bottom-tab-navigator)

## 🏛️ Architecture

- Clean Architecture — separation of data, domain, and presentation layers.
- MVVM — view models mediate between screens and use cases.
- The BaseProject below is the canonical Envnt implementation.

## 🧱 BaseProject

The team's reference React Native app and the Level 5 capstone target.

- Local path: `C:\Users\envnt\Desktop\BaseProject`
- Internal docs: `BaseProject/docs/superpowers/specs` and `BaseProject/docs/superpowers/plans`
- Feature slices live under `src/features/`; shared building blocks under `src/core/`.

## 🧩 Optional — TypeScript Refresher

For .NET developers who want a TypeScript refresher before React. Angular developers can skip this.

![TypeScript — Arabic Course](https://www.youtube.com/watch?v=OLa68pOFQJU&list=PL5gCk5NdNx5_QxWasJ3msGjlpB7hs1-nF)

## 🔗 Related Notes

- [[5.1.0 - React-Native-Map|React-Native-Map]]
```

- [ ] **Step 2: Verify convention compliance**

Confirm: every `#`/`##` heading has exactly one emoji; the TypeScript embed uses the `![Title](url)` form; external links are standard markdown links (not wikilinks); the single wikilink uses alias form.

- [ ] **Step 3: Commit**

```bash
git add "05-Learning-Paths/5.1 - React-Native/5.1.2 - React-Native-Resources.md"
git commit -m "docs(learning-paths): add React Native resources"
```

---

### Task 4: Link the path from the parent Learning-Paths map

**Files:**
- Modify: `05-Learning-Paths/5.0 - Learning-Paths-Map.md`

- [ ] **Step 1: Replace the placeholder under `## 📚 Paths`**

Find this block:

```markdown
## 📚 Paths

_No paths defined yet. The team will add curated learning paths over time._
```

Replace it with:

```markdown
## 📚 Paths

- [[5.1.0 - React-Native-Map|React-Native]] — from React fundamentals to contributing to the BaseProject. For Angular/.NET developers new to React.
```

- [ ] **Step 2: Verify**

Confirm the `## 🔗 Related` section and the `# 🎓 Learning Paths` heading are untouched, and the new bullet uses the alias wikilink form.

- [ ] **Step 3: Commit**

```bash
git add "05-Learning-Paths/5.0 - Learning-Paths-Map.md"
git commit -m "docs(learning-paths): list React Native path in map"
```

---

### Task 5: Final link-resolution check

**Files:** (read-only verification across the four files above)

- [ ] **Step 1: Confirm every wikilink resolves to a real file**

The target filenames (without `.md`) that must exist:
- `5.0 - Learning-Paths-Map`
- `5.1.0 - React-Native-Map`
- `5.1.1 - React-Native-Roadmap`
- `5.1.2 - React-Native-Resources`

Check each `[[...]]` target in all four files matches one of these names exactly (the alias after `|` is display text and need not match).

- [ ] **Step 2: Confirm no stray `.gitkeep` is needed**

The `5.1 - React-Native/` folder now contains three real files; no `.gitkeep` is required.

- [ ] **Step 3: Confirm the section is committed**

```bash
git status --short
```
Expected: no uncommitted changes under `05-Learning-Paths/` (the pre-existing `.obsidian/graph.json` and `Screenshots/` changes are out of scope and may remain).
