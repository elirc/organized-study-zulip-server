# Risk Register

| Risk | Evidence | File anchors | Impact | Likelihood | Suggested test | Suggested fix | Confidence |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Message-send hotspot is easy to regress | large multi-phase function | `zerver/actions/message_send.py:927-1045`, `1291-1335` | High | High | focused send + event tests | staged extraction/refactor | High |
| Compatibility vocabulary drift | multiple old/new term bridges | `zerver/views/message_send.py:130-140`, `zerver/lib/typed_endpoint.py:109-113` | Medium | High | contract tests | central normalization map | High |
| Initial state growth may hurt large realms | wide state builder | `zerver/lib/events.py:167-285` | High | Medium | payload/query profiling | measure and split/incrementalize | Medium |
| Attachment auth regressions could leak files | subtle cached auth | `zerver/lib/attachments.py:96-155`, `zerver/models/messages.py:756-772` | High | Medium | upload auth tests | protect invariants and cache invalidation | High |
| Worker batching/recovery can stall silently | custom loop/backoff | `zerver/worker/missedmessage_emails.py:127-220` | Medium | Medium | worker/unit tests, operational probes | add observability and simplify where possible | Medium |

