# AgentScore

Scoring and discovery platform for Claude Code power users — answers "how optimized is your Claude Code setup?"

## What it does

Run a CLI export against your `~/.claude/` directory (agents, MCP servers, hooks, commands, memory structure, workflows), get a score across 6 dimensions, and publish a shareable public profile — a way to benchmark your setup against the community and discover how others build.

```bash
git clone https://github.com/wkliwk/agent-score.git
cd agent-score/cli && npm install && npm run build && cd ..
node cli/dist/cli.js export
```

> **The CLI is not published to npm.** The package name `agentscore` on npm belongs to a different project, so do **not** run `npx agentscore`. Run the CLI from a local clone as shown above.

The CLI scans locally, shows a score preview and the manifest JSON before asking for confirmation, then submits to your public profile via GitHub OAuth. `--save` writes the manifest locally without submitting; `--auto` skips prompts for scripted use.

## Stack

Next.js, Drizzle ORM, Vitest, deployed on Vercel. CLI is a standalone Node package under `cli/`.

## Status

Active development — see `PRODUCT.md` for the full feature spec and acceptance criteria.
