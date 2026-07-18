# Runtime And Tooling Map

## Tooling stack

| Concern | Evidence | Notes |
| --- | --- | --- |
| Python package config | `pyproject.toml:1-120` | Uses Python `>=3.10`; Django 5.2; typed Python is first-class. |
| Node package config | `package.json:1-197` | Uses `pnpm`; TypeScript, webpack, Puppeteer, ESLint, stylelint. |
| Python env guard | `tools/run-dev:17-20`, `tools/test-backend:27-30`, `tools/lint:10-13` | Core tools require the Zulip venv. |
| Local app runner | `tools/run-dev:37-47`, `175-217` | Runs Django, Tornado, queue workers, scheduled-message delivery, tusd. |
| Backend tests | `tools/test-backend:190-240` | Parallel Django test runner with network blocking. |
| Lint/typecheck | `tools/lint:41-210` | Ruff, mypy, TypeScript, ESLint, stylelint, semgrep, prettier, more. |
| CI | `.github/workflows/zulip-ci.yml:95-206` | Frontend, backend, docs, API schema, migrations, mypy, lint, artifacts. |

## Runtime boundaries

| Boundary | Why it matters |
| --- | --- |
| Browser vs server | The browser locally echoes and applies events; the server owns truth and permission checks. |
| Django vs Tornado | Django handles authenticated business actions; Tornado handles long-poll event queue delivery. |
| Request thread vs worker | Some side effects must wait until after commit and then run asynchronously. |
| Local storage vs S3 | File serving behavior and response offloading differ in `zerver/views/upload.py:82-184`. |

## Environment and secrets

- `manage.py:121-142` distinguishes production access to `/etc/zulip/zulip.conf` and secrets from development assumptions.
- `zproject/settings.py:3-13` describes settings layering at a high level.
- `tools/run-dev:112-130` switches between `zproject.test_settings` and `zproject.settings`.

Do not memorize secrets. Learn the shape:

- Django settings are layered.
- Production has files and secrets that local clones do not.
- Test settings and dev settings are intentionally different runtime modes.

