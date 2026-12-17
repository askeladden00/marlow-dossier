# Incident note: Screen did not answer on go-live day

To: Elena Voss (compliance) and Dana Ruiz (head of commercial banking)
Cc: Priya Shah (relationship manager)
From: the FDE on the Marlow pilot

## What happened, and when

On Monday at 00:02, the Marlow pilot's Screen integration began timing out after Northline retired its v2 screening feed at midnight and migrated to v3. The pilot connection had been overlooked during the migration, despite advance notification from Northline on Friday.

All six subsequent Screen requests timed out after 30 seconds, causing the system to default to review without a Northline case number. Priya reported the issue at 09:30. The other source systems and AI drafting functions continued operating normally.

Marlow IT updated the connection to v3 at 10:57, and a successful canary test confirmed recovery at 10:59. The observed interruption lasted 10 hours and 57 minutes, with verified recovery achieved 89 minutes after Priya reported the incident.

### Timeline (Monday)

- 00:02 First Screen call with no answer, in the overnight batch.
- 09:04 Go-live run drafts four files. Every Screen call times out.
- 09:30 Priya reports that every draft says Screen review.
- 10:10 Found where it fails: the Screen call gets no answer, since midnight.
- 10:12 Triage call: Fix today.
- 10:15 Holding message to Priya.
- 10:22 Messaged Elena with the evidence.
- 10:27 Elena: Northline moved the feed to v3 at midnight on Sunday. She calls Marlow IT.
- 10:57 Marlow IT points the pilot at the v3 feed.
- 10:59 Canary: Kestrel drafted once. Screen answered in 190 ms, clear.
- 11:07 Re-drafted every file from the outage window (six files).
- 11:14 Priya confirms the re-drafted queue.

## What we first thought

My theory is that Marlow IT's firewall rule reload during network maintenance on Sunday from 23:30 to Monday 00:30 disrupted connectivity to Northline's v2 Screen feed.

The check run after Sunday's pilot update succeeded, returning Kestrel's Screen status as clear in 180 ms. However, the subsequent overnight batch and Monday go-live run experienced six Screen timeouts, each lasting 30 seconds. Atlas, Ledger and Vault continued to respond successfully.

The absence of Northline case numbers indicates that the reported review statuses are safety fallbacks caused by the failed connection, rather than genuine compliance reviews. The evidence points to a shared network connectivity issue rather than a memo prompt failure or client-specific compliance issue.

I would ask Marlow IT and Northline to confirm whether the firewall reload affected access to the v2 Screen endpoint before making any further changes.

## Triage

Fix today. Why: The Screen feed is timing out, but the system is safely defaulting to review, Priya caught the issue before committee submission, and no unauthorized action has occurred; therefore, we should restore connectivity today while allowing unaffected work to continue and prioritizing Kestrel's 14:00 committee deadline.

## Who it affected

The incident affected Priya Shah and six credit files drafted between 00:02 and 09:04 on Monday: Albury Tooling, Fenmore Dairy, Kestrel Tools, Harbor & Co, Copperline Foods and Ridgeway Print.

All six drafts contained fallback review statuses without Northline case numbers. Kestrel's scheduled 14:00 committee meeting was at risk.

Priya held the affected Kestrel draft. No incorrect screening clearance, unauthorized approval or submission of the affected drafts was reported. The system's safety controls remained operational, and genuine compliance reviews were preserved after recovery.

## What we did and what happens next

I classified the incident as "Fix today," instructed Priya to hold the affected Kestrel draft, and coordinated with Elena and Marlow IT to investigate the Screen integration.

Marlow IT migrated the pilot connection to Northline's v3 feed at 10:57. I validated the fix through an isolated Kestrel canary test at 10:59 and regenerated all six affected drafts at 11:07. Four files returned clear, while Harbor and Copperline retained their genuine compliance reviews, NS-4491 and NS-5102 respectively.

Priya confirmed Kestrel's corrected clear status at 11:12 and intends to proceed with the 14:00 committee meeting.

Preventive action: Marlow IT, supported by Elena and the FDE, will establish a vendor API change-management checklist covering all production and pilot integrations, with mandatory connectivity testing before vendor endpoint migrations.

Owner: Marlow IT. Target completion: Friday of this week, 17:00.

## When you will hear from us again

I will provide Elena, Dana and Priya with a follow-up update by 15:00 today, confirming the outcome of Kestrel's committee meeting, the continued stability of Northline's v3 connection, and the status of the preventive action.

I will provide an additional update by Friday at 17:00 on completion of the vendor API change-management checklist.
