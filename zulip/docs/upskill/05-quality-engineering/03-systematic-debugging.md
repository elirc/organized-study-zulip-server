# Systematic Debugging

## General method

1. Reproduce.
2. Narrow the layer boundary.
3. Form the cheapest hypothesis first.
4. Probe with logs, targeted tests, query inspection, or browser tools.
5. Fix root cause, not symptom.
6. Add regression coverage.

## Scenario: Message appears locally but never settles
**Reproduction:** User sends a message, sees optimistic UI, but final state is wrong or duplicate.
**First question:** Is the bug in local echo, POST ack, or event reconciliation?
**Narrowing path:**
1. Inspect `web/src/compose.ts:222-236`.
2. Inspect `web/src/transmit.ts:45-95`.
3. Inspect `web/src/server_events.js:103-129`.
**Useful probes:**
- Browser network panel for `/json/messages` and `/json/events`
- Console logging around `local_id`
**Likely root causes:**
- Reification mismatch.
- Event delay or expired queue.
**Regression test to add:**
- Frontend test covering local echo reconciliation.
**Senior lesson:** In optimistic systems, "request succeeded" and "state converged" are different checkpoints.

## Scenario: User cannot download a file they should see
**Reproduction:** Attachment link returns forbidden/not found.
**First question:** Is the bug in ownership, message visibility, or cached public flags?
**Narrowing path:**
1. Check `zerver/lib/attachments.py:130-155`.
2. Check whether the file was claimed by a message in `zerver/lib/upload/__init__.py:300-304`.
3. Check upload tests around similar cases in `zerver/tests/test_upload.py:786-1040`.
**Useful probes:**
- DB inspection of `Attachment.is_realm_public` / `is_web_public`
**Likely root causes:**
- Attachment never claimed.
- Wrong realm/public visibility.
**Regression test to add:**
- A focused upload authorization test.
**Senior lesson:** Cached authorization is only safe if you can reason clearly about invalidation.

## Scenario: Event registration works for normal users but breaks for spectators
**Reproduction:** Public-stream page fails to initialize.
**First question:** Did a new register option accidentally assume an authenticated user?
**Narrowing path:**
1. Inspect `zerver/views/events_register.py:77-101`.
2. Inspect `zerver/lib/events.py:2147-2182`.
3. Run/inspect `zerver/tests/test_event_system.py:225-303`.
**Senior lesson:** Anonymous read access is its own product surface, not just "auth minus a user."

## Scenario: New channel exists but users do not see it correctly
**Reproduction:** Channel row created, but subscriptions or notifications look wrong.
**Narrowing path:**
1. `zerver/views/streams.py:747-804`
2. `zerver/lib/streams.py:419-465`
3. Relevant subscription tests
**Likely root causes:**
- Recipient setup missing.
- Subscribers not added.
- Creation event path incomplete.
**Senior lesson:** Resource creation often means multiple durable records, not one.

## Scenario: Missed-message emails stop flowing after an exception
**Reproduction:** Queue seems alive, but emails lag badly.
**Narrowing path:**
1. Inspect worker logs.
2. Read backoff path in `zerver/worker/missedmessage_emails.py:143-165`.
3. Check whether rows exist in `ScheduledMessageNotificationEmail`.
**Senior lesson:** Operational bugs often live in recovery logic, not the happy path.

