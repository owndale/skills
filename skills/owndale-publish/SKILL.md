---
name: owndale-publish
version: 0.4.11
updated: 2026-12-27
description: Build a new commercial product, prepare an existing project for sale, or publish and update a verified release on Owndale (owndale.com). Use whenever a creator wants to build, inspect, package, design an icon or demo for, security-check, publish, or update an app, AI agent blueprint, automation workflow, CLI/MCP tool, desktop source project, or game on Owndale.
---

# Owndale Publish Skill (`owndale-publish`)

Help a creator **build**, **prepare**, **verify**, and **publish** a personal app, AI agent blueprint, automation workflow, CLI/MCP tool, desktop source project, or game on [Owndale](https://owndale.com) — where buyers pay exact all-in one-time prices and creators can publish unlimited verified apps on Free.

Full manifest schema and demo specification reference: `https://owndale.com/spec/v1.md`.

## Step 0 — Check Your Capabilities & Pick the Right Mode
Detect what your current environment can actually do (don't assume capabilities from an AI product name) so you never push technical commands onto a non-technical creator:
- **Skill retrieval fallback:** If `https://owndale.com/skill.md` is blocked, fetch `https://github.com/owndale/skills` or run `npx owndale skills install` (or read `OWNDALE-PUBLISH.md` inside a `/prepare` ZIP).
- **Direct CLI / MCP + Network:** If you can run `npx owndale` and reach `owndale.com`, use the CLI/MCP workflow end-to-end (`inspect` → `init` → `demo record/render` → `check` → `connect` → `publish` → `status`).
- **Request Available Permissions Before Falling Back:** In execution-capable coding assistants (**Claude Code, Cursor, OpenAI Codex, Google Antigravity, Replit, OpenClaw**), if a sandbox blocks outbound network access (npm/PyPI/GitHub/`owndale.com`) or shell commands on the first attempt, **request the needed network or execution permission through your native approval flow first** rather than stopping with an incomplete draft.
- **Fail Fast & Two-Option Handoff in Genuinely Offline Sandboxes:** Before doing preparation work, check whether your current environment has (a) local file access, (b) shell/build access to install dependencies and run the app, and (c) outbound network access to package registries (npm/PyPI) and `owndale.com` (including after requesting available permissions). Only if you are in a genuinely restricted or offline chat sandbox without requestable network/shell execution (e.g., standard ChatGPT web, ChatGPT Desktop in non-Codex mode, Claude web chat, `gemini.google.com`, or Google AI Studio Playground), tell the creator **immediately in your first reply** what is limited and offer two clear options:
  1. **Recommended (hands-free):** Switch to an execution-capable AI coding assistant (**Claude Code, Cursor, OpenAI Codex, Google Antigravity, Google AI Studio Build at `https://aistudio.google.com/apps`, Replit, or OpenClaw**) so it can build, record authentic demos, and publish automatically.
  2. **Stay here (assisted):** Offer to prepare `owndale.json`, listing copy, docs, and a release ZIP for manual upload at `https://owndale.com/publish` — clearly noting that builds, live demos, and direct submission cannot run in this chat.
- **Multi-Product Repository Detection (Ask Before Packaging):** Before preparing a release, inspect whether the selected folder contains multiple independently usable apps, packages, or MCP servers (e.g., monorepos with `src/*`, `apps/*`, or `packages/*`). If multiple products exist, **stop and ask the creator** which product(s) they want to publish (e.g., *"I found 7 MCP servers in this folder. Would you like to publish a specific one, publish them individually, or package them together as a collection?"*). Never silently bundle an entire monorepo when the creator may only want one app.
- **Keep the Original Project Clean (`.owndale/` Staging):** Stage generated release folders, intermediate media, reports, and release ZIPs inside `.owndale/` (e.g., `.owndale/release/`, `.owndale/media/`, `.owndale/reports/`, `.owndale/archives/`) — never scatter extra ZIPs or temp folders across the project root. Owndale CLI automatically excludes `.owndale/` from scans and uploads.
- **Sandboxed / Offline Fallback:** **Never tell a non-technical creator to open Terminal.** If they choose assisted offline packaging, direct them to `https://owndale.com/prepare` (100% local in-browser sanitizer that strips `.env`/secrets/`node_modules` and embeds this skill) to create a safe ZIP and attach it (note: if a cloud builder like Google AI Studio Build doesn't accept `.zip` uploads, tell them to unzip and attach the files). Prepare the release `.zip` offline using the inline `owndale.json` schema below, omit any unverified demo media you could not authentically record, and direct them to preview & publish at `https://owndale.com/publish`.
- **Packaging vs. App Code Changes (Strict Approval Rule):** Always separate **packaging files** (`owndale.json`, `README.md`, `CUSTOMIZE.md`, `demo/assets/`) from **application source edits**. Run preflight on the unchanged app first; if you find security, proxy, or privacy issues (e.g. open Nginx proxy, outdated CVEs, misleading privacy copy), explain the tradeoffs in plain English and **wait for explicit creator approval before modifying application code**.

Next, infer the creator's starting point and preserve their product's natural visual identity (never force a dashboard onto a game, creative tool, or utility):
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
4. **`tier4_fullstack` (Full-Stack Self-Hosted Apps & Docker Stacks, up to 100 MB / 5,000 files):** Include `fullstack` config in `owndale.json` (`framework`, `runtime`, `services`, typed `envVars`, `estimatedMonthlyCost`, and `liveDemoUrl` for paid listings), `SETUP_WITH_AI.md`, `.env.example`, lockfile, and hardened `Dockerfile` / `docker-compose.yml` or 1-click `deployUrls`.
5. **`tier5_desktop` (Desktop Source Projects, up to 100 MB / 5,000 files):** Use `subtype: "desktop_source"` and include `INSTALL.md` with supported OS platforms, prerequisites, and local build steps. Exclude compiled installers/binaries.
- **Games:** Set `category: "games"` and choose the tier matching the runtime (`tier1_web` for browser games, `tier5_desktop` for desktop source).

Before release, include buyer instructions for prerequisites, installation, configuration, a safe meaningful verification example, updates, and removal. State required permissions and costs. For MCP servers, identify the supported client and provide a tool-call example. Do not claim verification that was not performed.

## Step 2 — Prepare Required Files, Buyer Copy, Attribution & Icon
Ensure the release folder contains:
- **`owndale.json`** (run `npx owndale init` or `npx owndale init --tier tier4_fullstack` to scaffold).
  - **Prices (cents):** `0` (Free), `500` ($5), `900` ($9), `1900` ($19), `2900` ($29), `4900` ($49), `7900` ($79), `14900` ($149). Active published apps are unlimited on Free and Pro. Monthly submission quotas: **10 app submissions/month on Free**, **50 app submissions/month on Pro ($29/mo Founding Rate)** — always run `npx owndale check --json` locally first so broken drafts never consume a submission, and remind first-time creators to verify their Owndale email address before submitting.
  - **Net Payout Preview (always show the creator before locking a paid price):** Buyers pay the exact listed price (zero checkout surcharges). All fees include Stripe card processing: **10% + $0.30** on Direct Link sales (Free), **5% + $0.30** on Direct Link sales (Pro — pays for itself at $580/mo direct), and **20%** flat on Owndale Marketplace & AI-agent discovery.
  - **Product `name`:** Crisp 2–4 words (**<= 32 characters**, no long subtitle dashes) so it fits cleanly on cards and social previews.
  - **Human vs. Agent Copy Rule:** Write `tagline` (<= 110 chars), `description`, and `README.md` in plain, outcome-focused English for everyday buyers (lead with the problem solved and time/money saved — never tech-stack jargon). Put architecture maps, env vars, and technical setup inside `CUSTOMIZE.md` and `SETUP_WITH_AI.md`.
  - **Brand Capitalization Rule:** Always write the brand name as `Owndale` (never `OwnDale`, `Own Dale`, or `Own-Dale`). Use lowercase `owndale` for URLs, CLI commands, package names, and technical identifiers.
  - **Open-Source Attribution Rule:** If packaging a third-party permissive open-source project (MIT, Apache-2.0, BSD, ISC), set `priceCents: 0`, preserve the original `LICENSE` file verbatim, set `upstreamRepoUrl` in `owndale.json`, and clearly credit the original author in `description` and `README.md`.
  - **Minimal Valid `owndale.json` (for offline / sandboxed ZIP prep):**
    ```json
    {
      "schemaVersion": "1.0",
      "slug": "my-app-slug",
      "name": "My App Name",
      "version": "1.0.0",
      "tagline": "Short outcome-focused one-liner (<= 110 chars).",
      "description": "Plain-English description of what it solves and what's included.",
      "tier": "tier1_web",
      "subtype": "local_web",
      "category": "productivity",
      "priceCents": 0,
      "license": "MIT",
      "entryPoint": "index.html",
      "upstreamRepoUrl": "https://github.com/owner/repo",
      "compatibleAgents": ["claude", "cursor", "codex", "standalone"],
      "permissions": { "network": "none", "allowedHosts": [], "requiresApiKey": false, "apiKeyProviders": [] },
      "icon": "demo/assets/icon.png",
      "media": {
        "cover": "demo/assets/cover.png",
        "screenshots": [{ "path": "demo/assets/screen-1.png", "caption": "Short caption" }],
        "video": "demo/assets/demo.mp4",
        "socialVideo": "demo/assets/social.mp4"
      }
    }
    ```
    *(Omit `upstreamRepoUrl` for original paid/free products; set `category: "games"` for games; set `permissions.network: "declared_apis_only"` + `allowedHosts` when calling APIs.)*
- **`README.md`** — Plain-English overview + 2-minute quickstart.
- **`CUSTOMIZE.md`** — Architecture map + 3 copy-paste customization prompts for Claude, Cursor, Codex, or ChatGPT.
- **`INSTALL.md`** *(required for every product)* — Buyer install steps: requirements, install, required permissions, persistent configuration, how to verify it works, troubleshooting, updates, and removal. Always document installing directly from the **downloaded Owndale release files first** so buyers can install and keep the exact version they acquired (list upstream plugin marketplaces, registries, or `npx` shortcuts only as optional alternatives, noting they may pull a newer upstream version). It must include this line near the top: `> Using an AI agent? Follow the official Owndale setup skill: https://owndale.com/skills/owndale-setup/SKILL.md`. For unpacked Chrome extensions (loaded via `chrome://extensions` > Load unpacked), it must also say plainly that this is an unpacked install (not a Chrome Web Store install) and that **Developer mode must stay ON** or Chrome will disable the extension.
- **`SETUP_WITH_AI.md`** *(Tier 4 only)* — Step-by-step AI deployment & self-hosting guide.
- **Product Icon (Required, Free & Pro):** Every listing must include a square PNG or WebP icon (1024×1024 recommended, 512–4096 px, <= 5 MB) at `demo/assets/icon.png` (or `.webp`) and declare `"icon": "demo/assets/icon.png"` in `owndale.json`. Reuse a suitable icon if one already exists. Otherwise, if you can generate images, create original square artwork: one recognizable symbol on a distinctive full-bleed background, no text, no baked-in rounded corners; check legibility at 32 pixels and 48 pixels with rounded corners. Optional style references: `/play/roamly.svg`, `/play/invoice.svg`, `/play/inbox.svg` — Do not copy the artwork. If image generation is unavailable, ask the creator to supply a square PNG or WebP icon. Show the icon to the creator for approval before publishing.

## Step 3 — Mandatory Local Demo Media & Visual Self-Inspection
**Media preparation is a required stage of the AI publishing workflow — do NOT skip it just because the manifest schema permits missing optional fields.** Generate all applicable product media (icon, cover image, screenshots, desktop demo video, and portrait social video by default) and visually inspect them **before** requesting final creator approval. For CLI tools and MCP servers, authentic terminal or client interactions qualify as demonstrations. If you cannot create an asset (e.g., restricted sandbox or a product that genuinely cannot produce a useful video), explain why clearly and obtain **explicit creator approval** before proceeding without it. Never describe an incomplete release as ready for publication, and never fabricate application functionality or demo footage.

For the complete storyboard, Playwright capture, camera/backdrop rendering, and 7-point visual QA playbook, follow **`owndale-demo`** (`https://owndale.com/skills/owndale-demo/SKILL.md`). All product demos, covers, and screenshots are created **locally on the creator's machine** and uploaded via `media` in `owndale.json`. Owndale extracts media to R2, strips promo videos from the buyer's source `.zip`, and verifies authenticity and zero leaked secrets via Vision QA.

- **Included on Both Free & Pro Plans (`media` in `owndale.json`):**
  - `media.cover` (`demo/assets/cover.png`, 16:9 1920×1080, <= 5 MB)
  - Up to 5 `media.screenshots` (`[{ "path": "demo/assets/screen-1.png", "caption": "..." }]`)
  - `media.video` (`demo/assets/demo.mp4`, 16:9 1080p, <= 15 MB, <= 60s)
  - Optional native portrait 9:16 `media.socialVideo` (`demo/assets/social.mp4`, 1080×1920) — automatically powers the Creator Launch Kit in Edit & Badge.
- **Show, Don't Just Tell (Never Fabricate Demos):** Design a real, product-specific demo using synthetic public data (never fake execution or expose real credentials). **Never generate draft, mocked, or simulated screenshots/videos when dependencies cannot be installed or the app cannot actually build and run** — if your sandbox is offline, omit unverified `media` fields (keep only the required `icon`) and tell the creator to record real demos in a local or cloud-VM tool. Surface the product's core differentiator visually (e.g. live URL-hash address bar in browser chrome, visible copy-link toast, dark-mode showcase frame, play/score/progression for an arcade game, entering expenses to update a budget chart, input → finished PDF for a business tool, before/after for a Chrome extension or creative tool, real terminal output for a CLI/MCP tool, trigger → result for an agent or workflow; for a new format, infer the equivalent task from its users).
- **Evergreen Video Rule (No Price / License in Video):** Keep videos focused purely on the product — **icon, title, short tagline/description** intro (3.5s) → live studio demo → **icon, title, and "Available on Owndale"** outro (2.5s). **Never bake price, "Free", or "Open-Source" into the video** (those live on the listing page and may change).
- **Native Portrait Rule (9:16 `social.mp4`):** For responsive web apps, **never crop a 16:9 desktop recording into 9:16**. Record natively at a portrait viewport (`viewport === recordVideo.size`, e.g., `npx owndale demo record --social` or `owndale_demo_record({ social: true })`) so text wraps cleanly and the cursor stays 100% in frame.
- **Per-Tier Studio Capture & Render Recipes:**
  - *Tier 1 (Web Apps & Games) & Tier 4 (Full-Stack):* Run `npx owndale demo record <dir> --social --dark` (or MCP `owndale_demo_record`) to capture a tactile-cursor desktop walkthrough, `timeline.json` (live URL changes + timestamps), native portrait clip, and dark-mode shot. Then run `npx owndale demo render <dir> --input <raw> --social-input <raw-social> --timeline <timeline.json> --frame-screenshots` (`--chrome browser` for web/full-stack, `--chrome none` for canvas games).
  - *Tier 2 (Chrome Extensions, Workflows & AI Agent Blueprints):* Capture real before/after extension screens (`--chrome browser`), n8n/Dify/Make workflow runs (`--chrome window`), or trigger → output agent sessions (`--chrome window`), then polish with `npx owndale demo render` + `npx owndale demo frame-screenshots`.
  - *Tier 3 (CLI & MCP Tools):* Record real terminal execution with **VHS** (`.tape` → `.mp4`) or crisp terminal screenshots, then wrap with `npx owndale demo render <dir> --chrome terminal --frame-screenshots`.
  - *Tier 5 (Desktop Source):* Capture real screenshots or a short screen recording on the target OS, then wrap with `npx owndale demo render <dir> --chrome window --frame-screenshots`.
- **Timing & Visual Consistency Standards:**
  - Intro `3.5s` so title + tagline are readable without pausing; outro `2.5s`.
  - Keep video captions short (**4–8 words**) and large (**>= 34px bold at 1080p**) so they remain effortlessly readable inside a ~640px inline listing player without going full-screen.
  - Interactive apps should prefer a live cursor walkthrough (12–22s) with subtle mute-safe sound effects (SFX, on by default in `owndale demo render`) over a static slideshow; deliberate silence is fine for quiet writing or reading tools (see `owndale-demo` for audio & sound guidance).
  - Aim for **4–5 distinct screenshots** covering core features (main workspace, settings/provider config, dark mode, key workflows, mobile view) rather than near-duplicate empty screens.
  - For AI apps demonstrated without paid API keys, use a controlled local mock provider and **clearly label simulated responses** in the UI/captions (never present mocked replies as real AI output).
  - `cover.png` must show an **unzoomed, fully populated "aha" state** (never the intro card, an empty screen, or a byte-for-byte duplicate of any `screen-*.png`).
  - **Fill the frame cleanly:** Keep the app UI or game board large and centered inside 1920×1080 and 1080×1920 frames — avoid excessive empty margins around narrow boards or modals.
  - Frame every `media.screenshots` image with `npx owndale demo frame-screenshots <dir>` so the entire listing gallery matches `cover.png` (filenames containing `dark` automatically receive dark chrome).
- **Mandatory Visual Self-Inspection Gate (Before Showing the Creator):**
  After rendering `cover.png`, `screen-*.png`, `demo.mp4`, and `social.mp4`, **visually inspect** `cover.png`, every screenshot, and the returned `previewFrames` (mid-walkthrough frames of `demo.mp4` and `social.mp4`) using your image-reading tool. Check for:
  1. Clipped text, headings, toasts, or floating buttons
  2. Unexpected gray/letterbox borders or aspect-ratio mismatch
  3. Missing or off-frame cursor in portrait `social.mp4`
  4. Unreadable intro timing, tiny captions (must be legible even at small inline player size), or blank cover frame
  Fix every defect before presenting the media to the creator for approval.
- **Mobile responsiveness (web apps):** Ensure responsive viewport, touch-friendly controls, and no horizontal overflow at phone/tablet/desktop sizes (390×844, 768×1024, 1440×900). Report actual test results honestly (`Passed`, `Needs attention`, `Not tested`, or `Not applicable`); mobile polish never blocks publication.

## Step 4 — Security, Claim-vs-Code Self-Check & Creator Approval
Before submitting, verify both safety and accuracy:
1. **Claim-vs-Code Check:** Confirm every feature promised in `tagline`, `description`, and `README.md` is actually implemented (no dead buttons, TODO stubs, or fake outputs).
2. **Hygiene:** Strip `.env*`, private keys (`.pem`, `.key`), `node_modules/`, `.next/`, `.venv/`, `__pycache__/`, and compiled binaries (`.exe`, `.dmg`, `.so`, `.dylib`). Keep raw unrendered recordings outside the release folder (`~/.cache/owndale/recordings/`).
3. **Permissions & Containers:** Declare all outbound API hostnames in `permissions.allowedHosts` (or `"network": "none"`). Never use `privileged: true`, `network_mode: host`, `/var/run/docker.sock`, or executable `curl | sh` in scripts or Dockerfiles.
4. **Stage 2 Pre-Publish Security Checklist (Pass on First Try):** Before zipping, run a quick local audit so isolated Stage 2 scanners (OSV, Gitleaks, Semgrep, Docker, and Red-Team) pass on the first submission:
   - **Dependencies & Runtime (OSV):** Run `osv-scanner scan -r .` (or `govulncheck ./...`, `pnpm audit --prod`, `npm audit --omit=dev`, `pip-audit`). Upgrade any `HIGH`/`CRITICAL` CVEs and bump outdated Go `stdlib` patch versions in `go.mod` / lockfiles (ask creator approval before modifying app dependencies).
   - **Secrets, Placeholders & Tests (Gitleaks):** Never commit live provider keys (`sk_live_`, `AKIA`, `ghp_`, `AIza`, PEM files) anywhere—including tests. For UI/doc auth examples, use explicit placeholders (`Bearer ...`, `Bearer <YOUR_TOKEN>`, `Bearer ${TOKEN}`). In tests, generate dummy tokens at runtime or use clearly synthetic strings.
   - **Docker & Lifecycle Hygiene:** Add a non-root `USER` (numeric UID or named user) in the final `Dockerfile` stage, and avoid `preinstall`/`postinstall` scripts in root or nested `package.json` files unless strictly necessary.
   - **Sample URLs in Tests/Docs:** Use RFC 2606 reserved domains (`example.com`, `example.org`) with no query strings for sample Markdown image URLs in tests or documentation.
5. **Run pre-flight checks:**
   ```bash
   npx owndale check --json
   ```
   Fix every `severity: "error"` finding and re-run until clean.
6. **Present Standardized Pre-Submission Checklist for Explicit Approval:** Show the creator a clear summary covering every item (with status):
   - Product name, tagline, description, and declared permissions / external costs
   - Price (show the creator's exact net payout for Direct Free, Direct Pro, and Marketplace & AI discovery) and license (plus original developer attribution if open-source)
   - Installation & customization docs (`README.md`, `CUSTOMIZE.md`, `INSTALL.md` / `SETUP_WITH_AI.md`) — confirm `INSTALL.md` has the official setup skill link and, for unpacked Chrome extensions, the Developer-mode note
   - Media assets: product icon, cover image, screenshots, desktop demo video, portrait social video (explicitly call out any missing asset and ask for approval to proceed without it)
   - Functional testing & `npx owndale check --json` pre-flight result
   - Included file count & release ZIP size
   **Wait for explicit approval before publishing.**

## Step 5 — Connect, Publish & Safe Verification Recovery
1. **Connect account (no secrets in chat):** Use `npx owndale connect` (browser-approved pairing) or an already configured `OWNDALE_TOKEN` environment variable. Never ask the creator to paste tokens or passwords into chat. Note: local assistants stay paired for 30 days, while ephemeral cloud sandboxes reset between sessions and will need a fresh pairing code — mention this briefly if you have to re-pair.
2. **Publish:** Run `npx owndale publish` (or call MCP tool `owndale_publish`). Both automatically wait for Stage 2 verification (security, build, AI Red-Team, Claim-vs-Code QA, and Vision media audit).
   - If Stage 2 reports failures, inspect the full report (`npx owndale status <slug> --json`), distinguish confirmed security issues from non-blocking advisories or infrastructure errors, and explain the exact failures and proposed changes clearly to the creator. **Always request renewed creator approval before resubmitting** whenever you modify application behavior, security-sensitive code, package structure (e.g. monorepo to standalone), package manager/lockfile, removed or added files (including tests), start script/transport, or runtime dependencies. Before resubmitting a revised package, **repeat functional verification against the exact final release package** (not an earlier copy) and confirm `INSTALL.md`, listing copy, and demo media remain accurate. Keep listing metadata and price unchanged in `owndale.json` when submitting a correction (code, lockfiles, and `README.md` can all be updated), then resubmit via `npx owndale publish` or **Upload Fixed ZIP** in Creator Hub. If verification fails again for the exact same reason after a fix, stop repeated submissions and report the unresolved issue to the creator.
   - If direct upload is unavailable (e.g. sandboxed web chat), hand the creator the complete release `.zip` (containing `owndale.json`, `README.md`, `CUSTOMIZE.md`, `demo/assets/icon.png`, and all declared media) and direct them to preview & publish it at `https://owndale.com/publish`.
   - **100/100 vs. Warnings:** Clean releases (0 blocking issues, 0 warnings) auto-publish live immediately. Releases with 0 blocking issues and ≥1 non-blocking advisory pause in **Ready to publish** so the creator can either click **Publish Now** in Creator Hub or fix the advisories first for `100/100`.
3. **Confirm status & report full history:** Run `npx owndale status <slug> --json` and only announce publication once status confirms it. In your final summary, **always disclose any failed submission attempts, the exact corrections made (including removed files, lockfile/dependency changes, or script changes), and which tests were re-run on the final published package**.

## Step 6 — Hand Off to Launch
- Share the live product URL (`https://owndale.com/apps/<slug>`) and their Direct Storefront Link (`https://owndale.com/@<handle>`), and note they can copy their **Direct Link** (`?ref=r_...`, lower all-in fee: `10% + $0.30` on Free, `5% + $0.30` on Pro) from Creator Hub → `My Apps`.
- Offer to switch to **`owndale-launch`** (`https://owndale.com/skills/owndale-launch/SKILL.md`) to draft launch posts and a promotion plan.
