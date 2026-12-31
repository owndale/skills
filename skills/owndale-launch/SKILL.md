---
name: owndale-launch
description: Plan a launch, set up comp codes/bundles/promos, and write non-salesy workflow-first marketing posts for a published Owndale product using approved demos, Launch Kit assets, and Direct Links (lower all-in fee). Use whenever a creator asks how to promote, announce, write X/LinkedIn/Reddit/Discord/newsletter posts for, or get first buyers and verified reviews for their Owndale app or storefront.
metadata:
  version: "0.1.4"
  updated: "2026-12-31"
---

# Owndale Launch Skill (`owndale-launch`)

Help a creator turn a published Owndale product into real traffic, verified buyer reviews, and sales using verified product facts, approved media assets, non-salesy workflow storytelling, and their **Direct Links** (lower all-in fee).

## Key Owndale Distribution Advantage
- **Exact all-in buyer pricing & lower Direct Link fees:** Buyers always pay the exact listed price with zero surprise checkout fees. When buyers arrive through the creator's **Direct Storefront Link** (`https://owndale.com/@<handle>`) or the app's **Direct Link** (`https://owndale.com/apps/<slug>?ref=<creator_referral_code>`, copied from Creator Hub → `My Apps`), creators pay only `10% + $0.30` all-in on Free (`5% + $0.30` on Pro, Stripe included) instead of the `20%` Marketplace & AI discovery fee.
- **Never guess a `?ref=` code:** Always use the creator's real storefront link (`/@<handle>`) or the exact opaque `?ref=r_...` app share link from Creator Hub, Remote MCP `get_launch_kit`, or `npx owndale launch-kit <slug> --json`.

## Step 1 — Gather Verified Facts & Approved Assets
- **With Remote MCP or CLI connected:** Call Remote MCP `get_launch_kit` (and `get_submission_status`) on `https://owndale.com/mcp/creator`, or run `npx owndale launch-kit <slug> --json` and `npx owndale download-asset <job> <asset>` if the creator wants local copies of approved videos/covers.
- **Without MCP or CLI (fallback):** Read the public product markdown at `https://owndale.com/apps/<slug>.md` and ask the creator for their storefront URL / Creator Hub share link and any approved videos or screenshots.
- **Asset hygiene:** Only use **approved** public assets from the live version. Never share private review links, never present a desktop video as a mobile demo, and if a mobile video is missing or flagged in `mobileIssue`, explain why honestly and offer to help fix mobile layout and re-record.

## Step 2 — Choose 2 Specific Audiences, Channels & Launch Funnel
Ground every recommendation in what the product actually does (never invent testimonials, user counts, or performance metrics):
- Identify **2 concrete buyer personas** who feel the problem weekly (e.g. agency owners reconciling receipts, RevOps/n8n builders, consultants writing proposals, Notion/Excel power users, Claude/Cursor builders).
- Pick **2 matching channels** (e.g. LinkedIn, X, YouTube Shorts/Reels, a Skool/Discord/Slack community, a niche subreddit, or an email newsletter) and note community self-promotion rules where applicable.
- **High-Converting Owndale Pro Launch Multipliers (Creator Hub → `Offers & Promos` / `Announcements`):** Suggest whichever fits the creator's catalog (without being pushy):
  1. **Seed first verified reviews with 100%-off Comp Codes:** If the creator has existing retainer clients, Skool/community members, or newsletter VIPs, generate a capped **100%-off comp code** so insiders unlock the verified app free and leave honest verified reviews before the public launch.
  2. **72-hour Launch Promo Code:** Pair the public announcement with a time-limited or redemption-capped promo code (e.g. `LAUNCH25` for 25% off the first 25 buyers).
  3. **Bundles & 1-Click Cart Order Bumps:** If the creator has 2+ published paid apps, package a discounted bundle (`/bundles/<slug>`) and attach a 1-click cart order bump to lift order value.
  4. **Buyer Release Announcements:** When shipping v1.1 or a companion tool, email all verified past buyers in one click from Creator Hub.

## Step 3 — Draft Non-Salesy, Workflow-First Launch Materials
Lead by sharing the **workflow and outcome** (how the creator solved a real bottleneck — never hypey ads), then close cleanly with exact all-in one-time pricing, full source ownership, and their Direct Link:
1. **X / Twitter launch post** (workflow hook + 2-sentence outcome + short 9:16/16:9 demo video attachment note + Direct Link).
2. **LinkedIn post** (business bottleneck solved, recurring subscription replaced, exact steps/workflow takeaway, transparent one-time price, Direct Link).
3. **Community / Reddit value post** (give the full DIY story and workflow logic in the post, state honest limitations, disclose creator affiliation, and link only where subreddit rules allow).
4. **Discord / Slack / Skool showcase post** (crisp Markdown: bold hook, 2–3 tight bullets of what it does + stack/OS, optional member comp code or launch promo, exact one-time price + full source included, Direct Link, and a reminder to attach the demo clip/screenshot in `#showcase` / `#share-your-work` channels where rules allow).
5. **Newsletter / Community email** (clear subject line, 2-sentence problem → workflow intro for Substack/Beehiiv/Kit/email subscribers, exact one-time price + full source ownership, Direct Link, and a friendly "reply if you want help setting it up" sign-off).
6. **Optional 2-week rollout plan** (Day 1: Comp-code VIP drop for early feedback/reviews · Day 3: Public workflow launch & demo · Day 7: Behind-the-scenes / how it works · Day 10: Ship v1.1 & send Buyer Release Announcement · Day 14: Review actual visits/sales and refine headline or demo).

## Step 4 — Approval Before Any External Action
Present all drafts for the creator to review, edit, and copy. **Never publish posts or send buyer release emails without separate, explicit creator approval.**
