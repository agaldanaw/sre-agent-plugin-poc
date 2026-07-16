# payload-sre-poc

POC Azure SRE Agent plugin with **one skill** (`poc-mslearn-research`) and **one MCP server** (`poc-mslearn`, Microsoft Learn). Names are `poc-`prefixed to avoid colliding with existing `mslearn-research` skill / `mslearn` connector. Resource-agnostic — no cluster names, no App Insights IDs, no placeholders — so it isolates one question: *does a plugin install and light up a skill + its MCP end to end?*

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
```

## Publish
Push this folder to a GitHub repo (keep `marketplace.json` at the repo root).

## Install (portal)
1. `https://sre.azure.com` → a **Running** agent where you have **SRE Agent Author/Administrator**.
2. **Builder → Plugins → Add marketplace** → `<org>/payload-sre-poc` (private repo → OAuth/PAT with **Contents: Read**, or GitHub App for GHE).
3. Open **payload-investigation-poc** → **Install** (expect "installed with 1 skill").
4. Plugin detail page → **Add as connector** for **poc-mslearn** (pre-filled from `.mcp.json`).

## Test
Ask the agent: *"Using Microsoft Learn, what are the prerequisites to configure a managed identity connector?"* Confirm it loads `poc-mslearn-research` (Builder → Skill builder) and returns Learn links via `poc-mslearn_microsoft_docs_search` / `_fetch`.

## Notes
- A plugin ships **skills + MCP only**; it **cannot** substitute `{{placeholders}}` in `SKILL.md`, so plugin skills must be generic/connector-driven.
- This POC intentionally does **not** cover Kusto/App Insights connector binding.
