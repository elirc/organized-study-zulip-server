# Architecture Critique

## Strongest design choices

1. Typed request parsing is a major quality multiplier.  
   Evidence: `zerver/lib/typed_endpoint.py:448-560`.
2. Thin-view plus action-layer separation keeps the HTTP surface readable.  
   Evidence: `zerver/views/message_send.py:222-244`.
3. Side effects are mostly commit-safe.  
   Evidence: `zerver/lib/queue.py:465-466`, `zerver/tornado/django_api.py:240-254`.
4. Test and CI investment is real, not ceremonial.  
   Evidence: `.github/workflows/zulip-ci.yml:95-206`, `tools/lint:41-210`, `docs/testing/testing.md:18-97`.

## Confirmed risks and tradeoffs

1. `zerver/actions/message_send.py` is a complexity hotspot.  
   Evidence: `zerver/actions/message_send.py:927-1045`, `1291-1335`, `1463-1499`.
2. Compatibility vocabulary debt increases cognitive load.  
   Evidence: `zerver/views/message_send.py:130-140`, `zerver/lib/typed_endpoint.py:109-113`.
3. Initial-state/event coupling can make evolution expensive.  
   Evidence: `zerver/lib/events.py:196-199`, `2101-2195`.
4. Attachment authorization caching is subtle and could regress if changed casually.  
   Evidence: `zerver/lib/attachments.py:113-128`, `zerver/models/messages.py:756-772`.

## Hypotheses to investigate, not confirmed bugs

1. The size of initial event state may be a performance hotspot for large realms.  
   Evidence: `zerver/lib/events.py:167-285`.
2. The giant route table in `zproject/urls.py` raises onboarding cost and review load.  
   Evidence: file-wide inspection.

## What I would change in 3 months

1. Invest in narrowing and decomposing the message-send subsystem.  
   Migration path: extract more explicit sub-steps around recipient resolution, persistence, and post-commit fan-out behind stable interfaces.  
   Test strategy: pin existing behaviors using `zerver/tests/test_message_send.py` plus event-related tests before refactor.
2. Reduce compatibility vocabulary spread.  
   Migration path: create a single normalization module and add contract tests for old/new names.  
   Test strategy: endpoint tests plus client event tests.
3. Add more explicit performance observability around initial state size and message-send branch cost.  
   Migration path: measure first, add timing/logging/profiling hooks.  
   Test strategy: benchmark or query-count tests where practical.

