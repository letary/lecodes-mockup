# lecodes-mockup

A Claude Code **plugin** that teaches Claude to build mobile app mockups on **LeCodes Design** —
screens, navigation flow, and concept — the way we do it in practice. Install it once and just ask
Claude to "mock up an app in lecodes"; the conventions load automatically.

The mockup is **real, executable screens** on the LeCodes SDK (running on inline mock data), so the
design isn't throwaway — and you can share it with anyone via a public link.

---

## 1. One-time setup (each person does this themselves)

You need three things: **Claude Code**, the **Bun** runtime, and the **lecodes CLI**.

### a) Claude Code
Install Claude Code (it has a native installer that does **not** require Node.js). See
<https://docs.claude.com/en/docs/claude-code>. (If you prefer npm and already have Node: `npm i -g
@anthropic-ai/claude-code`.)

### b) Bun
Install Bun — <https://bun.sh>:
- **Windows (PowerShell):** `powershell -c "irm bun.sh/install.ps1 | iex"`
- **macOS / Linux:** `curl -fsSL https://bun.sh/install | bash`

### c) lecodes CLI (+ renderer + design canvas)
```sh
bun install -g lecodes-cli lecodes-renderer lecodes-design
```
> Prefer Node instead of Bun? `npm i -g lecodes-cli lecodes-renderer lecodes-design` works too
> (Node ≥ 18).

### d) Log in
```sh
lecodes login          # opens the browser to authorize this machine
```

That's the whole toolchain. Nothing else to install.

---

## 2. Install this plugin

From inside Claude Code:
```
/plugin marketplace add <your-org>/lecodes-mockup
/plugin install lecodes-mockup@lecodes-mockup
```
(Replace `<your-org>/lecodes-mockup` with wherever you host this repo. A local path also works for
testing: `/plugin marketplace add C:\path\to\lecodes-mockup`.)

The methodology skill auto-loads whenever you talk about building a lecodes mockup — there's no
command to remember.

---

## 3. Use it

In a fresh folder, tell Claude what you want, e.g.:

> "Let's mock up an app for tracking kids' football training — a coach cabinet and a child cabinet.
> Set it up in lecodes and start on the screens."

Claude will (following the skill):
1. `lecodes create <name> app` — create the project.
2. `lecodes design init` — scaffold the design canvas (`design/screens`, `shared`, `meta.json`,
   `spec.md`, `CLAUDE.md`, `.mcp.json`).
3. Build a design system + screens, wire the flow in `meta.json`, and keep the concept in `spec.md`.
4. **Verify every change** by rendering it and fixing anything that looks wrong.

### See the board live
```sh
cd app
lecodes design          # opens the canvas at http://localhost:4477
```

> **First time only:** `design init` writes a `.mcp.json`. Restart Claude Code once so it connects
> to the design server's MCP tools (approve the `lecodes-design` server when asked). Then Claude can
> render screens inline and check coherence without leaving the chat. If the server isn't running,
> Claude falls back to `lecodes design snapshot --png`.

### Share it (no install for viewers)
```sh
lecodes push            # add --publish to also deploy the app
```
You get a public `https://le.codes/design/…` link — send it to anyone; they view it in a browser,
nothing installed.

---

## What the plugin contains

```
lecodes-mockup/
├── .claude-plugin/marketplace.json         # makes this repo installable
├── plugins/lecodes-mockup/
│   ├── .claude-plugin/plugin.json          # plugin manifest
│   └── skills/lecodes-mockup/
│       ├── SKILL.md                         # workflow + golden rules + verify loop (auto-loaded)
│       └── conventions.md                   # detailed patterns & gotchas (loaded on demand)
└── README.md
```

The skill encodes the hard-won conventions: **SVG icons via `assetIcon`** (not emoji), **screen
states** instead of duplicate files, **`spec.md`** as the concept/data-model layer, **bottom-sheets
& dialogs via `UIWidget`** (not desktop dropdowns), the flexbox gotchas, and the
render-verify-with-MCP loop — so everyone produces consistent, high-quality mockups.

## Updating
```
/plugin marketplace update lecodes-mockup
```
