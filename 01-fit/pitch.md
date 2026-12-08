# Day-one pitch

> Module 1 · Choose the Right Client and Pitch the Plan

Marlow, commercial onboarding. Your first meeting with the sponsor.

## 1. The problem or the use case

Marlow's commercial onboarding desk wants files to move faster and stop coming back from compliance. About 40 files a month currently take a median of 11 days, with 2.3 compliance returns per file on average. Marlow wants to reduce the cycle time to 5 days or less and eliminate the compliance returns from the four reasons: 1) Missing source document; 2) Vault file under the wrong legal entity; 3) Unresolved Screen status; and 4) Undisclosed related-party use of proceeds.

We will focus on the missing source documents first at they account for 14 out of the 30 returned files which will take care of the bigger problem.

## 2. How the work is done today

The process:
- A file comes onto the desk.
- The relationship manager and the analysts build it.
- Compliance checks it.
- It either goes through or comes back to be fixed.

Who touches a file:
- The relationship manager builds the file. On Harbor & Co, that's Priya Shah.
- Sam Okonkwo's analysts build the file with the relationship manager.
- Compliance checks the file and sends it back when something is wrong.
- Sam Okonkwo runs the onboarding operations desk.

What a file holds:
- source documents
- a Vault record filed under a legal entity
- a Screen status
- a declared use of proceeds

## 3. A rough system sketch

1) A stakeholder requests a memo/analysis through the relationship manager. The relationship manager and/or data analyst builds the memo/analysis/file
2) The memo/analysis is built from the following sources:
- source documents
- a Vault record filed under a legal entity
- a Screen status
- a declared use of proceeds
3) The memo/analysis/file is sent to compliance to check its accuracy. It either gets sent to the the desk (approved by compliance) or sent back to the relationship manager/analyst if rejected for updates.
4) Sam Okonkwo runs the onboarding operations desk


```mermaid
flowchart TD
    S[Stakeholder] -->|Requests memo or analysis| RM[Relationship manager]
    RM --> BUILD[Relationship manager and/or data analyst<br/>builds the memo, analysis or file]

    subgraph Sources[Inputs]
        D1[Source documents]
        D2[Vault record filed under a legal entity]
        D3[Screen status]
        D4[Declared use of proceeds]
    end

    D1 --> BUILD
    D2 --> BUILD
    D3 --> BUILD
    D4 --> BUILD

    BUILD -->|Sent for accuracy check| C{Compliance review}
    C -->|Rejected: needs updates| BUILD
    C -->|Approved| DESK[Onboarding operations desk<br/>run by Sam Okonkwo]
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
