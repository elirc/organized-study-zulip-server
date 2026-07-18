# Key Flows

## Flow: Web client sends a channel message
**Why this flow matters:** This is the core product loop. It also demonstrates Zulip's most important architectural habits: thin views, action-layer logic, transaction-safe side effects, and client/server reconciliation.
**Open these files first:**
- `web/src/compose.ts:167-320` - packages request data and local echo metadata.
- `web/src/transmit.ts:33-99` - performs the POST to `/json/messages`.
- `zproject/urls.py:416-422` - maps `POST /messages` to `send_message_backend`.
- `zerver/views/message_send.py:105-244` - parses the typed request and dispatches to `check_send_message`.
- `zerver/actions/message_send.py:1463-1499` - converts request shape to `SendMessageRequest`.
- `zerver/actions/message_send.py:927-1045` - writes `Message` and `UserMessage` rows and prepares side effects.
- `zerver/actions/message_send.py:1291-1335` - sends events and queues deferred work after commit.
- `zerver/tornado/django_api.py:240-254` - defers event fan-out until transaction commit.
- `web/src/server_events.js:64-149` - applies the resulting `message` event.
**Trace:**

| Step | Owner | File | What happens | Data shape | Risk |
| --- | --- | --- | --- | --- | --- |
| 1 | Browser | `web/src/compose.ts:185-218` | Collects compose state into request payload | JS object with `type`, `to`, `content`, `queue_id` | Bad client-side assumptions |
| 2 | Browser | `web/src/compose.ts:222-236` | Tries local echo first | local fake message id | Reconciliation bugs |
| 3 | Browser | `web/src/transmit.ts:45-48` | POSTs to `/json/messages` | form-encoded request | Contract drift |
| 4 | Django view | `zerver/views/message_send.py:130-238` | Normalizes legacy names and checks mirrored-message edge cases | typed endpoint args | Compatibility debt |
| 5 | Action layer | `zerver/actions/message_send.py:1481-1499` | Builds addressee, validates, persists | `SendMessageRequest` | Missing permission checks |
| 6 | Persistence | `zerver/actions/message_send.py:948-1024` | Bulk-creates messages and usermessages | ORM writes | partial-side-effect hazards |
| 7 | Side effects | `zerver/actions/message_send.py:1295-1328` | Schedules events, embeds, service bots | event dicts, queue events | pre-commit fan-out bug |
| 8 | Event delivery | `zerver/tornado/django_api.py:240-254` | Publishes after commit | queue event | stale/uncommitted reads |
| 9 | Browser | `web/src/server_events.js:69-129` | Reifies local echo with real message | server event payload | ordering bugs |

**Validation and authorization:**
`typed_endpoint` parses request parameters in `zerver/views/message_send.py:105-129`. Mirroring and forged-sender rules are enforced in `zerver/views/message_send.py:163-215`. Recipient validation, stream access, empty-message handling, and normalization are pushed into the action/lib layer through `check_send_message` and `SendMessageRequest`; see `zerver/actions/message_send.py:1463-1499` and `zerver/lib/message.py:123-215`.
**Persistence and side effects:**
`do_send_messages` uses a DB transaction in `zerver/actions/message_send.py:927-933`, bulk-creates `Message` rows in `:948`, inserts `UserMessage` rows in `:993-1021`, and defers external consequences via `send_event_on_commit` and `queue_event_on_commit` in `:1295-1328`.
**Tests that cover it:**
- `zerver/tests/test_message_send.py:117-1660`
- `zerver/tests/test_events.py:1271-1271`
**What juniors usually miss:**
- The POST success response is not the whole story; the real UI state update comes from the event stream.
- The view is not where most rules live.
- Side effects are deliberately delayed until commit.
**What seniors notice:**
- Legacy vocabulary translation (`direct`/`private`, `channel`/`stream`) is compatibility debt that constrains refactors.
- `do_send_messages` is a hotspot with large blast radius and deserves careful review on every change.
**Drill:**
Trace what happens differently when the send fails validation versus when the DB write succeeds but the client event arrives late.
**Self-grade:**
- Basic: You can name the browser file and server view.
- Solid: You can explain why `send_event_on_commit` exists.
- Strong: You can describe the reconciliation contract between local echo, POST ack, and message event.

## Flow: Register and consume the live event queue
**Why this flow matters:** Zulip's "chat feels live" behavior depends on this. It is also a good example of a cross-runtime boundary between Django, Tornado, and the browser.
**Open these files first:**
- `zproject/urls.py:595-610`
- `zerver/views/events_register.py:39-134`
- `zerver/lib/events.py:167-199`
- `zerver/lib/events.py:2101-2195`
- `zerver/tornado/views.py:140-215`
- `web/src/server_events.js:152-303`
**Trace:**

| Step | Owner | File | What happens | Data shape | Risk |
| --- | --- | --- | --- | --- | --- |
| 1 | Django | `zproject/urls.py:595-596` | `/register` entrypoint is declared | HTTP route | bad auth defaults |
| 2 | Django | `zerver/views/events_register.py:65-132` | Distinguishes auth user vs spectator and validates options | register args | over-sharing data |
| 3 | Event library | `zerver/lib/events.py:2101-2195` | Builds queue request and initial state | dict payload | payload bloat |
| 4 | Event library | `zerver/lib/events.py:167-199` | Populates initial state and warns future changes need events too | `state` dict | contract drift |
| 5 | Tornado view | `zerver/tornado/views.py:140-215` | Serves long-poll reads using queue cursor | queue id / last event id | stale or stolen queue ids |
| 6 | Browser | `web/src/server_events.js:189-247` | Long-polls `/json/events`, retries, reloads on bad queue id | JSON events | retry storms |

**Validation and authorization:**
Spectator access is explicitly constrained in `zerver/views/events_register.py:77-101`. Guest/public-stream rules are checked before queue creation.
**Persistence and side effects:**
This flow is mostly read-side, but it creates an event queue registration and returns initial state plus future events.
**Tests that cover it:**
- `zerver/tests/test_event_system.py:53-1450`
- `zerver/tests/test_events.py:1959-2015`
**What juniors usually miss:**
- `/register` and `/events` are separate responsibilities.
- Initial state and future events must evolve together.
**What seniors notice:**
- `fetch_initial_state_data` is a contract magnet and performance hotspot.
- Capability flags in `zerver/lib/events.py:2126-2138` are part of compatibility strategy, not random booleans.
**Drill:**
Explain why a new field added to initial state often also needs an event, tests, and client apply logic.
**Self-grade:**
- Basic: You can explain queue id and last event id.
- Solid: You can explain the spectator branch.
- Strong: You can identify one likely payload-growth risk.

## Flow: Create a channel and subscribe users
**Why this flow matters:** This teaches permission-heavy write paths and the separation between stream creation and subscription state.
**Open these files first:**
- `zerver/views/streams.py:675-804`
- `zerver/lib/streams.py:367-465`
- `zerver/models/streams.py:33-166`
- `zerver/models/streams.py:360-442`
**Trace:**

| Step | Owner | File | What happens | Data shape | Risk |
| --- | --- | --- | --- | --- | --- |
| 1 | View | `zerver/views/streams.py:708-736` | Validates name and creation permissions | request params | authorization mistakes |
| 2 | View | `zerver/views/streams.py:738-772` | Resolves group-based permission settings and creates channel if needed | group-setting map | wrong defaults |
| 3 | Library | `zerver/lib/streams.py:392-443` | `get_or_create` stream and recipient, render description, audit log | ORM entities | duplicate/partial setup |
| 4 | View | `zerver/views/streams.py:783-799` | Adds subscribers and sends notifications | user ids | cross-user permission bugs |

**Validation and authorization:**
Channel creation permissions are checked in `zerver/views/streams.py:730-736`; stream names are checked before creation in `:708`.
**Persistence and side effects:**
The stream row, recipient row, rendered description, and audit log are all coordinated in `zerver/lib/streams.py:419-452`.
**Tests that cover it:**
- Open `zerver/tests` files matching stream/subscription changes when working here.
**What juniors usually miss:**
- A stream needs a `Recipient` object too.
- Subscription state is distinct from stream existence.
**What seniors notice:**
- Group-based channel permissions make the schema richer but increase migration and review complexity.
**Drill:**
List which writes must succeed together for a newly created channel to be fully usable.
**Self-grade:**
- Basic: You can name `create_channel`.
- Solid: You can name the related `Recipient`/`Subscription` entities.
- Strong: You can describe a rollback concern if creation succeeded but subscriber notification failed.

## Flow: Upload a file and authorize later access
**Why this flow matters:** Uploads are a classic cross-cutting feature: quotas, storage, MIME handling, claiming, authorization, and caching all meet here.
**Open these files first:**
- `zproject/urls.py:467-470`
- `zerver/views/upload.py:456-490`
- `zerver/lib/upload/__init__.py:51-58`
- `zerver/lib/upload/__init__.py:115-145`
- `zerver/lib/upload/__init__.py:308-314`
- `zerver/lib/attachments.py:96-155`
- `zerver/models/messages.py:737-834`
**Trace:**

| Step | Owner | File | What happens | Data shape | Risk |
| --- | --- | --- | --- | --- | --- |
| 1 | View | `zerver/views/upload.py:456-485` | Checks file count, size, and quota | uploaded file | quota bypass |
| 2 | Upload lib | `zerver/lib/upload/__init__.py:115-145` | Creates `Attachment` and optional thumbnail metadata | attachment row | orphan metadata |
| 3 | Later message claim | `zerver/lib/upload/__init__.py:300-304` | Marks attachment public flags based on message use | attachment row update | stale auth cache |
| 4 | Download auth | `zerver/lib/attachments.py:96-155` | Decides whether a user may access | user + attachment | IDOR-style leak |

**Validation and authorization:**
Upload size/quota checks happen before persistence in `zerver/views/upload.py:466-485` and `zerver/lib/upload/__init__.py:51-58`. Download authorization is contextual and uses owner, realm-public, direct-message receipt, and subscription evidence in `zerver/lib/attachments.py:130-155`.
**Persistence and side effects:**
Attachment metadata lives in the DB while content lives in a storage backend. Cached public-visibility fields on `Attachment` are used to avoid expensive repeated checks; see `zerver/models/messages.py:756-772`.
**Tests that cover it:**
- `zerver/tests/test_upload.py:57-1040`
**What juniors usually miss:**
- Upload success does not mean a message has claimed the file yet.
- Download authorization depends on message visibility semantics, not just file ownership.
**What seniors notice:**
- Cached authorization booleans are performance-friendly but require careful invalidation semantics.
**Drill:**
Explain why `is_realm_public` and `is_web_public` are stored as nullable caches instead of being recomputed for every request.
**Self-grade:**
- Basic: You can describe size/quota checks.
- Solid: You can explain at least two download-authorization branches.
- Strong: You can explain the race that `Attachment.objects.filter(...).update(...)` is trying to avoid.

## Flow: Fetch an API key with username/password or JWT
**Why this flow matters:** This is a clean auth boundary with security-sensitive error shaping.
**Open these files first:**
- `zerver/views/auth.py:1102-1173`
- `zerver/views/auth.py:634-652`
- `zerver/decorator.py:107-131`
**Trace:**

| Step | Owner | File | What happens | Data shape | Risk |
| --- | --- | --- | --- | --- | --- |
| 1 | View/decorators | `zerver/views/auth.py:1102-1148` | Exempts CSRF where appropriate and requires POST | auth request | misuse by browser clients |
| 2 | Auth logic | `zerver/views/auth.py:1149-1168` | Resolves realm, validates email if needed, authenticates | credentials | account enumeration |
| 3 | Response shaping | `zerver/views/auth.py:1088-1099` | Hides some internal auth distinctions | JSON response | information leak |

**Validation and authorization:**
`require_post` in `zerver/decorator.py:107-131` enforces method policy. `api_fetch_api_key` validates realm and sometimes email shape in `zerver/views/auth.py:1152-1160`.
**Persistence and side effects:**
This is mostly auth/session logic, not a heavy write path.
**Tests that cover it:**
- `zerver/tests/test_auth_backends.py:6167-6452`
- `zerver/tests/test_auth_backends.py:9323-9463`
**What juniors usually miss:**
- Security-sensitive code sometimes intentionally returns less-specific errors.
**What seniors notice:**
- Cross-org information leakage is explicitly considered in `zerver/views/auth.py:1093-1097`.
**Drill:**
Why is "invalid_subdomain" not surfaced directly to end users here?
**Self-grade:**
- Basic: You can identify the endpoint.
- Solid: You can explain one anti-enumeration choice.
- Strong: You can explain when CSRF exemption is appropriate for machine clients and when it is risky.

## Flow: Incoming webhook sends a message
**Why this flow matters:** This shows how Zulip isolates third-party integrations while reusing core message-send machinery.
**Open these files first:**
- `zerver/webhooks/zapier/view.py:13-48`
- `zerver/lib/webhooks/common.py:146-217`
- `zerver/tests/test_message_send.py:182-217`
- `zerver/webhooks/zapier/tests.py:4-24`
**Trace:**

| Step | Owner | File | What happens | Data shape | Risk |
| --- | --- | --- | --- | --- | --- |
| 1 | Webhook view | `zerver/webhooks/zapier/view.py:13-20` | Parses JSON body via `typed_endpoint` | webhook payload | malformed JSON |
| 2 | Webhook view | `zerver/webhooks/zapier/view.py:21-47` | Handles auth ping or validates topic/content | `WildValue` payload | weak validation |
| 3 | Shared helper | `zerver/lib/webhooks/common.py:146-217` | Applies event filters and sends DM or stream message | normalized webhook message | duplicate logic if bypassed |

**Validation and authorization:**
Webhook payloads are typed and validated, then routed through shared `check_send_webhook_message` instead of bespoke send logic.
**Persistence and side effects:**
The helper reuses normal message-send infrastructure, which is a big maintainability win.
**Tests that cover it:**
- `zerver/webhooks/zapier/tests.py:4-24`
**What juniors usually miss:**
- Webhook code should stay thin; it should not invent a parallel message-send path.
**What seniors notice:**
- Backwards compatibility around `subject` vs `topic` is preserved even in integrations.
**Drill:**
Find one more webhook view and compare whether it follows the same shape.
**Self-grade:**
- Basic: You can explain why `JsonBodyPayload` is used.
- Solid: You can explain why common send helpers matter.
- Strong: You can identify one reason webhook errors should avoid spamming logs.

## Flow: Batch missed-message email notifications in a worker
**Why this flow matters:** This is a concrete async reliability example with batching, wakeups, retries, and operational tradeoffs.
**Open these files first:**
- `zerver/worker/queue_processors.py:9-24`
- `zerver/worker/missedmessage_emails.py:25-220`
- `tools/run-dev:199-207`
**Trace:**

| Step | Owner | File | What happens | Data shape | Risk |
| --- | --- | --- | --- | --- | --- |
| 1 | Runtime | `tools/run-dev:199-207` | Local dev starts `process_queue --all` | worker process | false confidence if omitted |
| 2 | Queue mapping | `zerver/worker/missedmessage_emails.py:25-26` | Worker binds to `missedmessage_emails` queue | queue name | wrong routing |
| 3 | Consume | `zerver/worker/missedmessage_emails.py:47-110` | Creates/merges scheduled notification rows | event dict | duplicate or lost sends |
| 4 | Background loop | `zerver/worker/missedmessage_emails.py:127-220` | Waits, batches, retries with backoff | DB polling + CV | crash loops / stuck worker |

**Validation and authorization:**
This worker trusts queued internal events; correctness depends on enqueueing the right event shape and idempotent row creation.
**Persistence and side effects:**
It persists `ScheduledMessageNotificationEmail` rows and later sends emails in batches.
**Tests that cover it:**
- Search `zerver/tests/test_email_notifications.py` and worker-related tests before changes.
**What juniors usually miss:**
- Async systems need shutdown, wakeup, and backoff behavior, not just "do the work".
**What seniors notice:**
- Staging behavior in `zerver/worker/missedmessage_emails.py:116-121` is an operational tradeoff.
**Drill:**
Explain how the worker avoids busy-looping and what would happen if `cv.notify()` were omitted in the wrong branch.
**Self-grade:**
- Basic: You can name the queue and worker file.
- Solid: You can explain batching.
- Strong: You can explain one idempotency or crash-loop concern.
