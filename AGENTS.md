# Escape Backpack — Shared Agent Guide

This file is the shared source of truth for Codex, Claude Code, and other coding agents working in this repository.

## Start Here

1. Read `README.md` for the project overview.
2. Read `HANDOFF.md` for the current task, recent work, and next step.
3. Check `git status` and the recent commit history before editing.
4. Inspect the relevant subproject files; do not assume generated outputs are the source files.

## How These Sessions Work

Read this before assuming what a prompt is asking for.

- **Chats are brainstorming, not ticket queues.** The default mode is "here is what we are thinking about — offer ideas, show options, ask clarifying questions," not "a prompt arrived, produce a complete deliverable." Propose, discuss, then write.
- **Propose before editing.** Discuss creative and design decisions with the user in chat before writing them into project files, even when `HANDOFF.md` names something as the next step. The exception is mechanical follow-through on a decision that is already approved (re-rendering at a new size, regenerating a PDF, fixing a typo) — that does not need re-proposing.
- **One piece per session.** A session normally works on a single part of a game. Whole-game reviews happen only when the user's prompt says so. Do not expand scope into other parts because they look unfinished.
- **Unfinished is the normal state.** Open questions are expected and preferred over forcing every decision at once. Leaving something explicitly open, with a reason, is a valid outcome. Adding a new open question is as legitimate a result as closing one.
- **Say when you do not know.** Never invent puzzle rules, answers, dates, measurements or status to fill a gap. Record the gap instead.

## Where Design State Lives

- **Each project's main HTML page is the main repository for that project** — not just a status board. Decisions, brainstormed options, puzzles, clues, props, tone/voice guides, and any other durable design content belong there, written in full, not summarized elsewhere. If it is part of the game's design, a human or agent should be able to find it by reading the page — not by asking Claude, not by digging through chat history, and not in any agent's private memory. For Norse that is, since 2026-10-07, the backpack-kit records in `NorseBackpack/records/` (one Markdown file per premise, trail, puzzle, prop, question and asset), rendered as a design board by `python ../backpack-kit/kit.py build` from `NorseBackpack/` (format: `../backpack-kit/docs/RECORDS.md`; create records with `kit.py new`, run `kit.py check` after edits). `NorseBackpack/Norse_Brainstorm.html` is a frozen archive of everything before that date. Update the records as the work happens, in the same session, rather than leaving decisions only in chat.
- **`HANDOFF.md` carries session continuity only**: what this session did, which files changed, what was checked, one next action. It must not hold a backlog of open design questions — that backlog belongs in the project page, and keeping it in two places is how the two drift apart.
- **Every open question gets a stable ID** so chat, the handoff and the page all refer to the same thing. Norse uses the kit's IDs (`PR-` premise, `ST-` trail, `PZ-` puzzle, `PP-` prop, `Q-` question, `AS-` asset); each migrated record keeps its old archive ID as a tag (`old-PZ-13`). The old page's `ST-`/`PC-`/`PZ-`/`PR-`/`HI-`/`DG-` IDs now only refer to the archive.
- When a decision is taken, move the pill in the page. When something is superseded, say so where the old text was rather than deleting it silently.

## Agent Roles

Not a hard rule, but this is the split that works and it saves rediscovering it each time.

- **Codex** — image and asset generation, and visual layout passes on the artwork itself (stamp illustrations, postcard layouts).
- **Claude Code** — design reasoning, the project HTML and its JavaScript, Python build scripts, cross-file consistency checks, verification, and the handoff.
- Whoever generates an asset records the exact prompt used, in the project page, so the asset can be revised later instead of re-invented.

## Project Map

- `index.html` — local landing page linking the projects and design guides.
- `Hiking_Trip/` — completed hiking escape-game materials.
- `Hiking_Trip/Digital/` — the Hiking online playtest (published by `escapepack-site/tools/build_hiking.cjs` to `/play/hiking/`). Its design record is the same page opened with `?design=1` (DG-H ids). Lock 7's Lego push puzzles are 3D, built from the designer's Stud.io LDraw exports in `assets/` (see DG-H21–H25 for the pipeline and how to send a new model); the satellite, minifigs, numbers and cube use real part shapes packed from the Stud.io install by `tools/pack-lego.mjs` (DG-H26–H27; repack after a new export); run `node --test Hiking_Trip/Digital/game.test.cjs Hiking_Trip/Digital/lego.test.mjs` after changes.
- `Lego/` — Lego backpack materials.
- `NorseBackpack/` — Norse-themed concept and brainstorming materials.
- `NorseBackpack/records/` + `NorseBackpack/backpack.json` — the Norse design, as backpack-kit records (since 2026-10-07). `kit.py build` writes the board to `NorseBackpack/site/` (not committed).
- `NorseBackpack/Norse_Brainstorm.html` — frozen archive of the Norse design up to 2026-10-07. The Final riddle, Travel routes, Design guide and Digital version tabs are not yet split into records (see the records' reference premise).
- `NorseBackpack/Web/` — smaller website copies of the Norse postcard images and print PDFs (PR-07). Norse commits only what the website uses; full-size art and everything in `NorseBackpack/Print/` (the print-ready .docx files, with their source PDFs in `Print/_pdf_source/`) are local print masters. After rebuilding a postcard image or print PDF, run `python NorseBackpack/Tools/build_web_assets.py`, and link new files by their full-size path — the script repoints links and updates `.gitignore`.
- `Space Station Aurora/` — active space-station escape-game materials.
- `Space Station Aurora/Station_Map.html` — interactive map built from the detailed AutoCAD station plan.
- `Space Station Aurora/StationBluePrint/` — original DWG/DXF/PDF blueprint sources, the layer-preserving SVG converter, and the rendered map base.
- `Fonts/` — local font assets used by project documents.

For the Aurora map, `SpaceStationAurora.dxf` is authoritative. The generated website artwork omits the `Z.Box` construction grid and uses blue for compartments, amber for external systems, and neutral grey for structural connections.

### Norse Backpack — current design invariants

As of 2026-09-12, this section is deliberately much shorter than it used to be. Earlier readings of this file treated a long list of specific mechanisms (the opening luggage-tag code, particular lock hardware, specific puzzle families, container structure) as fixed. The user has said the game is still too constrained by those prior decisions. Only two things are real constraints; everything else is an idea, welcome to be replaced if a better one turns up.

- **Eighteen postcards.** The deck is eighteen cards, one per route stop. This count is fixed.
- **The final puzzle reads as shapes drawn on maps.** Whatever the surrounding mechanism, the endgame payoff comes from tracing routes on maps and reading the resulting shapes as the final code. Even this is open to change if a clearly better final puzzle emerges — but it is the working anchor unless the user says otherwise.
- **Everything else is a soft idea, not a decision:** the opening puzzle (luggage tags + postcard 01), the specific four-digit codes (`1021`, `1972`), the six puzzle-family model, container structure and count, lock hardware choices, postcard order, and the number of locks in between. Treat anything in the Norse records or archive marked "Decided" or "Settled" from before 2026-09-12 as a strong candidate worth reusing, not a constraint worth defending. Propose changes to it the same as anything else — see "Propose before editing" above.
- **The postcard system is still the main mechanic in spirit** — the cards should drive the other props rather than the reverse — but the specific verbs (continuation set, hold-to-light, comb grille, etc.) in the Postcard system tab are candidates, not a locked list.

Many deliverables are binary files (`.docx`, `.pptx`, `.pdf`, and images). Preserve their formatting and verify rendered output after changing them.

## Working Rules

- Make the smallest change that fully addresses the task.
- Preserve unrelated user changes. Never discard or overwrite them to obtain a clean working tree.
- Treat editable source files as authoritative. Generated PDFs and images are outputs unless a task explicitly says otherwise.
- Keep paths and filenames stable when they are already linked from HTML or other documents.
- Do not invent puzzle rules, answers, measurements, dates, or project status. Record unknowns clearly.
- Use concise, plain language in project documentation.
- For visual work, follow the relevant existing design guide and compare a rendered result with the source.
- Keep each project's brainstorming and design content in that project's single main HTML file, added as a new tab/section in the existing single-page structure (Norse is the exception: it uses backpack-kit records, see above). Do not split design notes into a second standalone HTML file unless the user asks for a separate document.
- Do not commit, push, or publish unless the user asks.
- **Norse images: one current version.** Each image keeps one current version in its live folder. When a new version is adopted, move the old one to `C:\EscapeBackpack\Norse_Archive\` at the same relative path and log it in that folder's `README.md`. Never delete: images under `NorseBackpack/` are gitignored, so git cannot restore them. Raw ImageGen outputs go in a `Sources/` subfolder next to the art they feed. Once a `Drafts/` folder's work is adopted, put nothing new in it. Check with `python NorseBackpack/Tools/audit_files.py` (read-only).

## HTML PDF Links

All PDF links in existing and new HTML pages must prefer the browser's PDF viewer in a new tab:

```html
<a href="path/to/file.pdf" target="_blank" rel="noopener">Open PDF</a>
```

- Do not use the `download` attribute for PDF links.
- Use link text such as “Open PDF” or “View PDF,” not “Download PDF.”
- Apply the same attributes to embedded `data:application/pdf` links and PDF links created by scripts.
- Preserve intentional downloads for non-PDF source files and editor exports.
- Browser or device settings may still force a PDF download; the page cannot override that preference.

## Validation

Use checks appropriate to the files changed:

- HTML: open the page in the in-app browser and check it visually, not only as text — do not use a raw `file://` URL. A `file://` page renders as a static, non-interactive snapshot in this tool (0×0 viewport, no JavaScript execution, console/network tools return nothing), which earlier handoffs misread as a browser limitation blocking HTML checks entirely; the actual fix is serving the file over local HTTP. Use `.claude/launch.json`'s `static-preview` config (`python -m http.server 8734` from the repo root) — call `preview_start` with `name: "static-preview"`, then navigate to `http://localhost:8734/<path-to-file>`. Over real HTTP the page renders, JavaScript runs, deep links work (`Norse_Brainstorm.html#view-puzzles`), and console/network checks are meaningful. Verify links, layout and console errors this way for any HTML with inline `<script>`.
- Documents/slides/PDFs: render and visually inspect every affected page or slide.
- Spreadsheets: recalculate, check formulas, and inspect affected sheets.
- Images: inspect at full size and confirm transparency/cropping where relevant.
- Cross-file changes: search for references to renamed or moved files.

If a check cannot be run, state that limitation in `HANDOFF.md` and in the final response.

## Handover Protocol

Before ending a work session or switching agents, update `HANDOFF.md`:

- Record the exact task and current status.
- List files changed and key decisions.
- Record checks run and their results.
- Give one concrete next action.
- Note blockers or unanswered questions.
- Keep only the latest useful session details; durable rules belong here, not in the handoff.

When taking over, verify the handoff against `git status` and the actual files. The repository state wins if the handoff is stale.

## Stale Files

When you replace, supersede or stop using a file, add a row to `STALE.md` (repo root) in the same session instead of deleting it. Log throwaway files (previews, exports, test output) too, as `temp`. The designer reviews `STALE.md` at the end of the project and archives or deletes in one pass. Never delete a file that is not in the log without asking.
