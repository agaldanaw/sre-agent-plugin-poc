# payload-sre-poc

POC Azure SRE Agent plugin used to validate what a plugin can and can't deliver. It ships **three skills only** — `poc-mslearn-research` (Microsoft Learn research), `poc-initial-investigation` (a **generic, read-only, investigation-only** first-pass skill), and `poc-signal-triage` (a **generic, read-only triage/classification** skill authored as a **multi-file skill** with `contexts/` + `references/` subfolders). **No `.mcp.json` / connector** — we proved plugins don't provision connectors, so this is skills-only and connector-agnostic. Names are `poc-`prefixed to avoid colliding with existing skills.

## Layout
```
marketplace.json
plugins/
  payload-investigation-poc/
    plugin.json
    skills/
      poc-mslearn-research/
        SKILL.md
      poc-initial-investigation/
        SKILL.md
      poc-signal-triage/                # multi-file skill (packaging test)
        SKILL.md
        contexts/
          triage-procedure.md
        references/
          signal-categories.md
          evidence-checklist.md
```

## Publish
Push this folder to a GitHub repo (keep `marketplace.json` at the repo root).

## Install (portal)
1. `https://sre.azure.com` → a **Running** agent where you have **SRE Agent Author/Administrator**.
2. **Builder → Plugins → Add marketplace** → `<org>/payload-sre-poc` (private repo → OAuth/PAT with **Contents: Read**, or GitHub App for GHE).
3. Open **payload-investigation-poc** → **Install** (expect "installed with 3 skills").

## Test
**Skill 1 — Learn research:** ask *"Using Microsoft Learn, what are the prerequisites to configure a managed identity connector?"* Confirm it loads `poc-mslearn-research` and returns Learn links (binds to whatever Learn MCP connector the agent has, e.g. `MSFTLearnMCP`).

**Skill 2 — generic investigation (read-only):** a **placeholder-free, connector-agnostic** version of the real `initial-investigation` skill that **only investigates** — it takes no incident actions (no acknowledge / mitigate / resolve / assign / post). Ask the agent to use `poc-initial-investigation` (or run it against a test incident) and confirm it queries the agent's **connected** App Insights / Kusto **without** any hardcoded cluster or resource name, and returns findings only.

**Skill 3 — signal triage (read-only, multi-file):** a **multi-file** skill (`SKILL.md` + `contexts/` + `references/`) that classifies a reported signal into a category and recommends the next investigation direction — **read-only**, no actions. This is the **packaging test**: after install, confirm the plugin shipped the *nested* files, not just `SKILL.md`. Ask the agent to use `poc-signal-triage` on a test signal and confirm it (a) follows the procedure from `contexts/triage-procedure.md`, (b) applies the taxonomy in `references/signal-categories.md`, and (c) uses the evidence list in `references/evidence-checklist.md` — all connector-agnostic and placeholder-free.

## Findings (validated)
- ✅ Plugins deliver **skills** (shown as "Managed by plugin" in Skill Builder).
- ❌ Plugins do **not** create MCP servers/connectors — confirmed by deleting the matching connector and reinstalling: nothing was created and no "Add as connector" appeared. Connectors are **manual, per-agent**.
- ⚠️ A skill's `tools:` are namespaced `<connector>_<tool>`, so hardcoding a connector name breaks unless a connector with that exact name exists. Keep skills connector-agnostic.
- ✅ A **generic, placeholder-free** skill (`poc-initial-investigation`) investigates correctly using only the agent's connected telemetry.
- ✅ **Multi-file skills package via a plugin.** `poc-signal-triage` installed with its nested files intact — Skill Builder's detail pane lists `contexts/triage-procedure.md`, `references/signal-categories.md`, and `references/evidence-checklist.md` under **Files**, tagged to the `payload-investigation-poc` plugin. So a plugin skill can ship its `contexts/` + `references/` subfolders, not just a flat `SKILL.md`.
