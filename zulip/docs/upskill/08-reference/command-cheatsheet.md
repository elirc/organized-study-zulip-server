# Command Cheatsheet

| Command | Status | Why |
| --- | --- | --- |
| `git status --short` | Verified | workspace state |
| `rg --files` | Verified | repo inventory |
| `./tools/provision` | Inferred | setup from docs |
| `source .venv/bin/activate` | Inferred | enter Python env |
| `./tools/run-dev` | Inferred | local runtime |
| `./tools/test-all` | Inferred | broad test suite |
| `./tools/test-backend <target>` | Inferred | focused backend tests |
| `./tools/lint <path>` | Inferred | focused linting |
| `./tools/run-mypy` | Inferred | Python static typing |
| `./tools/test-js-with-node <target>` | Inferred | frontend node tests |
| `./tools/test-js-with-puppeteer` | Inferred | browser E2E tests |
| `./tools/test-migrations` | Inferred | schema safety |

