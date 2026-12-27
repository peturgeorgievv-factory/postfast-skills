# PostFast Agent Skills

Official agent skills for [PostFast](https://postfa.st), the social media scheduling platform your AI agent can operate. Schedule and publish posts to 11 platforms (Instagram, TikTok, X, LinkedIn, Facebook, YouTube, Threads, Pinterest, Bluesky, Telegram, and Google Business Profile) through the PostFast API.

The `postfast` skill follows the [Agent Skills open standard](https://agentskills.io) (SKILL.md), so it works in any skills-compatible agent.

## Install

**Vercel skills CLI** (Claude Code, Cursor, Codex, GitHub Copilot, Gemini CLI, and 70+ other agents):

```bash
npx skills add peturgeorgievv-factory/postfast-skills
```

**Hermes Agent**: add the PostFast MCP server (recommended):

```bash
hermes mcp add postfast --command npx \
  --env POSTFAST_API_KEY=your-api-key \
  --args -y postfast-mcp
```

Or copy this skill into your Hermes skills folder. Read [SKILL.md](skills/postfast/SKILL.md) first, because a copied skill skips Hermes' own scan:

```bash
git clone --depth 1 https://github.com/peturgeorgievv-factory/postfast-skills
mkdir -p ~/.hermes/skills
cp -R postfast-skills/skills/postfast ~/.hermes/skills/
```

`hermes skills install` does not take this skill: Hermes' scanner refuses community skills whose commands send an API key with `curl`, and every PostFast API call does.

**OpenClaw / ClawHub** (use the scoped ref):

```bash
clawhub install @peturgeorgievv/postfast
```

## Setup

1. Sign up at [app.postfa.st/register](https://app.postfa.st/register) (7-day free trial, no credit card)
2. Go to Workspace Settings and generate an API key
3. Set it as an environment variable:

```bash
export POSTFAST_API_KEY="your-api-key"
```

The skill teaches your agent the full PostFast API: scheduling, cross-posting, media uploads, drafts, listing posts by account, platform, status or date, editing or rescheduling a post until it goes out, deleting posts one at a time or up to 100 per call, analytics (including video watch time and Instagram save rate), follower history, TikTok trending sounds, the Social Inbox for comments, webhooks for published and failed posts and for connected and disconnected accounts, client connect links, and the per-endpoint rate limits.

## What's inside

```
skills/postfast/
├── SKILL.md          # The skill: full API workflow instructions
├── references/       # API reference generated from the PostFast docs, platform controls, media specs, upload flow
└── examples/         # 36 ready-to-use request examples
```

## Guides

- [Hermes Agent setup](https://postfa.st/api-integrations/hermes)
- [OpenClaw setup](https://postfa.st/api-integrations/openclaw)
- [NanoClaw setup](https://postfa.st/api-integrations/nanoclaw)
- [MCP server](https://postfa.st/api-integrations/mcp) (if you prefer MCP tools over a skill)
- [Hermes Agent vs OpenClaw comparison](https://postfa.st/blog/hermes-agent-vs-openclaw)
- [API documentation](https://postfa.st/docs)

## Versioning

This repository is the canonical source. The files under `references/` that say so at the top (`api-reference.md`, `post-examples.md`, `social-inbox.md`, `webhooks.md`) are generated from the [PostFast API docs](https://postfa.st/docs) at every release, so they do not drift from the API. The same skill is published to ClawHub as [@peturgeorgievv/postfast](https://clawhub.ai/peturgeorgievv/skills/postfast). Versions follow the `version` field in SKILL.md frontmatter.

## License

MIT-0. Free to use, modify, and redistribute. No attribution required.
