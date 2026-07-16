---
name: poc-mslearn-research
description: "Read-only Microsoft Learn research: look up documentation, configuration guidance, and how-to references for a product/error scenario, and return documentation-grounded findings with links."
---

# Microsoft Learn Research (POC)

Connector-agnostic POC skill. It has **no** resource-specific values (no cluster names, no App Insights IDs, no `{{placeholders}}`) and **no hardcoded connector-name tools** — it relies on whatever Microsoft Learn MCP connector the agent already has (e.g. `MSFTLearnMCP`). That makes it a clean test of skill-only distribution via a plugin.

## Goal
Given a product/error scenario, search Microsoft Learn and return documentation-grounded links and guidance.

## When to use
- A product-type or configuration question
- Interpreting an error code / message against official docs
- Prerequisites, permissions, networking, identity, packaging, or publishing guidance

## Inputs to gather first
Product type, exact error text, error code / HTTP status, failing operation, impacted resource type, configuration concept. Infer product type only from explicit evidence — do not guess.

## Flow
1. Form a narrow query from product type + the most specific fact (exact error text or code). Broaden only if nothing relevant returns.
2. Use the agent's Microsoft Learn documentation tools to search, then open the most relevant result. Do not assume a specific connector name — use whichever Learn MCP tools the agent exposes.
3. Keep only results that match the observed product type and scenario.

## Output
- Scenario summary
- Search terms used
- Microsoft Learn references (title, URL, why relevant)
- Guidance summary (only what the docs support)
- Applicability (direct / partial / adjacent) and confidence

## Quality rules
- Microsoft Learn content only. Do not invent product behavior or steps.
- Distinguish observed facts from documentation guidance.
- If results are weak or ambiguous, say so.
