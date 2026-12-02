# Day-one pitch

> Module 1 · Choose the Right Client and Pitch the Plan

Marlow, commercial onboarding. Your first meeting with the sponsor.

## 1. The problem or the use case

Marlow's commercial onboarding desk wants files to move faster and stop coming back from compliance. About 40 files a month currently take a median of 11 days, with 2.3 compliance returns per file on average. Marlow wants to reduce the cycle time to 5 days or less and eliminate the compliance returns from the four reasons: 1) Missing source document; 2) Vault file under the wrong legal entity; 3) Unresolved Screen status; and 4) Undisclosed related-party use of proceeds.

We will focus on the missing source documents first at they account for 14 out of the 30 returned files which will take care of the bigger problem.

## 2. How the work is done today

The work: Marcus emails a request. Priya, the owner in Atlas, tells Dana what kind of request it is and pulls the file together from Atlas, the ledger and Vault. Screening runs through Northline. Priya drafts the memo from last year's. Elena reviews it, Dana gives it a committee slot, and Priya signs what goes to committee.

Who touches it:
Priya does the legwork and signs.
Elena clears screening, only in Northline, and sends back memos that break policy.
Dana owns the committee slot.
Marcus holds the missing subsidiary pack.
Lina waved the screening hit through and, according to Priya, owns 30% of Ortega Freight.

Which system holds what:
Atlas: who owns the file.
Ledger: facility history (FAC-1844).
Vault: the agreement and last year's pack. The 2024 waiver letter is filed under the old name, Harbor Logistics.
Northline: screening case NS-4491, still at review.
Email: $600k of the increase earmarked for Ortega Freight.
Data room: the parent company's financials only.

## 3. A rough system sketch

1) A stakeholder requests a memo. The request notifies Priya, who owns the data, and Dana, who owns committee management, so Dana knows a committee slot may be needed.
2) The system pulls data from Atlas, the ledger and the Vault.
3) The system puts together a memo from that data.
4) The memo is routed to Priya, who reviews it and checks the data.
5) If the data or memo needs updating, Priya puts in a request in the system. The system pulls the data, regenerates the memo and sends it back to Priya for review.
6) Once Priya is satisfied, the memo goes to Elena for screening.
     6a. If screening does not pass, the memo goes back to Priya with Elena's remarks. The system drafts an updated memo and a summary of what changed, with each change tied to the remark it answers. Priya reviews the memo with remarks, the updated memo and the summary side by side.
            - If she accepts the proposed memo, it goes back to Elena for screening.
            - If she rejects it, she gives her input in the system, and step 5 repeats until she is satisfied before the memo returns to Elena.
      This loop continues until Elena passes the memo.
      6b. If screening passes, Priya signs and approves the memo, and it is routed to get a committee slot.
7) Dana receives the memo and the system suggests available committee slots. Dana approves the slot.

```mermaid
flowchart TD
    A["1. Stakeholder requests a memo"] --> N1["Priya notified: data owner"]
    A --> N2["Dana notified: a committee slot may be needed"]
    N1 --> B["2. System pulls data from Atlas, the ledger and the Vault"]
    B --> C["3. System puts together the memo"]
    C --> D["4. Priya reviews the memo and checks the data"]
    D --> E{"5. Data or memo needs updating?"}
    E -- Yes --> F["Priya puts in a request in the system"]
    F --> G["System pulls the data and regenerates the memo"]
    G --> D
    E -- No --> H["6. Elena screens the memo"]
    H --> I{"Screening passes?"}
    I -- "No (6a)" --> J["Memo sent back to Priya with Elena's remarks"]
    J --> K["System drafts an updated memo and a summary of what changed, each change tied to Elena's remark"]
    K --> Q["Priya reviews side by side: memo with remarks, updated memo, change summary"]
    Q --> R{"Priya accepts the proposed memo?"}
    R -- Yes --> H
    R -- No --> F
    I -- "Yes (6b)" --> L["Priya signs and approves the memo"]
    L --> M["Memo routed to get a committee slot"]
    M --> O["7. Dana receives the memo, system suggests available slots"]
    O --> P["Dana approves the committee slot"]

    classDef system fill:#eeeeee,stroke:#666,color:#000
    classDef human fill:#dbeafe,stroke:#1d4ed8,color:#000
    class B,C,G,K,M,O system
    class A,N1,N2,D,F,H,J,L,P,Q,R human
```

## 4. How we will know it works

- One pilot on one slice of the desk, judged on 15 files in a row with no picking the easy ones.
- Two numbers, and both must be met on the same 15 files:
1) Median cycle time of 5 days or under. The desk median today is 11.
2) Zero compliance returns for four reasons, counting only the checks the pilot is allowed to run:
     - a missing source document
     - a Vault file under the wrong legal entity
     - an unresolved Screen status
     - a related-party use of proceeds nobody disclosed

## 5. What we don't know yet

1) How and what data is pulled?
2) What is considered start and stop period in the 11 days? When does the timer start and stop?
3) What does the Memo and the full file contain?

## 6. The ask

1) Access to the data bases and tables
2) Audit log and time stamp of correspondences between the various parties
3) Sample Memo along with any attachments
