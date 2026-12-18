---
name: owndale-demo
version: 0.1.0
updated: 2026-12-18
description: Storyboard, record, render, and visually QA studio-grade product demo videos (16:9 + native 9:16), covers, and framed screenshots for Owndale listings. Use whenever creating or upgrading demo media for any Owndale product.
---

# Owndale Product Demo Skill (`owndale-demo`)

Create crisp, Screen-Studio-grade product demos (`demo.mp4`, native portrait `social.mp4`, `cover.png`, and framed `screen-*.png`) locally on the creator's machine so every Owndale listing looks polished, authentic, and conversion-ready.

## Step 1 — Write a 4-Beat Storyboard First (Before Recording)
Never hit record and click randomly. Plan a tight **16–24 second** main walkthrough (plus `3.5s` intro and `2.5s` outro = ~22–30s total) broken into 4 clear beats:
1. **Beat 1 (0–4s) — Populated "Aha" State:** Open directly on a realistic, populated workspace (never an empty state, login wall, or blank canvas).
2. **Beat 2 (4–10s) — Core User Action:** Perform the primary task with smooth cursor travel and human-paced typing (35–55 ms/char).
3. **Beat 3 (10–16s) — Signature Differentiator:** Showcase what makes the product special (live URL-hash sync, instant chart/PDF output, keyboard shortcut HUD like `⌘K`, dark-mode toggle, game combo/score jump, before/after extension result, or real CLI/MCP output).
4. **Beat 4 (16–22s) — Payoff Hold:** Let the finished result breathe for **1.0–1.4 seconds** before ending so the viewer's eye registers the outcome.

**Caption & Copy Discipline:**
- Write **4–8 word** outcome-focused captions (e.g. `"Add expenses and watch totals update"`, `"Share live state with one link"`).
- **Evergreen Video Rule:** Never bake price, "Free", or "Open-Source" into the intro, captions, or outro — those live on the listing page and may change.

## Step 2 — Seed Realistic Synthetic Data (Zero Placeholders)
- Never type `"test123"`, `"asdf"`, `"foo"`, or `"Lorem ipsum"`. Use realistic, domain-authentic sample data (e.g. realistic project names, budgets, itineraries, code diffs, or notes) with **zero real credentials, API keys, or personal data**.
- For AI apps demonstrated without live API keys, use a deterministic local mock provider and **clearly label simulated replies** in the UI or caption.

## Step 3 — Record Natively with Timed Steps & Bounding Boxes
Use `npx owndale demo record <dir> --social --dark` (or MCP `owndale_demo_record`) with explicit steps in `owndale.json` (`demo.steps`) or a Playwright journey script that emits `timeline.json`:
- **Supported step actions:** `click`, `type`, `fill`, `select`, `press`, `drag`, `waitFor`, `wait`.
- **Pacing rules:** Pause ~0.4–0.6s after key clicks and **0.9–1.2s** after major visual results so animations settle cleanly.
- **Target-focused camera:** Each `click` and `type` event records normalized `x`, `y`, and element `box: { x, y, w, h }`. The studio renderer automatically pans and zooms (`1.28x` desktop, clamped to edges) onto the target and draws a subtle focus ring.
- **Keycap HUD:** Use `press` steps (or `{ "t": 6.2, "type": "keys", "keys": ["Meta", "K"] }` in `timeline.json`) to surface keyboard shortcuts and game controls cleanly.
- **Native Portrait Rule (9:16 `social.mp4`):** Always record portrait natively (`--social`, `viewport === recordVideo.size`) — never crop a 16:9 desktop capture into 9:16.

**Per-Tier Recipes:**
- **Web Apps & Full-Stack (`tier1_web`, `tier4_fullstack`):** `--chrome browser`, `--backdrop studio` (or `warm` / `slate` / `midnight` to complement the app's palette).
- **Browser Games (`category: "games"`):** `--chrome none`, keep the board large and centered, show real multi-move progression and score increases with keycap HUD.
- **CLI & MCP Tools (`tier3_cli_mcp`):** Record real terminal runs with **VHS** (`.tape` → `.mp4`) or crisp terminal captures, then render with `--chrome terminal --backdrop midnight`.
- **Extensions, Workflows, Agent Blueprints & Desktop (`tier2_dropin`, `tier5_desktop`):** Capture real before/after or trigger → output flows and render with `--chrome browser` (extensions) or `--chrome window`.

## Step 4 — Render Studio Video, Cover & Matching Screenshots
```bash
npx owndale demo render <dir> \
  --input <raw-desktop.webm> \
  --social-input <raw-social.webm> \
  --timeline <timeline.json> \
  --backdrop auto \
  --social \
  --frame-screenshots
```
- **Consistent gallery:** Pass the same `--chrome` and `--backdrop` to `npx owndale demo frame-screenshots <dir>` so every gallery screenshot matches `cover.png`.
- **Cover image rule:** `cover.png` must be an **unzoomed, fully populated "aha" frame** — never the intro title card, never an empty state, and never a byte-for-byte duplicate of any `screen-*.png`.
- **Aim for 4–5 distinct screenshots:** Main workspace, core workflow/result, settings/customization, dark mode (filename containing `dark` gets dark chrome automatically), and mobile/responsive view.

## Step 5 — Mandatory Visual Self-Inspection Gate
Before showing media to the creator, inspect `cover.png`, every `screen-*.png`, and every returned `previewFrames` image from `demo.mp4` and `social.mp4` using your image-reading tool:
1. **No clipping:** Headings, toasts, modals, and floating buttons are fully inside the frame.
2. **No letterboxing or dead margins:** The app UI fills the studio window cleanly.
3. **Cursor & focus accuracy:** In both 16:9 and 9:16, the cursor stays in frame and zooms land on the active control.
4. **Caption legibility:** Captions are 4–8 words, crisp, and readable even at ~640px inline player width.
5. **Populated cover:** `cover.png` immediately communicates what the product does at a glance.
6. **Zero secrets/junk:** No API keys, personal emails, localhost stack traces, or placeholder text.
7. **Evergreen:** No hardcoded price or license claims inside the video.

Fix any defect and re-render before presenting the finished media to the creator for approval.
