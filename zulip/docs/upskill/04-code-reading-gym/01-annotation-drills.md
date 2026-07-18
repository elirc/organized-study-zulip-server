# Annotation Drills

For each excerpt, annotate:

- Inputs
- Outputs
- Dependencies
- Invariants
- Side effects
- Failure modes

## Drill 1

Excerpt: `zerver/views/message_send.py:105-244`

Prompt: Mark where request parsing ends and domain logic begins.

## Drill 2

Excerpt: `zerver/actions/message_send.py:927-1045`

Prompt: Annotate which lines are pure persistence, which are derived-data maintenance, and which prepare later side effects.

## Drill 3

Excerpt: `web/src/compose.ts:185-236`

Prompt: Identify the optimistic assumptions the browser makes before the server answers.

## Drill 4

Excerpt: `web/src/server_events.js:64-149`

Prompt: Annotate how incoming events are partitioned and why ordering matters.

## Drill 5

Excerpt: `zerver/views/events_register.py:65-132`

Prompt: Mark spectator-only versus authenticated-user behavior.

## Drill 6

Excerpt: `zerver/lib/attachments.py:96-155`

Prompt: Draw the authorization decision tree.

## Drill 7

Excerpt: `zerver/lib/streams.py:419-465`

Prompt: Identify the minimum set of rows and notifications required for a truly usable new channel.

## Drill 8

Excerpt: `zerver/worker/missedmessage_emails.py:47-110`

Prompt: Mark where batching is encoded and where duplicate handling depends on the database.

## Self-grading rubric

- Weak: labels lines without naming boundaries or risks.
- Solid: identifies ownership, side effects, and at least one invariant.
- Strong: also identifies one alternative design and why Zulip may have chosen the current one.

