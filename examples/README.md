# Generic examples
## App: saving an offline note
Invariant: an accepted note must not disappear silently. Enforcement: atomic local persistence, explicit failure, recovery. Test: interrupt writing and restart. A passing test is evidence for the tested case, not a universal guarantee.
## Web: document access
Invariant: user A cannot read user B's document. Enforce server-side authorization, not merely a hidden button. Test direct API requests with the wrong owner.
## Integration: retry
Invariant: a repeated request must not create a duplicate invoice. Idempotency key and reconciliation; test concurrent retries.
## Handoff
A new agent reads Living Brain, compares status with git/tests, detects a stale claim and corrects authoritative status before continuing.
## Decision card
Recommendation first with reasoning, a genuine alternative, Other and a separate optional comment. A comment alone is not acceptance.
