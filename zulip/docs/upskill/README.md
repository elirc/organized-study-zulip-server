# Zulip Upskill Curriculum

This curriculum turns this repository into a serious training lab for a new Python/Django engineer who wants to become productive in Zulip and also develop transferable engineering judgment. It is written for learners who need both codebase-specific orientation and reusable mental models for Python, Django, TypeScript, testing, debugging, performance, security, and open source collaboration.

Zulip is a large monorepo-style application, even though it ships as one server product. The core Django app lives in `zerver/`, startup and settings live in `zproject/`, long-poll/event delivery uses Tornado code in `zerver/tornado/`, background jobs live in `zerver/worker/`, the web client lives in `web/src/`, and extensive contributor docs already live under `docs/`. The codebase is opinionated about typed Python, broad automated testing, explicit permission boundaries, and careful backwards compatibility. It also carries real complexity: old API names are preserved for compatibility, the event system spans multiple runtime surfaces, and the message-send path has a lot of side effects. That makes Zulip a very strong study repo for moving from junior implementation to senior judgment.

## Who this is for

- Brand-new junior engineers learning Python/Django through a real product.
- Juniors who can already code but have not worked in a large multi-surface web app.
- Mid-level engineers new to Zulip who need a grounded map and safe contribution path.
- Senior engineers doing architectural review, subsystem onboarding, or mentorship.

## How to use this

### One weekend

1. Read [00-fast-track.md](00-fast-track.md).
2. Read [01-codebase-cartography/01-system-map.md](01-codebase-cartography/01-system-map.md).
3. Trace the message-send flow in [01-codebase-cartography/05-key-flows.md](01-codebase-cartography/05-key-flows.md).
4. Do 2 drills from [04-code-reading-gym/01-annotation-drills.md](04-code-reading-gym/01-annotation-drills.md).

### Two weeks

1. Finish `01-codebase-cartography/`.
2. Read `02-stack-and-language-mastery/` and `03-architecture-and-patterns/`.
3. Run the focused tests listed in [08-reference/command-cheatsheet.md](08-reference/command-cheatsheet.md).
4. Pick 2 tickets from [06-contribution-practice/01-good-first-tickets.md](06-contribution-practice/01-good-first-tickets.md).

### Eight weeks

1. Work through all modules in order.
2. Complete 5 annotation drills, 4 trace tables, 3 review katas, and 2 debugging scenarios.
3. Write design notes for 1 mid-level ticket and 1 senior kata before touching code.
4. Use [08-reference/learning-rubrics.md](08-reference/learning-rubrics.md) every 2 weeks for self-assessment.

### Ongoing contribution practice

1. Re-read the relevant flow and pattern cards before each change.
2. Keep [08-reference/risk-register.md](08-reference/risk-register.md) open during review.
3. Use `05-quality-engineering/` when designing tests, debugging failures, or thinking about blast radius.

## Recommended paths

### Brand-new junior

Start with [00-fast-track.md](00-fast-track.md), then `01-codebase-cartography/`, then `02-stack-and-language-mastery/01-language-runtime-model.md`.

### Junior with basic stack familiarity

Start with `01-codebase-cartography/05-key-flows.md`, then `03-architecture-and-patterns/05-pattern-catalog.md`, then `05-quality-engineering/02-writing-tests-here.md`.

### Mid-level engineer new to this repo

Start with `01-codebase-cartography/02-file-reading-order.md`, `03-architecture-and-patterns/01-boundaries-and-layers.md`, and `05-quality-engineering/01-testing-strategy.md`.

### Senior engineer doing architecture review

Start with `01-codebase-cartography/01-system-map.md`, `03-architecture-and-patterns/06-architecture-critique.md`, `05-quality-engineering/04-performance-thinking.md`, and `08-reference/risk-register.md`.

## Learning tracks

- Cartography: repo shape, runtime surfaces, main flows.
- Stack mastery: Python, Django, typed endpoints, TS client, tooling.
- Architecture: boundaries, persistence, permissions, reliability, patterns.
- Active reading: drills, trace tables, fake-code contrasts, review katas.
- Quality engineering: testing, debugging, performance, security, operations.
- Contribution practice: realistic tickets from junior to senior.
- Career growth: code review, PRs, RFCs, maintainer communication, interview prep.

## Conventions

- File anchors: important claims cite exact files and line ranges like `zerver/views/message_send.py:105-244`.
- Fake code labeling: illustrative snippets are always marked as not from this repo.
- Drills: each drill asks you to do active work, not just read.
- Self-grading: strong answers identify invariants, boundaries, risks, and tests.
- Verification notes: key docs end with what was inspected, what was run, and what remains uncertain.

## Senior mindset

Junior asks, "How do I make it work?" Mid-level asks, "Is this the right pattern for this codebase?" Senior asks, "What does this commit us to, who pays the cost, what is the blast radius, and how do we keep rollback and future maintenance cheap?"

