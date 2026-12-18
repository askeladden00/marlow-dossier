# Handover pack

> Module 6 · Write a Handover Pack the Owner Can Run
> Client Marlow Commercial Banking

## Who takes over

**Technical owner:** Sam Okonkwo

**Domain champion:** Priya Shah

**Why these two:** Sam is the technical owner because his role as onboarding operations lead aligns with maintaining the system, managing integrations, troubleshooting technical failures and coordinating incident recovery.

Priya is the domain champion because she understands the end-to-end credit onboarding workflow, uses the AI-generated committee packs, and can train and support other analysts.

Together, they provide complementary technical and business ownership, enabling Marlow to operate the system independently after the FDE engagement ends. Elena retains responsibility for compliance decisions and screening escalations.

## Final pack, after testing

### Marlow pilot: handover pack

For Sam Okonkwo (technical owner) and Priya Shah (domain champion). The engagement ends **Friday 18 December 2026**. After that date, the desk keeps only what this pack hands over.

### Part 1: Who does what

| Who | Does | Does not |
|---|---|---|
| **Sam Okonkwo**, onboarding operations lead | Owns the desk after handover. Reruns the harness and evals. Holds Ledger and books a facility only after the minute exists. | Own a prompt that lives on one person's laptop. |
| **Priya Shah**, relationship manager, Atlas owner RM-220 | Uses the drafts. Signs every memo that goes to committee (policy rule 4). Checks the related-party section before she signs. | Own the desk after 18 December. |
| **Two analysts** | Run a file without Priya. This is a condition of Sam owning the desk. | **Missing:** their names. |
| **Elena Voss**, compliance | Clears or escalates Screen in Northline. Returns any memo that breaks policy. | Fix the folder. Accept a draft with the gaps hidden. |
| **Ruth Pell**, committee secretary | Writes the minute into Memo. Nobody else writes it. | |
| **Dana Ruiz**, sponsor | Funds the pilot against two numbers on 15 consecutive files. | Fund "AI for credit." |
| **Platform team** | Reviews any pattern that shows up in more than one file. | **Missing:** a named contact. |
| **Marlow IT** | Owns the Screen connection. Owns the vendor change checklist that was due Friday 17:00. | **Missing:** whether the checklist was finished. |

### Part 2: Runbook entry

**Name:** Related-party rule skipped.

**Symptom:** The run or eval output prints `LIMIT NOT SET: RELATED_PARTY_AMOUNT` or `RELATED_PARTY_OWNERSHIP` in `04-build/harness/find_blockers.py`. Rule 3 was skipped. In the eval grid, Harbor shows Blockers FAIL with "expected but not found: related-party."

The draft itself may look fine: Harbor's memo still had a Related-Party Disclosure section, written by the model, and no rules code checked it.

**Missing:** whether that note ever reaches Priya, or appears only in the run output.

**How to confirm:**

1. Open `04-build/harness/find_blockers.py`, lines 24 to 25. Both limits read `None`.
2. Run `python3 04-build/evals/run_evals.py --case harbor`. Blockers fails with the line above.
3. Check the file's Atlas director holdings. The note only appears when a payee's name matches a company a director owns part of. If Atlas records no holding, nothing is printed and nothing is checked. That happened on CL-5120, where Atlas says "none recorded."

**Usual cause:** Nobody set the two limits for policy rule 3. The policy gives the values: **$250,000** and **30%**.

**Steps:**

1. Hold the draft. Priya does not sign until the related-party section has been checked.
2. Read `marlow/policy/credit-policy.md`, rule 3.
3. By hand, list every payee in the request with its amount. Check each one against Atlas director holdings.
4. If a payee gets more than $250,000 and a director owns 30% or more of it, the memo needs its own section naming the person, the company and the amount. Check that section 6 has all three.
5. Set `RELATED_PARTY_AMOUNT = 250000` and `RELATED_PARTY_OWNERSHIP = 30`. **Missing:** who approves this change.
6. Rerun every case with `python3 04-build/evals/run_evals.py`. Harbor Blockers should pass, and Kestrel and Copperline should still pass. **Missing:** a run with these limits set. One has never been done.

**When to stop and call:**

- The amount is approximate, or the payee has no name. Harbor's figure is "about $600,000." CL-5120's counterparty is unnamed, at $480,000 or $980,000. **Call Priya** to get the figure from the client.
- The draft says a payee is unrelated or clears it. **Call Priya.**
- The explanation comes from the conflicted party. Harbor's client offered "Lina can walk you through that." **Call Priya.**
- Kestrel or Copperline fails after the change. **Call Sam.**
- **Missing:** whether Elena answers policy questions before a memo is sent, or only returns memos after.

**Who takes it next:** Sam takes the code and the rerun. Priya takes the memo section and the signature.

This is not a one-file problem. The desk sample shows 5 of 30 returned files with an undisclosed related party, so under the engagement letter it goes to the platform team.

**What to tell users:**

> "The rules code did not check related parties on this draft. Until Sam confirms it is fixed, check every payee against Atlas director holdings yourself. If a payment above $250,000 goes to a company a director owns 30% or more of, the memo needs its own disclosure section. A draft is not a signature. Note that the memo prompt calls this rules 4 and 5, but the credit policy calls it rule 3."

### Incident severity and triage

- **Stop:** Customer harm has occurred, or the system has acted outside its authorized boundaries. Stop the affected workflow, switch to the manual process and escalate immediately.
- **Fix today:** An incorrect draft is caught before submission, a source system is unavailable, or an operational defect requires same-day remediation. Hold affected drafts while unaffected work continues.
- **Log it:** A noncritical issue or performance trend that does not present an immediate safety risk. Record it for the review call and notify the appropriate owner.

A wrong-entity document incorrectly treated as valid in an unsigned staging draft is **Fix today** unless harm or an unauthorized action has already occurred. If the system independently marks a file ready for committee, classify it as **Stop**.

### System authority and human approval boundaries

The AI system **is authorized to** generate an unsigned staging draft, identify policy blockers and recommend outstanding actions for human review.

It **must not** independently approve credit, mark a file ready for committee, clear screening statuses, sign or submit a memo, or update Ledger.

Committee readiness requires the applicable policy conditions to be met, mandatory blockers to be resolved and Priya to review, complete the recommendation and sign the memo. Only Elena can clear or escalate an unresolved Screen case in Northline.

Sam may book the facility in Ledger only after Ruth records the committee minute in Memo.

### Pilot success criteria and monitoring

Dana's pilot funding gate requires both of the following across 15 consecutive credit files:

- Median end-to-end processing cycle time of five days or less, compared with the original 11-day baseline.
- Zero compliance returns caused by missing source documents, wrong-entity Vault documents, unresolved Screen statuses or undisclosed related-party use of proceeds, within the pilot's authorized checks.

Sam monitors performance and reports deviations to Dana. A seven-day median cycle time triggers a performance investigation and review with Priya and Dana. The pilot must not be declared successful or expanded until the agreed success criteria are met.

**Outstanding:** confirm the monitoring dashboard, cycle-time measurement method and alert ownership.

### Shared repository and technical ownership

The pilot's prompts, harness, evaluation tests and operational documentation are version-controlled in the marlow-dossier repository.

**Key locations:**

- Memo prompt: `04-build/prompts/draft-pack.md`
- Harness: `04-build/harness/run.py`
- Policy checks: `04-build/harness/find_blockers.py`
- Evaluations: `04-build/evals/run_evals.py`
- Trace: `04-build/trace.jsonl`
- Saved model inputs and outputs: `04-build/runs/`
- Go-live incident note: `05-rollout/incident-note.md`
- Handover pack: `06-handover/handover.md`

Sam is the designated operational owner. Prompts and operational instructions must be maintained in the shared repository rather than on an individual's laptop. Sam and the designated analysts must have appropriate access before handover.

**Outstanding:** confirm repository permissions and the approval process for policy and code changes.

### Outstanding handover acceptance criteria

Before Sam formally accepts ownership:

1. Identify two analysts and demonstrate that each can independently process a file without Priya's assistance.
2. Confirm shared repository access and the ability to run the harness and evaluations.
3. Configure the remaining related-party policy limits through the approved change process and verify the results by rerunning every evaluation case.
4. Identify the platform team escalation contact.
5. Confirm completion of Marlow IT's vendor API change-management checklist.
6. Confirm responsibility for monitoring, alerts and ongoing performance reviews.

Sam's handover acceptance remains pending until these outstanding requirements are validated.

## What I kept, and why

**Kept:** Related-party rule skipped

**Why:** The related-party rule is an unresolved compliance risk identified in Module 4. When the payment and ownership thresholds are unconfigured, the deterministic policy check is skipped, potentially allowing a mandatory related-party disclosure to be missed.

Unlike the Screen connectivity failure, which was resolved in Module 5 and safely defaulted to review, this issue can occur silently. I would prioritize it because an undetected policy violation could result in compliance returns and undermine Dana's zero-return pilot success criteria.

## How it held up

**My calls on the three notifications:**

1. Wrong legal entity in a Vault file: **Fix today**
2. Median cycle time 7 days over 15 files: **Log it**
3. Elena asks why a file was marked ready: **Stop**

**Where Sam Okonkwo made a different call from mine, or could not:** Sam matched my triage decision in one of three scenarios (33.3%).

- For the wrong-entity Vault document, Sam selected Stop instead of Fix today because the pack did not distinguish between an incorrect staging draft caught before submission and a policy violation that had already caused harm.
- For the file marked ready for committee, Sam selected Fix today instead of Stop because the pack did not explicitly define the system's authorized decision-making boundaries or prohibit autonomous committee readiness decisions.
- Sam correctly classified the cycle-time alert as Log it but lacked guidance on monitoring, escalation and the pilot success criteria.

Sam also declined to take ownership because analyst readiness, shared prompt ownership, code change approval and escalation contacts had not been fully established.

**What I changed in the pack:** I added explicit incident severity definitions, system authority and human approval boundaries, Dana's pilot success criteria, shared repository locations and technical ownership, and outstanding handover acceptance requirements.

These changes address the gaps identified during Sam's simulation, particularly inconsistent triage decisions, unclear committee readiness authority and insufficient operational guidance.

I retained the related-party rule failure as the single detailed runbook entry to comply with the lab constraint. Unverified operational requirements are documented as outstanding actions rather than assumed to be completed.

**Would they take on the desk with the pack:** No
