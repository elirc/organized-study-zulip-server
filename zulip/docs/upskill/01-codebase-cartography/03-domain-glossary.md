# Domain Glossary

## Core nouns

| Noun | Meaning in Zulip | Where to inspect |
| --- | --- | --- |
| Realm | An organization/workspace boundary | `zerver/models/realms.py:171-260` |
| UserProfile | The primary user/account model | `zerver/models/users.py:446-590` |
| Stream / Channel | A shared conversation space; the codebase still uses both terms for compatibility | `zerver/models/streams.py:33-166`, `zerver/views/message_send.py:136-140` |
| Topic / Subject | Sub-thread within a stream; `subject` remains in older storage/API layers | `zerver/lib/typed_endpoint.py:109-113`, `zerver/models/messages.py:275-283` |
| Recipient | Addressing object for DMs, group DMs, and streams | `zerver/models/recipients.py:15-75` |
| Message | Persisted chat item with sender, recipient, topic, rendered content, flags | `zerver/models/messages.py:167-289` |
| Subscription | A user's relationship to a stream, including notification overrides | `zerver/models/streams.py:360-442` |
| Attachment | Uploaded file metadata and authorization cache fields | `zerver/models/messages.py:737-834` |
| Client | Source application for a request, used for analytics/behavior | `zerver/decorator.py:224-256` |
| Event queue | Long-poll registration and delivery cursor for live updates | `zerver/views/events_register.py:39-134`, `web/src/server_events.js:152-303` |

## Confusing near-synonyms

- `stream` vs `channel`  
  Zulip is migrating terminology. The API surface still accepts legacy names. See `zerver/views/message_send.py:136-140` and `zerver/models/messages.py:172-176`.
- `topic` vs `subject`  
  Client-facing code prefers `topic`; older storage/API layers still preserve `subject`. See `zerver/lib/typed_endpoint.py:109-113` and `zerver/webhooks/zapier/view.py:38-40`.
- `direct` vs `private`  
  `direct` is the newer term; compatibility still keeps `private`. See `zerver/views/message_send.py:130-140`.
- `owner` of attachment vs `recipient` of message  
  Attachments are owned by uploaders, but access is broader if a user received the message or the file became realm-public. See `zerver/lib/attachments.py:130-155`.

## Drill

Pick 5 nouns above and write:

1. Which model owns the durable record?
2. Which view/action creates or changes it?
3. Which test file should you open if behavior changes?

Self-grade:

- Basic: you can name the file.
- Solid: you can name the layer boundary too.
- Strong: you can also describe one compatibility or permission risk.
