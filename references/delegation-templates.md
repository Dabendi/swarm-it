# Delegation Templates & Verification Checklists

Load this reference when drafting complex subagent briefs, independent verifier rubrics, or peer approval requests.

---

## 1. Self-Contained Subagent Brief Template (L3)

Use this structure whenever spawning a worker so it never has to guess unstated context:

```markdown
### Objective
<One concrete sentence describing the desired outcome.>

### Inputs & Context
- Target files/dirs: `<exact absolute paths>`
- Relevant constraints / prior decisions: <key invariants, API shapes, conventions>
- Do NOT touch: <explicit out-of-scope files or systems>

### Execution & Isolation
- Mode: <read-only | isolated worktree | output-only to <dir>>
- Stop condition: If blocked or the same error repeats twice, stop and report the exact blocker rather than guessing.

### Verification
- Run before finishing: `<exact test/lint/schema command, or "read-only: cite exact file paths and line numbers">`

### Return Format
- For authorized writers only, save bulky sanitized evidence to `<unique artifact path>`. Readers return inline evidence.
- Reply with:
  1. Status (`done` | `blocked`)
  2. Concise summary (max 10 lines)
  3. Files changed or inspected + verification results
```

---

## 2. Independent Verifier / Critic Brief Template (L4)

Give the verifier a **fresh context** (pass only the spec, diff/artifact, and checks):

```markdown
### Role
Independent verifier. Assume the implementation may contain subtle bugs, missed edge cases, or unstated regressions.

### Spec / Acceptance Criteria
<Bullet list of concrete requirements>

### Artifacts to Audit
- Diff / files: `<paths or git diff range>`
- Author's claimed checks: `<summary of tests author ran>`

### Audit Procedure
1. Run deterministic checks first (`<build/test/typecheck/lint commands>`).
2. Inspect the diff against every acceptance criterion and check for edge cases, error handling, and unintended side effects.
3. Classify findings strictly as:
   - **Blocker** (must fix before merge)
   - **Non-blocking** (optional cleanup)

### Return Format
- Verdict: `PASS` or `FAIL`
- Command results (exact pass/fail counts)
- Numbered findings with `file:line` evidence
```

---

## 3. L5 Peer-to-Peer Swarm Confirmation Prompt

When a task genuinely justifies L5 (tightly coupled parallel workstreams requiring live negotiation) and the user has not already authorized peer coordination, ask once with a concrete breakdown:

```markdown
This task has tightly coupled parallel streams that would benefit from a peer-to-peer swarm (L5) rather than hub-and-spoke subagents:
- **Why L5:** <what workers must negotiate mid-flight>
- **Proposed roster:** <2–4 scoped workers + ownership boundaries>
- **Isolation:** <separate worktrees / disjoint outputs>
- **Verification gate:** <tests/checks run before merge>
- **Tradeoff:** Extra coordination costs and expected benefit for this task.

Use L5 peers or L3 coordinated workers? This choice covers coordination only.
```

---

## 4. Quick Pre-Merge Verification Checklist

Before declaring any multi-agent run complete, confirm:
- [ ] Every concurrent writer's changes are merged/integrated cleanly with no silent overwrites or conflicting patterns.
- [ ] Deterministic verification ran **after** final integration (not only inside isolated branches).
- [ ] No stray temporary files, orphaned branches/worktrees, or unaddressed `blocked` worker reports remain.
- [ ] Final reply reports concrete files modified, verification commands run, and any residual risks.
