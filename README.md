# swarm-it

A skill for choosing how to divide work in Codex, Claude Code and Antigravity. Ask “swarm it” with a concrete task. The agent can keep a small fix local, script a repetitive job, or coordinate workers when independent judgment helps.

## How it chooses

Version 1.1 keeps the original level names. Pick one execution level and add **L4** whenever independent verification is required. The numbers identify workflows. A higher number does not imply better results.

| Request | Route | Why |
| --- | --- | --- |
| “Swarm it, trace this flaky test.” | L1 · Single agent | Each observation determines the next step. |
| “Swarm it, rename this field across 40 documents.” | L2 · Script | One rule applies throughout. Check the diff and count changes. |
| “Swarm it, audit auth, billing and webhooks for race conditions.” | L3 · Coordinated workers | Readers can work independently and return evidence. |
| “Change a permission check and have someone else verify it.” | L1 + L4 · Independent review | Even a one-line change can warrant a second reviewer. |
| “Migrate all pricing records with this mapping and get independent sign-off.” | L2 + L4 | Test the transformation before a fresh reviewer checks the result. |
| “The two solvers must renegotiate constraints directly after every iteration.” | L5 · Peer team | Propose a peer team if central coordination cannot keep up. Confirm before starting unless already approved. |

A planning question gets a recommendation only. Approving a team covers coordination alone. Deployment, publication and other external actions stay within the user's authorization.

## Install

With the skills CLI, select the agents you use.

```sh
npx skills add Dabendi/swarm-it -g
```

For a manual installation pinned to v1.1 on macOS or Linux, use the shared skills directory and link Claude Code to it. Check for an existing installation first.

```sh
mkdir -p ~/.agents/skills ~/.claude/skills
git clone --branch v1.1 --depth 1 https://github.com/Dabendi/swarm-it.git ~/.agents/skills/swarm-it
ln -s ~/.agents/skills/swarm-it ~/.claude/skills/swarm-it
```

Codex and Antigravity can discover the shared directory. Start a fresh session and try “How would you swarm an audit of three independent packages? Plan only.” Expect an L3 proposal without launching workers.

## What the skill provides

[SKILL.md](SKILL.md) supplies routing rules and examples. [Delegation templates](references/delegation-templates.md) cover handoffs, verification and peer approval. Available tools and permissions determine which workflows can actually run. If workers are unavailable, the agent can work sequentially and disclose the limitation. Required independent review remains blocked until a fresh reviewer is available.

Use the [20 routing scenarios](evals/README.md) to evaluate changes. The suite checks decisions in simulation. It does not measure runtime performance or verify native tool support.

[MIT license](LICENSE)
