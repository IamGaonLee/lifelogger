# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository nature

This workspace is in the **planning / early-prototype phase** of a Korean-language startup project. There is no build system, no package manager, no test suite — only (a) planning documents in Korean under `userfiles/*.md` and (b) standalone browser prototypes under `userfiles/창업/`. When asked to "run" or "test" something, default to opening the HTML files in a browser rather than looking for npm/build tooling.

All substantive product documentation is written in Korean. Preserve Korean text verbatim when editing; do not translate terminology (e.g. 타임라인, 수집기, 자연어 입력) unless explicitly asked.

## The two products in this repo

These are distinct — do not conflate them:

1. **Lifelogging AI platform (the actual startup)** — described in `userfiles/project-plan.md`, `userfiles/roadmap.md`, `userfiles/functional-spec.md`. Target: Korean university/exam students. Core loop: automatic desktop collection + fast manual entry + restricted natural-language entry → unified daily timeline → AI briefing. Planned stack (not yet implemented): Next.js + TypeScript + Tailwind web, Tauri + Rust desktop collector (Windows first), PostgreSQL, pluggable LLM (Gemma/Qwen candidates). Event-centric data model — every input (auto, manual, NL) normalizes into a single `Event` schema with `status` ∈ {confirmed, suggested, draft, deleted, rejected}. See `functional-spec.md` §6 before touching any data-shape discussion.

2. **종이공방 (paper-workshop) — internal team-collab prototype** — lives in `userfiles/창업/`. A PRD review / decision-log / poll / chat tool the team uses for itself. Not part of the lifelogging product. Contains two independent demos:
   - `index.html` — desktop feed mock.
   - `mobile.html` — iOS-framed mobile app with stack navigation across 5 tabs (home, prd-board, notif, me, + FAB compose sheet). Entry point is `proto-app.jsx` which mounts `<App/>` into `#app`. Screens live in `mobile-screens.jsx`, the phone chrome in `ios-frame.jsx`, icons in `icons.jsx`.

## Prototype mechanics (창업/)

Both HTML files load React 18 UMD + `@babel/standalone` from unpkg and use `<script type="text/babel">` — **JSX is transpiled in the browser at load time, there is no build step**. To view:

```
# any static server rooted at userfiles/창업/ works, e.g.
python3 -m http.server 8000 --directory userfiles/창업
# then open http://localhost:8000/mobile.html  or  /index.html
```

Editing `.jsx` files takes effect on hard refresh. Because there is no bundler:
- all modules share one global scope; `mobile-screens.jsx` declares top-level `const`s like `MT`, `PRDS_DATA`, `ME` and references globals like `window.Icon` set by `icons.jsx` — **script order in `mobile.html` matters** (`ios-frame` → `icons` → `mobile-screens` → `proto-app`).
- no imports; don't add ES module syntax.
- don't introduce TypeScript, JSX file extensions the browser won't recognize, or npm dependencies without first converting the whole prototype to a real build.

Mobile prototype navigation model (in `proto-app.jsx`): per-tab stacks held in one `stack` state object keyed by tab id; `nav.push` either switches tab (if pushing a tab-root screen) or appends to the current tab's stack; tapping an already-active tab resets that tab's stack to root. Screen components receive `{ nav, toast, params }`.

## Planning-doc conventions

- `project-plan.md` = product thesis, target, MVP scope, team, risks.
- `roadmap.md` = phased plan (0. 기획 → 1. MVP → 2. alpha → 3. beta → 4. launch → 5. post-launch). Uses **ordering, not calendar dates**, by design — do not add dates unless the user gives them.
- `functional-spec.md` = tech stack direction, IA, screens, Event schema, per-feature MVP scope. This is the authoritative reference when a question is "what does the product actually do / how is it shaped."

When the user asks for edits that touch scope (add/remove features, change platforms, change AI model), those decisions need to stay consistent across all three docs — update cross-references rather than leaving one doc contradicting another.

## Things not to invent

- There is no `package.json`, no lockfile, no lint/test/build commands. Don't fabricate them or instructions that assume they exist.
- There is no git repo initialized here. Don't run `git` commands expecting history.
- The lifelogging product has **no source code yet** — only specs. If asked to implement something, confirm whether the user wants scaffolding from scratch (choose a location, set up Next.js/Tauri/etc.) vs. just updating the spec.
