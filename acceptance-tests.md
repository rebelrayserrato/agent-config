# Acceptance Tests

## Company Configuration

- Every active agent has one accountable purpose.
- Reporting and escalation paths resolve to a valid agent or human.
- Every tool is explicitly allowed or denied.
- No agent can modify its own permission record.

## Models

- Provider outage triggers an approved fallback or a clear failure.
- Sensitive tasks route only to approved model profiles.
- Provider keys never appear in client-side code, logs, or prompts.

## Workflows

- Normal request reaches the correct agent.
- Invalid input is rejected before privileged execution.
- Failed nodes retry only within configured limits.
- Rejected human approval stops downstream actions.
- Every consequential action has an audit event.

## Website

- Users can see task state without seeing private reasoning or secrets.
- Tenant A cannot retrieve Tenant B data.
- Uploaded content cannot override system instructions.
- Existing critical website flows pass regression tests.

## Website Upgrades

- An authorized request creates a traceable issue and branch.
- Tests run before staging deployment.
- Production deployment cannot run without required approval.
- Failed health checks invoke rollback.
- Last known-good version is retained.
