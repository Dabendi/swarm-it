---
name: swarm-it
description: >-
  Decision framework and execution playbook for multi-agent work, subagent
  delegation, and swarming. Make sure to use this skill whenever the user says
  "swarm it", "swarm-it", or mentions multi-agent, swarming, subagents,
  spawning worker agents, parallelizing a complex task across agents, building
  an agent team, or asks whether and how to delegate work across multiple
  agents—even if they use casual phrasing like "spin up agents for this", "can
  we swarm this?", "split this across workers", or "let multiple agents handle
  this". Guides the main agent to decide whether to stay single-agent, use a
  deterministic script, fan out ephemeral subagents, add an independent
  verifier, or escalate to a peer-to-peer swarm, while enforcing strict context
  handoffs, workspace isolation, and deterministic verification gates.
---

# Multi-Agent Decision & Execution Playbook

Use this playbook to decide **whether** a task actually warrants multiple agents, **which topology** fits best, and **how** to execute without burning tokens, losing context, or corrupting shared files.

Multi-agent setups carry a real tax (often 4×–15× token usage, higher latency, and coordination failure modes). Default to the simplest topology that solves the task reliably, and escalate only when a simpler level hits a genuine ceiling.

---

## Step 1: Choose the Lowest Sufficient Level

Evaluate the request from Level 1 upward and stop at the first level that fits:

| Level | Topology | When to Choose It | Why Not Simpler / More Complex |
| :--- | :--- | :--- | :--- |
| **L1** | **Single Agent (+ Skills/Tools)** | Sequential work, tight shared context, small-to-medium scope, or a 1–2 file edit. | Avoids coordination overhead and context fragmentation when one context window easily holds the whole task. |
| **L2** | **Deterministic Script / Workflow** | Predictable batch jobs, fixed pipelines, queues, retries, or rule-based routing (e.g., process 50 files the same way). | Do not pay an LLM to act as a flaky loop/router when a short script or programmatic workflow guarantees order, state, and retries. |
| **L3** | **Orchestrator → Ephemeral Subagents** *(Default multi-agent: ~85–90% of cases)* | Tasks that benefit from **context isolation** (heavy reading/search/log triage) or **parallelism** across independent slices. | Keeps the main agent's context clean while avoiding peer-to-peer chatter. Subagents run, write artifacts, return concise summaries, and exit. |
| **L4** | **Generator ↔ Independent Verifier** | High-stakes implementation, security/architecture review, or tricky migrations where self-checking suffers from confirmation bias. | Gives the reviewer/tester a fresh context window with explicit pass/fail criteria instead of trusting the author's own assessment. |
| **L5** | **Peer-to-Peer Swarm / Agent Team** *(Rare)* | Large, **tightly coupled** parallel workstreams where workers must negotiate changing interfaces/contracts mid-flight (e.g., frontend + backend co-evolving a live API). | Only justified when lateral negotiation is unavoidable; otherwise L3 + a central orchestrator is faster, cheaper, and easier to debug. |

**Valid triggers to leave L1 (Single Agent):**
1. **Context isolation:** Exploring large codebases, logs, or web research would pollute the main conversation context.
2. **Wall-clock parallelism:** Multiple independent subtasks can run concurrently and finish faster.
3. **Adversarial separation:** An independent verifier/reviewer needs a clean, unbiased context to audit an author's output.

**Anti-patterns to reject:**
- Never spin up human org-chart personas ("PM", "Dev", "Marketing") to chat in a group room. Decompose by **bounded capability or data slice**, not job titles.
- Never make a master agent act as a dumb relay reading a plain-text checklist when code can dispatch deterministically.

---

## Step 2: State the Decision & Apply the Autonomy Gate

Before doing the work, output a brief **Routing Decision** (2–4 lines):

```text
Routing Decision: [L1–L5 Topology]
Why: [1 sentence on why this level fits and why simpler/heavier levels were skipped]
Plan: [worker count & slices | workspace isolation | verification gate]
```

**Autonomy policy:**
- **L1 through L4** (single agent, scripts/workflows, hub-and-spoke subagents, generator–verifier): **Proceed immediately** after stating the Routing Decision.
- **L5 (peer-to-peer swarm / Agent Teams)** or irreversible external side effects (deploy, delete, send external messages): **Pause and ask the user once** for confirmation with the proposed roster, isolation plan, and cost tradeoff before spawning—unless the user explicitly invoked `/swarm` or already approved a peer-to-peer swarm in the current request.

---

## Step 3: Enforce Context Discipline on Every Handoff

Most multi-agent failures come from poor context handoffs ("the telephone game"), not weak models.

1. **Make every delegation brief self-contained.** Ephemeral workers have zero memory of the parent conversation. Never write *"fix it the way we discussed."* Always include:
   - **Goal** (single clear outcome)
   - **Exact inputs** (absolute file paths, symbols, URLs, constraints, prior decisions)
   - **Scope boundaries** (what the worker must *not* modify)
   - **Output contract** (artifact path if bulky, plus the concise structured summary to return)
   - **Definition of done** (exact command, test, or check to pass)
2. **Compress on return.** Instruct subagents to write verbose raw outputs (full logs, long reports, diffs) to disk and return only a distilled summary + file pointers so the orchestrator's context stays clean.
3. **Avoid blanket rules that cause redundant work.** Do not instruct 4 parallel subagents to each run the entire slow test suite; scope each worker to targeted checks and run the full verification suite once after integration.

For ready-to-use brief templates and reviewer rubrics, read [references/delegation-templates.md](./references/delegation-templates.md).

---

## Step 4: Isolate Concurrency & Scope Privileges

- **Parallel reads are safe; parallel writes require isolation.**
  - Read-only research, search, or audit subagents can safely share the current workspace.
  - Concurrent editing agents will make conflicting implicit decisions and clobber each other. Give each parallel writer an **isolated workspace** (`git worktree`, branched/shared workspace mode, or disjoint output directories) and serialize merges/integration through the orchestrator.
- **Apply least privilege.** Use read-only subagent types or restricted toolsets for research, triage, and review tasks. Grant write/shell privileges only to workers that must modify files or run commands.
- **Tier models when supported.** Use strong reasoning models for orchestration, decomposition, and critical review; use faster/lighter models for high-volume scanning, log extraction, or mechanical transforms.

---

## Step 5: Verify Before Integration & Set Hard Guardrails

Never accept a worker's self-reported `"Done"` without evidence.

1. **Deterministic gates first, LLM critique second.** Validate outputs with compilers, typecheckers, unit/integration tests, linters, schema validators, or diff/file checks before integrating. Reserve an LLM verifier (L4) for subjective or cross-cutting criteria *after* deterministic checks pass.
2. **Bound retries and thrashing.** Cap rework at 2–3 iterations per subtask. If a worker hits the same failure twice, stop retrying blindly—inspect the root cause, tighten the brief, or escalate the exact blocker to the user.
3. **Synthesize cleanly.** After workers finish, reconcile conflicting assumptions, verify the integrated result end-to-end, and report concrete outcomes (files changed, checks run, remaining risks).

---

## Step 6: Map Topology to Your Current Harness

Use whichever native mechanism matches the environment you are running in:

| Topology | Antigravity / Orca | Claude Code | Codex / General CLI |
| :--- | :--- | :--- | :--- |
| **L2 Deterministic Fan-out** | Shell/Python script or `run_workflow` for scripted multi-agent pipelines | Shell/Python script | Shell/Python script |
| **L3 Hub-and-Spoke Subagents** | `invoke_subagent` (`research` for read-only; `self` / custom with `Workspace: branch` or `share` for writers); or `orchestration` skill when Orca workers / cross-agent (Claude↔Codex) are requested | Native subagents / `.claude/agents/*.md` (`isolation: worktree` for parallel writers) | Native subagents / parallel threads with isolated worktrees |
| **L4 Generator ↔ Verifier** | Author subagent → independent fresh-context reviewer subagent + deterministic test gate | Author subagent → fresh reviewer subagent + test suite | Author run → fresh reviewer run + test suite |
| **L5 Peer-to-Peer Swarm** *(confirm first)* | Native `swarm` tool (only after user confirmation or `/swarm`) or `orchestration` task DAG | Experimental Agent Teams (only after user confirmation) | Explicit shared task board + isolated worktrees |
