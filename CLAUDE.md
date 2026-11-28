# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project status

Planning only: the repo currently contains `PRD.md` (requirements) and `STEPS.md` (build order). `index.html` has not been written yet. The docs are written in Korean; keep them and the UI text in Korean.

Read `PRD.md` before implementing: its section 9 is the acceptance checklist, and `STEPS.md` defines the build order (skeleton → features → design → verification), done in that order.

## Commands

There is no build, lint, or test tooling, and none should be added. The app is a single static file: open `index.html` directly in a browser. Verify changes by opening it and exercising the features by hand (including a page reload to check persistence).

## Architecture constraints

- **Everything lives in one file, `index.html`**: HTML, CSS and JS inline. No external libraries, servers, or build step.
- **Persistence is localStorage only**, written on every change (add, delete, check, edit) and restored on load. Missing or corrupt stored data must fall back to an empty list rather than throwing.
- Todo shape: id, text, category (`업무` / `개인` / `공부`), importance (`높음` / `보통` / `낮음`, default `보통`), done flag. Exactly these three categories; adding or removing categories is out of scope. Stored items lacking importance are treated as `보통`. No sorting/filtering by importance.
- Rendering should be driven by that one list plus the active filter (`전체`/`업무`/`개인`/`공부`), so list, filter and progress stay in sync after every mutation.

## Behavior details easy to get wrong

- Progress ("2/5 완료 (40%)") and per-category done counts are always computed over **all** todos, not the filtered view. Handle 0 todos as "0/0 완료 (0%)" with no divide-by-zero.
- Add via Enter key or the [추가] button; ignore empty/whitespace-only input.
- Double-click or the [수정] button edits in place (same edit mode): Enter confirms, Esc cancels, and an empty result keeps the previous text.
- Importance is shown as a badge on each card and cycles 낮음 → 보통 → 높음 on click; its colors must not be confusable with the category colors.
- Each category has its own color, applied consistently to card marker, filter button and progress display. Layout must not break or scroll horizontally at ~360px width.
