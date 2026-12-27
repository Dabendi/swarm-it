# swarm-it

A decision framework and execution playbook skill for **multi-agent work, subagent delegation, and swarming**—compatible with **Claude Code**, **Codex**, and **Antigravity / Orca**.

Instead of blindly spinning up noisy "AI org-chart group chats" or burning 10× tokens on unnecessary swarms, `swarm-it` teaches your primary agent to pick the **lowest sufficient coordination level** and execute with strict context handoffs, workspace isolation, and deterministic verification gates.

---

## Why `swarm-it`?

Most multi-agent setups fail for predictable engineering reasons:
- **The Multi-Agent Tax:** Spawning extra agents often costs 4×–15× more tokens and adds latency and failure modes.
- **Roleplay Theater:** Putting a "PM", "Dev", and "Ops" agent in a group chat wastes tokens on banter instead of software engineering.
- **LLM-as-a-Loop:** Paying a reasoning model to read a checklist and route batch jobs that a 30-line script handles deterministically.
- **Context Fragmentation & Write Collisions:** Sending thin briefs to blind subagents or letting parallel writers edit the same files without isolation.
- **Fire-and-Pray Execution:** Trusting `"Done!"` without deterministic verification gates.

`swarm-it` turns those engineering lessons into an on-demand skill your agent automatically applies whenever you ask to parallelize, delegate, or swarm a task.

---

## The 5-Level Escalation Ladder

When triggered, the main agent evaluates the task from **L1** upward and selects the lowest level that fits:

| Level | Topology | When to Use It | Autonomy |
| :--- | :--- | :--- | :--- |
| **L1** | **Single Agent (+ Skills/Tools)** | Sequential work, tight shared context, small/medium edits | Execute immediately |
| **L2** | **Deterministic Script / Workflow** | Predictable batch jobs, fixed pipelines, queues, retries, rule-based routing | Execute immediately |
| **L3** | **Orchestrator → Ephemeral Subagents** *(default ~85–90%)* | Context isolation (heavy search/log triage) or parallel independent slices | Execute immediately |
| **L4** | **Generator ↔ Independent Verifier** | High-stakes changes needing a fresh-context critic/tester after deterministic checks | Execute immediately |
| **L5** | **Peer-to-Peer Swarm / Agent Team** *(rare)* | Tightly coupled parallel workstreams requiring live mid-flight negotiation | Pause & confirm once |

Before executing, the agent outputs a brief **Routing Decision**:

```text
Routing Decision: L3 (Orchestrator → 3 Ephemeral Read-Only Subagents)
Why: Independent audits across 3 modules benefit from parallelism and context isolation without write conflicts.
Plan: 3 read-only subagents (auth, billing, webhooks) | shared workspace (read-only) | synthesize findings with file:line evidence
```

---

## Installation

### Recommended: `npx skills` CLI

Install globally across your coding agents:

```bash
npx skills add Dabendi/swarm-it -g
```

Or install into the current project only:

```bash
npx skills add Dabendi/swarm-it
```

### Manual Installation

Clone this repository into your agent's skills directory:

- **Shared / Antigravity (`~/.agents/skills`):**
  ```bash
  git clone https://github.com/Dabendi/swarm-it.git ~/.agents/skills/swarm-it
  ```
- **Claude Code:** symlink/junction `~/.claude/skills/swarm-it` → `~/.agents/skills/swarm-it`
- **Codex:** symlink/junction `~/.codex/skills/swarm-it` → `~/.agents/skills/swarm-it`

---

## Usage

Once installed, the skill triggers automatically when you ask for multi-agent or parallel work:

- *"Swarm it: audit auth, billing, and webhooks for race conditions."*
- *"Can we parallelize this migration across 40 markdown files?"* (Likely routes to **L2** deterministic script!)
- *"Spin up agents to fix this null pointer in `user.ts`."* (Likely stays **L1** single agent!)
- *"Build the new billing API and dashboard UI in parallel."* (Evaluates **L3** vs. **L5** and asks before spawning a peer-to-peer swarm.)

---

## Repository Structure

```text
swarm-it/
├── SKILL.md                           # Core decision framework & execution rules
├── references/
│   └── delegation-templates.md        # L3 brief, L4 verifier rubric, L5 confirmation & pre-merge checklist
├── README.md
└── LICENSE
```

---

## License

[MIT](./LICENSE)
