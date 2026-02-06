# Synthetic User Feedback — Claude Code Skills

Claude Code skills that simulate real user feedback by having detailed personas explore a website or app, providing running commentary and a structured synthesis report.

## What This Does

These skills create synthetic but realistic user testing sessions. Each persona browses your site (via browser MCP or Chrome extension), narrates their experience in real-time, then produces a structured report with friction points, conversion barriers, and actionable recommendations.

## Skills Included

### `synthetic-user-feedback.md` — Restaurant Industry
Three restaurant personas (SMB owner, multi-unit operator, franchise marketing director) evaluate restaurant tech products for usability or purchase intent.

### `synthetic-user-feedback-yacht.md` — Yacht Charter (Playa del Carmen)
Three personas (bachelorette planner, anniversary trip, girls trip/content creator) evaluate a yacht rental landing page on mobile, focused on ad-to-inquiry conversion.

## Setup

### 1. Install the skill

Copy the `.md` file(s) you want into your project's `.claude/skills/` directory:

```bash
mkdir -p .claude/skills
cp synthetic-user-feedback.md .claude/skills/
```

### 2. Enable browser access (required)

These skills need a browser. Use one of:

**Option A — Chrome Extension (preferred):**
```bash
claude --chrome
```

**Option B — Playwright MCP:**
Add to `~/.claude/settings.json`:
```json
{
  "mcpServers": {
    "playwright": {
      "command": "npx",
      "args": ["-y", "@anthropic/mcp-playwright"]
    }
  }
}
```

### 3. Run it

```
/synthetic-user-feedback https://yoursite.com purchase
```

## Creating Your Own Persona Set

Use either skill as a template. The key sections to customize:

- **Personas** — 2-4 distinct people within your target demographic, with different motivations, budgets, and decision styles
- **Feedback Type** — What you're measuring (usability, purchase intent, inquiry conversion, signup flow, etc.)
- **Behavioral Realism** — How each persona actually behaves (attention span, device, entry point, what they do when confused)
- **External Actions** — What they Google when your site leaves questions unanswered

## License

MIT
