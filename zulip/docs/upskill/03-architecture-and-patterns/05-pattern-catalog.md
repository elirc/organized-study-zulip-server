# Pattern Catalog

## Pattern: Typed endpoint parameter parsing
**Problem it solves:** Raw HTTP parameters are strings, but the app wants validated typed values.
**General shape:** Annotate view parameters, let a decorator parse and validate them, and keep the view signature as the contract.
**Real example:** `zerver/views/message_send.py:105-129`
**Second example:** `zerver/views/events_register.py:39-55`
**Why this implementation works:** `typed_endpoint` centralizes extraction, alias handling, defaults, and validation in `zerver/lib/typed_endpoint.py:448-560`.
**Failure modes:**
- Adding undocumented parameters.
- Breaking aliases old clients still use.
**Use it when:**
- Building or updating API endpoints.
**Avoid it when:**
- You are not parsing request parameters at all.
**Drill:** Find another `@typed_endpoint` view and list one alias or special config.

## Pattern: Thin view, heavy action layer
**Problem it solves:** Keeps HTTP concerns separate from business logic.
**General shape:** View normalizes request/auth context, then calls an action/lib function to do real work.
**Real example:** `zerver/views/message_send.py:222-244`
**Second example:** `zerver/webhooks/zapier/view.py:34-48`
**Why this implementation works:** The view stays readable while shared logic becomes testable outside endpoint glue.
**Failure modes:**
- Hidden request coupling inside the action layer.
- Duplicating domain logic across views.
**Use it when:** Multiple callers or complex write behavior exist.
**Avoid it when:** The action is truly trivial and shared nowhere.
**Drill:** Compare message send and webhook send.

## Pattern: Transactional side effects with `on_commit`
**Problem it solves:** Prevents external effects for rolled-back writes.
**General shape:** Persist first, then schedule fan-out via `transaction.on_commit`.
**Real example:** `zerver/lib/queue.py:465-466`
**Second example:** `zerver/tornado/django_api.py:240-254`
**Why this implementation works:** Readers and workers only see committed state.
**Failure modes:**
- Publishing before commit.
- Side effects that still read uncommitted in-memory assumptions.
**Use it when:** A DB write must precede notifications or async jobs.
**Avoid it when:** No transaction/state boundary exists.
**Drill:** Explain why message-send events use this.

## Pattern: Local echo with later reconciliation
**Problem it solves:** Keeps chat UI responsive despite network latency.
**General shape:** Render optimistic local message, POST, then reconcile on server event.
**Real example:** `web/src/compose.ts:222-236`
**Second example:** `web/src/server_events.js:71-76`
**Why this implementation works:** The browser gets fast feedback without pretending the POST response is final.
**Failure modes:**
- Duplicate messages.
- Missing reification from local to real id.
**Use it when:** Users expect sub-second send feedback.
**Avoid it when:** The action is not worth optimistic UI complexity.
**Drill:** Describe the three ids/states involved.

## Pattern: Long-poll event queue with cursor
**Problem it solves:** Delivers live updates without making every request stateful websocket logic.
**General shape:** Register queue, store `queue_id`, poll `/events` with `last_event_id`.
**Real example:** `web/src/server_events.js:152-247`
**Second example:** `zerver/tornado/views.py:140-215`
**Why this implementation works:** Explicit cursors make replay and expiry handling possible.
**Failure modes:**
- Queue expiry.
- Payload growth from oversized initial state.
**Use it when:** Many live-updating clients need ordered events.
**Avoid it when:** Simple request/response is enough.
**Drill:** Explain `BAD_EVENT_QUEUE_ID`.

## Pattern: `get_or_create` plus completion work
**Problem it solves:** Avoids duplicate creation under races while still performing first-create setup.
**General shape:** `get_or_create`, then if `created`, create linked rows and audit log.
**Real example:** `zerver/lib/streams.py:419-452`
**Second example:** "No second example found."
**Why this implementation works:** It makes stream creation race-resistant while still initializing `Recipient`.
**Failure modes:**
- Forgetting the post-create setup.
- Assuming `created` is always true.
**Use it when:** Natural uniqueness exists and creation races are possible.
**Avoid it when:** The setup is so complex that partial completion risk dominates.
**Drill:** List everything only-new streams need.

## Pattern: Cached authorization hints
**Problem it solves:** Repeated expensive permission checks on attachments are costly.
**General shape:** Store nullable derived booleans and refresh them carefully when stale.
**Real example:** `zerver/models/messages.py:756-772`
**Second example:** `zerver/lib/attachments.py:113-128`
**Why this implementation works:** Fast-path checks stay cheap without fully denormalizing everything permanently.
**Failure modes:**
- Stale authorization after permission changes.
- Unsafe check-then-set races.
**Use it when:** Read traffic is high and derivation is expensive.
**Avoid it when:** Invalidation cannot be made trustworthy.
**Drill:** Explain why the cached field is nullable.

## Pattern: Shared webhook send helper
**Problem it solves:** Prevents every integration from inventing its own message-send rules.
**General shape:** Thin integration parser, common helper for filtering and send behavior.
**Real example:** `zerver/webhooks/zapier/view.py:13-48`
**Second example:** `zerver/lib/webhooks/common.py:146-217`
**Why this implementation works:** Core permission and send semantics stay centralized.
**Failure modes:**
- Integration-specific forks of send logic.
- Missing compatibility behavior like `subject` fallback.
**Use it when:** Integrations end up sending standard messages.
**Avoid it when:** The subsystem truly has a distinct delivery contract.
**Drill:** Find another webhook that calls a shared helper.

## Pattern: Rich compatibility aliasing
**Problem it solves:** Lets old and new clients coexist during terminology or contract migration.
**General shape:** Accept old and new vocabulary, normalize internally, phase migration slowly.
**Real example:** `zerver/views/message_send.py:130-140`
**Second example:** `zerver/lib/typed_endpoint.py:109-113`
**Why this implementation works:** It protects deployed clients from abrupt breakage.
**Failure modes:**
- Inconsistent normalization across paths.
- Permanent complexity because migration is never finished.
**Use it when:** Public API clients are already deployed.
**Avoid it when:** The contract is private and cheap to change atomically.
**Drill:** List the old/new name pairs in message send.

## Pattern: Dedicated worker registry by queue name
**Problem it solves:** Keeps async processors discoverable and testable.
**General shape:** Decorate workers with `@assign_queue`, resolve by queue name.
**Real example:** `zerver/worker/missedmessage_emails.py:25-26`
**Second example:** `zerver/worker/queue_processors.py:9-24`
**Why this implementation works:** Queue names become explicit architecture, not hidden config.
**Failure modes:**
- Queue name mismatch between enqueue and consume.
- Worker side effects coupled too tightly to request assumptions.
**Use it when:** Async work is substantial and varied.
**Avoid it when:** A synchronous call is simpler and safe.
**Drill:** Name 4 assigned queues from `zerver/worker/`.

## Pattern: Bulk create followed by targeted post-processing
**Problem it solves:** Write-heavy flows need throughput without giving up downstream behavior.
**General shape:** Bulk insert rows, then loop only for cases requiring follow-up work.
**Real example:** `zerver/actions/message_send.py:948-1024`
**Second example:** "No second example found."
**Why this implementation works:** Core rows are written efficiently while thumbnails/widgets/service bot events still happen.
**Failure modes:**
- Forgetting a required post-processing branch.
- Performing per-row expensive work before bulk persistence.
**Use it when:** A high-volume path mixes simple writes and selective side effects.
**Avoid it when:** Every row needs very custom transactional behavior.
**Drill:** List two post-save branches in `do_send_messages`.

## Pattern: Tests as executable subsystem documentation
**Problem it solves:** Complex behavior is easier to trust when edge cases are named concretely.
**General shape:** Big focused test files enumerate contract cases.
**Real example:** `zerver/tests/test_message_send.py:92-1660`
**Second example:** `zerver/tests/test_upload.py:57-1040`
**Why this implementation works:** Test names reveal business rules and weird corners quickly.
**Failure modes:**
- Reading only implementation and missing expectations.
- Adding code paths without extending representative tests.
**Use it when:** A subsystem has many edge cases.
**Avoid it when:** Behavior is too trivial to deserve a giant matrix.
**Drill:** Pick 3 test names and infer the invariant each protects.

## Pattern: Tooling debt tracked in code, not vibes
**Problem it solves:** Large repos need honest accounting of where guarantees are still incomplete.
**General shape:** Explicit lists of not-yet-fully-covered files or skipped flaky jobs.
**Real example:** `tools/test-backend:48-147`
**Second example:** `.github/workflows/zulip-ci.yml:203-206`
**Why this implementation works:** The team records debt as searchable code, not folklore.
**Failure modes:**
- Debt lists becoming permanent.
- Engineers treating exclusions as "nobody owns this."
**Use it when:** You need honest short-term exceptions.
**Avoid it when:** The exception is never reviewed again.
**Drill:** Identify one place where the repo documents a known testing gap.

