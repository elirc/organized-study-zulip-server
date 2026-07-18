# Fast Track

This is the weekend-sized path for getting a first real win in Zulip without pretending you understand all of it yet.

## What you will learn

- How the development environment is expected to start.
- Where a browser action becomes a Django view, an action-layer call, a DB write, and an event sent back to clients.
- How to run one focused test instead of the whole world.
- How to make one safe documentation or test-only contribution.

## Install and run

These commands are grounded in the repo's own docs and scripts. They are marked `inferred` unless explicitly noted otherwise.

```bash
# inferred from docs/development/setup-recommended.md:273-284
./tools/provision
source .venv/bin/activate
./tools/run-dev
```

Why these are the right entry points:

- `docs/development/setup-recommended.md:273-284` documents `./tools/provision`, `source .venv/bin/activate`, and `./tools/run-dev`.
- `tools/run-dev:37-47` says it starts Django, Tornado, and a reverse proxy for local development.
- `tools/run-dev:175-217` shows it also starts queue processors and scheduled-message delivery unless `--streamlined` is used.

## One or two end-to-end flows to trace

### Flow 1: Send a channel message from the web app

Open these files first:

- `web/src/compose.ts:167-320`
- `web/src/transmit.ts:33-99`
- `zproject/urls.py:416-422`
- `zerver/views/message_send.py:105-244`
- `zerver/actions/message_send.py:927-1045`
- `zerver/actions/message_send.py:1291-1335`
- `zerver/tornado/django_api.py:240-254`
- `web/src/server_events.js:64-149`

What to notice:

- The client locally echoes messages before the server confirms them.
- The Django view is thin and mostly translates request data into a call to `check_send_message`.
- The action layer owns validation, persistence, and fan-out.
- Event delivery is deferred until DB commit.

### Flow 2: Upload a file and later authorize access to it

Open these files first:

- `zproject/urls.py:467-470`
- `zerver/views/upload.py:456-490`
- `zerver/lib/upload/__init__.py:51-58`
- `zerver/lib/upload/__init__.py:115-145`
- `zerver/lib/attachments.py:96-155`
- `zerver/models/messages.py:737-834`

What to notice:

- Upload quota checks happen before persistence.
- Attachment metadata is stored separately from message claiming.
- Download authorization is not "owner only"; it also depends on realm visibility, direct-message receipt, and channel subscription history.

## First 10 files to open

1. `README.md`  
   Why: repo identity and links to contributor docs.
2. `CONTRIBUTING.md`  
   Why: Zulip is documentation-driven; this explains the contributor contract.
3. `manage.py:1-150`  
   Why: command entrypoint, settings boot, and production/dev differences.
4. `zproject/settings.py:1-34`  
   Why: settings layering model.
5. `zproject/urls.py:416-422`  
   Why: one of the most important API routes in the system.
6. `tools/run-dev:37-47` and `tools/run-dev:175-217`  
   Why: local runtime shape.
7. `web/src/compose.ts:167-320`  
   Why: browser-side send flow.
8. `zerver/views/message_send.py:105-244`  
   Why: typed endpoint and thin-view pattern.
9. `zerver/actions/message_send.py:927-1045`  
   Why: transaction, bulk writes, side effects.
10. `zerver/tests/test_message_send.py:92-1660`  
    Why: concrete edge cases and expectations.

## One small safe change to attempt

Try a docs-only contribution in `docs/upskill/` or a test-only improvement in one focused backend test file after reading the relevant subsystem doc.

Recommended first code-safe exercise:

- Add one extra explanatory note to a personal copy of this curriculum after tracing the message-send path.
- Or write down a proposed new assertion for `zerver/tests/test_message_send.py` after reading `test_message_to_stream_by_name` and `test_empty_message`.

## One test or check to run

```bash
# inferred from docs/testing/testing.md:34-44
./tools/test-backend zerver.tests.test_message_send.MessagePOSTTest.test_message_to_stream_by_name
```

Alternative:

```bash
# inferred from docs/testing/testing.md:35-39
./tools/lint zerver/views/message_send.py
```

## Teach-back exercise

Explain, in 5 minutes and without opening the code:

1. Why Zulip locally echoes a message before the server confirms it.
2. Where the server avoids sending events before the database commit.
3. Why file-download authorization cannot just check `attachment.owner_id`.

## What this fast path does not cover

- Realm creation and auth flows.
- Full event registration and Tornado queue lifecycle.
- Worker retries and operational failure handling.
- Schema migrations and data backfills.
- Frontend state management beyond compose and event receipt.

## Verification Notes

- Inspected: `docs/development/setup-recommended.md`, `tools/run-dev`, `web/src/compose.ts`, `web/src/transmit.ts`, `zproject/urls.py`, `zerver/views/message_send.py`, `zerver/actions/message_send.py`, `zerver/views/upload.py`, `zerver/lib/upload/__init__.py`, `zerver/lib/attachments.py`.
- Commands run: `git status --short`, `rg --files`, targeted `Get-Content`/`rg`.
- Uncertainties: I did not run `./tools/provision` or `./tools/run-dev`, so setup commands are documented as inferred from the repo's own docs and scripts.

