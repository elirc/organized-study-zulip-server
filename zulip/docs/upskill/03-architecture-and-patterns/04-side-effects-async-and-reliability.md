# Side Effects, Async, And Reliability

## Side-effect map

| Side effect | Evidence | Reliability note |
| --- | --- | --- |
| Event fan-out to clients | `zerver/tornado/django_api.py:240-254` | Waits for commit |
| Embed link processing | `zerver/actions/message_send.py:1297-1304` | queued async |
| Service bot triggers | `zerver/actions/message_send.py:1318-1328` | queued async |
| User activity tracking | `zerver/decorator.py:74-103` | queue-based |
| Missed message emails | `zerver/worker/missedmessage_emails.py:47-220` | batched worker |

## Concepts

- Idempotency: workers may retry or see duplicates; row-creation patterns and integrity errors matter.
- Retry boundaries: `zerver/lib/queue.py:476-485` shows a generic retry counter.
- On-commit dispatch: `zerver/lib/queue.py:465-466` and `zerver/tornado/django_api.py:240-254` prevent sending side effects for rolled-back transactions.

## Risky places

- Large write paths with many side effects, especially message send.
- Cached auth fields on attachments.
- Complex worker wakeup/backoff logic that can deadlock or silently lag if changed carelessly.

