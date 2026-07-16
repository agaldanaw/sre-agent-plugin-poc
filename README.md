# payload-sre-poc

POC Azure SRE Agent plugin used to validate what a plugin can and can't deliver. It ships **two skills** — `poc-mslearn-research` (Microsoft Learn research) and `poc-initial-investigation` (a **generic, placeholder-free** first-pass investigation skill) — and **one MCP server** (`poc-mslearn`, Microsoft Learn). Names are `poc-`prefixed to avoid colliding with existing skills / connectors.

## Layout
```
marketplace.json
plugins/
  payload-investigation-poc/
    plugin.json
    .mcp.json
    skills/
      poc-mslearn-research/
        SKILL.md
      poc-initial-investigation/
        SKILL.md
```

## Publish
Push this folder to a GitHub repo (keep `marketplace.json` at the repo root).

## Install (portal)
1. `https://sre.azure.com` → a **Running** agent where you have **SRE Agent Author/Administrator**.
2. **Builder → Plugins → Add marketplace** → `<org>/payload-sre-poc` (private repo → OAuth/PAT with **Contents: Read**, or GitHub App for GHE).
3. Open **payload-investigation-poc** → **Install** (expect "installed with 2 skills").

## Test
**Skill 1 — Learn research:** ask *"Using Microsoft Learn, what are the prerequisites to configure a managed identity connector?"* Confirm it loads `poc-mslearn-research` and returns Learn links (binds to whatever Learn MCP connector the agent has, e.g. `MSFTLearnMCP`).

**Skill 2 — generic investigation:** this is a **placeholder-free, connector-driven** version of the real `initial-investigation` skill. Test whether a fully generic skill works when delivered by a plugin — e.g. run it against a test incident (or ask the agent to use `poc-initial-investigation`) and confirm it queries the agent's **connected** App Insights / Kusto **without** any hardcoded cluster or resource name.

## Findings (validated)
- ✅ Plugins deliver **skills** (shown as "Managed by plugin" in Skill Builder).
- ❌ Plugins do **not** create MCP servers/connectors — confirmed by deleting the matching connector and reinstalling: nothing was created and no "Add as connector" appeared. Connectors are **manual, per-agent**.
- ⚠️ A skill's `tools:` are namespaced `<connector>_<tool>`, so hardcoding a connector name breaks unless a connector with that exact name exists. Keep skills connector-agnostic.
- ❔ Under test now: whether a **generic, placeholder-free** skill (`poc-initial-investigation`) investigates correctly using only the agent's connected telemetry.
