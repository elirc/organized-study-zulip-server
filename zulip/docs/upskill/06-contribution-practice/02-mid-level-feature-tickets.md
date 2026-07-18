# Mid-Level Feature Tickets

Each ticket here should start with design notes before implementation.

## Ticket 1: Add a unified compatibility map page for old/new API vocabulary
**Difficulty:** Medium
**Estimated time:** 3-5 hours
**Skills practiced:** API contracts, docs, review-ready writing
**Risk:** Low product risk, medium contract reasoning risk
**Rollback:** docs-only rollback

## Ticket 2: Add a focused test that proves message-send events are commit-safe
**Difficulty:** Medium
**Estimated time:** 4-6 hours
**Read these anchors first:**
- `zerver/tornado/django_api.py:240-254`
- `zerver/actions/message_send.py:1291-1328`

## Ticket 3: Add a tracing note on `fetch_initial_state_data` payload growth risks
**Difficulty:** Medium
**Estimated time:** 3-4 hours
**Read these anchors first:**
- `zerver/lib/events.py:167-285`

## Ticket 4: Add a teaching note comparing stream creation and subscription creation
**Difficulty:** Medium
**Estimated time:** 3-5 hours
**Read these anchors first:**
- `zerver/views/streams.py:675-804`
- `zerver/models/streams.py:360-442`

## Ticket 5: Add a repo-specific security review checklist section for uploads
**Difficulty:** Medium
**Estimated time:** 3-4 hours

## Ticket 6: Add one more pattern card for webhook integration shape
**Difficulty:** Medium
**Estimated time:** 2-3 hours

## Ticket 7: Add a trace-table exercise comparing auth endpoints
**Difficulty:** Medium
**Estimated time:** 2-4 hours

## Ticket 8: Add a docs note on worker operational tradeoffs in staging
**Difficulty:** Medium
**Estimated time:** 2-4 hours

## Ticket 9: Add a command guide for running the smallest useful test loop by subsystem
**Difficulty:** Medium
**Estimated time:** 3-5 hours

## Ticket 10: Add a PR template example for a risky cross-layer change
**Difficulty:** Medium
**Estimated time:** 2-4 hours

