# Fake Code Contrasts

```ts
// Illustrative fake code: not from this repo.
```

## Contrast 1: Coupling UI shape to DB shape

Bad idea: send ORM-ish field names directly from the client because the server "already uses them."

Better shape: normalize client state into request contracts, then map to domain objects server-side like `web/src/compose.ts:185-218` and `zerver/actions/message_send.py:1481-1499`.

## Contrast 2: Missing permission filters

Bad idea: `return Attachment.objects.get(path_id=path_id)`

Better shape: follow the layered authorization in `zerver/lib/attachments.py:96-155`.

## Contrast 3: N+1 query instinct

Bad idea: loop through messages and query subscribers or recipients each iteration.

Better shape: bulk work, precomputed sets, and targeted indexes like `zerver/actions/message_send.py:983-1021`.

## Contrast 4: Side effects before commit

Bad idea: publish to a queue immediately after `.save()`.

Better shape: `queue_event_on_commit` in `zerver/lib/queue.py:465-466`.

## Contrast 5: Swallowing auth details into generic success UI

Bad idea: let client state assume auth is valid because the request "usually works."

Better shape: centralized XHR error handling in `web/src/channel.ts:79-145`.

## Contrast 6: Casual contract rename

Bad idea: rename `subject` to `topic` everywhere in one shot.

Better shape: compatibility aliasing in `zerver/lib/typed_endpoint.py:109-113` and `zerver/webhooks/zapier/view.py:38-40`.

## Contrast 7: Worker without backoff

Bad idea: `while True: do_work()` after exception.

Better shape: controlled backoff in `zerver/worker/missedmessage_emails.py:143-165`.

## Contrast 8: Public contract change without client event plan

Bad idea: add data to initial state and stop there.

Better shape: `zerver/lib/events.py:196-199` explicitly reminds you to add matching events and tests.

