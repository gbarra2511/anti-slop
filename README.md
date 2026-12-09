# anti-slop skill

Give your coding agents a map of the product and a way to prove their changes work. Anti-slop tells agents to create Markdown files only when asked and helps them find the right route, navigate the app, and follow state transitions.

When an improvement changes a flow, your agent knows where the journey starts, what needs to keep working, and how to verify the result. The feature map lives alongside the code and keeps track of who uses each feature, how they get there, what should happen, and how to check it.

Use it with Codex, Claude Code, or other agents that support `SKILL.md`.

## Use it to

- **Ship improvements.** Build on the existing flow and update the map when a route, step, or outcome changes.
- **Fix bugs.** Find the affected journey and repeat the actions that expose the problem.
- **Review changes.** Walk the affected paths and report what you observed and what's still open.
- **Build your first feature map.** Start with the main journeys. Keep existing docs up to date as the product changes. The agent asks before adding a Mermaid diagram.

## In practice

> Move `/orders` to `/account/orders` and keep old links working.

The agent looks up how users reach **My Orders**, changes the route, and updates the map with the new path and redirect. Then it opens **My Orders** from the account menu and follows an old link. Both should show the same order list. The agent reports which paths it tried and what it saw.

## Install

### Codex

```sh
mkdir -p ~/.agents/skills
git clone https://github.com/gbarra2511/anti-slop.git ~/.agents/skills/anti-slop
```

Open a new session and invoke `$anti-slop`.

### Claude Code

```sh
mkdir -p ~/.claude/skills
git clone https://github.com/gbarra2511/anti-slop.git ~/.claude/skills/anti-slop
```

Open a new session and invoke `/anti-slop`.

To apply the Markdown rule in every session, add it to your agent's global instructions.

The feature map and verification workflow were inspired by [Lauren Tan's pstack](https://github.com/cursor/plugins/tree/main/pstack).
