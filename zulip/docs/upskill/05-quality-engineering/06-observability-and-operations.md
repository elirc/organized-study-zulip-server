# Observability And Operations

## How would I know this broke?

| Flow | Signal |
| --- | --- |
| Message send | failing focused tests, UI send failures, delayed events |
| Event queue | reconnect banners, `BAD_EVENT_QUEUE_ID` reloads |
| Uploads | upload tests, download authorization errors |
| Worker email batching | worker logs, pending scheduled notification rows |

## Evidence

- Run-dev keeps multiple services visible in one loop: `tools/run-dev:175-217`
- Sentry/browser instrumentation wraps requests in `web/src/channel.ts:47-67`
- Worker uses Sentry spans/transactions: `zerver/worker/missedmessage_emails.py:47-48`, `130-165`

