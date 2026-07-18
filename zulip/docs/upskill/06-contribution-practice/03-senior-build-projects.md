# Senior Build Projects

## Project 1: Decompose the message-send hotspot
**Problem statement:** `zerver/actions/message_send.py` is a core subsystem and a review hotspot.
**Product value:** Faster safer iteration on the most central workflow.
**Design checklist:** preserve compatibility, preserve event ordering, preserve worker enqueue semantics.
**Likely files/modules:** `zerver/actions/message_send.py`, related tests, event send helpers.
**Migration plan:** extract internal phases behind unchanged external behavior.
**Test plan:** pin with message-send tests and event tests first.
**Security plan:** verify no permission checks move client-side.
**Performance plan:** compare query counts before/after.
**Rollout/rollback plan:** land in slices behind identical contracts.
**Open questions:** which sub-phase is the cleanest first extraction?

## Project 2: Make event initial-state growth measurable
**Problem statement:** `fetch_initial_state_data` is likely to grow over time.
**Likely files/modules:** `zerver/lib/events.py`, tests, observability hooks.

## Project 3: Harden and document attachment authorization invariants
**Problem statement:** upload/download behavior is subtle and security-sensitive.
**Likely files/modules:** `zerver/lib/attachments.py`, `zerver/views/upload.py`, tests.

## Project 4: Rationalize compatibility vocabulary boundaries
**Problem statement:** `stream/channel`, `private/direct`, and `subject/topic` coexist in multiple layers.
**Likely files/modules:** views, typed endpoint aliases, webhook helpers, tests, docs.

## Project 5: Worker reliability review for email batching
**Problem statement:** missed-message batching has non-trivial concurrency and recovery logic.
**Likely files/modules:** `zerver/worker/missedmessage_emails.py`, email notification tests.

