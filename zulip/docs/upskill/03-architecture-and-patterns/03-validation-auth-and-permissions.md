# Validation, Auth, And Permissions

## Validation layers

| Layer | Example |
| --- | --- |
| HTTP method | `zerver/decorator.py:107-131` |
| Typed parameter parsing | `zerver/lib/typed_endpoint.py:448-560` |
| View-level rules | `zerver/views/events_register.py:72-101`, `zerver/views/upload.py:457-485` |
| Domain-level rules | `zerver/actions/message_send.py:1463-1499`, `zerver/lib/webhooks/common.py:161-217` |
| Data-shape/model assumptions | `zerver/models/messages.py:184-273`, `zerver/models/streams.py:45-48` |

## Authentication and authorization

- API key fetch: `zerver/views/auth.py:1149-1173`
- Event registration spectator checks: `zerver/views/events_register.py:77-101`
- Non-guest gate for channel creation: `zerver/views/streams.py:675-678`
- Attachment access decision tree: `zerver/lib/attachments.py:130-155`

## What a junior might miss

- Successful authentication is not the same as authorization for a resource.
- Attachments and channels have richer visibility rules than "same org means yes."

## What a senior checks

- Are errors exposing internal distinctions that help attackers?
- Are permission checks near the business action or only in the client?
- Are cached authorization fields invalidated safely?

