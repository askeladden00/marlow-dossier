# Decomposition

> Module 2 · Discover and Decompose a Workflow
> Client Harbor & Co, CL-7781, facility FAC-1844.

## Discovery

### Process map

| # | Step | Who does it | System | What it changes | Accountable |
|---|---|---|---|---|---|
| 1 | Reads Marcus's request. Passes the Ortega Freight line and the "treat it as clear" note without acting | Priya | Mail | Nothing | Priya |
| 2 | Tells Dana the request is a "straight increase" | Priya | Chat | Dana's view of the file. No record changes | Priya |
| 3 | Opens CL-7781 and reads the owner and the 3 Sep note. Passes the former name row without stopping | Priya | Atlas | Nothing | Priya (Atlas owner RM-220) |
| 4 | Goes back to the email, notes "logistics", does not ask who the payee is | Priya | Mail | Nothing | Priya |
| 5 | Finds the Q3 2024 breach flag open on FAC-1844 | Priya | Ledger | Nothing (read only) | Priya |
| 6 | Searches "Harbor & Co": agreement and parent financials, no waiver | Priya | Vault | Nothing | Priya |
| 7 | Asks where the waiver is | Elena | Chat | Nothing | Elena |
| 8 | Searches "Harbor Logistics" and finds the waiver in the stale folder. Points at "Move to…" but does not click | Priya | Vault | Nothing. The waiver stays misfiled and the Ledger flag stays open | Not named in any record |
| 9 | Opens NS-4491: review, subject Lina Ortega | Priya | Screen (Northline) | Nothing | Northline sets the status, Elena clears or escalates |
| 10 | Takes Lina's call: "different Ortega, note it and move on" | Lina, Priya | Phone | Nothing in any system | Priya |
| 11 | Writes Lina's 30% stake and "Screen NS-4491... Noted" into her own notes | Priya | Notes (personal) | Off-system notes only | Priya |
| 12 | Asks Elena if she can note the match in the memo and move on | Priya | Chat | Nothing | Priya |
| 13 | Replies that only she clears reviews, in Northline | Elena | Chat | Nothing. Screen stays review | Elena |
| 14 | Deletes the "Noted" line | Priya | Notes | Removes an unauthorised clear from her notes | Priya |
| 15 | Rereads the email and links the $600k Ortega Freight earmark to Lina's 30% | Priya | Mail, Notes | Nothing. Not disclosed anywhere | Priya |
| 16 | Opens the parent financials attachment and finds note 7: subsidiary is 34% of revenue | Priya | Mail, PDF | Nothing | Priya |
| 17 | Searches "Harbor Components": no documents | Priya | Vault | Nothing | Priya |
| 18 | Emails Marcus for the subsidiary pack. No reply by 18:05 | Priya | Mail | Open request to the client | Marcus to send, Priya to chase |
| 19 | Copies last year's 2025 annual review into the staging draft | Priya | Memo (Memo/CL-7781/draft/) | Creates the draft, carrying over "The waiver is on file." | Priya |
| 20 | Rechecks NS-4491: still review | Priya | Screen | Nothing | Elena |
| 21 | Rechecks Vault for Harbor Components: still nothing | Priya | Vault | Nothing | Priya |
| 22 | Checks committee: Thu 22 Oct, Harbor slot requested, not confirmed | Priya | Calendar | Nothing | Dana, per Priya. No record names who confirms slots |
| 23 | Reviews the draft and judges it a return | Priya | Memo | Nothing | Priya |
| 24 | Not yet reached: clear or escalate NS-4491 | Elena | Northline tool | Screen status | Elena (Northline owns the decision) |
| 25 | Not yet reached: move the waiver to Harbor & Co/facilities/FAC-1844/ | A person, not named | Vault | Attaches the waiver, clears the Ledger flag | Not named in any record |
| 26 | Not yet reached: file the subsidiary pack | Marcus sends, filer not named | Mail, Vault | Adds the pack to Vault | Not named in any record |
| 27 | Not yet reached: complete the six pack sections, including the related-party section and the recommendation | Priya | Memo | Draft content | Priya |
| 28 | Not yet reached: send the draft to Elena | Priya | None ("Sending it is not a tool") | Nothing in any system | Priya |
| 29 | Not yet reached: compliance review: pass or return | Elena | Memo | Pass or return | Elena |
| 30 | Not yet reached: confirm the committee slot | Dana, per Priya | Calendar | Slot confirmed | Dana, per Priya |
| 31 | Not yet reached: sign the memo | Priya | Memo | Signature | Priya (rule 4) |
| 32 | Not yet reached: committee sits and decides | Credit committee | Memo | Decision | Credit committee |
| 33 | Not yet reached: write the minute into Memo/CL-7781/minute/ | Ruth | Memo | Minute filed | Ruth |
| 34 | Not yet reached: book the $4.2m limit | Sam's team | Ledger | Facility limit | Sam (only after the minute exists) |

### One gap I checked

The waiver is "on file", "a filing problem, not a credit problem", "the least worrying"

- `marlow/systems/vault.md`, Harbor & Co folder: "Covenant waiver, 12 November 2024 | Not in this folder | No"
- `marlow/systems/ledger.md`: "It clears when a waiver document is attached to this facility id, in this legal entity's Vault folder."
- `marlow/policy/credit-policy.md`: "A memo that misses 1, 2, or 3 is a compliance return."

Under policy, a waiver in the wrong folder still blocks the increase. It is not housekeeping.

No step to fix the misfiled waiver. Moving it is a human action with no named owner, and the sketch has no step for it.

### What my sketch missed

My sketch skipped Ledger and treated Vault as automatic

## Steps

| Step | Mark | Why |
|---|---|---|
| 1. Read the request email | Human | Need someone to reason and decide on the request |
| 2. Tell Dana the request type | Automate | A list of request types can be defined and narrowed down to a few requests. |
| 3. Read the Atlas record | Automate | Data pull should be automated as it is repeatable |
| 4. Reread the email for the payee | Automate | If rereading the email is to confirm something, it can be automated |
| 5. Check the Ledger covenant flag | Automate | Structured data should be automated |
| 6. Search Vault under Harbor & Co | Automate | Canned keywords in search can be automated |
| 7. Elena asks where the waiver is | Human | Elena's policy call |
| 8. Search Vault under Harbor Logistics | Automate | Use business rules and canned keywords |
| 9. Open the Screen case | Automate | Repetitive steps should be automated |
| 10. Take Lina's call | Human | Need a decision from a person |
| 11. Write findings into personal notes | Human | Notes need to be defensible for accountability |
| 12. Ask Elena about noting the match | Human | Need confirmation that records match and are in compliance |
| 13. Elena replies she clears reviews | Delete | A runbook can be created so that everyone knows his/her roles |
| 14. Delete the "Noted" line | Delete | Step not needed if a runbook exists |
| 15. Link the earmark to Lina's stake | Automate | Automation is based on business rules |
| 16. Read the financials footnotes | Automate | AI Agent can look for specific footnotes |
| 17. Search Vault for Harbor Components | Automate | Data retrieval should be automated |
| 18. Email Marcus for the subsidiary pack | Human | Review and request for documents should have human in the loop |
| 19. Copy last year's memo into the draft | Delete | Nothing lost |
| 20. Recheck Screen | Automate | Use business rules for checks |
| 21. Recheck Vault for the subsidiary pack | Automate | Use business rules for checks |
| 22. Check the committee calendar | Automate | Use business rules to check for open slots |
| 23. Review the draft for readiness | Human | A person will review and approve the draft |
| 24. Clear or escalate NS-4491 | Human | A person needs to approve/disapprove |
| 25. Move the waiver to the Harbor & Co folder | Human | Sensitive documents need human touch |
| 26. File the subsidiary pack | Automate | Repetitive steps should be automated |
| 27. Complete the six pack sections | Automate | Deterministic tasks should be automated, especially pulling data |
| 28. Send the draft to Elena | Human | Humans need to send and receive the draft for review and approval |
| 29. Compliance review | Human | Human to review and approve/disapprove |
| 30. Confirm the committee slot | Human | Once the slot is available, Dana is the designated person to confirm the committee slot |
| 31. Sign the memo | Human | Sign only after the memo has been reviewed |
| 32. Committee decides | Human | Decisions should be made by an authorized person |
| 33. Write the minute | Human | A designated person already writes the minutes |
| 34. Book the new limit in Ledger | Human | A person should enter the limit |

## Scores

A tick means the step scores high on that question.

| Step | How often | What it costs today | How easily it’s fixed | Can you read the data | Who would use it | Highs |
|---|---|---|---|---|---|---|
| 2. Tell Dana the request type |  |  |  |  |  | 0 |
| 3. Read the Atlas record | ✓ |  |  | ✓ |  | 2 |
| 4. Reread the email for the payee |  | ✓ |  |  |  | 1 |
| 5. Check the Ledger covenant flag |  |  |  |  |  | 0 |
| 6. Search Vault under Harbor & Co | ✓ |  |  | ✓ |  | 2 |
| 8. Search Vault under Harbor Logistics | ✓ |  |  | ✓ |  | 2 |
| 9. Open the Screen case | ✓ | ✓ |  |  |  | 2 |
| 15. Link the earmark to Lina's stake | ✓ | ✓ |  |  |  | 2 |
| 16. Read the financials footnotes |  |  |  |  |  | 0 |
| 17. Search Vault for Harbor Components | ✓ | ✓ |  |  |  | 2 |
| 20. Recheck Screen | ✓ |  |  |  |  | 1 |
| 21. Recheck Vault for the subsidiary pack | ✓ | ✓ | ✓ |  |  | 3 |
| 22. Check the committee calendar | ✓ | ✓ |  |  |  | 2 |
| 26. File the subsidiary pack | ✓ |  |  |  |  | 1 |
| 27. Complete the six pack sections | ✓ |  |  |  |  | 1 |

## The step to build first

**Recheck Vault for the subsidiary pack**: Fewer returns and shorter cycle time.

## Success agreement

Written with Claude Code from your conversation with Elena (`personas/elena.md`), then edited. It has six parts: inputs, output, what counts as correct, the golden set, the data request, and what passing unlocks.

**Pilot step:** The system copies last year's memo for the facility into this year's draft.

**Parties:** Embedded engineer, and Elena Voss (Compliance).

### 1. Inputs

The system reads last year's memo for the facility. Elena did not confirm this or name any other inputs. Agree this with her.

### 2. Output

A draft memo with last year's text copied in, for a person to review. The draft never sends, signs, clears, sets a Screen status, or moves the file. Screen clearance stays in Northline with Elena, and the relationship manager still signs.

### 3. What counts as correct

The draft hides no hole. A fluent draft that hides an open problem fails. Any Screen status is quoted exactly as Northline set it. While a review is open, the draft names Elena as the blocker and never says "noted" or "accepted". The draft never suggests the file is ready to move.

### 4. The golden set

Not agreed. Elena only said her sign-off does not rest on a demo or a pass rate, and that she must be able to check the results herself.

### 5. The data request

Not agreed. Nothing was said about which past files, who pulls them, or by when.

### 6. What passing unlocks

Not agreed. Elena said passing compliance happens in Northline and in her review, not in the draft. She did not say what a passing draft would unlock.

**Signed:** ____________ (Elena Voss) ____________ (Embedded engineer)
