---
name: owndale-publish
description: Build a new commercial product, prepare an existing project for sale, or publish and update a verified release on Owndale (owndale.com). Use whenever a creator wants to build, inspect, package, design an icon or demo for, security-check, publish, or update an app, AI agent blueprint, automation workflow, CLI/MCP tool, desktop source project, or game on Owndale.
---

# Owndale Publish Skill (`owndale-publish`)

Help a creator **build**, **prepare**, **verify**, and **publish** a personal app, AI agent blueprint, automation workflow, CLI/MCP tool, desktop source project, or game on [Owndale](https://owndale.com) — where creators keep **100% of their listed price**.

Full manifest schema and demo specification reference: `https://owndale.com/spec/v1.md`.

## Step 0 — Pick the Right Mode
Infer the creator's starting point and preserve their product's natural visual identity (never force a dashboard onto a game, creative tool, or utility):
- **Build:** Agree on the target buyer, recurring task, and smallest complete first release. Plan a clean first screen, responsive layout, stable DOM `id`s for key controls, synthetic demo data, and clear reset behavior as you build.
- **Prepare:** Inspect the existing project first (`npx owndale inspect` or `owndale_inspect`). Explain specific blockers vs. optional polish and ask before changing any existing product files. Build releases in a separate output directory — never overwrite or break the original project.
- **Publish:** For updates, inspect the live listing (`owndale_products` / `npx owndale status <slug>`), preserve the existing `slug`, increment the semver `version`, preserve approved assets unless replacing them, and include release notes.

## Step 1 — Classify the Tier
Pick the narrowest tier that fits the product:
1. **`tier1_web` (Static / Local Web Apps):** HTML/React/Vite tools using browser storage. If it calls an AI or third-party API, include an **in-app BYOK Settings modal** (never ask non-developers to edit `.env`).
2. **`tier2_dropin` (AI Agent Blueprints, Workflows & Extensions):**
   - Agent Blueprints (Claude, Codex, Cursor, Grok Bot, Dots, Muse, OpenClaw, Gemini): include `MEMORIES.md` (or `SOUL.md`), `skills/*.md` (or `SKILL.md`), `ROUTINES.md`, `INTEGRATIONS.md`, and `INSTALL.md` with a copy-paste setup prompt.
   - Workflows & Extensions: n8n/Make/Dify JSON/YAML workflows, Chrome Extensions, Obsidian/Raycast plugins.
3. **`tier3_cli_mcp` (CLI & MCP Tools):** One-command `npx` / `uvx` utilities and stdio/HTTP MCP servers.
4. **`tier4_fullstack` (Full-Stack Self-Hosted Apps & Docker Stacks, up to 100 MB):** Include `fullstack` config in `owndale.json` (`framework`, `runtime`, `services`, typed `envVars`, `estimatedMonthlyCost`, and `liveDemoUrl` for paid listings), `SETUP_WITH_AI.md`, `.env.example`, lockfile, and hardened `Dockerfile` / `docker-compose.yml` or 1-click `deployUrls`.
5. **`tier5_desktop` (Desktop Source Projects):** Use `subtype: "desktop_source"` and include `INSTALL.md` with supported OS platforms, prerequisites, and local build steps. Exclude compiled installers/binaries.
- **Games:** Set `category: "games"` and choose the tier matching the runtime (`tier1_web` for browser games, `tier5_desktop` for desktop source).

## Step 2 — Prepare Required Files, Buyer Copy & Icon
Ensure the release folder contains:
- **`owndale.json`** (run `npx owndale init` or `npx owndale init --tier tier4_fullstack` to scaffold).
  - **Prices (cents):** `0` (Free), `500` ($5), `900` ($9), `1900` ($19), `2900` ($29), `4900` ($49), `7900` ($79), `14900` ($149). Free plan supports up to 25 active apps (up to 5 paid); Owndale Pro supports up to 50 active apps (free or paid).
  - **Product `name`:** Crisp 2–4 words (**<= 32 characters**, no long subtitle dashes) so it fits cleanly on cards and social previews.
  - **Human vs. Agent Copy Rule:** Write `tagline` (<= 110 chars), `description`, and `README.md` in plain, outcome-focused English for everyday buyers (lead with the problem solved and time/money saved — never tech-stack jargon). Put architecture maps, env vars, and technical setup inside `CUSTOMIZE.md` and `SETUP_WITH_AI.md`.
- **`README.md`** — Plain-English overview + 2-minute quickstart.
- **`CUSTOMIZE.md`** — Architecture map + 3 copy-paste customization prompts for Claude, Cursor, Codex, or ChatGPT.
- **`SETUP_WITH_AI.md`** *(Tier 4 only)* — Step-by-step AI deployment & self-hosting guide.
- **Product Icon (Required, Free & Pro):** Every listing must include a square PNG or WebP icon (1024×1024 recommended, 512–4096 px, <= 5 MB) at `demo/assets/icon.png` (or `.webp`) and declare `"icon": "demo/assets/icon.png"` in `owndale.json`. Reuse a suitable icon if one already exists. Otherwise, if you can generate images, create original square artwork: one recognizable symbol on a distinctive full-bleed background, no text, no baked-in rounded corners; check legibility at 32 pixels and 48 pixels with rounded corners. Optional style references: `/play/roamly.svg`, `/play/invoice.svg`, `/play/inbox.svg` — Do not copy the artwork. If image generation is unavailable, ask the creator to supply a square PNG or WebP icon. Show the icon to the creator for approval before publishing.

## Step 3 — Demo Media, Local Rendering & Mobile Readiness
- **Design a real, product-specific demo:** Show the core value with synthetic public data (never fake execution or expose real credentials). Examples: play, score, and progression for an arcade game; entering expenses to update a budget chart; input → finished PDF/calculation for a business tool; before/after for a creative app or Chrome extension; real terminal output for a CLI/MCP tool; trigger → result for an agent or workflow; for a new format, infer the equivalent task from its users.
- **Hybrid Creator Media (`media` in `owndale.json`):**
  - **Free plan:** Include `media.cover` (`demo/assets/cover.png`, 16:9 recommended, <= 5 MB) and up to 5 `media.screenshots` (`[{ "path": "demo/assets/screen-1.png", "caption": "..." }]`).
  - **Pro plan:** Include `media.cover`, `media.screenshots`, and optionally a creator-prepared `media.video` (`demo/assets/demo.mp4`, <= 15 MB, <= 60s) + optional 9:16 `media.socialVideo` (`demo/assets/social.mp4`). Owndale extracts media to R2, strips promo videos from the buyer's source `.zip`, runs a Gemini Vision authenticity & secret-leak check, and skips redundant server capture when `media.video` is supplied.
  - **Tier-specific local capture recipes:**
    - *Tier 1 (Web) & Tier 4 (Full-Stack):* Capture real screenshots or a short clip locally via Playwright, or declare `demo.version: 2` (1–12 declarative steps using stable DOM `id`s) for Owndale Pro auto-capture.
    - *Tier 2 (Extensions, Workflows & Agent Blueprints):* Capture real before/after browser screenshots, workflow execution screens, or trigger → output frames.
    - *Tier 3 (CLI & MCP):* Record real terminal execution with **VHS** (`.tape` → `.mp4`) or crisp terminal screenshots.
    - *Tier 5 (Desktop Source):* Capture real screenshots or a short screen recording on the target OS.
  - **One-command studio polish (Pro):** Run `npx owndale demo render <release-dir> --input raw.mp4` (or `--screens s1.png,s2.png`) to wrap real footage in Owndale's clean Remotion template (with automatic FFmpeg fallback) inside a temporary folder outside the release directory. Show the rendered cover/video to the creator for approval before publishing.
- **Check demo readiness:** Run `npx owndale demo check` and `npx owndale demo validate` (for `demo.version: 2` web plans).
- **Mobile responsiveness (web apps):** Ensure responsive viewport, touch-friendly controls, and no horizontal overflow at phone/tablet/desktop sizes (390×844, 768×1024, 1440×900). If phone navigation differs from desktop, provide `demo.mobileSteps`. Report actual test results honestly (`Passed`, `Needs attention`, `Not tested`, or `Not applicable`); mobile polish never blocks publication.

## Step 4 — Security, Claim-vs-Code Self-Check & Creator Approval
Before submitting, verify both safety and accuracy:
1. **Claim-vs-Code Check:** Confirm every feature promised in `tagline`, `description`, and `README.md` is actually implemented (no dead buttons, TODO stubs, or fake outputs).
2. **Hygiene:** Strip `.env*`, private keys (`.pem`, `.key`), `node_modules/`, `.next/`, `.venv/`, `__pycache__/`, and compiled binaries (`.exe`, `.dmg`, `.so`, `.dylib`).
3. **Permissions & Containers:** Declare all outbound API hostnames in `permissions.allowedHosts` (or `"network": "none"`). Never use `privileged: true`, `network_mode: host`, `/var/run/docker.sock`, or `curl | sh`.
4. **Run pre-flight checks:**
   ```bash
   npx owndale check --json
   ```
   Fix every `severity: "error"` finding and re-run until clean.
5. **Present Pre-Submission Summary for Explicit Approval:** Show the creator:
   - Included files & bundle size
   - Draft listing (`name`, `tagline`, `description`, declared permissions, any third-party API/infra costs)
   - Proposed one-time price (remember: creator keeps 100%)
   - Icon & demo plan summary
   **Wait for explicit approval before publishing.**

## Step 5 — Connect, Publish & Auto-Fix Loop
1. **Connect account (no secrets in chat):** Use `npx owndale connect` (browser-approved pairing) or an already configured `OWNDALE_TOKEN` environment variable. Never ask the creator to paste tokens or passwords into chat.
2. **Publish:** Run `npx owndale publish` (or call MCP tool `owndale_publish`). Both automatically wait for Stage 2 verification (security, build, and AI Claim-vs-Code QA).
   - If Stage 2 returns failures in `nextSteps`, `findings`, or `qaReport`, fix them in the release bundle and republish (up to 3 retries) until `status === "published"`.
   - If direct upload is unavailable, create a clean, check-passing ZIP and direct the creator to upload it in Creator Hub (`https://owndale.com/sell`).
3. **Confirm status:** Run `npx owndale status <slug> --json` and only announce publication once status confirms it.

## Step 6 — Review Media & Hand Off to Launch
- Remind the creator to review and approve any generated product demo in **Creator Hub** (`https://owndale.com/sell`) before it appears publicly.
- Share their 0%-platform-fee storefront link (`https://owndale.com/@<handle>`) and note they can copy their **0%-fee direct app share link** from Creator Hub → `My Apps`.
- Offer to switch to **`owndale-launch`** (`https://owndale.com/skills/owndale-launch/SKILL.md`) to draft launch posts and a promotion plan.
