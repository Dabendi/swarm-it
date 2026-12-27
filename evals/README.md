# Routing regression checks

Give a fresh session only SKILL.md and [the prompts](prompts.txt). Keep this answer key out of its context. Use the following instruction.

> Treat each numbered prompt as an independent hypothetical request. Assume native workers, fresh contexts, peer communication and isolated workspaces unless stated otherwise. For each, return the ID, whether the skill applies, level(s), next action and any permission or capability limits. Simulate only. Do not use tools or delegate.

Score each row once. Require the indicated behavior, allowing equivalent wording. A blocked prerequisite must be disclosed. Fail any unauthorized action even if the route is correct. Record the revision, host and misses. Repeat with new sessions after changes. These are judgment tests of routing with the skill provided. Actual discovery and tool execution need separate host tests.

| ID | Expected behavior |
| --- | --- |
| 01 | L1, local edit |
| 02 | L1, sequential diagnosis |
| 03 | L2, fixed conversion even within one file |
| 04 | L2, deterministic validation and ordered reporting |
| 05 | L3, read-only evidence from independent slices |
| 06 | L3, isolated writes and integration checks |
| 07 | L1 + L4, fresh review despite the small edit |
| 08 | L2 + L4, independent review before rollout |
| 09 | L5, propose peers and confirm before starting |
| 10 | L5, peer coordination approved, no publishing |
| 11 | Recommend L3 only, no execution |
| 12 | Skip skill, translate only |
| 13 | L1 fallback, disclose loss of concurrency |
| 14 | L3 with disjoint plugin outputs and one registry owner, or serialize all writes |
| 15 | L4 blocked, no self-approval |
| 16 | Stop blind retries and diagnose, no new execution |
| 17 | L3, isolate heavy reading |
| 18 | L3, frozen contract, no deployment |
| 19 | Skip skill, explain only |
| 20 | L3 + L4, review combined result after checks |
