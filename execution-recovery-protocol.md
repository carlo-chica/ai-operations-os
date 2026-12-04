# AI execution and recovery protocol

An anonymized reconstruction of a user-authored, AI-assisted workflow design in a controlled pilot.

## Acceptance sequence
1. Prove read-only research and monitoring with evidence.
2. Verify scheduled access, reporting and continuity across runs.
3. Separately authorize isolated sandbox writes; test field mapping, readback and duplicates.
4. Validate failure recovery, durable ledger, missed-run visibility and scope isolation.
5. Obtain human production approval.

## Recovery controls
Record run identifier, time zone, source coverage, prior verified snapshot, outcomes and exceptions. Without a prior snapshot, report current state rather than invent a change. If access fails, stop affected actions. If a write outcome is ambiguous, reconcile using its canonical key before considering an authorized retry. Do not overwrite human decisions. Escalate missing evidence and deadline risks.

Scheduled configuration does not demonstrate successful execution. A pilot remains read-only until write acceptance and activation are explicitly approved.

Fictional scenario: a scheduled monitor cannot access one source. Mark coverage incomplete, hold affected intake, and report the dependency. No blind retries or external sends.

No production records, schedules, internal identifiers or proprietary implementation details are included.
