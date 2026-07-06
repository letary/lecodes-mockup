---
name: lecodes-mockup
description: >-
  Build a mobile app mockup / prototype on LeCodes Design with Claude Code —
  screens, navigation flow, and concept. Use whenever the user wants to mock up,
  prototype, wireframe, or design an app's screens and flow using lecodes
  (mentions "lecodes", "lecodes design", "lecodes create", or "app mockup /
  prototype"). Covers the create → design → verify loop, UI/screen conventions,
  icons, screen states, spec.md, bottom-sheets & dialogs, and the render-verify
  loop. Assumes the lecodes CLI is installed and logged in (see the repo README).
allowed-tools: Bash, Read, Write, Edit, Glob, Grep
---

# Build an app mockup on LeCodes Design

LeCodes Design is a **code-first** screen prototyping canvas: each `design/screens/<id>.ts` is a
real, executable screen on the actual LeCodes SDK, running on inline mock data. You write screens,
the developer views them live on the canvas (`lecodes design`) or via a public link after
`lecodes push`. This is intent capture — real screens, real components, before any backend.

> **Prerequisite:** the `lecodes` CLI must be installed and you must be logged in. If commands fail
> with "not found" or auth errors, point the user to this plugin's README (Bun + `lecodes` install
> + `lecodes login`) — do this setup manually, don't auto-install.

## Workflow

1. **Create the project** (once): `lecodes create <name> <dir>` scaffolds a project (types +
   `main.ts`). For a monorepo, put it in a subfolder like `app/`.
2. **Init the design canvas** (once, inside the project): `lecodes design init` scaffolds
   `design/` — `screens/`, `shared/`, `meta.json`, `spec.md`, `CLAUDE.md`, a `tsconfig.json` + SDK
   types, and `.mcp.json`. **Read `design/CLAUDE.md` first** — it is the authoritative spec and may
   be newer than this skill.
3. **Establish the design system** in `design/shared/` before screens: `tokens.ts` (colors as hex,
   spacing, radius, font scale), `icons.ts`, `components.ts` (reused across every screen).
4. **Write screens**, one file each, register them in `meta.json`, wire edges. Keep each screen an
   island (imports only from `../shared/`).
5. **Verify every change** (see below) — look at what you built and fix overflow / clipping /
   contrast before reporting back.
6. **Share:** `lecodes push` (add `--publish` to also deploy) → the developer gets a public
   `le.codes/design/...` link. No install needed to view.

## Golden rules (these are where people trip)

- **Icons: use `assetIcon("pack:name")`, never emoji.** Emoji render as tofu boxes in headless
  snapshots. `assetIcon` is a compile-time macro that vendors a real SVG (lucide/tabler/heroicons/
  feather/bi/carbon) from the registry. **Colour gotcha:** `{ color }` only tints a *statically
  visible* literal/token in the call; for a **runtime** colour (a function param) tint via the
  **style** prop `.style({ tintColor: color })` instead, or the icon renders black. Browse names at
  https://icon-registry.jt3.ru.
- **One screen, multiple looks → screen states, not extra files.** Default-export a **function of a
  string-literal union**: `export default (s: "default" | "empty" = "default") => UIScreen([...])`.
  The union members ARE the states; the `= default` is canonical. Edges target `id@state`
  (`child-home@empty`). Use it for empty/loading/error, create/edit, direct/group, etc.
- **`spec.md` is the concept layer** — the data model (entities + fields), actors + permissions,
  and rules/decisions that never render as a screen. The mock data at the top of each screen is the
  first draft of the schema; promote stable entities into `spec.md`. Link screens with
  `[[screen-id]]`.
- **`meta.json` positions belong to the developer.** Add new screens **without `pos`** (the board
  auto-places them); add `role` (`list`/`detail`/`form`/`auth`/`modal`/`scanner`) and `group`
  (2–6 screens per group). Never reposition or regroup existing screens. Never run `arrange` over a
  hand-laid board.
- **Pickers & dialogs are `UIWidget` overlays, not desktop dropdowns.** On mobile a select/date/
  time picker is a **bottom sheet** (scrim + `overlayColor` + slide-up); a destructive confirm is a
  **centered dialog**. In the mock, represent each as a `role: "modal"` screen (scrim + sheet/card);
  in real code it's a `UIWidget` shown over the current screen.

## SDK / layout gotchas

- Everything is **global** — no SDK imports. Only import from `../shared/` and assets. Colours are
  **hex strings**.
- Layout is **flexbox (Yoga)**, logical px, Y-down. `UIButton` and containers default to
  **`flexDirection: "column"`** — set `"row"` explicitly for a row. `flexShrink: 0` is the default,
  so: equal-width cells need `flexBase: 0`; a long text next to another element **overflows** unless
  you put the fixed element in its own non-shrinking column.
- Only `UIButton`, `UIScreen`, `UIWidget` receive touches — wrap anything tappable in a `UIButton`
  and give it a `name` if an edge points at it (the edge's `activator`).
- No text truncation/ellipsis — keep mock strings short enough not to wrap awkwardly.

## Verify loop (do this after every batch of edits)

Prefer the **design MCP tools** when the server is running (they use the warm cache and return
images inline — much faster than files):

- `check_screens` — fast compile check ("did I break anything?").
- `render_screen` (id, state?, format) — see what a screen actually looks like, inline PNG.
- `check_concept` — spec.md `[[links]]` resolve + which screens lack a `role`.
- `design_state` — live screens + states + edges (fresher than re-reading meta.json).
- `board_activity` — what the developer just did / which screen is selected (call at turn start).

> The MCP tools appear only when the design server is running **and** the session picked up
> `.mcp.json` (restart Claude Code after `design init` the first time; approve the `lecodes-design`
> server). **Fallback when the server is down:** `lecodes design snapshot <id> --png` (and
> `--all-states`) writes PNGs to `design/.snapshots/` — read them with the Read tool.

Always **look at the rendered screen** and fix overflow, overlap, unreadable contrast, or
off-screen content before saying it's done.

## Full reference

See [conventions.md](conventions.md) for the detailed UI model, reusable component patterns
(buttons, tab bar, cards, chat scaffold, bottom sheet, confirm dialog), a worked screen-state
example, and the complete gotcha list.
