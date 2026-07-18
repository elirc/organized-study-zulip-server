# Refactor And Design Katas

## Kata 1: Identify one boundary leak in `message_send`
Self-grade:
- Basic: name a mixed responsibility.
- Solid: propose a better owning layer.
- Strong: explain migration and test strategy.

## Kata 2: Propose an outbox-style variant for one queue path
Start from:
- `zerver/lib/queue.py:465-485`

## Kata 3: Split one large module without changing behavior
Suggested target:
- `zerver/actions/message_send.py`

## Kata 4: Improve type safety without widening compatibility debt
Suggested target:
- `zerver/lib/typed_endpoint.py`

## Kata 5: Design a migration for terminology normalization
Suggested target:
- `stream/channel`, `subject/topic`, `direct/private`

## Kata 6: Reduce one N+1 or repeated permission check risk
Suggested target:
- upload auth or event state fetch

## Kata 7: Write an RFC for a risky cross-layer change
Suggested target:
- event payload evolution

## Kata 8: Review a flawed PR involving worker retries
Suggested target:
- `zerver/worker/missedmessage_emails.py`

