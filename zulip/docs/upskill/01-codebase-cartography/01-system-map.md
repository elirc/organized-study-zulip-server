# System Map

## Repo shape

Zulip is best understood as a single product repository with multiple runtime surfaces and subsystem roots.

```text
zulip/
|- zproject/              Django settings, URL routing, startup glue
|- zerver/                Main app: views, actions, models, libraries, workers, tests
|  |- views/              HTTP handlers
|  |- actions/            Write-heavy business logic
|  |- lib/                Shared domain/infrastructure helpers
|  |- models/             Django ORM models
|  |- tornado/            Event queue and long-poll integration
|  |- worker/             Queue processors
|  |- tests/              Backend tests
|  `- webhooks/           Incoming integration endpoints
|- web/                   TypeScript web client and E2E tests
|- analytics/             Analytics models, views, management commands
|- corporate/             Billing/cloud-oriented code
|- zilencer/              Self-hosting / remote server support paths
|- tools/                 Developer tooling and test runners
|- scripts/               Operational and setup scripts
`- docs/                  Existing contributor/operator docs
```

Evidence:

- Root inventory from `rg --files` and `Get-ChildItem`.
- `manage.py:1-150` shows Django entrypoint behavior.
- `tools/run-dev:175-217` shows local runtime processes beyond Django itself.

## Runtime surfaces

| Surface | Primary files | What it owns | What it should not own |
| --- | --- | --- | --- |
| Browser web app | `web/src/compose.ts:167-320`, `web/src/server_events.js:152-303` | UI state, local echo, request dispatch, event application | Source-of-truth permissions or persistence |
| Django request/response | `zproject/urls.py:416-422`, `zerver/views/message_send.py:105-244` | Request parsing, auth context, thin endpoint orchestration | Heavy business logic |
| Action/domain layer | `zerver/actions/message_send.py:927-1045`, `zerver/lib/webhooks/common.py:146-217` | Validation, persistence choreography, side-effect decisions | HTML rendering or browser-specific state |
| ORM/data model | `zerver/models/messages.py:167-273`, `zerver/models/streams.py:33-166`, `zerver/models/users.py:446-590` | Schema, indexes, entity-level invariants | Request parsing |
| Tornado/event delivery | `zerver/tornado/django_api.py:240-254`, `zerver/tornado/views.py:140-215` | Queue fan-out and long-poll event delivery | Core write transactions |
| Background workers | `zerver/worker/queue_processors.py:9-24`, `zerver/worker/missedmessage_emails.py:25-220` | Deferred processing, batching, retries/backoff | Immediate request lifecycle |
| Tooling/test harness | `tools/test-backend:190-240`, `.github/workflows/zulip-ci.yml:95-206` | Developer feedback and CI guarantees | Product behavior |

## Public interfaces vs private internals

Public-ish contracts:

- HTTP endpoints declared in `zproject/urls.py`.
- API parameter contracts enforced by `zerver/lib/typed_endpoint.py:448-560`.
- Event payloads consumed by `web/src/server_events.js:64-149`.
- Management commands surfaced through `manage.py:16-63`.

Mostly private internals:

- Exact queue names and worker mappings in `zerver/worker/*.py`.
- Internal event delivery details in `zerver/tornado/django_api.py`.
- Upload storage backend internals in `zerver/lib/upload/local.py` and `s3.py`.

## Ownership map

| Area | Start here |
| --- | --- |
| Startup/config | `manage.py`, `zproject/settings.py` |
| URL/API routing | `zproject/urls.py` |
| Message send/read | `zerver/views/message_send.py`, `zerver/actions/message_send.py`, `zerver/views/message_fetch.py` |
| Auth | `zerver/views/auth.py`, `zerver/decorator.py` |
| Channels/subscriptions | `zerver/views/streams.py`, `zerver/lib/streams.py`, `zerver/models/streams.py` |
| Uploads | `zerver/views/upload.py`, `zerver/lib/upload/__init__.py`, `zerver/lib/attachments.py` |
| Event system | `zerver/views/events_register.py`, `zerver/lib/events.py`, `zerver/tornado/views.py`, `web/src/server_events.js` |
| Workers | `zerver/worker/queue_processors.py`, `zerver/worker/base.py`, individual workers |
| Frontend | `web/src/`, `web/e2e-tests/` |
| Tooling/tests | `tools/`, `.github/workflows/zulip-ci.yml` |

## Verification Notes

- Inspected: root inventory, `manage.py`, `zproject/settings.py`, `zproject/urls.py`, `tools/run-dev`, worker/event/message/client files.
- Uncertainty: this map intentionally omits less central directories like translations and templates except where they are needed for a learning path.

