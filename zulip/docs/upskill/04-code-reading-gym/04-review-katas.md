# Review Katas

## Kata 1: "Simplify send_message by publishing events inline"
**Author intent:** Remove indirection around commit hooks.
**Fake diff summary:**
- Replaces `send_event_on_commit` with direct queue publish after save.
**Files this resembles:**
- `zerver/actions/message_send.py:1291-1328`
- `zerver/tornado/django_api.py:240-254`
**Your task:** Review this PR.
**Expected findings:**
Blocking:
- Breaks the committed-state invariant for client events.
Important:
- Harder-to-debug rollback bugs.
Optional:
- None.
**Good review comment example:**
> This changes a correctness boundary, not just style. Events currently wait for transaction commit, which prevents clients and workers from observing rows that later roll back. Can we preserve the `on_commit` behavior?

## Kata 2: "Use attachment owner check only"
**Author intent:** Speed up file authorization.
**Fake diff summary:**
- Deletes recipient/subscription logic from attachment access.
**Files this resembles:**
- `zerver/lib/attachments.py:96-155`
**Expected findings:**
Blocking:
- Breaks valid access for DM recipients and stream readers.

## Kata 3: "Rename all subject references to topic"
**Author intent:** Reduce legacy naming.
**Files this resembles:**
- `zerver/lib/typed_endpoint.py:109-113`
- `zerver/webhooks/zapier/view.py:38-40`
**Expected findings:**
Blocking:
- Public API compatibility risk.
Important:
- Needs migration strategy and contract tests.

## Kata 4: "Move stream creation notification to client only"
**Author intent:** Reduce server work.
**Files this resembles:**
- `zerver/lib/streams.py:445-465`
**Expected findings:**
Blocking:
- Server remains source of truth; client-only notification misses other users.

## Kata 5: "Retry event queue forever without reload"
**Author intent:** Make the client more resilient.
**Files this resembles:**
- `web/src/server_events.js:206-245`
**Expected findings:**
Important:
- `BAD_EVENT_QUEUE_ID` requires a full state refresh, not blind retry.

## Kata 6: "Inline webhook-specific send code"
**Author intent:** Make Zapier handling easier to read.
**Files this resembles:**
- `zerver/webhooks/zapier/view.py:13-48`
- `zerver/lib/webhooks/common.py:146-217`
**Expected findings:**
Important:
- Duplicates message-send rules and increases divergence risk.

## Kata 7: "Remove not-yet-fully-covered list from test-backend"
**Author intent:** Encourage better coverage.
**Files this resembles:**
- `tools/test-backend:48-147`
**Expected findings:**
Important:
- Good goal, but removal without new tests turns explicit debt into hidden flakiness/failures.

## Kata 8: "Guest can create channels if UI hides risky options"
**Author intent:** Faster onboarding UX.
**Files this resembles:**
- `zerver/views/streams.py:675-736`
**Expected findings:**
Blocking:
- Permission checks must live server-side.

