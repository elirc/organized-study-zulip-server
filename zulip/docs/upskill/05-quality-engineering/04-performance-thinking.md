# Performance Thinking

## Measure first

Performance work should start with a concrete symptom: slow send, slow initial load, slow file auth, slow queue handling, too many DB queries, oversized payloads.

## Likely hotspots

| Domain | Evidence | What to inspect |
| --- | --- | --- |
| Message send | `zerver/actions/message_send.py:927-1045` | query counts, side-effect branches |
| Initial state / register | `zerver/lib/events.py:167-285` | payload size and query count |
| Event retry/reload loops | `web/src/server_events.js:206-245` | reconnect storms |
| Attachment auth | `zerver/lib/attachments.py:96-155` | repeated permission checks |
| Message/topic search | `zerver/models/messages.py:188-273` | index usage |

## Common repo-specific performance smells

- Adding work inside `do_send_messages` without understanding volume.
- Growing initial state instead of incremental events.
- Replacing indexed query shapes with Python loops.
- Turning cached authorization hints into expensive recomputation.

