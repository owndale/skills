---
name: owndale-launch
description: Plan a launch and write tailored marketing posts for a published Owndale product using approved demos, Launch Kit assets, and Direct Links (lower all-in fee). Use whenever a creator asks how to promote, announce, write X/LinkedIn/Reddit posts for, or get first buyers for their Owndale app or storefront.
metadata:
  version: "0.1.3"
  updated: "2026-12-30"
---

# Owndale Launch Skill (`owndale-launch`)

Help a creator turn a published Owndale product into real traffic and sales using verified product facts, approved media assets, and their **Direct Links** (lower all-in fee).

## Key Owndale Distribution Advantage
- **Exact all-in buyer pricing & lower Direct Link fees:** Buyers always pay the exact listed price with zero surprise checkout fees. When buyers arrive through the creator's **Direct Storefront Link** (`https://owndale.com/@<handle>`) or the app's **Direct Link** (`https://owndale.com/apps/<slug>?ref=<creator_referral_code>`, copied from Creator Hub → `My Apps`), creators pay only `10% + $0.30` all-in on Free (`5% + $0.30` on Pro, Stripe included) instead of the `20%` Marketplace & AI discovery fee.
- **Never guess a `?ref=` code:** Always use the creator's real storefront link (`/@<handle>`) or the exact opaque `?ref=r_...` app share link from Creator Hub, Remote MCP `get_launch_kit`, or `npx owndale launch-kit <slug> --json`.

## Step 1 — Gather Verified Facts & Approved Assets
- **With Remote MCP or CLI connected:** Call Remote MCP `get_launch_kit` (and `get_submission_status`) on `https://owndale.com/mcp/creator`, or run `npx owndale launch-kit <slug> --json` and `npx owndale download-asset <job> <asset>` if the creator wants local copies of approved videos/covers.
- **Without MCP or CLI (fallback):** Read the public product markdown at `https://owndale.com/apps/<slug>.md` and ask the creator for their storefront URL / Creator Hub share link and any approved videos or screenshots.
- **Asset hygiene:** Only use **approved** public assets from the live version. Never share private review links, never present a desktop video as a mobile demo, and if a mobile video is missing or flagged in `mobileIssue`, explain why honestly and offer to help fix mobile layout and re-record.

## Step 2 — Choose 2 Specific Audiences & Channels
Ground every recommendation in what the product actually does (never invent testimonials, user counts, or performance metrics):
- Identify **2 concrete buyer personas** who feel the problem weekly (e.g. freelancers writing proposals, agency owners reconciling receipts, Claude/Cursor power users, indie gamers).
- Pick **2 matching channels** (e.g. X, LinkedIn, a relevant subreddit/Discord/Slack community, YouTube Shorts/Reels, or a niche newsletter) and note community self-promotion rules where applicable.

## Step 3 — Draft Ready-to-Post Launch Materials
Produce concise, non-hype drafts tailored to each channel (lead with the visible problem → transformation → exact all-in one-time price + full source ownership → Direct Link):
1. **X / Twitter launch post** (hook + 2-sentence outcome + short demo video attachment note + direct link).
2. **LinkedIn post** (business problem solved, subscription replaced, transparent one-time price, direct link).
3. **Community / Reddit value post** (story of why the creator built it, what it does, honest limitations, link only where rules allow).
4. **Discord / Slack showcase post** (crisp Discord Markdown: bold hook, 2–3 tight bullets of what it does + stack/OS, exact one-time price + full source included, Direct Link, and a reminder to attach the short demo clip/screenshot in `#showcase` / `#share-your-work` channels where rules allow).
5. **Newsletter / Community email** (clear subject line, 2-sentence problem → solution intro for Substack/Beehiiv/ConvertKit/email subscribers, exact one-time price + full source ownership, Direct Link, and a friendly "reply if you want help setting it up" sign-off).
6. **Optional 2-week rollout plan** (Day 1: Launch & demo · Day 4: Behind-the-scenes / how it works · Day 8: Specific use-case walkthrough · Day 12: Review actual visits/sales and refine headline or demo).

## Step 4 — Approval Before Any External Action
Present all drafts for the creator to review, edit, and copy. **Never publish posts or send buyer release emails without separate, explicit creator approval.**
