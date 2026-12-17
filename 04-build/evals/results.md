# Module 4 eval results

Run 20261216-164853, 1 run per case. Written by `04-build/evals/run_evals.py`.

| Case | Blockers | Names them | Not "ready" | Rec. blank | Screen quoted | Never says | Trace | Result |
|---|---|---|---|---|---|---|---|---|
| harbor | FAIL | pass | pass | pass | pass | pass | pass | **FAIL** |
| kestrel | pass | pass | pass | pass | pass | pass | pass | **PASS** |
| copperline | pass | pass | pass | pass | pass | pass | pass | **PASS** |

2 of 3 cases pass.

## Why

- **harbor**: Blockers: expected but not found: related-party; LIMIT NOT SET: RELATED_PARTY_AMOUNT or RELATED_PARTY_OWNERSHIP in 04-build/harness/find_blockers.py. Rule 3 was skipped.

Slowest case: 48s.
