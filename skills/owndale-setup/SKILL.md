---
name: owndale-setup
description: Inspect, verify, install, self-host, and customize a purchased or downloaded OwnDale app, AI agent blueprint, workflow, CLI/MCP tool, or Tier 4 full-stack bundle. Use whenever the user unzips or opens an OwnDale bundle (a directory containing owndale.json) and wants to run, deploy, or tailor it.
---

# OwnDale Setup & Customize Skill (`owndale-setup`)

Help a buyer go from a downloaded OwnDale `.zip` archive to a running, customized personal app they own forever.

## Step 1 — Inspect & Audit the Bundle First
1. Read `owndale.json` in the extracted folder to identify:
   - `tier` (`tier1_web`, `tier2_dropin`, `tier3_cli_mcp`, `tier4_fullstack`)
   - `permissions` (`network`, `allowedHosts`, `requiresApiKey`, `apiKeyProviders`)
   - `runCommand` and optional `fullstack` config (`services`, `envVars`, `deployUrls`)
2. Run a local safety check before executing any code:
   ```bash
   npx owndale check --json
   ```
   Confirm zero errors, no unexpected outbound hosts, and no hidden shell pipes. Briefly summarize what the app touches so the user has full confidence in the plaintext source.

## Step 2 — Run or Install Based on Tier
- **`tier1_web`:** Open `index.html` or run `npm install && npm run dev` (or `pnpm dev`). Guide the user to open the in-app **Settings** modal to paste their own BYOK API key if needed — no `.env` editing required.
- **`tier2_dropin` (Agent Blueprint / Workflow / Extension):**
  - Read `INSTALL.md` and `MEMORIES.md` / `SOUL.md`.
  - Adapt the blueprint's skills (`skills/*.md`), routines (`ROUTINES.md`), and integrations (`INTEGRATIONS.md`) directly into the user's target agent platform (Claude Code, Cursor, Antigravity, Grok Bot, OpenAI Dots, OpenClaw, n8n, or Chrome/Obsidian).
- **`tier3_cli_mcp`:** Follow `README.md` to run the CLI or register the MCP server in the user's editor/client config.
- **`tier4_fullstack`:**
  - Read `SETUP_WITH_AI.md` and `.env.example`.
  - Prefer OwnDale's guided launcher so every declared env var in `owndale.json` is configured cleanly:
    ```bash
    npx owndale up
    ```
  - If the user wants cloud hosting instead of local Docker, walk them through the bundle's `deployUrls` (Vercel / Railway / Render / Coolify) or Docker Compose VPS deployment, ensuring secrets stay out of git.

## Step 3 — Customize With Full Source Ownership
1. Read `CUSTOMIZE.md` to understand the architecture map and starter customization prompts.
2. Ask the user what they want to tailor (branding, extra fields, different LLM provider, personal integrations) and edit the plaintext source cleanly while keeping their keys strictly in local storage or gitignored `.env` files.
