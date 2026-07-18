# Data Model And Persistence

## Key entities

| Entity | Why it matters | Evidence |
| --- | --- | --- |
| `UserProfile` | users, bots, roles, identity compatibility | `zerver/models/users.py:446-590` |
| `Stream` | channel settings, visibility, permission groups, retention | `zerver/models/streams.py:33-166` |
| `Subscription` | per-user relationship to streams | `zerver/models/streams.py:360-442` |
| `Message` | core conversation storage with performance indexes | `zerver/models/messages.py:167-273` |
| `Attachment` | file metadata and cached visibility hints | `zerver/models/messages.py:737-834` |

## Indexes worth studying

- `Message` search and recipient/topic indexes: `zerver/models/messages.py:188-273`
- `Subscription` active lookup index: `zerver/models/streams.py:405-413`
- `Attachment` realm/create_time index: `zerver/models/messages.py:810-817`

## Transaction boundaries

- Message send wraps persistence in a transaction: `zerver/actions/message_send.py:927-933`.
- View composition for subscription add/delete also wraps in a single transaction: `zerver/views/streams.py:591-605`.

## Safely changing schema here

1. Read the model and its indexes.
2. Search the tests and migrations touching that model.
3. Run or plan `tools/test-migrations`; see `docs/testing/testing.md:62-65`.
4. Look for cached/derived fields that must be backfilled or invalidated.

