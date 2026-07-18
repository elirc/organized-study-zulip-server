# Tooling And Build System

## Commands you should actually remember

- Local runtime: `tools/run-dev:37-47`
- Backend tests: `tools/test-backend:210-240`
- Lint/type checks: `tools/lint:41-210`
- CI expectations: `.github/workflows/zulip-ci.yml:95-206`

## Why the tooling is shaped this way

- Fast focused loops matter in a large repo.
- The project treats docs, schema checks, and static typing as real build surfaces.
- Tests are expected to run without Internet access; see `tools/test-backend:166-187` and `docs/testing/testing.md:99-120`.

## Drill

Compare what `tools/lint` checks for backend files versus frontend files using `tools/lint:43-74`.

