# Boundaries And Layers

## Layer map

| Layer | Owns | Must not own | Examples |
| --- | --- | --- | --- |
| Client | UI state, local echo, request dispatch | durable authorization rules | `web/src/compose.ts`, `web/src/server_events.js` |
| View/transport | request parsing, auth context, response shaping | heavy domain logic | `zerver/views/message_send.py`, `zerver/views/events_register.py` |
| Action/lib | business rules, orchestration, batching, side-effect decisions | browser concerns | `zerver/actions/message_send.py`, `zerver/lib/webhooks/common.py` |
| Model/persistence | schema, indexes, entity invariants | request parsing | `zerver/models/messages.py`, `zerver/models/streams.py` |
| Worker | deferred effects, retries, batch windows | synchronous request UX | `zerver/worker/missedmessage_emails.py` |

## Good boundaries

- Thin send-message view calling action-layer logic: `zerver/views/message_send.py:222-244`.
- Event delivery after commit, not inline with DB writes: `zerver/tornado/django_api.py:240-254`.
- Webhook views delegating to shared send helpers: `zerver/webhooks/zapier/view.py:34-48`.

## Boundary leaks to watch

- `zproject/urls.py` is a very large central registry. That is operationally normal, but it raises code-reading cost.
- `zerver/actions/message_send.py` is a powerful subsystem hotspot. It is the right owner for the flow, but also a complexity magnet.

