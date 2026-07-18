# Language Runtime Model

## Python in this repo

### Concept

Python here is not "just scripting." Zulip uses Python as a typed application language with explicit contracts, request parsing, ORM-backed persistence, worker processes, and substantial static checking.

### Why it matters in production

When a large Python codebase does not enforce boundaries, every request path turns into stringly typed glue. Zulip pushes hard in the other direction: `mypy` is a required tool, `typed_endpoint` converts HTTP strings into typed parameters, and core write paths use dataclasses like `SendMessageRequest`.

### Code

- `pyproject.toml:380-420` configures `mypy` and plugins.
- `zerver/lib/message.py:123-188` defines the `SendMessageRequest` dataclass.
- `zerver/lib/typed_endpoint.py:448-560` shows typed request parsing.

### Failure modes

- Confusing request strings with validated domain values.
- Treating `Any`-like dynamic data as trusted.
- Smuggling side effects into helpers that callers assume are pure.

### Drill

Open `zerver/lib/message.py:123-188` and list 5 fields that exist because message send is more than "save one row."

### Self-grade

- Basic: You can name 3 fields.
- Solid: You can group them into persistence, notification, and compatibility concerns.
- Strong: You can infer which fields are likely expensive to compute.

## Browser JavaScript/TypeScript in this repo

### Concept

The frontend is a stateful client that optimistically updates UI, performs network calls, and reconciles with an authoritative event stream.

### Code

- `web/src/compose.ts:167-320`
- `web/src/transmit.ts:33-99`
- `web/src/server_events.js:64-149`

### Pitfalls

- Thinking the POST response is the durable state transition.
- Forgetting race conditions between local echo, POST ack, and event receipt.

