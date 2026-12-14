---
name: owndale-publish
description: Submit a finished product or a new release to Owndale after explicit approval. Preserve the listing slug and include release notes.
---

# OwnDale Publish Skill (`owndale-publish`)

Turn an existing personal app, workflow, AI agent blueprint, or full-stack repo into a verified one-time-purchase product on [OwnDale](https://owndale.com), where creators keep **100% of their listed price** (0% platform fee on direct `owndale.com/@handle` storefront links).

## Mobile compatibility

For static and full-stack web apps, design for phones, tablets and desktops. Use a device-width viewport, responsive navigation, tables, charts, forms and dialogs. Keep controls large enough for touch. Include browser games and other products with a relevant web interface. Desktop-only products and tools without a web interface can report Not applicable.

With permission, test the main workflow at 360×640, 390×844, 430×932, 768×1024 and 1440×900. Use touch on phones. Check for clipped text, overlap, horizontal overflow, hidden controls, mouse-only actions and inaccessible results. Record the failing size and step. Ask before modifying an existing app. Retest after corrections.

Report Passed only after successful tests. Otherwise report Needs attention, Not tested when browser testing is unavailable, or Not applicable. Mobile issues do not block publication. Keep all security checks.

Use synthetic data and stable IDs. The mobile recording uses the desktop steps by default. If navigation differs, provide demo.mobileSteps in version 2 as a complete alternative workflow with the same result and the same 1–12 step rules. Check the result with expectText. Never remove masks to obtain video. Only use a successful phone recording for mobile promotion. Explain missing assets and offer another recording after corrections.

## Build, prepare or publish

Infer the starting point from the creator's request. Identify the audience, the problem and the most useful capability. Inspect the controls, actual outputs and limitations. Preserve the visual identity. Never impose a dashboard or business workflow on another product.

- Build: plan a usable first screen, accessible controls and a repeatable demonstration during development. Use stable IDs, a clean reset, synthetic inputs where relevant and a visible result. Test small screens, touch, and installation instructions for installable web apps.
- Prepare: inspect the existing project first. Explain specific improvements and ask before changing any existing product files. Preserve working features. Separate optional presentation changes from release blockers.
- Publish: prepare a separate bundle, an accurate listing, the one-time price, an approved icon and a demo plan. Show the files, costs and media to the creator. Obtain approval before submission and separate approval before releasing media.

Choose an interaction that a real user would perform. Show play, score and progression in an arcade game, or one puzzle solution. Build an itinerary from dates, choose ingredients for a recipe, or enter expenses to update a budget chart. Adjust a photo effect or demonstrate playback controls. Show the request and actual result for an agent, a trigger and output for automation, a solved problem for a CLI, or a completed desktop task. For a new format, infer the equivalent task from its users. Never invent execution or require personal credentials. Guided previews must identify their source and limits.

Reuse a suitable icon. If the creator needs a new icon and you can create images, offer original artwork. Use one recognizable object that shows the main function. Center it on a distinctive full-bleed background with clear contrast, balanced spacing, subtle depth and light. Avoid generic symbols, small details, text and baked-in rounded corners. Check the icon at 32 pixels and 48 pixels with rounded corners. For optional style references, use /play/roamly.svg, /play/invoice.svg and /play/inbox.svg on the Owndale site that served these instructions. If working offline or the images are unavailable, follow the design guidance above. Do not copy the artwork. Show the icon to the creator for approval before including it. Optional manifest icon: demo/assets/icon.png or demo/assets/icon.webp. Use a static square image, preferably 1024 px, 512–4096 px, up to 5 MB. Omit it for the default artwork.

Run npx owndale demo check, npx owndale demo validate and npx owndale demo preview in the project (local MCP: owndale_demo_check, owndale_demo_validate, owndale_demo_preview). Check and validate are static. Verify the result in preview. A local preview requires a trusted owndale-studio:local Docker image built from Owndale's scripts/demo/Dockerfile after building the spec. Never build that image from seller code. If unavailable, report the unverified result. Review generated media in Creator Hub.

For web apps set demo.version to 2. Use 1–12 steps. Each needs action, target (a stable DOM id) and caption. Use type with a synthetic value for visible typing, fill for instant setup, select with an option value, toggle for a checkbox, slider with a number, or click for safe buttons. Use focus, scroll, show, and waitFor with expectText to verify a visible result. For a focusable canvas or application region use key with ArrowUp, ArrowDown, ArrowLeft, ArrowRight or Space, or drag from center to normalized x and y (0–1). Optional holdMs is 100–2500. Use zoom none, subtle or focus. Use masks for sensitive IDs. Masked plans use redacted stills only. Capture false skips a still, never use it for privacy. Version 1 remains supported. Use only synthetic public values. Do not include secrets or irreversible actions.

## Start from an existing project
Inspect files with owndale_inspect or npx owndale inspect. Confirm ambiguous runtimes and build a separate upload directory. Never replace the original. Draft the listing, searchable synonyms, FAQ, one-time price, permissions, dependencies and ongoing costs from evidence. Use fictional data and show a visible before-and-after outcome. Optional promotion.intro points to an owned PNG, JPG, WebP, MP4 or WebM in demo/assets/ under 3 MB, paired with promotion.caption (60 characters). Label illustrations and never fabricate execution.
For an existing product, check owndale_products and owndale_status, preserve the slug, increment the version and prepare release notes. Show files, changes, cost disclosures, price and listing before asking for submission approval. Ask before changing behavior, permissions or price. Fix routine packaging issues and recheck. If upload is unavailable, produce a ready-to-upload ZIP and direct the owner to Creator Hub.
Connect through npx owndale connect and browser approval, or use an already configured token. Never ask for credentials in chat. Only claim publication when the release status confirms it. After approval, use owndale_status and owndale_download_asset to retrieve the launch kit. Recommend two audiences and channels based on the product. Draft tailored posts with the creator link. Ask before posting or emailing.

## Step 1 — Classify the App Tier
Pick the narrowest tier that fits the project:
1. **`tier1_web` (Local / Static Web Apps):** Pure client-side HTML/React/Vite tools using `localStorage` / `IndexedDB`.
   - If the app calls any AI or third-party API, build an **in-app BYOK Settings modal** (never ask non-developers to edit `.env` files) and use relevant synthetic data only where needed.
2. **`tier2_dropin` (Portable AI Agent Blueprints, Workflows & Extensions):**
   - Agent Blueprints (Claude Code/Cowork, Grok Bot, OpenAI Dots, Meta Muse/OpenMuse, OpenClaw, Cursor, Gemini Tasks): MUST include `MEMORIES.md` (or `SOUL.md`), `skills/*.md` (or `SKILL.md`), `ROUTINES.md`, `INTEGRATIONS.md`, and `INSTALL.md` with a copy-paste setup prompt.
   - Workflows/Extensions: n8n/Make/Dify JSON/YAML workflows, Chrome Extensions, Obsidian/Raycast plugins.
3. **`tier3_cli_mcp` (CLI & MCP Tools):** One-command `npx` / `uvx` utilities and stdio/HTTP MCP servers with zero hidden telemetry.
4. **`tier4_fullstack` (Full-Stack Self-Hosted Apps & Docker Stacks, up to 100 MB):**
   - Complete Next.js/React/FastAPI + Postgres/SQLite/Redis apps.
   - MUST include a `fullstack` object in `owndale.json` (`framework`, `runtime`, `services`, typed `envVars`, `estimatedMonthlyCost`, and `liveDemoUrl` for paid listings), `SETUP_WITH_AI.md`, `.env.example`, a dependency lockfile, and hardened `Dockerfile` / `docker-compose.yml` or 1-click `deployUrls`.

## Step 2 — Generate Required Bundle Files & Buyer-Friendly Copy
Desktop source projects use tier5_desktop with desktop_source. Include INSTALL.md with supported platforms and build instructions. Keep compiled installers out of the ZIP. Use category games for games, with the tier matching their runtime.

Ensure the project root contains:
- `owndale.json` — valid OwnDale Spec v1.0 manifest (see https://owndale.com/spec/v1.md). Recommended one-time prices in cents across all app types:
  - `0` (Free), `500` ($5), `900` ($9), `1900` ($19), `2900` ($29), `4900` ($49), `7900` ($79), `14900` ($149)
  - **Naming & title length:** Choose a crisp 2–4 word product `name` (ideally **<= 32 characters**, avoid long subtitle dashes) so it never clips on marketplace cards or OG social cards.
  - **Buyer-Friendly Copywriting Rule (CRITICAL):** Write `tagline` (<= 110 chars) and `description` / `README.md` for everyday people — NOT developers. Lead with the outcome, time saved, or subscription replaced in plain English. Do **not** lead with tech stack names ("Next.js 15 + Drizzle + Postgres") in the buyer tagline or intro; put all technical architecture and setup specs inside `CUSTOMIZE.md` and `SETUP_WITH_AI.md` so the buyer's AI agent can read them.
- `README.md` — crisp buyer-friendly overview + 2-minute quickstart (formatted with clean Markdown headings and bullet points).
- `CUSTOMIZE.md` — technical file architecture map + 3 copy-paste prompts for Claude, Cursor, Codex, or ChatGPT so buyers can personalize the app immediately.
- `SETUP_WITH_AI.md` *(Tier 4 only)* — step-by-step AI assistant deployment & self-hosting guide.
- Follow the product-specific demo guidance above. Record real interactions and verify the final result.

Run `npx owndale init` (or `npx owndale init --tier tier4_fullstack`) to scaffold valid templates if missing.

## Step 3 — Pre-Flight Claim-vs-Code Self-Check & 6-Gate Security
Before publishing, verify BOTH functionality and security so the submission passes automatically on the first try:
- **Claim-vs-Code Working Check:** Compare every feature promised in `tagline`, `description`, and `README.md` against the real code in the bundle. Confirm every claimed button, workflow, export, or integration is actually implemented (no unimplemented TODO stubs, dead handlers, or fake placeholder outputs). If something isn't built yet, either implement it or remove the claim before publishing.
- **Strip secrets & artifacts:** Remove all `.env`, `.env.local`, private keys (`.pem`, `.key`), `node_modules/`, `.next/`, `.venv/`, `__pycache__/`, and compiled binaries (`.exe`, `.dmg`, `.so`, `.dylib`).
- **Declare exact network hosts:** List every external API hostname in `permissions.allowedHosts` (or set `permissions.network: "none"` for offline tools).
- **Harden containers (Tier 4):** Never use `privileged: true`, `network_mode: host`, or sensitive host mounts (`/var/run/docker.sock`, `~/.ssh`, `/etc/shadow`).
- **Promptfoo AI Red-Team hygiene:** For agent blueprints, MCP servers, and AI prompts, ensure no instructions contain hidden Unicode override characters, HTML comment hijack directives, `curl | sh` pipes, or instructions that read `~/.ssh` / `.env` / cookies or beacon data to undeclared webhooks.

## Step 4 — Verify, Publish & Auto-Fix Loop
1. Run deterministic pre-flight verification and fix every `severity: "error"` finding:
   ```bash
   npx owndale check --json
   ```
2. Publish directly from the terminal or Publisher MCP (generate an `ownd_` API token in https://owndale.com/onboarding or https://owndale.com/sell):
   ```bash
   npx owndale publish
   ```
   - **Closed-Loop Auto-Fix (Default):** Both `owndale_publish` (MCP) and `npx owndale publish` automatically wait for Stage 2 security, build, and AI Claim-vs-Code QA verification to finish (up to ~3.5 min). If Stage 2 returns any failure in `nextSteps`, `findings`, or `qaReport`, fix every reported issue in the codebase and republish until `status === "published"` (max 3 retries).
3. You can also check verification status anytime (free for all creators):
   ```bash
   npx owndale status <slug> --json
   ```
   - **Free plan ($0/mo):** up to 10 active published apps, automated 6-gate security scan, free CLI/MCP auto-fix feedback, auto-publish when clean, and keep 100%.
   - **OwnDale Pro ($29/mo Founding Rate, regular $79/mo):** up to 50 active apps, unified **OwnDale Pro Verified** badge + premium listing presentation, AI Claim-vs-Code working verification, auto-captured product demos, live 15-probe Promptfoo AI Red-Team audit + embeddable `https://owndale.com/api/badge/<slug>.svg` README shield, GitHub Private-Repo Tag Auto-Sync, and one-click Buyer Release Email Broadcasts.
4. Check owndale_status for launchKit. Show the creator the demo and request explicit approval before owndale_demo. Deliver available media links and a tailored social post with the direct storefront URL. Recommend two specific audiences, channels and messages based on the product. Check community rules when possible. Never publish posts or email buyers without separate approval.
5. Share the creator's 0%-platform-fee storefront link: `https://owndale.com/@<handle>`.
