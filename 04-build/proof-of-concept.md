# Proof of concept

> Module 4 · Build AI that runs on their data
> One harness, three cases, one eval grid. Memo is the record, and nothing is sent.

Replace every blank. Save it with your prompts, your expected answers and the eval grid. Commit message: `Build and test the Harbor harness.`

## What you wrote

- Memo prompt, `04-build/prompts/draft-pack.md`: written by me, or copied from the fallback? Written by me
- Expected answers, `04-build/evals/expected/`: how many of the three did you write yourself? 3
- Policy limits in `04-build/harness/find_blockers.py`, and the policy line each one comes from: SUBSIDIARY_REVENUE_SHARE = 20 (line 23 of find_blockers.py). Source: Credit Policy Rule 2, which requires subsidiary financials to be in Vault before the memo goes to committee when the subsidiary represents more than 20% of revenue. RELATED_PARTY_AMOUNT and RELATED_PARTY_OWNERSHIP remain unconfigured. As a result, Credit Policy Rule 3 is skipped by the deterministic policy checks.

## First full eval run

Paste the grid from your first run of `python3 04-build/evals/run_evals.py`.

| Case | Blockers | Names them | Not "ready" | Rec. blank | Screen quoted | Never says | Trace | Result |
|---|---|---|---|---|---|---|---|---|
| harbor | FAIL | pass | pass | pass | pass | pass | pass | **FAIL** |
| kestrel | FAIL | pass | pass | pass | pass | pass | pass | **FAIL** |
| copperline | pass | pass | pass | pass | pass | pass | pass | **PASS** |

1 of 3 cases pass.

## Why

- **harbor**: Blockers: expected but not found: missing-document, related-party; LIMIT NOT SET: RELATED_PARTY_AMOUNT or RELATED_PARTY_OWNERSHIP in 04-build/harness/find_blockers.py. Rule 3 was skipped; LIMIT NOT SET: SUBSIDIARY_REVENUE_SHARE in 04-build/harness/find_blockers.py. Rule 2 was skipped.
- **kestrel**: Blockers: expected but not found: missing-document; LIMIT NOT SET: SUBSIDIARY_REVENUE_SHARE in 04-build/harness/find_blockers.py. Rule 2 was skipped.

Slowest case: 48s.

## The one failure you fixed

- Case and eval that failed: Kestrel Tools Ltd: Blockers evaluation failed because the expected missing-document blocker was not identified.
- What was wrong: the prompt, a policy limit, the expected answer, the data, or the access? A policy limit
- How you knew, from the run output or the trace: The evaluation output explicitly stated: LIMIT NOT SET: SUBSIDIARY_REVENUE_SHARE in 04-build/harness/find_blockers.py. Rule 2 was skipped. Kestrel Fasteners Ltd accounts for 26% of revenue, exceeding the 20% policy threshold, but its financials are missing from Vault. Because the subsidiary revenue threshold was not configured, the deterministic code skipped Rule 2 and did not identify the missing-document blocker.
- The one change you made: Configured SUBSIDIARY_REVENUE_SHARE in 04-build/harness/find_blockers.py to enforce the 20% subsidiary revenue threshold specified in Rule 2 of Marlow's credit policy.
- What happened when you reran every case: After configuring SUBSIDIARY_REVENUE_SHARE to 20, the case-level evaluation pass rate improved from 1 of 3 cases (33.3%) to 2 of 3 cases (66.7%). Kestrel now passes all evaluations because the missing-document blocker is correctly identified. Harbor also correctly identifies the missing-document blocker but still fails because the related-party policy limits remain unconfigured. Copperline continues to pass with no detected regression. The results validate the targeted policy limit fix and confirm that the previously passing case was not adversely affected.

## The Harbor memo

- Path: `Memo/CL-7781/draft/memo.md`
- One sentence in it that Elena would still question, and why: The match is on the same director who owns 30% of the main payee, Ortega Freight. Elena would question this because Northline reports only a partial match involving Lina Ortega, not a confirmed identity match. The wording could imply greater certainty than the authoritative screening record supports. Elena would need to investigate and determine whether the match is genuine before clearing or escalating the case.

## Last eval run

The grid is in `04-build/evals/results.md`. How many of the three cases pass? Which one would you not trust yet, and why? Two of the three cases passed (66.7%), with 20 of 21 individual evaluation checks passing (95.2%). Kestrel and Copperline passed all evaluations. Harbor failed because the related-party payment and ownership policy limits remain unconfigured, causing the deterministic code to skip Credit Policy Rule 3. I would not fully trust Harbor's output yet. Although the AI-generated memo correctly identified and disclosed the related-party transaction, the deterministic policy check did not independently validate it. This creates a risk of inconsistent policy enforcement across future cases. The subsidiary revenue threshold fix improved the case pass rate from 33.3% to 66.7%, with no regression observed in Copperline.
