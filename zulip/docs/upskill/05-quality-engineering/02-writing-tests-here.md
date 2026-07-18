# Writing Tests Here

## Recipes

1. Happy path message send  
   Start in `zerver/tests/test_message_send.py:117-252`.
2. Validation failure  
   Start in `zerver/tests/test_message_send.py:1092-1131`.
3. Permission failure  
   Start in `zerver/tests/test_message_send.py:277-545`.
4. Cross-resource rejection  
   Start in `zerver/tests/test_upload.py:786-896`.
5. Async side effect  
   Start in `zerver/tests/test_link_embed.py` search results around mocked `queue_event_on_commit`.
6. Event registration/auth variant  
   Start in `zerver/tests/test_event_system.py:225-303`.
7. Upload behavior  
   Start in `zerver/tests/test_upload.py:57-226`.

## Commands

```bash
# inferred
./tools/test-backend zerver.tests.test_message_send.MessagePOSTTest.test_empty_message
./tools/test-backend zerver.tests.test_event_system.EventsEndpointTest.test_events_register_spectators
./tools/test-backend zerver.tests.test_upload.FileUploadTest.test_rest_endpoint
```

