---
name: anti-slop
description: Keeps code and product changes scoped and verifiable. Use when implementing or reviewing a behavior change, fixing a bug, or creating, updating, or checking a project's user-facing feature map. Reuse existing flows, verify the result, and create Markdown files only when explicitly requested.
---

# Anti-slop

## Work on the requested behavior

Identify the repository that builds and runs the product using its instructions, build manifest, and source entry points. Resolve this even when the session starts in a documentation repository, workspace root, or sibling checkout. Find the canonical feature map inside the application repository. Use separate product documentation as source material unless the user has explicitly designated it as the home of the canonical map. Read the entries relevant to the task. Confirm ambiguous or stale details against the running product or its owning code. If there is no map, reconstruct only the affected journey from available evidence and continue.

Use the normal entry point and reuse the existing implementation and verification tools where they fit. Before adding a helper, component, dependency, or parallel flow, check what the repository already uses. Keep edits tied to the requested outcome. Raise unrelated findings in chat when they materially affect the task or need a decision.

Create a `.md` file only when the user explicitly asks for that file or for a deliverable that clearly calls for it, such as creating the first feature map. A missing map, an internal plan, and a verification run do not authorize a new Markdown file. Update existing Markdown when the change would leave it incomplete or inaccurate. Keep unsolicited plans, reports, and explanations in chat.

## Create the first feature map

Run this routine when the user asks to create the map. Store it in the repository that implements the mapped behavior, alongside the code and verification tools. Reuse a suitable guide or an existing project-local verification map in that repository. Otherwise use `docs/feature-map.md` if the repository already has a `docs/` directory, or `FEATURE_MAP.md` at its root. Follow a different location when the user explicitly designates it. If the owning repository cannot be identified or edited, report the blocker in chat and do not create the map elsewhere. If a draft map already exists outside the owning repository, use it as input and surface the location mismatch before creating a second copy or relocating it. Use more files only when the user has authorized that structure.

Start with a small set of primary journeys in the requested scope. Keep the map short and group related journeys by feature. Expand entries only where roles, branches, or prerequisites matter. Link to the existing setup instructions or record the exact local startup command, how to tell the app is ready, and the synthetic accounts or seed data needed to repeat a check. Keep credentials and real user data out of the map.

For each journey, record:

- **Goal and actor** — what the person wants to do, who can do it, and where they enter using visible product labels.
- **Scenario and expected result** — the starting state, concrete actions, and the result a person can observe. Include alternate entry points, failure paths, persistence, or side effects when they affect the outcome.
- **How to verify** — the shortest repeatable path through the normal UI, CLI, or API. Prefer existing tools and stable labels or routes. If one entry covers multiple outcomes, give each outcome its own check or mark it as unverified.
- **Last verified** (when observed) — which scenario was run, date and method (for example HTTP, browser, or device), and evidence or environment when useful. Record partial and blocked separately from verified. Opening a dialog does not verify its confirmation, and a server response cannot establish visual layout or device behavior.

Run at least one representative journey end to end when possible and record the actual coverage. If no new map has been requested, continue the task and summarize the affected journey in chat when useful.

### Visual map

Mermaid is optional. Whenever the task creates or updates a feature map, ask the user whether they want a Mermaid diagram for that task, unless they have already answered. Continue the written map work while waiting. Add or change diagrams only if the user opts in. If a change affects an existing diagram while the decision is pending, flag the possible mismatch in chat.

Use a small inline Mermaid flowchart or state diagram when branches, role handoffs, or state transitions are easier to scan visually. Start from the user's entry point, label actions and decisions in product language, and show distinct outcomes. Keep the written steps and checks beside the diagram so the journey is searchable and usable where Mermaid does not render. Keep one canonical map and update its diagram and written checks together when the flow changes. Use a diagram in chat if sharing the visual would otherwise require an unrequested file.

## Update an existing feature map

Update or add an entry in the existing map when the work changes who can use a feature, how they reach it, what they do, or what happens. Adjust only the affected scenarios and verification steps. If the structure would require a new Markdown file, follow the explicit-request rule above. Internal changes need a map edit if an existing entry would otherwise mislead.

When the app and the map diverge, use the task, product decisions, and observed behavior to establish what is expected. Correct stale documentation. Report a product regression and preserve the intended outcome. If a prerequisite or a verification tool prevents reaching the expected state, record that gap rather than broadening a pass. If the expected behavior is unclear and materially changes the outcome, ask for the decision.

## Close with evidence

Choose the smallest check that could expose the failure the change is meant to prevent. Start from known test data and use the project's existing tools. For a user journey, follow the affected path on the running app. For a logic change, run the targeted test or an equivalent reproducible check. Verify the action, resulting state, and relevant side effects. Check alternate paths when they are part of the change.

In chat, state what changed, what you actually ran and observed, and any material gap. Scope claims to the scenario and method exercised. Link a screenshot, recording, or test output when it lets the reader verify the result. Use existing or temporary artifact locations for optional evidence.

When delegating, give the subagent the application repository path, the canonical map path or relevant entry, the expected evidence, and the Markdown rule in its task.

## Reference

Adapted from the workflow in Lauren Tan's pstack [create-verification-skill](https://github.com/cursor/plugins/blob/main/pstack/skills/create-verification-skill/SKILL.md) and [maintain-verification-skill](https://github.com/cursor/plugins/blob/main/pstack/skills/maintain-verification-skill/SKILL.md).
