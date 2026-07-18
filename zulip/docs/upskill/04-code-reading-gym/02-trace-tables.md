# Trace Tables

## UI to API trace: sending a channel message

| Step | File/line | Value shape | Owner | Transformation | Risk |
| --- | --- | --- | --- | --- | --- |
| Compose state | `web/src/compose.ts:205-217` | browser object | client | topic/stream packaged | stale UI state |
| HTTP POST | `web/src/transmit.ts:45-48` | form fields | client | JS object -> request | contract mismatch |
| Typed endpoint | `zerver/views/message_send.py:105-129` | typed kwargs | Django view | string parsing -> typed values | alias drift |
| Domain request | `zerver/actions/message_send.py:1481-1499` | `SendMessageRequest` | action layer | recipient normalization | access bug |
| Event fan-out | `zerver/actions/message_send.py:1291-1328` | event dict | action/Tornado | committed rows -> event | pre-commit visibility |

## Persistence trace: file upload claim

| Step | File/line | Value shape | Owner | Transformation | Risk |
| --- | --- | --- | --- | --- | --- |
| Upload request | `zerver/views/upload.py:456-486` | file object | view | validates count/size/quota | quota bypass |
| Attachment row | `zerver/lib/upload/__init__.py:133-145` | `Attachment` | upload lib | metadata persisted | orphan row |
| Message claim | `zerver/lib/upload/__init__.py:300-304` | attachment flags | upload lib | attach to message | stale visibility cache |

## Auth trace: API key fetch

| Step | File/line | Value shape | Owner | Transformation | Risk |
| --- | --- | --- | --- | --- | --- |
| POST method gate | `zerver/decorator.py:107-131` | request | decorator | rejects non-POST | inconsistent error format |
| Auth attempt | `zerver/views/auth.py:1149-1168` | credentials | auth view | request -> user | enumeration |
| Response | `zerver/views/auth.py:1168-1173` | JSON result | auth view | user -> API key payload | overexposure |

## Error trace: expired event queue

| Step | File/line | Value shape | Owner | Transformation | Risk |
| --- | --- | --- | --- | --- | --- |
| Poll failure | `web/src/server_events.js:206-218` | XHR error | client | status/code inspect | retry loop |
| Reload | `web/src/server_events.js:212-217` | reload request | client | bad queue -> full reload | dropped local state |

