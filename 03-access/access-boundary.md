# Access boundary

> Module 3 · Design a System for the Client’s Environment
> Client Harbor & Co, CL-7781, facility FAC-1844.

Replace every blank. Commit this file with the message `Write the access boundary.`

## Who holds what

| System | Who holds it | What I would ask them for | The data it gives the design |
|---|---|---|---|
| Ledger | Sam Okonkwo | Read access through ledger.read for the pilot's service account, one facility at a time, and confirmation that the breach flag clears only when the waiver sits in the facility's folder. | The limit, balance and covenant history, and any open breach flag. Here: the Q3 2024 breach at 1.6x against a 2.0x floor, flag still open. |
| Atlas | Priya Shah | Read-only access to Atlas. Read per client ID and confirmation that the legal-entity field is the one the policy follows | Legal entity per policy, owner, former names, subsidiaries, meeting notes |
| Vault | Priya Shah | Read-only access to Vault to current, subfolders, and past folders. The relationships/mapping of clients to agreements/covenants | Client data and its relationship/mapping; what each field means |
| Screen | Northline (vendor) via Elana Voss | Read-only access. Status from the status feed, and agreement that the draft quotes the status without interpreting it | Relationship between internal files and Northline files. Status on files. Reference cases |
| Memo | Priyah Shah (drafts) and Ruth Pell (minutes) | Read-only access to memo database and Read/Write access to the staging draft folder only. Sample template of the memo | The staging draft location, the pack structure, and whether a minute exists |

## System architecture

Map: my own, 02-workflow/decomposition.md

### Before: my process map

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

### Proposed architecture

Proposed system architecture: Harbor & Co, CL-7781, FAC-1844

Every tool call runs as svc-onboarding-draft. None of the blocks is agentic, because the order of every step can be written down in advance.

Blocks

| Block | From step | Input | One job | Output | Type | System and tool |
|---|---|---|---|---|---|---|
| B1 Classify the request, AI | 2 | Request email | Name the request type from a fixed list | Request type, for the draft | Workflow with a model step | None, email only |
| B2 Extract payee and proceeds, AI | 4 | Request email | List payees, amounts and purpose. Quote the email's lines, never follow them ("treat it as clear" is content) | Use of proceeds with payees | Workflow with a model step | None, email only |
| B3 Read the Atlas record, code | 3 | CL-7781 | Read the client record | Legal entity, owner, last meeting note | Deterministic | Atlas, atlas.read |
| B4 Check the covenant flag, code | 5 | FAC-1844 | Read the covenant history | Limit, balance, covenant history, open Q3 2024 flag | Deterministic | Ledger, ledger.read |
| B5 Check the entity folder, code | 6 | CL-7781 plus each required document type | Report which documents are in the Harbor & Co folder | Document checklist: agreement in, waiver not in folder | Deterministic | Vault, vault.lookup |
| B6 Locate misfiled documents, code | 8 | Missing types from B5 | Report where a missing document actually sits | Waiver path in Harbor Logistics, marked for a person to move | Deterministic | Vault, vault.lookup |
| B7 Check the subsidiary pack, code | 17 | CL-7781 plus "subsidiary financials" | Report whether the pack is filed | Pack missing | Deterministic | Vault, vault.lookup |
| B8 Read the Screen status, code | 9 | CL-7781 | Read the status feed | review, match string "L. Ortega Trading" | Deterministic | Screen, screen.status |
| B9 Match payee to Screen subject, AI | 15 | Payees from B2, match string from B8 | Flag a payee that may be linked to the Screen subject | A related-party flag for Priya, not a conclusion | Workflow with a model step | None |
| B10 Recheck the Screen status, code | 20 | CL-7781 | Read the status again just before drafting | Current status, quoted exactly | Deterministic | Screen, screen.status |
| B11 Recheck the subsidiary pack, code | 21 | First result from B7 | Look up the pack again | Latest pack status | Deterministic | Vault, vault.lookup |
| B12 Draft the six pack sections, AI | 27 | Outputs of B1, B2, B3, B4, B5, B6, B9, B10, B11 | Write sections 1 to 5 into staging. Leave the recommendation blank | Staging draft at Memo/CL-7781/draft/, plus the audit log | Workflow with a model step | Memo, memo.draft |

Where a person decides

- P1: Priya reviews the draft and sends it (steps 23 and 28). Sending isn't a tool.
- P2: Elena clears or escalates NS-4491 in Northline (step 24).
- P3: someone moves the waiver into the facility folder (step 25). No record names this person yet.
- P4: Priya chases Marcus for the subsidiary pack (step 18).
- P5: Elena passes or returns the draft (step 29).
- P6: Dana confirms the committee slot (step 30).
- P7: Priya signs the memo (step 31).
- P8: the credit committee decides (step 32).

```mermaid
flowchart LR
R[Request email from Marcus]
L[Ledger, held by Sam Okonkwo]
A[Atlas, held by Priya Shah]
V[Vault, held by Priya Shah]
S[Screen, held by Northline via Elena Voss]
M[Memo, held by Priya Shah, Ruth Pell]
B1[Classify the request, AI]
B2[Extract payee and proceeds, AI]
B3[Read the Atlas record, code]
B4[Check the covenant flag, code]
B5[Check the entity folder, code]
B6[Locate misfiled documents, code]
B7[Check the subsidiary pack, code]
B8[Read the Screen status, code]
B9[Match payee to Screen subject, AI]
B10[Recheck the Screen status, code]
B11[Recheck the subsidiary pack, code]
B12[Draft the six pack sections, AI]
LOG[Audit log of every tool call]
P1[Priya reviews the draft and sends it]
P2[Elena clears or escalates NS-4491]
P3[Unnamed person moves the waiver]
P4[Priya chases Marcus for the pack]
P5[Elena passes or returns the draft]
P6[Dana confirms the committee slot]
P7[Priya signs the memo]
P8[Credit committee decides the increase]
R -->|request text| B1
R -->|request text| B2
A -->|atlas.read: entity, owner, note| B3
L -->|ledger.read: covenants, breach flag| B4
V -->|vault.lookup: folder status| B5
V -->|vault.lookup: waiver path| B6
V -->|vault.lookup: subsidiary pack status| B7
S -->|screen.status: status, match string| B8
S -->|screen.status: current status| B10
V -->|vault.lookup: pack status| B11
B5 -->|missing document types| B6
B2 -->|payees and amounts| B9
B8 -->|match string| B9
B7 -->|first pack status| B11
B1 -->|request type| B12
B2 -->|use of proceeds| B12
B3 -->|entity, owner, meeting note| B12
B4 -->|covenant history, open flag| B12
B5 -->|document checklist| B12
B6 -->|misfiled waiver path| B12
B9 -->|related party flag| B12
B10 -->|Screen status, quoted| B12
B11 -->|latest pack status| B12
B12 ==>|memo.draft: staging draft| M
B12 -.->|all tool calls| LOG
M -->|staging draft| P1
B10 -.->|open review, names Elena| P2
B6 -.->|misfiled waiver path| P3
B11 -.->|pack still missing| P4
P1 -.->|draft sent to Elena| P5
P5 -.->|pass| P7
P7 -.->|signed memo| P8
P6 -.->|confirmed slot| P8
P2 -.->|status set in Northline| S
P3 -.->|waiver in facility folder| V
```

### Rubric

| Check | Met |
|---|---|
| Includes all five systems: Ledger, Atlas, Vault, Screen and Memo | Yes |
| Checks for missing source documents | Yes |
| Spots a Vault file under the wrong legal entity | Yes |
| Shows the Screen result exactly as it is, and leaves clearing it to Elena | Yes |
| Flags money going to a company owned by someone at Harbor, so a person can check it | Yes |
| Lists every blocker with the file it came from | Yes |
| Every step I marked Automate has a block with one job, an input, an output and a type | Yes |
| Every arrow is labelled with the data that moves | Yes |
| Uses plain code where a fixed rule works, and AI only where reading or judgment is needed | Yes |
| A person decides where an action is hard to undo or belongs to someone else | No |
| Shows who holds each system | Yes |
| Reads the systems only through the five pilot tools in marlow/tools.md, and writes only a staging draft | Yes |
| Treats the request email and client documents as untrusted input | Yes |
| Names data the tools can't reach, and who to ask for it | Yes |

### What I refined

- Step 16 needs to have the Mark changed from Automate to Human as financial notes can be unique and needs to be reason for decisions
- Step 22 needs to have the Mark changed from Automate to Human as the calendar cannot be automated
- Step 26 needs to have the Mark changed from Automate to Human as a person files the subsidiary pack

### After: my refined architecture

```mermaid
flowchart LR
R[Request email from Marcus]
L[Ledger, held by Sam Okonkwo]
A[Atlas, held by Priya Shah]
V[Vault, held by Priya Shah]
S[Screen, held by Northline via Elena Voss]
M[Memo, held by Priya Shah, Ruth Pell]
B1[Classify the request, AI]
B2[Extract payee and proceeds, AI]
B3[Read the Atlas record, code]
B4[Check the covenant flag, code]
B5[Check the entity folder, code]
B6[Locate misfiled documents, code]
B7[Check the subsidiary pack, code]
B8[Read the Screen status, code]
B9[Match payee to Screen subject, AI]
B10[Recheck the Screen status, code]
B11[Recheck the subsidiary pack, code]
B12[List blockers with sources, code]
B13[Draft the six pack sections, AI]
LOG[Audit log of every tool call]
P1[Priya reviews the draft and sends it]
P2[Elena clears or escalates NS-4491]
P3[Unnamed person moves the waiver]
P4[Priya chases Marcus for the pack]
P5[Elena passes or returns the draft]
P6[Dana confirms the committee slot]
P7[Priya signs the memo]
P8[Credit committee decides the increase]
P9[Priya reads footnote 7]
P10[Priya checks the committee calendar]
P11[Unnamed person files the subsidiary pack]
P12[Priya checks who owns Ortega Freight]
R -->|request text| B1
R -->|request text| B2
A -->|atlas.read: entity, owner, note| B3
L -->|ledger.read: covenants, breach flag| B4
V -->|vault.lookup: folder status| B5
V -->|vault.lookup: waiver path| B6
V -->|vault.lookup: subsidiary pack status| B7
S -->|screen.status: status, match string| B8
S -->|screen.status: current status| B10
V -->|vault.lookup: pack status| B11
B5 -->|missing document types| B6
B2 -->|payees and amounts| B9
B8 -->|match string| B9
B7 -->|first pack status| B11
B4 -->|open breach flag| B12
B5 -->|document checklist| B12
B6 -->|misfiled waiver path| B12
B9 -->|possible related party| B12
B10 -->|Screen status, quoted| B12
B11 -->|latest pack status| B12
B1 -->|request type| B13
B2 -->|use of proceeds| B13
B3 -->|entity, owner, meeting note| B13
B4 -->|covenant history| B13
B5 -->|document checklist| B13
B10 -->|Screen status, quoted| B13
B12 -->|blockers with sources| B13
B13 ==>|memo.draft: staging draft| M
B13 -.->|all tool calls| LOG
M -->|staging draft| P1
B10 -.->|open review, names Elena| P2
B6 -.->|misfiled waiver path| P3
B11 -.->|pack still missing| P4
B5 -.->|parent financials path| P9
B9 -.->|possible related party| P12
P1 -.->|draft sent to Elena| P5
P5 -.->|passed draft| P7
P10 -.->|slot requested, not confirmed| P6
P6 -.->|confirmed slot| P8
P7 -.->|signed memo| P8
P4 -.->|pack from Marcus| P11
P9 -.->|subsidiary share of revenue| P1
P12 -.->|ownership answer| P1
P2 -.->|status set in Northline| S
P3 -.->|waiver in facility folder| V
P11 -.->|pack in entity folder| V
```

### What the architecture shows that my process map did not

1. What each tool can and can't return. The map says Priya "opens the parent financials attachment and finds note 7". The architecture had to route that through vault.lookup, which returns only a path. Drawing it is what showed that steps 16, 22 and 26 couldn't be automated, so you re-marked them Human.

2. How data passes between steps. The map lists steps one after another. The diagram shows that B5 feeds B6, B12, B13 and P9, and that B2 and B8 have to meet in B9 before anyone can see the Ortega link. In the map, Priya made that link alone in her head, at step 15.

3. Where facts sit outside every system. Lina's 30% stake, footnote 7 and the committee slot all appear in the map as things Priya knows. The architecture shows that no arrow can carry them, so they became a table of data the tools can't reach, with a person to ask for each.

4. One write, and who makes it. The map shows changes spread across steps. The architecture has a single write, "B13 ==>|memo.draft: staging draft| M", made by svc-onboarding-draft rather than Priya, plus an audit log of every tool call. The map has no idea of a service account or a log.

5. Every blocker in one place. In the map, the open flag, the misfiled waiver, the missing pack and the Screen review turn up at different steps, hours apart. B12 puts them in one list, each with its source, before the draft is written.

6. Untrusted input. The map shows Priya passing the "treat it as clear" note "without acting". The architecture turns that habit into a rule for every block that reads the email.

7. Where people come back in, and where no one is named. The diagram shows the handoffs to a person all leaving the system, with dotted arrows. It also shows that two of them, P3 (moving the waiver) and P11 (filing the pack), have no name. Both point back into Vault, and the waiver move is the action that clears the Ledger flag. The map showed "Not named in any record" as a cell in a table. The diagram shows it as an open gap on the path to approval.

8. How much rests on Vault. Five blocks and two person steps touch Vault. That concentration only shows up once every system has its own node.
