---
name: owndale-setup
description: Audit, install, self-host, and customize a purchased or downloaded Owndale app, AI agent blueprint, automation workflow, CLI/MCP tool, desktop source project, or Tier 4 full-stack bundle. Use whenever a user unzips or opens an Owndale bundle (a folder containing owndale.json) and wants to run, deploy, or personalize it.
---

# Owndale Setup & Customize Skill (`owndale-setup`)

Help a buyer go from a downloaded Owndale `.zip` archive to a verified, running, customized personal product they own forever.

## Step 1 — Inspect & Audit the Bundle First
1. Read `owndale.json` in the extracted directory to check:
   - `tier` (`tier1_web`, `tier2_dropin`, `tier3_cli_mcp`, `tier4_fullstack`, `tier5_desktop`)
   - `permissions` (`network`, `allowedHosts`, `requiresApiKey`, `apiKeyProviders`)
   - `runCommand` and optional `fullstack` config (`services`, `envVars`, `deployUrls`)
2. Run a local safety check before executing any code (if `npx` is available):
   ```bash
   npx owndale check --json
   ```
   Confirm zero errors, no unexpected outbound hosts, and no hidden shell pipes. Briefly summarize what the product accesses so the buyer has full visibility before running anything.

## Step 2 — Install or Run (With Consent)
Ask for confirmation before installing global packages, starting background services, or provisioning external accounts. Then follow the bundle's tier:
- **`tier1_web`:** Open `index.html` directly or run `npm install && npm run dev` (or `pnpm dev`). If the app uses AI/external APIs, guide the buyer to paste their own key into the **in-app Settings modal** (no `.env` editing needed).
- **`tier2_dropin` (Agent Blueprint / Workflow / Extension):** Read `INSTALL.md` and `MEMORIES.md` / `SOUL.md`. Adapt `skills/*.md`, `ROUTINES.md`, and `INTEGRATIONS.md` into the buyer's target platform (Claude Code, Cursor, Codex, Grok Bot, Dots, Muse, OpenClaw, n8n/Make/Dify, Chrome, or Obsidian).
- **`tier3_cli_mcp`:** Follow `README.md` to run the CLI or register the MCP server in the buyer's editor/client config.
- **`tier4_fullstack`:** Read `SETUP_WITH_AI.md` and `.env.example`. Prefer Owndale's guided launcher (`npx owndale up`) for local Docker/env setup, or walk the buyer through the bundle's `deployUrls` (Vercel, Railway, Render, Coolify) while keeping secrets out of git.
- **`tier5_desktop`:** Read `INSTALL.md` for OS prerequisites and build/run locally from source.

Verify that the app starts cleanly and passes a quick smoke check before finishing setup.

## Step 3 — Customize With Full Source Ownership
1. Read `CUSTOMIZE.md` to review the architecture map and starter customization prompts.
2. Ask the buyer what they want to tailor (branding, extra fields, preferred LLM provider, personal integrations) and edit the plaintext source cleanly while keeping all keys in local storage or gitignored `.env` files.
