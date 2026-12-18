# Marlow dossier

> My final project for Product School's **Forward Deployed Engineering Certification**. One engagement at Marlow, one file per module, then a final presentation.

This repository is a complete forward deployed engineering (FDE) engagement, from choosing the client to handing the system over. The client, Marlow Commercial Banking, is a fictional regional bank. Over six modules I worked out how its commercial onboarding desk really runs, designed and built a human-in-the-loop AI drafting system, tested it against real-shaped cases, planned its rollout, handled a simulated go-live incident and wrote the handover pack its new owner would run.

**Final presentation:** [`06-handover/final-presentation.html`](06-handover/final-presentation.html) (download and open it in a browser).

---

## The problem (why)

Marlow's commercial onboarding desk builds a credit file for each client request. A relationship manager pulls evidence from five systems, compliance reviews the file and the credit committee reads one memo. About 40 files a month take a **median of 11 days**, and files come back from compliance an average of **2.3 times each**.

Almost all of those returns have four causes:

1. A missing source document
2. A Vault file under the wrong legal entity
3. An unresolved Screen (sanctions and KYC) status
4. An undisclosed related-party use of proceeds

Dana Ruiz, the sponsor, would fund a pilot only if, on **15 consecutive files**, the median cycle time fell to **5 days or under** and returns from those four causes fell to **zero**. She would not fund "AI for credit."

## The people (who)

| Person | Role in the case |
|---|---|
| Priya Shah | Relationship manager. Builds the file, uses the drafts and signs every memo that goes to committee. |
| Elena Voss | Compliance. The only person who clears or escalates a Screen case, in Northline. Returns memos that break policy. |
| Ruth Pell | Committee secretary. The only person who writes the committee minute. |
| Sam Okonkwo | Onboarding operations lead. Named owner of the desk after handover, on conditions. |
| Dana Ruiz | Head of commercial banking and sponsor. |
| Marcus Adeyemi, Lina Ortega | The client, Harbor & Co. Lina is a director who also owns 30% of a payee. |

## The systems

| System | What it holds | Who may write |
|---|---|---|
| Ledger | Facilities, balances, covenants | Onboarding operations, after a committee minute exists in Memo |
| Atlas | The relationship: legal entity, owner, meetings | Relationship data team |
| Vault | Documents | The relationship manager files them. The folder is often wrong. |
| Screen | Sanctions and KYC status | Northline, a vendor. Marlow does not own this system. |
| Memo | The paper the committee reads | The relationship manager drafts. The committee secretary records the minute. |

## What was built (how)

A controlled AI drafting system with three stages:

1. **AI reads the request.** It extracts payees, amounts and requested changes from the client email, and treats the email as untrusted input.
2. **Code finds blockers.** Deterministic Python applies the credit policy's limits: missing documents, wrong entity, unresolved Screen status and related-party payments.
3. **AI drafts the pack.** It combines the trusted facts and the code's results into an unsigned staging draft that cites its evidence, names who owns each blocker and leaves the recommendation blank.

The system reads only from the five systems and writes to one place: the Memo staging folder. It never signs, submits, clears a Screen case, marks a file ready for committee or updates Ledger. Every tool call, prompt and answer is logged in a trace.

## What is in the repository

| Module | What it covers | File |
|---|---|---|
| 1 | Choose the Right Client and Pitch the Plan | `01-fit/fit-test.md`, `01-fit/pitch.md` |
| 2 | Discover and Decompose a Workflow | `02-workflow/decomposition.md` |
| 3 | Design a System for the Client's Environment | `03-access/access-boundary.md` |
| 4 | Build AI That Runs on Their Data | `04-build/proof-of-concept.md` |
| 5 | Drive Adoption with a Staged Rollout | `05-rollout/rollout-ladder.md`, `05-rollout/incident-note.md` |
| 6 | Write a Handover Pack the Owner Can Run | `06-handover/handover.md`, `06-handover/final-presentation.html` |

Other folders:

- **`marlow/`**: the case itself. The engagement letter, cast, credit policy, system descriptions and a shadow recording of Priya's week. The systems and the policy extracts are the record. Priya's notes and her account of the week are not.
- **`04-build/`**: the working system. Prompts in `prompts/`, the harness in `harness/` (`find_blockers.py` holds the policy checks), three test cases in `cases/` and the evals in `evals/`, with results in `evals/results.md`.
- **`Memo/`**: staging drafts the system wrote for client files.
- **`tools/`**: the adapter to Marlow's simulated systems and the permissions it runs under.
- **`personas/`**: role cards used to rehearse conversations with Dana, Priya and Elena.

Each numbered folder also has a `LAB.md` with that module's brief. In the case, today is Friday 16 October 2026 and the engagement ends Friday 18 December 2026.

## Outcome

- **Client choice:** Marlow was chosen over Halden Health because it passed five of the six fit questions, with a known workflow, a sponsor, funding, a delivery date and a named owner.
- **First fix:** the first build skipped a policy rule because a limit was never set. Setting the subsidiary revenue limit to 20% took the evals from **1 of 3 cases passing to 2 of 3**, and **20 of 21 checks** now pass. Harbor still fails, because the related-party limits are not set yet.
- **Rollout:** a 15-week plan from pre-production to the whole desk, with a pre-flight check tied to Dana's funding criteria.
- **Go-live incident:** Northline retired its v2 Screen feed at midnight and the pilot was still pointed at it. Every Screen call fell back safely to "review", nothing was cleared wrongly, and service was confirmed working again 89 minutes after Priya reported it.
- **Handover:** Sam Okonkwo is the technical owner and Priya Shah the domain champion. A test run showed gaps in the first pack, so it now includes triage levels, what the AI may and may not do, the funding criteria and where everything lives. Sam has **not yet accepted** the desk. Six items are still outstanding, including naming two analysts who can run a file without Priya, setting the related-party limits through an approved change and a named platform team contact.

## License

MIT. See `LICENSE`.
