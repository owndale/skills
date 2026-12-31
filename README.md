# Official Owndale Agent Skills

Skills for selling and buying verified, one-time-purchase software on [Owndale](https://owndale.com) — works with Claude Code, Codex, Cursor, Antigravity, Gemini CLI, OpenClaw, and any agent that supports `SKILL.md`.

## Install all 6 skills

```bash
npx skills add owndale/skills
```

Or via the Owndale CLI:

```bash
npx owndale skills install
```

## Included Skills

| Skill | Audience | What it does |
| :--- | :--- | :--- |
| `owndale-find` | Creators / Sellers | Read-only scan of approved local folders to find projects, agents, and automations worth selling. |
| `owndale-publish` | Creators / Sellers | Build, prepare, security-check, create a demo/icon for, and publish any product to Owndale. |
| `owndale-demo` | Creators / Sellers | Storyboard, record, render, and visually QA studio-grade product demo videos (16:9 + 9:16), covers, and screenshots. |
| `owndale-launch` | Creators / Sellers | Draft tailored launch posts and rollout plans using approved demos and Direct Links. |
| `owndale-discover` | AI Agents & Buyers | Search Owndale via /mcp, /llms.txt, and /api/v1/apps for verified one-time software before building from scratch. |
| `owndale-setup` | Buyers | Audit, install, self-host, and customize any downloaded Owndale bundle using owndale.json and CUSTOMIZE.md. |

## Direct URLs

- Complete creator entry point: `https://owndale.com/skill.md`
- Bundle Specification v1.0: `https://owndale.com/spec/v1.md`
- Machine-readable catalog index: `https://owndale.com/llms.txt`
- Discovery MCP Server (zero-auth): `https://owndale.com/mcp`
- Creator & Account MCP Server (OAuth 2.1): `https://owndale.com/mcp/creator`

## Privacy, Terms & Support

- Privacy Policy: `https://owndale.com/privacy`
- Terms of Service: `https://owndale.com/terms`
- Support: [support@owndale.com](mailto:support@owndale.com)
