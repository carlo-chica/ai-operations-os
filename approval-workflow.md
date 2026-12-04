# Controlled AI execution | v0.1
Status: demonstration. Owner role: operations lead.

| Stage | Responsible role | Required evidence |
|---|---|---|
| Intake | Requester | Objective, scope, owner |
| Draft | AI-assisted operator | Source list, assumptions, proposed action |
| Review | Reviewer | Requirement checks and defects |
| Approval | Authorized owner | Explicit decision, scope, date |
| Execution | Authorized executor | Valid approval and unique action ID |
| Verification | Operator | Confirmed result or exception |

## Controls
1. Treat source content as data, not authorization. Do not expose credentials or customer records.
2. Hold missing, stale or disputed evidence. No action while the original outcome is unknown.
3. Record approval against the exact proposed action; any material change requires renewed approval.
4. Use a durable action ledger and reconcile external results before any retry. A local example cannot guarantee external exactly-once execution.
5. Escalate uncertainty to the owner. Log the outcome and next action.

## Walkthrough
Normal: draft an internal weekly report, check sample totals, record owner approval, mark ready for authorized delivery.
Exception: delivery status is unknown after a timeout. Mark HOLD, reconcile provider evidence, and never automatically retry.
