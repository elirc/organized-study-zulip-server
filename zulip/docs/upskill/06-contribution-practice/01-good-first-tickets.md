# Good First Tickets

## Ticket 1: Add a note to this curriculum after tracing message send
**Difficulty:** Easy
**Estimated time:** 30-60 minutes
**Skills practiced:** reading, documentation, precise anchoring
**Story:** As a new contributor, I want a trace note I personally understand so that I can teach it back accurately.
**Why this is a good contribution:** Zero product blast radius.
**Acceptance criteria:**
- [ ] Add one anchored note in `docs/upskill/`.
**Read these anchors first:**
- `web/src/compose.ts:167-320` - client side
- `zerver/views/message_send.py:105-244` - server side
**Files likely touched:**
- `docs/upskill/*`
**Implementation plan:**
1. Trace the flow.
2. Write one clearer explanation.
**What could go wrong:**
- Inaccurate claims without anchors.
**Suggested checks:**
- Read your note against the code.
**Review questions:**
- Did you anchor every non-obvious claim?

## Ticket 2: Add a reading note for attachment authorization
**Difficulty:** Easy
**Estimated time:** 45 minutes
**Skills practiced:** permissions reasoning
**Read these anchors first:**
- `zerver/lib/attachments.py:96-155`
- `zerver/tests/test_upload.py:786-1040`

## Ticket 3: Add a glossary entry for `Recipient`
**Difficulty:** Easy
**Estimated time:** 30 minutes
**Skills practiced:** model reading
**Read these anchors first:**
- `zerver/models/recipients.py`

## Ticket 4: Document one compatibility alias
**Difficulty:** Easy
**Estimated time:** 30 minutes
**Skills practiced:** API compatibility awareness
**Read these anchors first:**
- `zerver/views/message_send.py:130-140`
- `zerver/lib/typed_endpoint.py:109-113`

## Ticket 5: Add a self-check question to the fast track
**Difficulty:** Easy
**Estimated time:** 20 minutes
**Skills practiced:** pedagogy

## Ticket 6: Add one more review kata based on a real TODO
**Difficulty:** Easy
**Estimated time:** 45 minutes
**Read these anchors first:**
- `zerver/views/streams.py:1252`
- `web/e2e-tests/message-basics.test.ts:156`

## Ticket 7: Add a note about why tests block Internet
**Difficulty:** Easy
**Estimated time:** 30 minutes
**Read these anchors first:**
- `tools/test-backend:166-187`
- `docs/testing/testing.md:99-120`

## Ticket 8: Create a command alias section for new contributors
**Difficulty:** Easy
**Estimated time:** 45 minutes
**Read these anchors first:**
- `docs/testing/testing.md:23-44`
- `tools/lint:41-210`

## Ticket 9: Trace one worker queue from assignment to consumption
**Difficulty:** Easy
**Estimated time:** 45 minutes
**Read these anchors first:**
- `zerver/worker/queue_processors.py:9-24`
- `zerver/worker/missedmessage_emails.py:25-220`

## Ticket 10: Add a "what not to touch first" note for `message_send`
**Difficulty:** Easy
**Estimated time:** 30 minutes
**Skills practiced:** scoping risk

## Ticket 11: Add one drill on event queue expiry
**Difficulty:** Easy
**Estimated time:** 45 minutes
**Read these anchors first:**
- `web/src/server_events.js:206-245`

## Ticket 12: Add one rubric item for "good anchor quality"
**Difficulty:** Easy
**Estimated time:** 20 minutes

## Ticket 13: Summarize `tools/run-dev --streamlined`
**Difficulty:** Easy
**Estimated time:** 30 minutes
**Read these anchors first:**
- `tools/run-dev:62`
- `tools/run-dev:194-217`

## Ticket 14: Add a test command example for a webhook
**Difficulty:** Easy
**Estimated time:** 30 minutes
**Read these anchors first:**
- `zerver/webhooks/zapier/tests.py:4-24`

## Ticket 15: Add one debugging scenario about queue expiry
**Difficulty:** Easy
**Estimated time:** 45 minutes
**Read these anchors first:**
- `web/src/server_events.js:212-217`

