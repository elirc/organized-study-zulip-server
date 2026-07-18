# File Reading Order

Use this instead of wandering.

## Junior path

1. `README.md`  
   Look for: repo identity and doc links.  
   Ignore: badges.
2. `CONTRIBUTING.md`  
   Look for: contributor expectations and AI policy.  
   Ignore: outreach-program specifics.
3. `manage.py:1-150`  
   Look for: Django command bootstrapping and filtered commands.  
   Ignore: minor help-text formatting.
4. `zproject/settings.py:1-34`  
   Look for: settings layering.  
   Ignore: Python-version compatibility patch details.
5. `zproject/urls.py:416-422` and `595-610`  
   Look for: how major API routes are declared.  
   Ignore: every endpoint name.
6. `tools/run-dev:37-47` and `175-217`  
   Look for: local runtime processes.  
   Ignore: aiohttp proxy implementation details.
7. `web/src/compose.ts:167-320`  
   Look for: how the browser packages a send request.  
   Ignore: preview-mode details on first pass.
8. `web/src/transmit.ts:33-99`  
   Look for: actual POST to `/json/messages`.  
   Ignore: widget-reply helper.
9. `zerver/views/message_send.py:105-244`  
   Look for: typed endpoint and thin-view pattern.  
   Ignore: mirroring edge cases on first pass.
10. `zerver/actions/message_send.py:1463-1499` and `927-1045`  
    Look for: validation-to-persistence path.  
    Ignore: every notification branch.
11. `zerver/tornado/django_api.py:240-254`  
    Look for: event-on-commit invariant.  
    Ignore: lower-level port routing details.
12. `web/src/server_events.js:64-149`  
    Look for: how server events re-enter the client.  
    Ignore: retry/backoff details on first pass.
13. `zerver/tests/test_message_send.py:92-1660`  
    Look for: expected behaviors and edge cases.  
    Ignore: performance tests until later.

## Mid-level path

14. `zerver/lib/typed_endpoint.py:50-112` and `448-560`
15. `zerver/decorator.py:107-131`, `224-256`, `670-784`
16. `zerver/views/events_register.py:39-134`
17. `zerver/lib/events.py:167-199` and `2101-2195`
18. `zerver/tornado/views.py:140-215`
19. `zerver/views/streams.py:675-804`
20. `zerver/lib/streams.py:367-465`
21. `zerver/models/streams.py:33-166` and `360-442`
22. `zerver/views/upload.py:456-490`
23. `zerver/lib/upload/__init__.py:51-58`, `115-145`, `308-314`
24. `zerver/lib/attachments.py:96-155`
25. `zerver/models/messages.py:167-273` and `737-834`
26. `zerver/worker/queue_processors.py:9-24`
27. `zerver/worker/missedmessage_emails.py:25-220`
28. `docs/testing/testing.md:18-97`
29. `.github/workflows/zulip-ci.yml:95-206`

## Senior path

30. `zproject/urls.py` as a whole  
    Look for: route density and subsystem sprawl.
31. `zerver/actions/message_send.py` as a whole  
    Look for: write path complexity, side effects, batching, and compatibility debt.
32. `zerver/lib/events.py` as a whole  
    Look for: initial-state payload size, event evolution pressure, client-capability branching.
33. `zerver/lib/attachments.py` and `zerver/views/upload.py`  
    Look for: cached authorization fields and consistency hazards.
34. `tools/test-backend:38-152`  
    Look for: where the project explicitly tracks testing debt.
35. `.github/workflows/zulip-ci.yml` as a whole  
    Look for: what the project considers release-blocking.

