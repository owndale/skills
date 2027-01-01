# Official Owndale Agent Skills

Skills for selling and buying verified, one-time-purchase software on [Owndale](https://owndale.com) — works with Claude Code, Codex, Cursor, Antigravity, Gemini CLI, OpenClaw, and any agent that supports `SKILL.md`.

## Commercial disclosure

Owndale operates the marketplace and earns fees on paid sales. Results can include links to Owndale listings, checkout, and creator services. When you ask about creator features or calculate a payout, answers can mention the paid Owndale Pro plan and its fees. The skills do not add unsolicited upgrade offers.

[Documentation](https://owndale.com/docs/spec) · [Privacy](https://owndale.com/privacy) · [Terms](https://owndale.com/terms) · [Support](https://owndale.com/report)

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

## Data and network access

This plugin bundles only declarative Markdown skills and two declared remote HTTP MCP servers (`https://owndale.com/mcp` and `https://owndale.com/mcp/creator`); it ships no executable scripts, hooks, or local servers.

The public connector sends catalog searches to Owndale without storing personal data or raw search queries. The creator connector uses OAuth 2.1 to access authorized account information. Approved publishing operations can send listing details, media, and project files to Owndale through its API or CLI. Owndale can retain account and listing records for more than 30 days (see our Privacy Policy). Local project discovery (`owndale-find`) stays on your device.

In local coding environments, optional CLI commands (`npx owndale ...`) run only with explicit user approval and can download packages from npm. Setup (`owndale-setup`) can contact package registries and services required by the selected project — review permissions and approve network access before installation. Launch drafts require separate user approval before distribution.

## Privacy, Terms & Support

- [Privacy Policy](https://owndale.com/privacy)
- [Terms of Service](https://owndale.com/terms)
- [Trust & Security](https://owndale.com/security)
- Support: [support@owndale.com](mailto:support@owndale.com) ([Report or contact](https://owndale.com/report))
