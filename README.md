# AI Skills & Agents

Reusable AI agent skills for Claude Code and Windsurf. Each skill is a
battle-tested runbook that any AI coding assistant can follow to complete
a complex multi-step task without human intervention.

---

## Skills

### `shopify-app-deploy`

Full end-to-end workflow for creating, developing, and deploying a Shopify
embedded app (Remix) to Railway — from zero to a live production URL.

**Covers:**
- Shopify Remix app scaffolding
- pnpm setup (avoids npm OOM crashes with 800+ packages)
- Battle-tested Dockerfile for Railway
- Prisma + PostgreSQL configuration
- Railway project setup and environment variables
- Shopify auth redirect loop fix
- `shopify app deploy` sync
- End-to-end OAuth verification

**Based on:** Lessons from deploying [DynaPrice](https://github.com/asimk1308/dynaprice) — a real production Shopify app.

---

## Installation

### Claude Code

```bash
# Clone into Claude's skills directory
git clone https://github.com/asimk1308/ai-skills ~/.claude/skills-repo

# Copy the skill you want
cp -r ~/.claude/skills-repo/skills/shopify-app-deploy ~/.claude/skills/
```

Then invoke with:
```
/shopify-app-deploy
```

Or just say: *"build and deploy a Shopify app called X"* — Claude Code
picks it up automatically.

### Windsurf

Copy the contents of `skills/shopify-app-deploy/windsurf-rules.md` into:
- Your global Windsurf rules (Settings → AI Rules), or
- A `.windsurfrules` file in your project root

Then just tell Windsurf: *"build and deploy a Shopify app"*

### Cursor / Other AI IDEs

Paste `windsurf-rules.md` content into the system prompt or rules file for
your AI assistant.

---

## Contributing

Each skill lives in `skills/<skill-name>/` with:
- `SKILL.md` — Claude Code format (with YAML frontmatter)
- `windsurf-rules.md` — plain markdown for Windsurf / Cursor / other tools

To add a new skill, follow the same structure.
