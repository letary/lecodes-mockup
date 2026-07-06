# LeCodes Design — conventions & patterns (reference)

Detailed reference for the `lecodes-mockup` skill. Read the project's own `design/CLAUDE.md` first —
it ships with the tool and wins if anything here is out of date.

## The UI model

- Fluent, code-first. Elements are built by **global factory functions** (`UIScreen`, `UIColumn`,
  `UIRow`, `UIText`, `UIButton`, `UIImage`, `UIInput`, `UIScrollable`, `UISpacer`, `UIWidget`, …) —
  **no imports** for the SDK. Configure by chaining `.style({...})` and `.onClick(...)`.
- Children are plain arrays; `null` / `false` entries are skipped (that's conditional rendering).
- Layout is **flexbox (Yoga)**, logical px, screen space **Y-down**. Colours are **hex strings**.
- Capture a nested ref with an assignment inside the array: `label = UIText("Hi")`.

## Project shape

```
app/                      # the lecodes project (lecodes create)
  main.ts                 # entry (the real app; not touched during mockup)
  design/
    screens/<id>.ts       # one screen per file, default-exports a screen (or a state function)
    shared/
      tokens.ts           # colors (hex), spacing, radius, font scale
      icons.ts            # Icon() wrapper over assetIcon
      components.ts       # reusable building blocks
    meta.json             # screens (pos/role/group/desc) + groups + edges  ← developer owns pos
    spec.md               # concept: data model, actors, rules & decisions
    CLAUDE.md             # authoritative conventions (read first)
```

Screens are **islands**: a screen imports ONLY from `../shared/`, never another screen, and takes no
props. All relational info lives in `meta.json`.

## Design tokens (light theme example)

```ts
export const colors = {
  bg: "#F4F6F5", bgSoft: "#FFFFFF", card: "#FFFFFF", cardHi: "#EEF1EF", border: "#E4E8E6",
  text: "#131A17", muted: "#606B65", faint: "#98A29C",
  accent: "#15A34A", accentDim: "#0E7C38", accentSoft: "#E7F6ED", onAccent: "#FFFFFF",
  danger: "#E5484D", dangerSoft: "#FDECEC", warn: "#E08600", warnSoft: "#FCF0DD",
  info: "#2E82F5", infoSoft: "#E8F1FE",
}
export const spacing = { xs: 4, sm: 8, md: 16, lg: 24, xl: 32 }
export const radius = { sm: 8, md: 12, lg: 18, xl: 26, pill: 999 }
export const font = { h1:{fontSize:28,fontWeight:700}, h2:{fontSize:22,fontWeight:700},
  h3:{fontSize:18,fontWeight:600}, body:{fontSize:16,fontWeight:400},
  bodyStrong:{fontSize:16,fontWeight:600}, small:{fontSize:14,fontWeight:400},
  label:{fontSize:13,fontWeight:600}, tiny:{fontSize:12,fontWeight:500} }
```

Always set `bgColor` and text `color` explicitly — the default screen background is black and the
default fontSize is 14.

## Icons — `assetIcon`, runtime-tinted

`assetIcon("pack:name")` is a compile-time macro (arg must be a **string literal**) that vendors an
SVG from the registry into `design/assets/icons/` — commit those + `icons.lock.json` +
`ICON-NOTICES.md` for offline, deterministic builds. Wrap it so screens keep a stable API:

```ts
// shared/icons.ts
export type IconName = "ball" | "chat" | "user" | "bell" | "check" /* … */
const source = (name: IconName) => {
  switch (name) {
    case "ball":  return assetIcon("tabler:ball-football")
    case "chat":  return assetIcon("lucide:message-circle")
    case "user":  return assetIcon("lucide:user")
    case "bell":  return assetIcon("lucide:bell")
    case "check": return assetIcon("lucide:check")
    // …one literal per icon
  }
}
// Colour is a RUNTIME value → tint via the style prop, NOT the macro's { color } option
export const Icon = (name: IconName, size = 24, color: string = colors.text) =>
  UIImage(source(name)).style({ width: size, height: size, tintColor: color })
```

> `assetIcon("lucide:bell", { color: colors.accent })` works only because the token is *literally in
> the call*. `assetIcon(x, { color })` where `color` is a param does **not** tint → black icon. Use
> `.style({ tintColor })` for dynamic colour. Both render correctly in headless snapshots.

## Screen states (variants without extra files)

```ts
type State = "default" | "empty"
export default (state: State = "default") =>
  UIScreen([
    Header(child),
    state === "empty"
      ? EmptyState("Вы ещё не в группе", "join-group")   // button name for the edge
      : UIScrollable(items.map(Card)),
    TabBar(tabs, "home"),
  ]).style({ bgColor: colors.bg })
```

- Union members = the states, in order; `= "default"` is canonical (what a bare render shows).
- Derive per-state data at the top: `const items = state === "empty" ? [] : MOCK`.
- Edges can target a state: `{ "from": "x", "to": "home@empty", ... }`.
- Snapshot a state: `lecodes design snapshot home --state empty` or `--all-states`.

Good uses: list vs empty vs loading vs error; create vs edit form; direct vs group chat.

## Bottom sheet & confirm dialog (mobile pickers)

Real implementation: a **`UIWidget`** created once at module scope, shown over the current screen,
with `overlayColor` as the scrim and a `transform: translateY` slide-up (+ drag-to-dismiss via
`onTouchStart` → `ev.track({ claim: "pan-y" })`, dismiss on `onOverlayTap`). In the **mock**,
represent each as a `role: "modal"` screen: a full-screen scrim button + the sheet/card.

```ts
// Bottom sheet: scrim + rounded sheet pinned to the bottom
export const BottomSheet = (title: string, body: UINodeChild[]) =>
  UIColumn([
    UIButton([]).style({ name: "scrim", position: "absolute", top:0,left:0,right:0,bottom:0,
                         bgColor: "rgba(17,24,20,0.5)" }),
    UISpacer(),
    UIColumn([ /* grab handle, title row + close, ...body */ ])
      .style({ bgColor: colors.bgSoft, borderTopLeftRadius: 22, borderTopRightRadius: 22,
               pb: "safe-bottom-comfort" }),
  ]).style({ flexGrow: 1 })
```

A destructive confirm ("Cancel training?") is a **centered dialog** (scrim + centered card, warning
icon, red destructive button + neutral cancel) — a decision, not a selection. Wire it from the
triggering field's `name` via an edge (`{ activator: "cancel-training", to: "dialog-cancel" }`).

## meta.json

```json
{
  "screens": {
    "login": { "role": "auth", "group": "Onboarding", "desc": "Phone login" }
  },
  "groups": { "Onboarding": { "desc": "First-run flow" } },
  "edges": [
    { "from": "login", "to": "code", "label": "get code", "activator": "get-code" },
    { "from": "code", "to": "home@empty", "label": "first sign-in", "activator": "confirm" }
  ]
}
```

- **Add new screens WITHOUT `pos`** — the board auto-places them next to their flow neighbours.
  Positions are the developer's; never rewrite them, never `arrange` a hand-laid board.
- `role`: the screen's *kind* — `list`, `detail`, `form`, `auth`, `modal`, `scanner`. `group`:
  user-facing area, 2–6 screens each. `activator`: the `name` of the element that triggers the edge.
- The live board rewrites `meta.json` (positions, formatting). When editing it by hand, anchor edits
  on stable text (desc/role/edge fields), not on `pos` values, or use `design_state` for the fresh
  copy.

## spec.md (the concept half)

Prose + tables for what never renders: **Data model** (one table per entity: fields, types, refs),
**Actors** (who + permissions), **Rules & decisions** (validation, notifications, edge cases, and
the *why*). Link screens with `[[screen-id]]`; `check_concept` flags broken links. Half-filled is
fine — it's the bridge to the backend.

## Full gotcha list

- `UIButton` / containers default to `flexDirection: "column"` — set `"row"` for a row.
- `flexShrink: 0` everywhere by default: equal columns need `flexBase: 0`; a long text beside a
  fixed element overflows/clips unless the fixed element sits in its own non-shrinking column, or
  the text column gets `flexShrink: 1`.
- Only `UIButton` / `UIScreen` / `UIWidget` take touches — wrap tappables in `UIButton`.
- No text ellipsis — keep mock strings short.
- `lineHeight: 1.5` means 1.5 **px**; a multiplier is `"1.5em"`.
- Emoji → tofu in headless. Use `assetIcon`.
- Whole screen scrolls → `UIScreen(...).makeScrollable()`; a region inside a fixed layout → a child
  `UIScrollable` with `flexGrow: 1, flexShrink: 1`.
- Pin a header + tab bar and scroll the middle: `UIScreen([ header, UIScrollable([...]).style({flexGrow:1,flexShrink:1}), TabBar ])`.
- Camera/scanner screens stay dark even in a light app — set light-on-dark colours explicitly there.

## Verify loop

After each batch: `check_screens` (compile) → `render_screen` (look at it) → fix → `check_concept`
(coherence). Fallback without the server: `lecodes design snapshot <id> --png [--all-states]` →
read the PNGs. Then `lecodes push` to share the public link.
