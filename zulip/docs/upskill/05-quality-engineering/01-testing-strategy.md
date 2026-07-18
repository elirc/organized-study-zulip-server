# Testing Strategy

## Test layers in this repo

| Layer | Where | Use it for |
| --- | --- | --- |
| Backend Django tests | `zerver/tests/`, `tools/test-backend:210-240` | permission logic, models, actions, views |
| Webhook tests | `zerver/webhooks/*/tests.py` | integration payload handling |
| Frontend node tests | `docs/testing/testing.md:51-56` | logic that does not need a real browser |
| Puppeteer E2E | `web/e2e-tests/`, `.github/workflows/zulip-ci.yml:169-173` | UI behavior across real browser flows |
| Docs/API/schema checks | `.github/workflows/zulip-ci.yml:127-137`, `docs/testing/testing.md:62-72` | broken docs links, OpenAPI drift, API examples |

## What not to test

- Trivial framework behavior already covered by Django or library tests.
- Redundant copies of the same edge case at every layer.

## Habits to learn

- Use focused test commands, not full-suite brute force.
- Prefer existing helpers and fixtures.
- Treat test names as part of the design language of the codebase.

