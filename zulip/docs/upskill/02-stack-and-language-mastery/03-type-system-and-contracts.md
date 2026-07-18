# Type System And Contracts

## Core contract pattern: typed endpoints

### Concept

HTTP gives you strings. The app wants validated domain values. `typed_endpoint` is the bridge.

### Code

- Metadata/config model: `zerver/lib/typed_endpoint.py:50-112`
- Runtime parser/decorator: `zerver/lib/typed_endpoint.py:448-560`
- Example usage: `zerver/views/events_register.py:39-55`

### Why it matters

This keeps validation rules near the endpoint signature and lets docs/tests inspect request parameters consistently.

### Failure modes

- Adding parameters in a way that skips docs/tests.
- Treating path params and query/body params the same.
- Changing aliases casually and breaking old clients.

## Contract layering in Zulip

| Layer | Example |
| --- | --- |
| HTTP parameter contract | `typed_endpoint` |
| View-level auth/method contract | `require_post`, `require_non_guest_user` |
| Domain request object | `SendMessageRequest` |
| Persistence schema contract | model fields and indexes |
| Event payload contract | `web/src/server_events.js` consumer logic |

