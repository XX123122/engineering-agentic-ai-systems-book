# Chapter 12: Action Execution and External Operations

## Abstract

A business operation can span multiple deliveries, and client responses may omit effects that have already committed. This chapter explains unknown outcomes through execution histories and observable state. It examines the scope of transactions, idempotency, conditional writes and compensation. Faults in a SQLite ticket service and a quota ledger expose the business consequences of duplicate delivery, lost receipts and failed compensation.

## Keywords

Action execution · Side effect · Idempotency · Status verification · Transaction boundary · Compensation

## 12.1 Effects and Observability of External Operations

### 12.1.1 Business Intent, Delivery and Commitment

An agent handing a goal to an external system encounters at least three separately countable events. Business intent identifies the change requested on a particular occasion. Delivery accounting further distinguishes task-level deliveries, per-call write attempts, and requests actually received by the service. The system responsible for business state determines commitment. A batch interface can carry several intents in one delivery. Measuring duplicate effects therefore requires specifying which objects, changes and time interval belong to one intent.

Within a transaction, the commit point separates tentative changes that the transaction can roll back from changes that have taken effect. A client may receive acknowledgment later. If the transaction records a pending notification, the database can commit the business record and the pending entry together. Delivery of the notification still depends on another system. A single operation can therefore have a committed business record and an unknown notification outcome.

Let $h$ denote a possible execution history, $o(h)$ the events observable by the caller, and $C(h)$ whether a specified effect has committed. Suppose two histories satisfy

$$
o(h_1)=o(h_2),\qquad C(h_1)\ne C(h_2).
\tag{12.1}
$$

A judgment based solely on these observations cannot be correct in both histories. A request that did not reach the service and a committed request whose receipt was lost can both yield a client timeout. A longer wait may reveal a late response, but another expired deadline alone cannot distinguish these histories. An unknown outcome describes the observer’s information. It can coexist with a definitive commit record at the service.

Consider two concrete histories $h_1$ and $h_2$: in $h_1$ a load balancer drops the request before `TicketStore.create` runs ($C(h_1)=0$), whereas in $h_2$ ticket 1 commits before the response is lost at the client socket ($C(h_2)=1$). Both produce the identical client observation $o(h_1)=o(h_2)$ of a 2-second timeout. An unkeyed retry risks violating safety in $h_2$, whereas abandoning the operation leaves the intent unfulfilled in $h_1$. An authoritative lookup can resolve the uncertainty; server-enforced idempotency can instead make redelivery safe.

### 12.1.2 Repeat Safety and Recovery

Idempotency concerns the intended effect of repeated requests [1](#ref-12-1). With identical parameters and no intervening changes, an operation $f$ satisfying $f(f(s))=f(s)$ on the specified business state produces the same state after one or two applications. Setting a switch to off has this property. Toggling it generally does not. Even an idempotent setting can overwrite a newer decision if another operator turns the switch back on between attempts. An expected-version check protects against that intervening change.

Idempotency keys and conditional version checks therefore address distinct conflicts. An idempotency key deduplicates repeated deliveries of the same business intent across network retries, whereas an expected-version or entity-tag precondition prevents interleaving modifications from different intents so a delayed request cannot overwrite a newer state. Treating the two as interchangeable leaves concurrent updates exposed to unnoticed overwrites.

Creation operations often require a stable intent identifier for service-side duplicate detection [2](#ref-12-2). Preventing duplicate effects is a safety property. Eventual fulfillment of a valid intent also depends on service recovery, scheduling, continuing permission and a sufficient retry budget. An executor that sends no requests achieves zero duplicates while completing no tasks. Evaluation must count incomplete work, duplicate effects and unresolved intents together.

Preview and confirmation bind user approval to specific arguments. They do not provide atomic commitment across services. If one service commits and another declines, business rules determine whether to complete the remaining actions or correct earlier effects through separately authorized compensation [6](#ref-12-6). Compensation itself can time out and needs its own identity and query path.

### 12.1.3 Why One Ticket Became Two

In a simulated policy review, a user asks the assistant to create a ticket awaiting approval for an internal policy exception. The tool-selection module finds the correct creation tool, parameters pass schema validation, and pre-call authorization allows a draft to be created. After sending the request, the executor waits two seconds without receiving a response. It records “creation failed” and sends a second request. The second request returns a ticket number, so the assistant tells the user that the ticket was created. Later, an approver sees two identical tickets.

The initial assumption is that a timeout means the server did not complete the operation. The client log records only the send time and timeout event, so it cannot support that assumption. The server business table shows that the first ticket was already committed. What was lost was the post-commit response. The second call used a new business-request identity, so the server had no reason to treat it as a duplicate. The fix must change both execution semantics and evidence. Keep an idempotency key for the original business intent, query the result with that key, and record the timeout as an uncertain observation instead of an immediate business failure. This is a typical problem addressed by idempotent APIs [1](#ref-12-1), [2](#ref-12-2).

Fig. 12.1 distinguishes a server commit from delivery of the response. When the response is lost in step 4, the client can still look up the operation by its original key in steps 5–7.

<a id="fig-12-1"></a>

![Ticket 1 commits before its response is lost. A lookup by tenant and original key confirms creation without a second write.](../../images/ch12/figures/Fig-12-01-EN.svg)

**Fig. 12.1** A committed write with a lost response

The problem must be understood on two timelines. The server's critical moment is transaction commit. The client's critical moment is obtaining enough evidence to judge the result. These moments often differ. A disconnect before commit, a disconnect after commit, and a client that stops waiting while the service is still processing can all appear as similar timeout exceptions. From the exception type alone, the executor cannot infer which moment the server reached.

For that reason, this chapter separates commit-observation states (“observed committed,” “confirmed not committed,” and “unknown”) from per-request dispositions such as “request rejected” or key conflict, since a validation rejection can coincide with confirmed noncommitment while a same-key conflict can coincide with an already-committed original operation. Unknown is business information that must be preserved: it forbids creating a new intent, triggers a query budget, and opens a path for human reconciliation. If compressed into failure too early, later retries and replanning may create a second side effect.

### 12.1.4 Call Completion and Business Completion

An HTTP status expresses the semantics of one protocol exchange. In particular, `202 Accepted` means that processing has been accepted. It does not promise that processing has completed, and the response should provide current status or a status-monitoring entry point [1](#ref-12-1). Even when an endpoint returns `201 Created`, it states only that a resource was created within its contract. “Approval obtained,” “policy compliant,” and “the user's goal completed” are separate acceptance conditions. The executor must retain the resource reference and readback evidence for Chapter 13 to judge later business results.

Conversely, an error response cannot be interpreted as zero side effects in every case. Stripe's official documentation explicitly requires some `500` results to be treated as uncertain and reconciled through object state, request records, or events. Trying with a new idempotency key may create the business object again [5](#ref-12-5). This chapter uses that material to explain the boundary of error semantics. It does not connect to Stripe or apply its behavior to other services.

The fix in this case is not “add a retry loop.” The repaired executor must know which intent is being redelivered, which evidence is sufficient to stop writing, and which queries still cannot remove uncertainty. The local experiment later retains a sample in which querying is unavailable. A ticket really exists in the business table, yet the client must still report `unknown`. This shows that observation capability and the state of the real world can be separate.

Chapter 13 treats these outcomes separately. A `201 Created` response supplies the creation fact and a resource reference for later approval and goal checks. A `202 Accepted` response leaves the task pending and supplies a monitoring reference when available. An ambiguous `500` or timeout produces an `unknown` record bound to the original key. That key must remain stable during reconciliation.

## 12.2 Side Effects and Authorization Models

### 12.2.1 From Tool Names to Business Effects

A side effect is a change to externally observable state. Creating a record, changing a file, reserving quota, and sending a notification are typical side effects. A read can also create an audit entry, incur billing, or leave an access trace. HTTP safe methods and idempotent methods are different concepts. A safe method is primarily expected to read, while idempotency compares the expected effect of one execution with multiple executions. A log entry may be added for every request without automatically making the requested business effect non-idempotent [1](#ref-12-1).

Risk classification must follow the actual business object. Marking a tool `write=true` tells the executor that a write occurs, but does not decide authorization or recovery. Changing an unpublished draft and changing a published decision both modify a record, yet have different consequences. “Reversible” must name who can restore which state, within what period, and under which preconditions. Without those conditions, “supports undo” is not an executable description.

Table 12.1 classifies operations by whether their prior state can be restored after execution.

<a id="tab-12-1"></a>

**Table 12.1** Operation risks and control gates

| Risk | Example | Authorization and preview | Execution condition | Remaining limits |
|---|---|---|---|---|
| Read-only | Policy search, ticket query | Limit tenant, index, fields, and purpose. Use least query privilege. | Check result version, sensitive fields, and call budget. | Reads may create audit or billing traces. Stale results may mislead later actions. |
| Reversible write | Create a draft, reserve simulated quota, replace a recoverable export | Preview target, parameters, version, and compensation. Bind approval. | Idempotency and status query. Keep a backup or old version when needed, and reserve compensation budget. | Concurrent changes, external notifications, or compensation faults may prevent recovery. |
| Irreversible operation | Send an external notification, permanently delete an object without backup | State the impact and irreversibility. Add a human gate proportional to risk. | Execute only within the authorized scope. Never bypass an unknown result with a new key. | Disseminated information and completed external effects may be impossible to retract. |

These classes must not be mechanically equated with an HTTP method. `DELETE` can be idempotent in protocol semantics, while its business consequence may remain irreversible. Repeating deletion of an object has no additional expected effect, but does not restore the deleted data. A draft can often be closed as business compensation, yet explicit idempotency is still needed for safe redelivery.

### 12.2.2 Authorization Must Bind to the Action That Will Actually Execute

Chapter 11 handles tool selection, parameter validation, and pre-call authorization. This chapter consumes that decision and checks at actual delivery time that it still applies. Tool descriptions, model explanations, and guesses about what the user would probably approve cannot replace trusted authorization. A concrete confirmation should identify at least the principal, tenant, resource, operation type, key parameters, version, maximum call budget, possible side effects, and irreversible boundary.

“Allow ticket creation” must not be expanded into “allow any number of tickets and notifications to external recipients.” The local case creates only a pending record. It does not mean that approval was granted or that a notification was sent. If a later plan adds notification, it is another action with separate authorization. Retries must not exceed the authorized count. Redelivery of one intent can seek the original single effect, without turning into a second business intent.

Authorization is also constrained by time and version. A file version, ticket state, or policy version can change after preview and before execution. Revalidate authorization before dispatch and enforce any state-dependent precondition atomically with the write. It must not obtain approval using old parameters and then execute against new parameters. An authorization fingerprint can bind stable normalized business parameters, but a hash is not authentication and does not prove that the issuer is trusted or replace server-side permission checks.

The example `Grant` binds tenant, action fingerprint, stable key, and expiry. Tests or trusted calling code construct it. It cannot be deserialized directly from model output and treated as approval. `Action` accepts only the specified tool version and a title between 1 and 200 characters. Identity fields are limited to 1–128 characters. This demonstrates input allowlists and authorization binding. It does not implement a complete identity service, signed approval credentials, a revocation list, or a real clock service. These limits must be read together with the passing tests.

This action binding connects directly to the execution envelope and `normalized_arguments_digest` handed off from [Chapter 11](ch11_tool_discovery_calling.md). Consider Chapter 11’s catalog migration from v1 (`sku` and `amount` in yuan) to v2 (`product_id` and `amount` in fen): before dispatching, Chapter 12 recomputes the full action fingerprint over task, tool ID, tool version, and `normalized_arguments_digest` and compares it against the bound grant fingerprint. Any request diverging from the approved grant is rejected before writing, forcing regeneration from business intent, renewed approval binding, and a pre-write check on whether an earlier v1 dispatch remained unresolved.

### 12.2.3 Boundaries for Four Types of External Operations

**APIs and search.** For read-only policy retrieval, the boundary includes tenant, index, query length, returned fields, and resource budget. A read-only label does not exempt data-access permission. For a ticket-creation API, the executor also carries a stable business intent, an allowed target, the tool version, and a status-query method. The server should return an operation or resource reference so the original request remains findable after a timeout. Do not judge an effect solely by the word “success” in response text.

`LocalTicketAPI` is a local-method API that uses deterministic exceptions to simulate transport faults. It opens no HTTP port and does not validate TLS, proxy behavior, HTTP connection pools, or real network timeouts. A real adapter must map endpoint-specific receipt, commit, rate-limit, and query semantics into the executor. It must not map every `OSError` to “not sent.”

**Files.** A file-write boundary includes allowed directories, file names, maximum data, overwrite rules, and recovery. The example permits `tickets.json` only in the experiment’s exclusive directory, rejects traversal and identified symlink targets, writes a temporary file first, and replaces the target. This avoids exposing partial JSON. It does not make the database and export file one transaction or prove power-loss durability.

Path normalization solves only part of the problem. If an untrusted process can modify the directory, a link can still be replaced between checking and opening. The usable condition here is an experiment-exclusive directory, a fixed file name, and no malicious concurrent process. A production file adapter needs OS-supported directory handles, permissions, and stronger creation constraints. The example rejects arbitrary user paths and does not recursively delete a user directory.

**Databases.** SQL parameter binding and database permissions have different jobs. Binding prevents data from becoming SQL syntax. Permissions limit which tables and rows the connection can operate on. The example fixes table and SQL statements, binds business values through placeholders, and isolates idempotency with a unique `(tenant, key)` constraint. SQLite is a local file database, and the experiment process owns that file. This does not prove permission isolation for a multi-tenant production database. A real database normally uses a dedicated account and endpoint and prevents a model from composing arbitrary administrative statements.

**Code execution.** An executor can inherit files, network, environment variables, and child-process capabilities. Setting `cwd` to a temporary directory does not revoke those capabilities. The example starts only a fixed trusted Python program, reads a fixed export, and counts rows. It uses an argument list and `shell=False`, and runs no user code, batch file, or arbitrary command. Python documentation explains the escaping responsibility introduced by explicit shell invocation and the special behavior of Windows batch files. A Boolean flag alone cannot form a secure sandbox [9](#ref-12-9).

If untrusted code must run, the execution boundary also needs operating-system or container controls for identity, mounts, network, credentials, process count, memory, and time, together with verification of process-tree termination. This chapter does not implement that boundary. It demonstrates the narrower policy of allowing only fixed trusted tasks. A file written or request sent before a child process is terminated does not disappear automatically, which is the same issue raised by cancellation semantics later.

### 12.2.4 Register Side Effects Before Defining Retry Policies

Before configuring “retry three times” for a tool, complete the side-effect register. An executable register specifies seven items: the business effect and affected resources, idempotency scope and retention window, the authoritative readback source, errors confirmed as uncommitted, errors whose outcome must remain unknown, the compensation contract with preconditions, and the escalation owner if compensation fails.

Enabling generic retries when key entries are missing turns routine network hiccups into duplicate business effects. Suppose an external notification or ticket endpoint supports neither caller-supplied idempotency keys nor operation-status lookup; wrapping it in a blanket “retry three times on timeout or `500`” policy means that any lost response after server commit can create a second ticket or duplicate notification.

If the register lacks a trusted status-query path and an explicit redelivery contract, the executor has no basis for wrapping write failures in a generic retry loop. The local ticket, simulated ledger, export file, and fixed program illustrate how recovery procedures must follow the actual effect and available evidence rather than applying one uniform retry count across every write tool.

### 12.2.5 Describe an Action Boundary with an Effects Checklist

Before execution, expand a tool name into a checkable effects list. “Submit a policy-exception application” may create a draft, upload an attachment, name an approver, and send a notification. These appear to be one user task but involve different resources, permissions, and recovery abilities. If a creation endpoint sends a notification automatically, the register must include that observable effect. It may determine whether automatic retry is allowed.

This chapter recommends four checklist groups: target object, possible changes, quantity limit, and external propagation. The target specifies which tenant and resource can change. Possible changes distinguish creation, overwrite, append, and state transition. A quantity limit states how many objects one action can affect. External propagation says whether other people or systems will see the result. The list need not predict every internal log record. It makes the business consequences that a trusted adapter must declare visible to the caller.

For a draft ticket, the allowed target can be the current tenant’s application queue, the expected effect one pending ticket, the quantity limit one, and the propagation scope no external notification. If the service also reserves quota, that reservation belongs in the list. Conversely, finding a record afterward does not prove that the whole list is satisfied. The record may exist while the attachment upload failed. The executor should report each fact and leave complete-goal acceptance to the later verifier.

Quantity limits must be enforced at the actual execution boundary. “Create only one” in model output is not an implementation. The example uses a stable key and database record so redelivery remains associated with the original resource. A batch call can affect hundreds of objects even when it is one network request. It needs a fixed object set or reviewable selection condition, a maximum impact count, and per-item states for partial success.

### 12.2.6 Conditional Updates Protect the State Used for Preview

Authorization can bind the right parameters while execution still targets the wrong object state. Suppose an operator previews version v7 and approves changing title A to B. Another user then changes the title to C. An executor that checks only modification permission may overwrite C with B, even though the approver had not seen C. This is stale preview state, not duplicate delivery. An idempotency key prevents one intent from producing two effects, but cannot by itself stop different intents from overwriting one another.

The service should test the write precondition and perform the write together. A database can require resource ID, tenant, and expected version to match, then increment the version on success. Zero affected rows must not be interpreted as completion. HTTP can use `If-Match` when supported. RFC 9110 explains that it matches the entity tag of the current representation to prevent an accidental concurrent overwrite [1](#ref-12-1). The version field here is illustrative and does not claim that every API accepts the same field.

When a precondition fails, the executor should read the current state, form a new preview, and determine whether fresh approval is required. It must not update the expected version to the latest value and continue automatically. That would solve a technical conflict while bypassing the business condition bound to approval. Nor should it generate new keys repeatedly to evade a version check. A new key cannot turn stale authorization into new authorization.

The local ticket example implements creation only. Passing same-database deduplication tests is not evidence that concurrent updates cannot overwrite data. A future modification adapter would need separate tests for conditional-update failure, re-preview and re-approval, and redelivery of the same modification intent. Two invariants must hold: old approval cannot overwrite new state, and one intent cannot execute twice.

### 12.2.7 Write Permission and Verification Permission Need Separate Designs

Permission to create a ticket does not imply permission to read every ticket in the tenant. Yet without any verification permission, a client cannot confirm an original request after a lost response. Engineering needs a narrow operation-query capability. It should query only the authorized intent and return its commit status and necessary resource reference, rather than exposing arbitrary search.

This capability can bind a trusted principal, tenant, and operation identity. A client key locates a record but does not prove ownership of the business object. The server must check that the querying principal may observe the operation. Otherwise, anyone who guesses or obtains the key may read another party’s result. Hashing a title into a key does not automatically solve sensitivity. Low-entropy parameters can be guessed and logs can correlate business activity over time.

The local `Grant` demonstrates delivery authorization only. A trusted local process performs status queries, without an independent query-credential service. A real integration must define the scope and expiry of both permissions. After write approval expires, a restricted read-only reconciliation permission may still be needed for the original operation. The model cannot extend it. Cancellation and revocation must also distinguish stopping new writes from retaining necessary audit observation.

Consider a post-expiry reconciliation scenario: a user grants a 5-minute write approval for `ticket.create`, the request is dispatched at 4 minutes 55 seconds, and the response is lost after server commit. At 5 minutes 5 seconds, write approval has expired and no further write attempts are permitted, yet the system still requires a narrow read-only query privilege bound to `(subject, tenant, idempotency_key)` to confirm commitment without re-enabling writes or opening tenant-wide ticket reads.

### 12.2.8 Reversibility Requires an Executable Recovery Condition

Calling an operation a reversible write must identify the recovery object, permitted window, dependent state, and completion evidence. Closing an unprocessed draft may require only that it remain a draft. Closing a ticket already handled by an approver may require another business procedure. Both may appear as “cancel” in a UI but have different recovery conditions. Without the distinction in the tool contract, an executor may attach a generic delete compensation to every creation.

A recovery action can change visible history. Closing a draft leaves an audit record, and readers do not forget that they saw it. Recovery should therefore target an acceptable current business state rather than claim that time ran backward. The simulated quota case defines recovery as “the original reservation no longer consumes quota and its processing record remains queryable.” It does not require deleting the reservation or treat historical records as compensation failure.

Recovery can also overwrite a legitimate change made by another party. If a reservation was consumed later, releasing the original amount may corrupt quota. If a ticket changed, restoring an old snapshot may erase work. Recovery must execute with a current-state precondition and pause for reconciliation when it does not hold. Backups and compensation functions are recovery materials, not proof that recovery is allowed.

For an irreversible step, design can reduce early exposure by producing a reviewable preview, completing required checks, and submitting only while approval remains valid. This does not remove risk. It places the irreversible effect after an explicit authorization gate. The final action still needs stable identity, status verification, and failure handoff.

### 12.2.9 Restricting Outputs and the Execution Environment Is Also Side-Effect Control

File and code tools often restrict the input command while leaving output destinations broad. A task that can read arbitrary environment variables, send to any network destination, or write unlimited data still has a wide capability surface. Resource boundaries must cover readable material, writable locations, output size, process and network capability, and ownership of artifacts after execution.

The example lets a fixed program read fixed JSON and return only a count on standard output. It does not expose ticket titles or a database path. This narrows the example’s permission surface but is not a general code sandbox. `shell=False` prevents one command-interpreter path. It does not stop the program from using file or network APIs, and Python isolation is not an operating-system security boundary [9](#ref-12-9).

File replacement also separates atomic visibility from recovery. A reader may see an old or new snapshot and still need to know which database read produced it. If export fails, recovery should regenerate a snapshot from confirmed business state rather than create another ticket. A downstream reader of the old snapshot will not have its later action undone by the new export. Registering the file artifact as a separate effect exposes this limit during design.

## 12.3 Execution, Idempotency, and Transactions

### 12.3.1 Intent Identity and Delivery Identity

Idempotency first answers which two requests should be treated as the same event. Identical content does not necessarily represent the same business intent. A user may legitimately create two tickets with the same title for different purposes. Conversely, after queue redelivery or runtime recovery, the same intent may arrive at a different time over a different connection, yet it should still create only one ticket. The deduplication key must therefore express the caller-confirmed business intent, rather than substituting a hash of the parameter contents. AWS engineering material likewise distinguishes caller-provided request identity from intent inferred from content [2](#ref-12-2).

The example uses `(tenant, key)` as the idempotency scope and a separate fingerprint that binds the task, tool identifier, tool version, and normalized business-argument digest. The fingerprint is not the idempotency key. The key says “this is the same intent”, while the fingerprint checks whether that intent was altered. The same tenant, key, and fingerprint return the original resource. The same key with a different fingerprint returns a conflict. The same key under another tenant belongs to another scope. Every retry reuses the original key, and delivery counts are recorded separately from the original action identity so one business effect can be explained across multiple requests.

This separation between key and fingerprint is essential during catalog migrations. Suppose a request under the v1 schema in Chapter 11 times out after the server has stored a record. The retry uses v2, converts the monetary units and reuses the original key. A full action fingerprint binds the task, tool ID, tool version and `normalized_arguments_digest`. The change in version alone is enough to trigger a key conflict. The server can reject the request without silently returning or overwriting the earlier resource. The caller must first resolve whether the original v1 dispatch committed before deciding whether to open a new v2 intent.

An idempotency key must not be generated randomly for every call, because a retry would then be mistaken for a new intent. A safer flow allocates and persists the key before a write is allowed, associates it with the plan version and approved action, and carries it through every delivery path. The example inputs use stable `Ch12-local-*` IDs and contain no names, email addresses, or policy text. Persistence across multiple instances or runtime restarts belongs to Chapter 23. The local server in this chapter persists keys, while client-side plan state is not yet connected to the runtime.

### 12.3.2 Key Records and Side Effects Must Commit Together

A seemingly reasonable but dangerous implementation is “look up the key, create the ticket, then store the key”. If the process exits after creating the ticket, the business effect exists while the deduplication record is missing, so the next request creates another ticket. Reversing the order to “store the key first, then create” does not remove the gap. A failure can leave an occupied key without the business effect. AWS material treats the key record and the mutation as jointly subject to an atomic commit requirement [2](#ref-12-2).

The two write orders leave different evidence after a crash. If `INSERT ticket` commits alone, the counts are `(tickets = 1, ops = 0)` and redelivery can create a duplicate. If `INSERT operation` commits alone, the counts are `(tickets = 0, ops = 1)`. The operation now blocks a legitimate retry until reconciliation completes or removes the orphan record. This implementation closes both gaps by committing or rolling back both rows inside one same-database transaction.

`TicketStore.create` checks the unique key, inserts the ticket, and records the operation in one SQLite transaction. The transaction acquires write access with `BEGIN IMMEDIATE`. The primary key prevents two rows for the same tenant and key in that database. The algorithm takes a validated Action and an optional idempotency key and returns a resource ID or an explicit conflict. The blind-retry baseline group deliberately omits the key. The idempotency-plus-query group always supplies the original key and checks the operation status first when a timeout leaves the outcome uncertain.

The following excerpt illustrates the transaction in `TicketStore.create`.

```text
BEGIN IMMEDIATE
old = lookup(tenant, key)
if old exists:
    if old.fingerprint != current.fingerprint: reject conflict
    else: return old.ticket_id without inserting another ticket
else:
    insert ticket
    insert operation(tenant, key, fingerprint, ticket_id)
COMMIT
```

The guarantee depends on a single database, a unique constraint, a common key space, and consistent use of the transaction; production implementations wrap all branches in a transaction context manager (committing on normal exit and rolling back on conflict or exception, while the unkeyed baseline bypasses the operation table). SQLite’s account of atomic commit specifies underlying assumptions about locks, file systems, and disk writes [8](#ref-12-8). An ordinary exception rollback test cannot validate every hardware failure. Here an exception after ticket insertion but before key insertion checks that neither commits. The test neither simulates sudden power loss nor establishes disk controller behavior.

A preliminary client lookup that finds no record cannot rule out races. Two calls may both observe an empty result. Enforce mutual exclusion and uniqueness at the service boundary that produces the effect. The test uses 4 threads to deliver 12 requests with one key, then reopens the database. All calls must return the same ticket ID and the business table must contain one row. This supports the local SQLite deduplication invariant without establishing equivalent guarantees for a multiregion remote service.

Key records have a cost. With K retained intents and fixed-size fingerprints and resource references, storage grows linearly with K. A primary key index supports lookup, but lock waits, hot keys, and connection costs require measurement. The example reports neither throughput nor tail latency. Moving to remote storage requires a fresh justification of atomic scope, conflict policy, and retention, even if the class name stays the same.

### 12.3.3 Status Queries Are a Separate Capability

A query should locate the original operation identity whenever possible, rather than perform a fuzzy title search. A title search may mistake another legitimate ticket and cannot reliably distinguish “not created” from “not yet indexed”. The example `query` operation looks up the operation table by tenant and key and compares the fingerprint again. Thus even the query path cannot disguise a same-key, different-parameter request as a success.

A query result must also state its authority. Failure to find a key in the local database can support the conclusion that the local atomic operation has not committed. In a remote system, replica lag, insufficient query permission, retention cleanup, and asynchronous acceptance can all prevent a `404` from supporting the same conclusion. The adapter must distinguish “authoritatively confirmed as not committed” from “no record is visible to me yet”. The latter remains unknown and requires further read-only verification or escalation.

Replica lag provides a concrete false-negative counterexample: the primary database commits ticket 1 while a read replica trails by 400 ms, and a status lookup routed to that replica 100 ms after the primary commit returns `404`. Treating that non-authoritative `404` as `not_committed` and retrying under a rotated key can create a second ticket on the primary. Concluding `not_committed` from an empty business-table lookup requires both an authoritative empty primary read and confirmation that the original request has terminated or can no longer commit.

A query confirming commitment establishes only that the operation had produced the associated resource at observation time. The resource may later change, and cross-step acceptance remains separate. If a retry returns a historical response after another legitimate operation has closed the resource, preserve the creation history and read the current state. AWS’s discussion of late arrivals illustrates why response semantics and resource lifecycles must be defined together [2](#ref-12-2).

This chapter returns `resource_id`, query count, write-attempt count, the termination reason, and event excerpts. A production adapter should also provide observation time, state version, and evidence references. Downstream readers use these fields to judge whether a record belongs to the same operation and whether it is sufficiently fresh.

### 12.3.4 Idempotency Is Not a Permanent Promise of Repeated Responses

A service may cache the initial response, or it may guarantee only that the business effect is not duplicated. These choices produce different recovery experiences. Stripe API v1 documentation states that the same key can return the initial result during its retention period, including some `500` responses. Validation failures and concurrent conflicts that occur before endpoint execution have different retention behavior [4](#ref-12-4). Therefore, “try again until a successful response arrives” cannot be an unconditional algorithm.

When keys have a retention period, queue delay, offline clients, and backup recovery must also be considered. Stripe API v1 gives cleanup after at least 24 hours as a concrete example and states that reusing a key after cleanup creates a new request [4](#ref-12-4). That number is a contract for a particular service, not a default for every idempotency implementation. The local example retains keys indefinitely. It demonstrates stable deduplication without claiming to solve storage governance for indefinite retention.

If recovery may redeliver a very old operation, it should first check the retention window or use a durable business uniqueness constraint, operation archive, and human reconciliation. A missing or expired key must not automatically mean that rebuilding the effect is safe. Likewise, a backup that restores the business table but omits the deduplication table can still break the original invariant. Disaster recovery must treat these records as associated assets.

Dead-letter-queue replay illustrates retention boundaries directly: suppose a write commits remotely before the client crashes, and the message remains queued for 30 hours until an operator replays it. If the remote API purges idempotency keys after 24 hours, replaying the original key may create a second business object unless an authoritative lookup by domain identifier or a durable business uniqueness constraint intercepts it first.

### 12.3.5 Transaction Boundaries Determine What Can Be Recovered

The local transaction covers only tickets and operation records in the same SQLite database. Exporting a JSON file is a later independent action, and reading it from a child process is another action. Putting these steps in one Python function does not enlarge the database transaction. If export fails after the database commits, the correct record is “ticket created, export pending recovery”. Re-running the whole function without distinguishing the boundary turns a local file failure into a duplicate business write.

In the local example, the composite primary key `(tenant, key)` belongs to `operations`. It limits each non-null pair to one operation record. The ticket and its mapping to that key commit together. If a client changes the key on retry, a second ticket can satisfy both tables’ constraints.

Now suppose a local ledger reserves 10 units before calling an independent ticket service. The service commits but its response is lost. The reservation proves only that the ledger committed. To establish the ticket outcome, the caller must obtain evidence tied to the original operation, for example through an authoritative lookup or reconciliation with the service’s event history.

Isolation levels address concurrent visibility, but they do not replace cross-system transactions. PostgreSQL documentation distinguishes Read Committed, Repeatable Read, and Serializable, and requires applications to handle serialization failures and retry the complete transaction from the beginning when necessary [7](#ref-12-7). This does not mean that external notifications carried inside a transaction can be resent unconditionally. A database rollback cannot retract a message already received by another system.

One design stores the business write and the intent to send in the local transaction, then lets a sender deliver it while the receiver deduplicates by stable identity. This requires a durable queue, send records, and a consumer protocol. This chapter does not implement a complete transactional outbox and does not present it as a validated feature. The design reminds readers to model “local commit” and “remote observation” separately. The next section uses Saga and compensation to explain the recovery boundary across services.

### 12.3.6 Check Deduplication Design with an Invariant

For a fixed tenant t, intent key k, and fingerprint f, let R be the set of ticket resources eventually associated with repeated deliveries. Local creation deduplication aims to maintain this invariant: while the original key record remains valid and the server has not bypassed the deduplication path, R contains at most one resource. The invariant constrains the business effect, not the number of requests, and does not require every delivery to receive a response. R may be empty if the business operation has not committed. If the client cannot obtain evidence, its observed state may remain `unknown`.

A second invariant is also required. A key in the same scope must not be interpreted as two different fingerprints. Otherwise the first request creates A, while the second returns the original resource and treats two distinct actions as equivalent without raising an error. Returning “already processed” is insufficient. The server must reject the intent conflict and let the caller determine which approval and parameters should continue. AWS’s discussion of one request identity with different intents describes this boundary [2](#ref-12-2).

Two legitimate, different intents must not be forced together even when their titles and other parameters are identical. Experiment B12-02 uses two keys with the same title and obtains two tickets and two operation records. This is the correct result because the input explicitly expresses two intents. It rejects the simplification that a hash of identical parameters is automatically the business deduplication key. The rule for deciding duplication comes from the business identity contract and cannot be chosen by the executor from textual similarity.

### 12.3.7 Persist the Intent Before Sending the Request

Server-side persistence of deduplication records solves only part of the problem after a request arrives. If the client generates key K before the first send, crashes, forgets K, and uses K2, the server still treats the requests as two events. Intent assignment must therefore precede the first delivery and enter recoverable task state. The system can first create an immutable action snapshot containing the task and plan versions, tool and catalog versions, normalized parameters, approval reference, and key, and only then allow the executor to send.

Here, “immutable” means that once delivery is allowed, the parameters used for the decision do not change in place for the same intent. Otherwise authorization may inspect one title while serialization reads another. A real execution boundary should copy and freeze the request snapshot or use a synchronization mechanism with the same guarantee. The example implementation assumes a trusted caller does not mutate the payload concurrently during execution. It does not turn Python dictionary mutability into a production guarantee.

Request snapshots and diagnostic information should also be separate. Retry counts, connection IDs, and timestamps usually change per delivery and must not be added casually to the business fingerprint, or every retry becomes a conflicting parameter set. Fields that change the business interpretation should be bound, such as tool and catalog versions. If a newer tool changes a default, an old request must not be reinterpreted just because its field names match. Defaults for omitted parameters should be fixed before approval so that approval and execution do not use different behavior.

This distinction is especially important during plan revision. Chapter 10 may change steps that have not executed, but an action that may already have produced an effect must retain its original intent and be checked before recovery. Revised parameters must not be written back into the original object and replayed. If the business really decides to perform a different action, it must explicitly close or hand off the old intent and obtain authorization for the new action. The new intent does not erase the fact that the old intent remains unresolved.

### 12.3.8 Concurrent Duplicate Requests Must Meet at the Commit Boundary

Consider two workers delivering the same key at the same time. If both first cache an in-process “not found” result, create tickets independently, and write the key asynchronously, both effects may be produced. An in-process lock constrains only callers that share that lock. Another process, standby instance, or worker after restart may not be controlled by it. The constraint that prevents duplicate effects must therefore sit at the boundary where the service commits the effect, rather than only in the client retry loop.

The example starts with `BEGIN IMMEDIATE`, then checks the primary key, inserts the ticket, and writes the operation record in one transaction. SQLite documentation states that IMMEDIATE immediately attempts to start a write transaction, and another active write transaction may cause `SQLITE_BUSY`. It is not a cost-free or conflict-free concurrency scheme [10](#ref-12-10). The wait time configured on the local connection is an implementation setting, not a promise that every write completes under every load.

A lock-wait failure must not be unconditionally converted into “the business operation did not happen”. The adapter must know which attempt and transaction phase failed, and whether an earlier delivery remains unresolved. A new connection’s inability to acquire the write lock supports only the conclusion that this connection has not performed a controlled write. It does not prove that another worker did not process the original key. When possible, the service should query the original operation instead of hiding hot-key contention by increasing the lock wait.

If the design first records “in progress” in another table and then calls a remote service, the transaction boundary changes again. Completing the record does not mean that the remote effect completed. A recovery worker sees a record without a terminal state and needs to know whether the original executor is still working, how to obtain the server result, and how to prevent two recovery workers from writing at the same time. Such a design usually also requires durable ownership and a server-side constraint. Adding only a timeout lease field cannot invalidate a request already in flight from the old executor. This chapter does not implement that recovery protocol and does not generalize the local SQLite serial-write result to it.

### 12.3.9 A “Not Found” Query Needs a Complete Evidence Chain

For a query result to support re-execution, it must answer at least three questions. Is the query about the original intent? Does it cover a state source that could have received the original request? Does the observation time allow the original request still to be in flight? A title search does not satisfy the first question. An asynchronous search index does not necessarily satisfy the second. An empty result observed while the original request may still be queued does not satisfy the third. If any one of these is unclear, the empty result means only that this observation found no object.

A finding of `not_committed` needs evidence. A `404` alone is insufficient. A real service might expose an explicit operation state, a rejection record, or a mechanism preventing the original request from committing later. The endpoint contract determines what suffices. In this example no other path can commit asynchronously for the same intent before the local transaction returns. Reading the same database by the original key therefore has a narrow but clear meaning. The result depends on that synchronous assumption.

B12-03 deliberately misclassifies a stale read as `not_committed`. The executor dispatches once more, but reuse of the original key leaves one ticket after two service requests. Server-side deduplication limits some consequences of a faulty query policy without validating it. The same mistake could still create inconsistencies if the key expired, a request bypassed deduplication, or a later action prematurely released resources based on the wrong state.

Even when a query confirms commitment, retain the original key, fingerprint, resource reference, and observation location to establish the link to this intent. Finding a similar ticket is weaker evidence than finding that key K maps to resource 1. Caching that mapping as an immutable account of current state would overlook later closure or revision. Represent historical commitment separately from current resource state.

### 12.3.10 Check the Transaction Implementation Through Four Failure Windows

Trace four failure windows during creation. First, a failure before the database transaction starts leaves storage untouched. Second, if the ticket has been inserted but the key has not, the code must end the transaction with neither committed. Third, after `COMMIT` but before response delivery, the effect exists and the client must verify it by key. Fourth, if the client obtained a resource reference but has yet to record it in task state, recovery must retrieve the original intent without creating a new one.

The existing rollback test covers the second window. The lost-response experiment covers the third. Persisting client task state is an integration requirement for Chapter 23. The runtime implementation is absent, so the fourth window remains unverified. Specifying coverage shows what the tests contribute and prevents a test count from being mistaken for coverage of every crash window.

Python connection management also affects the reliability of this check. `with connection` commits or rolls back a transaction without automatically closing the connection. The official documentation recommends `contextlib.closing` when closure must be managed [11](#ref-12-11). The example explicitly closes connections in the store and simulated ledger to avoid relying on garbage collection. Releasing a connection does not undo a business operation. A committed ticket should survive closure.

Interpret database exceptions according to the interface. SQLite explains that some errors may undo the current statement or roll back the entire transaction. Applications need to determine whether the transaction remains active [10](#ref-12-10). The example’s create method explicitly rolls back and rethrows exceptions without automatically marking them safe to retry. Any finer classification needs evidence specific to the adapter’s driver and transaction controls.

### 12.3.11 Cleanup and Backups Must Preserve Associations, Not Only Objects

An idempotency record can look like a temporary cache, but it identifies redeliveries. Suppose ticket 1 survives cleanup while its operation record disappears. The current implementation treats a redelivery with the same key as unprocessed and creates ticket 2. B12-04 deliberately deletes the operation record from a fresh experimental database and observes the ticket count rise from 1 to 2. This boundary counterexample implements no legitimate time-to-live (TTL) cleanup feature.

Retention must cover the longest possible redelivery window unless another stable business constraint prevents duplicates after cleanup. If deduplication is guaranteed only for a stated period, recovery needs that window and must route older requests to reconciliation. A system that erases verifiable identity history cannot promise every offline client that old keys remain safe indefinitely. Stripe’s retention guidance and AWS’s discussion of late arrivals illustrate this limit [2](#ref-12-2), [4](#ref-12-4).

Backup restoration poses the same risk. Restoring tickets without their matching operation records preserves business objects but changes how redelivery is interpreted. B12-05 uses Python’s `Connection.backup` to copy the local database, then deliberately removes operation records from one copy. After redelivery the paired copy still has one ticket and the mismatched copy has two [11](#ref-12-11). This is a local counterexample involving record associations. It certifies neither production disaster recovery nor crash consistency.

Treat business effects and deduplication evidence as linked recovery objects. Check snapshot times, schema versions, and event positions. Migrations must specify how to interpret old keys and fingerprints. A new normalization algorithm that cannot recognize historical fingerprints may report false conflicts. Ignoring every difference may swallow a genuinely new intent. Store the version explicitly and test migrations without relaxing comparisons ad hoc in exception handlers.

Concretely, each operation record should store `fingerprint_version` alongside `normalized_arguments_digest`. When canonicalization rules evolve from v1 to v2, retries against existing records recompute the digest using the stored v1 rule while new intents compute and persist v2 digests; this avoids false key-conflict rejections during rollout without disabling argument-integrity checks.

### 12.3.12 Request Deduplication and Business Uniqueness Are Different Constraints

Same-key deduplication prevents repeated effects from redelivery of one intent. Business uniqueness determines whether distinct intents may coexist. A rule might allow only one active ticket per application number. If two operators assign different keys to the same application, the idempotency layer sees two intents. A business uniqueness constraint or state check must decide whether to reject the second ticket. The keys alone cannot detect the conflict.

Establish the application identity recognized by the business, then associate action identities with it. The application may span creation, additional materials, and withdrawal. Each action still needs its own idempotency identity. Using the application ID as every action’s key may cause a document update to collide with the creation record. Changing the application ID for each action defeats the business constraint. Define object, intent, and delivery separately.

Database constraints should reflect this distinction. If only one active ticket is permitted per application, enforce the rule on the controlled commit path and specify whether reapplication is allowed after closure or withdrawal. Do not return the original ticket indiscriminately on conflict. It may belong to a different legitimate process that the caller cannot read. Return conflict information within the caller’s permissions and leave the next decision to the business layer. The example has no application number field and tests only request deduplication, leaving stronger domain uniqueness untested.

Acceptance should distinguish two failures. Two tickets under one key indicate failed request deduplication. Two different keys violating the one-ticket-per-application rule indicate a failed business constraint. Both can look like duplicate tickets, but they require different fixes. Check key stability, retention, and atomic recording in the first case, then business object identity and concurrency constraints in the second. Longer retry intervals rarely explain or resolve either identity error.

## 12.4 Retry and Compensation Design

### 12.4.1 Retries Are Decisions Constrained by Conditions

An error code answers only part of the question. The executor must assess outcome certainty, whether the fault may be transient, whether redelivery is safe, and whether authorization and budget remain valid. First determine what the evidence establishes about the original operation. Then decide whether the remaining resources permit another action. Do not bypass an unknown outcome by generating a new intent.

Table 12.2 maps delivery evidence and side-effect certainty to the next execution action.

<a id="tab-12-2"></a>

**Table 12.2** Retry decisions

| Signal | Certainty about the business outcome | Verification | Next action |
|---|---|---|---|
| Trusted adapter proves dispatch never occurred | Confirmed uncommitted | No inference from a timeout is necessary | Retry with the same key within the authorization, write limit, and deadline |
| Timeout or disconnect after sending | Unknown | Check the original operation without creating a new intent | Stop if committed. Preserve uncertainty if unresolved. Retry under policy once noncommitment is confirmed |
| Query timeout or replica returns `404` | Unknown | Authoritative read or later reconciliation | When the query budget runs out, flag for verification without recreating the object |
| `429` or `503` | Depends on endpoint semantics | Determine whether the service may have accepted the request | Follow service retry guidance and budget limits. The status code alone is insufficient |
| Invalid arguments or different arguments under the same key | Rejection or conflict | Inspect the original request, preview, and existing record | Revise the plan and renew authorization. Never mask a conflict by changing keys |
| Service replays a cached `500` | Possibly committed | Reconcile the business object, request, or event | The same key may still return `500`. Never gamble on a second attempt under a new key |
| Cancellation arrives while the operation may be in flight | Unknown or committed | Perform necessary read-only checks | Halt further dispatches. Reversal requires a separately authorized action |

Services may give specific instructions, such as Stripe’s `Stripe-Should-Retry` header. Let the adapter interpret them. A single hard-coded list of status codes cannot apply to all services [5](#ref-12-5). Authentication failures, different arguments under one key, and program defects usually require a change in conditions. Repeating the same request cannot repair them automatically.

The local code catches only two defined transport faults. `NotSubmitted` means the adapter knows delivery did not occur. `AmbiguousTimeout` means the outcome is unknown. Treating general program exceptions as retryable could conceal missing fields or database corruption in a loop and amplify side effects when outcomes are uncertain.

### 12.4.2 Budget Writes, Queries, and Time

Set separate limits on write attempts, queries, and total elapsed time. Count the initial dispatch as a write attempt. A three-attempt cap does not allow three retries after the first attempt. Each delivery here allows up to 3 write attempts and 2 queries under a shared logical deadline of 10 seconds. A runtime would need to persist the aggregate budget across calls. The example totals usage only in the report and enforces no global task allowance.

Backoff increases the interval between attempts. Jitter prevents many clients from resending at once. The local executor illustrates full jitter with capped exponential backoff. After failure n, the delay ranges from 0 to `min(cap, base × 2^(n-1))`. Skip the next write if the wait would cross the deadline. For reproducibility the experiment sets base to 0 and uses a fixed logical clock. Results exclude real waits, network latency, and production retry performance.

AWS engineering guidance explains that independent retries at several layers can multiply downstream requests. Combine backoff with local rate limits and budgets [3](#ref-12-3). For example, if a task queue, an HTTP SDK, and a tool executor each allow up to 3 attempts independently without a shared budget, persistent timeouts can amplify one logical intent into $3 \times 3 \times 3 = 27$ downstream deliveries, overwhelming an already degraded service. Assign retry ownership to one layer and share a single business identity, total attempt cap, and remaining deadline across every redelivery.

Interpret `Retry-After` as a relative delay in seconds or an HTTP date according to the specification, then reconcile it with the local deadline [1](#ref-12-1). Resending after that deadline violates the user’s time budget. The example neither parses HTTP headers nor implements real request timeouts. It cannot interrupt an arbitrary blocked low-level call. A real adapter must propagate the remaining time to connection and read timeouts and verify the outcome after a timeout.

### 12.4.3 Saga Handles Partial Completion with Business Corrections

**Policy rejection after a simulated quota reservation.** The example uses a local ledger with no payment processing. T1 reserves 10 units and commits. T2 receives a definitive policy rejection before creating the ticket. T1 has ended, so its database transaction can no longer roll back. The system issues C1 to release the original reservation and restore a state in which work can proceed.

The original Saga paper divides a long transaction into subtransactions that can interleave with other transactions and provides compensation for partial completion. Compensation corrects the original operation semantically. Other transactions may have observed or changed intermediate state, so the database need not return to its initial state [6](#ref-12-6). Here releasing quota reduces the allocation from 10 to 0 while retaining ledger evidence of both reservation and release.

In Fig. 12.2, execution enters the reservation-release branch only after confirming that the second step did not commit.

<a id="fig-12-2"></a>

![A confirmed failure permits an authorized release of the reservation. An unknown outcome requires a lookup before further writes.](../../images/ch12/figures/Fig-12-02-EN.svg)

**Fig. 12.2** Compensation after a reservation

Compensation is itself an action with authorization, identity, timeout, query, and retry concerns. Releasing a reservation requires a stable compensation identity linked to the original step. Repeated releases must not drive the allocation below zero. The example links the reservation through `saga_id` and changes only `reserved` to `released` under a state condition. Subsequent calls report that release has already occurred. Recovery must use current ledger state. Sending a compensation request alone cannot establish completion.

Compensation in reverse order is common when steps have ordering dependencies, but not every operation has an acceptable inverse. Sent notifications, data already downloaded by external users, and actions beyond a revocation window may allow only an explanatory or corrective follow-up. Before execution, designers must decide which steps may later be compensated, which should be deferred, and who owns disposition when recovery is incomplete. Naming a function `rollback` does not create these capabilities.

### 12.4.4 Compensation Failure Must Be Preserved as a Result

Inject a failure into C1. The business still has 10 units allocated. The system must neither mark the Saga rolled back nor retry indefinitely until the logs look successful. The example retains the `reserved` record and writes `manual_review / C1_unavailable`. The operator receives the reservation identity, remaining allocation, compensation error, and verification method and can resume under the original compensation identity once conditions recover. Here `manual_review` is a local proposal, outside the book’s shared enumerations.

Compensation could fail long before modern APIs existed. In “Other Errors,” the original Saga paper discusses errors in compensation code that prevent further progress and suggests alternative code or human intervention [6](#ref-12-6). This limitation rules out any promise of automatic recovery for every cross-service transaction. A production coordinator also needs durable progress records, ownership of recovery, and concurrency control. The function here illustrates one known failed step and its compensation branch. It implements none of those coordinator features.

If T2 times out instead of definitively rejecting the operation, releasing T1 immediately may leave a created ticket without its required reservation. Verify the original step before triggering compensation. For an unknown T2 outcome, retain the original reservation and association and query the ticket operation. Proceed only when a known state and the business rules permit compensation. An unresolved record reflects the business facts more faithfully than an apparently tidy ending unsupported by evidence.

Once `C1` fails and records `manual_review / C1_unavailable`, the handoff to Chapter 13 and human remediation must support safe continuation. After service availability returns, an operator should verify that the reservation still stands in `reserved` and has not been consumed by another workflow before reissuing idempotent release under the original `saga_id`, avoiding both double release and releasing quota backing an active ticket.

### 12.4.5 Cancellation Stops Future Work but Preserves History

A cancellation signal and business compensation are different. Cancellation may ask the executor to stop deliveries that have not started, stop later plan steps, or stop showing stale results to the user; it does not make a committed transaction disappear. Depending on when the signal arrives, the executor faces three distinct paths.

First, if cancellation arrives before initial dispatch, no remote request has been sent, so the executor can abort locally with zero external effect. Second, if cancellation arrives while a request is in flight or after a lost receipt, the executor halts further write retries, retains the original idempotency key, and runs bounded authorized read-only lookup to check whether commitment occurred. Third, if commitment is already confirmed, the system must not report a rollback; it surfaces the committed `resource_id` and leaves any reversal to separately authorized business compensation.

The example checks cancellation before dispatching a write. After a lost response following commitment, it permits necessary status queries even if the caller cancels at that point. The test explicitly requires the ticket to survive. In a deployed system, the runtime must coordinate the scope of cancellation, event ordering and authorization for status queries. This chapter supplies consumer requirements without introducing public event names. Compensation after cancellation still depends on business authorization. Cancellation grants no blanket permission to reverse operations.

### 12.4.6 Per-Delivery Budget Is Not the Whole Task Budget

Suppose each execute call allows 3 attempts and the queue delivers the same task 4 times. Resetting the counter on each call permits up to 12 attempts. In boundary case B12-06, every attempt fails before transmission. The service receives 0 requests, yet the client consumes 12 write attempts. Even with no business effects, this shows why a per-call budget cannot bound recovery costs for the entire task. More generally, if each delivery resets a per-call cap of $m$ attempts, $d$ deliveries can accumulate up to $dm$ write attempts.

A production runtime must persist budget ownership alongside the business identity and update the remaining allowance before allocating another attempt. Workers need a shared, auditable total. Each cannot assume it still has three attempts. These semantics must align with runtime scheduling, cancellation, and recovery mechanisms. Automatically granting a fresh budget on client restart or a change of plan version would undermine the original cost limit.

Suppose two workers each read a remaining allowance of one. If they check and decrement in separate operations, both may dispatch. The budget store must condition the decrement on a positive balance and an unexpired deadline in one transaction. A crash after reservation but before transmission may consume a unit without producing a request. The record therefore distinguishes a reservation from a transmission and a confirmed effect. Releasing a reservation requires evidence that the corresponding request cannot still take effect.

Time limits also have different scopes. The user task deadline, authorization expiry, service request timeout, and query waiting period may all differ. The next write must satisfy every applicable limit. Time left on the task does not imply that approval remains valid. A separate policy determines whether read-only verification may continue after write authorization expires. When the outcome is uncertain, stopping writes leaves a duty to reconcile. Hand off the remaining observations with the original identity.

### 12.4.7 Define Compensation Success in Business Terms

A successful compensation response does not necessarily show that the business state has recovered. For the quota mock, acceptance requires the original reservation to reach `released` with zero occupancy. If compensation was only accepted by a queue, state verification must still wait. Likewise, adding a “canceled” note to a ticket may not change its current state. Compensation acceptance must read the affected business object, rather than relying on a function name or log wording.

Multistep compensation also depends on preconditions and concurrent visibility. In the quota-and-ticket sequence, if ticket creation `T2` times out with an unknown outcome and the coordinator prematurely runs `C1` to release the 10-unit reservation, a committed ticket can be left without its required quota backing.

Saga permits compensation to interleave with other transactions, and the original paper offers no guarantee that other observers cannot see intermediate states [6](#ref-12-6). If another concurrent workflow already observed the 10-unit reservation before `C1` executed and made scheduling or approval decisions from it, checking only that the outstanding reservation returned to zero allocated units cannot erase downstream inconsistency. Compensation acceptance must therefore evaluate both final object state and intermediate-visibility assumptions across steps.

### 12.4.8 Choose Between Query-First and Direct Redelivery

The idempotency-plus-query group queries first after a timeout to make the relationship between observation evidence and side effects explicit. It does not claim that every unknown result must be handled through a query. If an endpoint guarantees that replaying the same key will not add the intended effect, the key remains valid, and parameters and authorization are unchanged, a client may replay the original key within budget. RFC retry semantics for idempotent methods and AWS guidance on caller request identity support this conditional approach [1](#ref-12-1), [2](#ref-12-2).

The choice depends on the service’s actual capabilities. A query endpoint may be independently available, cheaper, and able to return a clear terminal state, making it useful for avoiding another write. A service may instead provide reliable same-key replay while queries are temporarily unavailable, in which case waiting for a query is not the only way to make progress. Both paths depend on the original intent identity. “Direct redelivery” must not be replaced with “try again with a new key.”

The engineering trade-off hinges on write cost versus read authority. When a write endpoint is tightly rate-limited or runs expensive downstream checks while a primary-backed operation-status endpoint is cheap and authoritative, query-first conserves write quota and separates in-progress work from committed effects. Conversely, when a service exposes only a synchronous idempotent write endpoint with verified key retention and no dedicated status API, budgeted same-key replay avoids stalling on an absent query path.

If the service replays a cached `500`, another call with the same key may add neither side effects nor business evidence. Further spending of the write budget may be pointless. Reconcile objects or events instead [4](#ref-12-4), [5](#ref-12-5). Once the key falls outside its retention window, the earlier safety assumption also lapses. Past support for idempotency cannot justify continued replay. Assess safety and the ability to make progress separately.

Accordingly, this chapter’s implementation uses the conservative query-first strategy and stops when the query remains unknown. It is a narrowly defined execution strategy. An extension that replays the same key after a query failure must state the endpoint guarantee and key-retention conditions, add budget and cached-error tests, and report observations separately. An unexecuted local path cannot be used to explain existing experimental output.

### 12.4.9 A Stop Path Should Leave a Task That Can Be Continued

Budget exhaustion, expired authorization, a key conflict, and failed compensation can all halt automation. Each requires a different handoff. For an unknown outcome with no budget left, provide the original intent, write and query counts, and the next verification entry point. If authorization expires before a confirmed nondelivery, retain the preview for a fresh, valid approval. For a key conflict, show how the two request versions relate without selecting one argument set unilaterally.

The stop reason determines which actions remain safe in Chapter 13. With `budget_exhausted_unknown` only read-only verification under the original key is permitted. The state `grant_expired_uncommitted` requires a new preview and fresh authorization. An `idempotency_conflict` suspends retries until the parameters have been compared. If `compensation_failed`, the residual allocation remains linked to the original `saga_id` until the conditions for release have been verified. Keeping these stop states separate prevents recovery from overstepping authorization boundaries.

“Please retry” is an inadequate handoff. The operator needs to know which facts are established, which states remain beyond the client’s view, and whether the next step could produce another side effect. If the original ticket was committed, the operator may only need to confirm it and resume approval. If compensation left 10 units allocated, the operator must also check the original reservation and release conditions. A generic failure message erases those distinctions.

A record that allows work to resume should carry as little sensitive data as possible. Resource references, fingerprints, essential versions, error classes, and evidence locations usually suffice. There is no need to copy entire policies or credentials. Business and governance policies still determine retention and access. Chapter 12 supplies action facts. Chapter 13 uses them with task acceptance criteria to select a recovery path. This handoff neither permits the executor to declare an unknown outcome successful nor obliges it to continue indefinitely whenever a stop condition occurs.

## 12.5 External-Operation Fault Experiments

### 12.5.1 Inputs, Groups, and Observation Method

The first experiment compares the blind-retry baseline group with the idempotency-plus-query group. Each of the five local tasks represents one business intent to create a single ticket with status `open`. This experiment checks ticket counts and write state; whether approval has been granted must be read separately from the approval record. Each group receives 7 deliveries, including one duplicate each for two tasks. The task IDs run from `Ch12-local-001` through `005`. Do not pool them directly with other chapters’ task sets to compute a success rate.

Both groups use the same `TicketStore` implementation and fault script, with separate fresh databases. The blind-retry baseline group deliberately sends no idempotency key and performs no state query, continuing after the specified transport error. The idempotency-plus-query group carries the original key and queries state first after an uncertain timeout. The comparison is between two execution strategies, not separate estimates of the causal contribution of the key and the query. Separating those contributions would require an additional idempotency-only group and a separately documented design.

The fault script injects failures at commit boundaries. `after_commit` raises after the database commit to simulate a lost response. `before_send` fails before storage is called and provides trusted evidence of non-delivery. Duplicate deliveries reuse the original business intent. The unavailable-query sample makes both state queries return `unknown`. The script does not cut a real network and does not involve a model. SQLite writes, queries, file export, and fixed-program reads do run locally.

Each delivery allows at most 3 write attempts, 2 queries, and 10 logical seconds. Test faults incur no real wait. The logical clock stays at 0 and the backoff base is 0. The budget therefore tests call counts and decision paths and yields no measurement of actual timeout latency. A separate test advances the clock to check that dispatch stops at the deadline. It does not measure the ability to interrupt requests.

Observe executor returns and business effects separately. After each sample, the program independently queries SQL for the actual row count in the business table. A return of `status == committed` alone cannot establish uniqueness. The numerator for tasks with exactly one effect counts tasks with precisely one ticket in the table. The denominator is fixed at 5 intents per group. Extra effects sum `max(ticket count−1, 0)` over intents. Duplicate service requests sum `max(requests actually received by the service−1, 0)` over intents. Write attempts include failures before transmission and must be distinguished from requests the service receives. Unknown outcomes are counted per delivery, with 7 deliveries per group.

### 12.5.2 Runs and Results

The local simulation ran on November 2, 2026, on Windows 10 build 19045 with Python 3.11.11 and SQLite 3.45.3. Each condition used a separate database. The experiment recorded return values and database observations separately.

Each run used a fresh database. The record for each condition includes the inputs, environment, implementation version, client responses, and ticket counts read directly from the service database. This separation prevents residual data or a successful return code from determining the outcome.

If a query returns no result, check the original operation key and the service’s response cache policy. Changing the key before establishing what happened can produce a second effect [4](#ref-12-4), [5](#ref-12-5).

Table 12.3 reports ticket counts for the five business intents. Repeated deliveries of the same intent do not increase the denominator.

<a id="tab-12-3"></a>

**Table 12.3** Business effects by fault scenario

|Task scenario|Blind-retry baseline group (tickets)|Idempotency-plus-query group (tickets)|Idempotency-plus-query group (observed state)|Explanation|
|---|---:|---:|---|---|
|001 Lost response after commit|2|1|`committed`|One write and one query recovered the original result in the idempotency-plus-query group|
|002 Duplicate delivery|2|1|`committed` twice|Both requests returned the same ticket|
|003 Confirmed unsent|1|1|`committed`|The first attempt never reached the service. Both groups continued within budget|
|004 Lost response and unavailable queries|2|1|`unknown`|The idempotency-plus-query group neither creates a second ticket nor falsely reports success|
|005 Lost response and duplicate delivery|3|1|`committed` twice|The status query and the later duplicate delivery returned the same ticket|

In aggregate, the blind-retry baseline group produced 2, 2, 1, 2, and 3 tickets across the five intents (10 total), leaving only 1/5 intents with a unique effect and 5 extra effects; the idempotency-plus-query group produced 1 ticket on every intent, achieving 5/5 with 0 extra effects.

Across deliveries, blind-retry made 11 write attempts with 10 requests reaching the service (excluding the unsent failure on 003), including 5 duplicate service requests, whereas idempotency-plus-query made 8 write attempts, 7 service receipts (2 duplicate service requests), and 4 queries. Idempotency-plus-query retained `unknown` on 1/7 deliveries, while every blind-retry delivery received a success response despite creating five duplicate tickets.

The two observations for scenario 004 come from different permission boundaries: a post-hoc reviewer can read the database directly, whereas the executor at runtime could only gather evidence through the unavailable query interface. Even if the Chapter 22 runtime cancels the wait at that point, Chapter 23’s event log must still retain the original operation key and pending state so recovery can reconcile against them.

A response-only success metric would reward the wrong strategy. The idempotency-plus-query group’s `unknown` result does not mean that no ticket exists in the business table; it indicates insufficient client evidence for completion. Report side-effect uniqueness, observation certainty, and budgets together, with explicit denominators. These five fault inputs demonstrate mechanisms. They are not a random sample and support no calculation of model capability, confidence intervals, or external service reliability.

### 12.5.3 Successful and Failed Compensation

The compensation experiment uses separate simulated ledgers for successful and failed compensation. Each fixed scenario runs once. Both reserve 10 units and receive a policy rejection at T2 before ticket creation. Only C1 availability differs. SQL readback of the original reservation and durable handling record determines success independently of whether the function returns.

Three execution paths distinguish successful compensation, failed compensation, and idempotent replay. In the successful branch, the reservation transitions from `reserved` to `released`, the durable record writes `compensated / C1_release_committed`, and allocated quota drops from 10 to 0. In the failure branch, the ledger retains `reserved` with 10 units allocated and records `manual_review / C1_unavailable`, preserving residual business state for Chapter 13 acceptance and human triage; this expected failure evidence must remain in summaries and must not be counted as a rollback.

In a third repair-and-replay unit test on the same ledger, the script injects `C1` unavailability, restores availability, and invokes release twice under the same `saga_id`. SQL readback confirms that the state transitions once and final allocation stays 0 without over-deducting to `-10`. This supports idempotency of the local conditional update without establishing full Saga coordinator correctness under crashes, competing recovery workers, or cross-service delays. The original implementation has no recovery scheduler, human ticketing system, or unbounded background retries.

### 12.5.4 Reference Adapters for Files and a Fixed Program

Four local reference-adapter tests isolate distinct containment and atomicity boundaries. First, the file-export test creates one ticket, writes a temporary file, atomically replaces `tickets.json`, and runs a fixed trusted subprocess with `shell=False` that outputs `{"ticket_rows": 1}`, verifying post-replacement file integrity and reader behavior while atomic visibility is provided by the rename mechanism itself (without cross-resource atomicity with SQLite). Second, the path-traversal test submits `../escape.json` and requires rejection before opening any file.

The third and fourth tests verify same-database rollback and concurrency uniqueness: a midtransaction failure injected after ticket insertion and before key insertion must leave zero rows in both tables, and concurrent redelivery of 12 same-key requests across 4 threads must leave one ticket after reopening the database.

Atomic file replacement and cross-resource atomic commitment must remain distinct: writing a temporary file before rename prevents readers from seeing truncated JSON, yet the SQLite commit and the `tickets.json` export remain two separate failure domains. If the process exits after SQLite commits and before rename completes, recovery regenerates the export from confirmed database state rather than calling ticket creation again. These checks verify narrow local reference adapters and do not cover untrusted program isolation, malicious link races, surviving subprocess trees, real network timeouts, power loss, or long-term key cleanup.

### 12.5.5 Finding Where Guarantees Break Down

The first two experiments illustrated protection and compensation under controlled conditions. Six fixed inputs probe the limits of those conditions. Each uses a fresh local database. Abnormal queries and missing records are explicit fault injections. Operation records are deleted only in this run’s directory. This is no storage cleanup API and touches no existing user business data.

The first input makes the first query after a timeout inconclusive and restores the second. The trace contains one dispatch, one timeout, and two queries yielding `unknown` then `committed`. The business and operation tables each contain one row. No extra write occurs. The added opportunity to observe is budgeted. This case uses one more query than 001. Unlike 004, query service recovers before budget exhaustion. Treating all three as a single “timeout success” would obscure these differences.

The second input uses the same title for two explicit business intents. SQL shows two tickets and two operation records with distinct resource IDs. This tests the definition of identity. An acceptance script demanding one ticket per title unconditionally would reject a legitimate request. The number of intents determines the criterion. Deduplicate one intent across deliveries and allow distinct intents to complete independently.

The third input deliberately makes the query adapter incorrectly report confirmed noncommitment. The executor sends a second request with the same key. The service receives two requests, yet the business table contains only one ticket. This sample preserves evidence of both an adapter defect and server-side protection. It cannot justify driving recovery from stale queries. It shows only that another constraint blocked duplicate creation on this local path while the key remained valid.

The fourth input creates one ticket normally, loses the key record, and redelivers under the original key. The result is two tickets and one new operation record. The client can still receive `committed` even though the original guarantee of a unique effect has failed. Checking only the returned status or the absence of duplicate primary keys in the operations table misses the problem. The business effect was duplicated without violating the primary key constraint.

The fifth input checks whether restored data remain paired. The program makes two copies of the same committed database, keeps one intact, injects a missing operation record into the other, and redelivers to each. The intact copy retains one ticket. The mismatched copy has two. Recovery acceptance must include redelivery. Opening the backup or checking that ticket rows survived is insufficient. The test did not simulate power loss, cross-machine transfer, or concurrent backup loads, so its conclusions cannot extend to those settings.

The sixth input calls the executor four times, each time failing before dispatch. Raw output shows 12 write attempts, 0 service receipts, and 0 business effects. The reset exposes a scope problem. Every call respects its three-attempt cap while the task as a whole exceeds three attempts. This counterexample informs the contract requirement for a runtime-defined budget across deliveries. Changing the reporting denominator to “per call” would conceal the cumulative cost.

Table 12.4 summarizes the six boundary inputs, their observed outcomes, and the scope of conclusions they support.

<a id="tab-12-4"></a>

**Table 12.4** Boundary cases and the limits of the evidence

|Boundary input|Observed business outcome|Supported conclusion|Unsupported conclusion|
|---|---|---|---|
|B12-01 Query recovery|1 ticket, 2 queries|`unknown` can become `committed` within budget|Probability of real network recovery|
|B12-02 New intent with identical arguments|2 tickets, 2 key records|Identical arguments do not establish identical intent|Reliable deduplication by arbitrary text similarity|
|B12-03 Misleading stale read|2 service receipts, 1 ticket|Server deduplication under the same key limits some consequences|Stale queries are authoritative evidence|
|B12-04 Lost key record|2 tickets, 1 new key record|The guarantee depends on retaining identity history|Safe removal of expired key records|
|B12-05 Mismatched restored records|1 ticket in the intact copy, 2 in the mismatched copy|Recovery must check the link between business records and keys|Production disaster recovery has passed acceptance|
|B12-06 Budget reset across deliveries|12 attempts across 4 calls|A per-call budget cannot represent the task total|A durable global budget is implemented|

The six records are linked to the databases used for this run. Each fixed input ran once. A counterexample that behaves as predicted does not count as business success. Keep these inputs separate from the five intents in Section 12.5.1. Review each input, business table, and scope of inference. In particular, retain evidence of failures such as B12-04/05, where a response arrived despite duplicate effects.

These six cases distinguish failures of effect uniqueness, outcome verification, identity handling, and task-level budget enforcement, corresponding to the conditions underlying idempotency-plus-query execution: bounded query recovery, intent identity distinct from argument text, authoritative readback, durable key retention, paired backup restoration, and persistent task-scoped budgets.

### 12.5.6 Recheck an Unknown Result from Primary Evidence

In reviewing the results, distinguish what the runner observed from what the acceptance script permits one to infer. For the original run of scenario 004 in the idempotency-plus-query group, first check the JSON for just one write attempt, two queries, and a final `unknown` result. Then use the recorded database path to read the business table. Finding one ticket is consistent with the client’s `unknown` result. The reviewer with local database access obtained evidence that the client lacked at the time.

An independent check uses a read-only database connection without importing the executor. It checks 10 input/group pairs and two Saga branches, verifies that 004 retains `unknown`, and checks the write and query budgets for each call.

Ticket counts come directly from the database. The script compares observed values against the prespecified fault criteria without inferring counts from the JSON effects field. Missing inputs, duplicate report rows, or unexpected business table counts trigger errors. For the Saga branches it compares the original reservation state, remaining allocation, and durable handling records to avoid relying on a single return code.

This check assumes that the reviewer can read the local experimental database and that no other program modifies it during verification. It provides no side channel for querying remote services. Ordinary model calls must not receive this local read access. Moving a report to another machine requires transferring the associated databases and updating explicit path mappings. JSON alone cannot reproduce SQL evidence. Delivering evidence access alongside the execution environment gives independent reviewers readable objects to inspect.

### 12.5.7 From Failure Evidence to Design

The comparison does not justify applying this executor to every write API. The service must support verifiable intent identity, the local key and effect must commit in a controlled transaction, queries must distinguish unknown from absent, and authorization and budget must remain valid before redelivery. If any condition is missing, the safe choice may be to stop automated writes and preserve a record for reconciliation.

In deployment readiness, these four prerequisites serve as an admission checklist for this query-first execution strategy: enable automated recovery on a write endpoint only after verifying intent-key deduplication, atomic or contract-level key recording, authoritative status lookup, and shared task-level budgets. When no dedicated status API exists, evaluate reliable same-key replay within key retention per Section 12.4.8; whenever deduplication or budget prerequisites are absent, degrade to a single controlled attempt and hand unresolved outcomes to Chapter 13 for verification and human reconciliation.

The chapter makes no claim of inherent remote exactly-once execution. Duplicate deliveries still occur, effect deduplication depends on specific storage and contracts, and observations may remain inconclusive. Before deployment, repeat these fault paths with real adapters, verify service versions, concurrency, key retention, and recovery semantics, then obtain independent review and security assessment.

Cases 004 and 005 in Table 12.3 each leave one ticket in the idempotency-plus-query group. In 004, queries are unavailable and the client must retain an `unknown` result; in 005, duplicate deliveries can be linked to the original resource. This pairing (same commit, different observations) complements Eq. (12.1) (same observation, different commits): inferring client success in both cases from identical database counts would give the executor knowledge available only in retrospect, so every judgment must specify the observer and decision time.

## 12.6 Summary and Action Checklist

The execution layer turns authorized intent into an observable external action that can be constrained and handed off. A reliable final state may be committed, explicitly uncommitted, in conflict, or awaiting reconciliation. Preserving uncertainty prevents retries, plan recovery, and human intervention from producing mutually contradictory accounts of the same operation.

For each new tool, inspect the side-effect register. Are the resource and tenant explicit? Is the preview bound to the actual arguments? Does the idempotency key identify the original intent? Is the status query authoritative? Do retries share a budget? Is there a durable record of residual effects after failed compensation? Response text alone, without an object that can be read back, gives insufficient evidence of business completion. If cancellation follows commitment, hand off the actual effects before considering reversal.

Give [Chapter 13](ch13_action_traces_recovery.md) the original action, tool version, business key, events, resources, and verification outcomes for cross-step acceptance and recovery decisions. Convey durable event and recovery deduplication requirements to [Chapter 23](../part6/ch23_sessions_events_state.md) and align cancellation with [Chapter 24](../part6/ch24_streaming_interrupts.md). [Chapter 28](../part7/ch28_reliability_failure.md) extends fault coverage. [Chapter 29](../part7/ch29_security_safety_alignment.md) covers permissions and isolation of untrusted code.

### 12.6.1 Key Terms

Table 12.5 summarizes key terms and common distinctions used when auditing action records. Its nine terms span three auditing dimensions: side effect, transaction boundary, and compensation define the physical and semantic scope of external state changes; business intent, idempotency, and idempotency key define identity mapping across deliveries; unknown outcome, retry budget, and cancellation bound control decisions under observational uncertainty.

Three confusions recur in post-incident reviews. First, unknown outcome does not mean failure: a timeout or unavailable query establishes only that the observer lacks commit evidence, and treating it as failure under a new key creates duplicate writes. Second, idempotency does not require identical response text across retries: repeating one intent prevents duplicate business effects even if response bodies or timestamps vary. Third, cancellation does not roll back history: cancellation stops future dispatches, whereas committed external facts require authorized status checks and separate business compensation.

<a id="tab-12-5"></a>

**Table 12.5** Key terms and common distinctions

|Concept|Technical term|Meaning and common pitfalls|
|---|---|---|
|Observable change|side effect|A change to externally observable state. Even a read may create an audit or billing record|
|Repeat behavior|idempotency|Repeating the same request adds no intended business effect. Responses may differ in wording|
|Logical operation|business intent|One operation the user wants to occur, distinct from each network delivery|
|Intent identifier|idempotency key|A stable key identifying the same intent within the agreed scope and retention period|
|Insufficient evidence|unknown outcome|Current evidence cannot establish commitment. Failure has not been established either|
|Atomic scope|transaction boundary|The scope a particular storage system commits or rolls back as a unit|
|Corrective action|compensation|A later semantic correction to an already committed effect. The original world state may be unrecoverable|
|Resource allowance|retry budget|Explicit limits on writes, queries, time, and other resources|
|Stop request|cancellation|A request to halt subsequent work. Historical side effects remain|

### 12.6.2 Limitations

The fault-injecting transport is a deterministic mock. Persistent business writes, files, and fixed programs use local reference adapters. There are no actual model measurements or external production data. Input size and fault coverage cannot support inferences about production reliability. The experiments excluded real HTTP faults, process crashes or power loss, multiregion concurrency, actual TTL cleanup and production disaster recovery, a full Saga coordinator, and an untrusted-code sandbox. Key loss and mismatched backups were local injections only. A fixed logical clock cannot establish real latency bounds, and ordinary file replacement cannot establish cross-resource transactions.

The example uses the Chapter 11 identifier `ticket.create@1.0 / ch11-v1`. Downstream verification and runtime consumers (Chapters 13 and 23) have not yet validated this local business-outcome schema or key-based lookup interface.

The retained `(tenant, key)` mapping lets concurrent deliveries of the same intent recover one ticket ID when they use the same key, fingerprint and transaction path. Removing the mapping or changing the key permits another creation even though the primary key remains unique. An audit therefore needs to count effects for the original intent, as illustrated in [Chapter 37](../part9/ch37_agent_testing.md).

Without a shared transaction protocol across independent services, local table uniqueness cannot observe remote commit state; confirming commitment or refusal requires an authoritative remote lookup, reliable same-key replay within key retention, or independent event reconciliation tied to the original operation identity.

When execution ends in `unknown`, Chapter 12 hands an unresolved record into the acceptance workflow of [Chapter 13](ch13_action_traces_recovery.md), carrying at minimum the action ID, tool version, original idempotency key, `normalized_arguments_digest`, observed status `unknown`, write and query counts, last query error, and next verification owner. The handoff contract requires that Chapter 13 neither mark the task accepted without authoritative external evidence nor bypass uncertainty by rotating to a new key; Chapter 13 should hold acceptance pending until authoritative readback resolves the outcome or escalate for human reconciliation. A missing receipt alone cannot authorize a second write.

## References

Unless otherwise noted, online documentation was accessed on 2 November 2026. Check the applicable version when integrating a live service.

<a id="ref-12-1"></a>

[1] Fielding R T, Nottingham M, Reschke J (eds) (2022) *HTTP Semantics*. RFC 9110. DOI: 10.17487/RFC9110. See §9.2.1–2, §10.2.3, §13.1.1, and §15.3.2–3. [RFC 9110](https://www.rfc-editor.org/rfc/rfc9110.html)

<a id="ref-12-2"></a>

[2] Featonby M (2021) *Making retries safe with idempotent APIs*. AWS Builder Center. Accessed 30 December 2026. See caller request identity, ACID, semantic equivalence, late arrivals, and differing intents. [Article](https://builder.aws.com/content/3Ev0BENTyBr0XxzRk5FDZzgNYos/making-retries-safe-with-idempotent-apis)

<a id="ref-12-3"></a>

[3] Brooker M (2019) *Timeouts, retries, and backoff with jitter*. AWS Builders’ Library, 5 December 2019. See the discussion of retries across layers, local budgets, and jitter. [Article](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/)

<a id="ref-12-4"></a>

[4] Stripe (n.d.) *Idempotent requests*. API Reference, continuously updated. See the official API v1 discussion of caching, parameter comparison, retention, and when execution begins. [API reference](https://docs.stripe.com/api/idempotent_requests)

<a id="ref-12-5"></a>

[5] Stripe (n.d.) *Advanced error handling*. Continuously updated official English documentation. See Network errors, Server errors, Idempotency, and Stripe-Should-Retry. [Documentation](https://docs.stripe.com/error-low-level?locale=en-US)

<a id="ref-12-6"></a>

[6] Garcia-Molina H, Salem K (1987) *Sagas*. Proceedings of ACM SIGMOD, pp 249–259. <https://doi.org/10.1145/38713.38742>. See compensation and intermediate visibility on printed page 250 and Other Errors on pages 254–255.

<a id="ref-12-7"></a>

[7] PostgreSQL Global Development Group (n.d.) *PostgreSQL 18 Documentation: 13.2. Transaction Isolation*. See isolation levels and transaction retries after serialization failures in the official documentation. [PostgreSQL 18](https://www.postgresql.org/docs/18/transaction-iso.html)

<a id="ref-12-8"></a>

[8] SQLite (n.d.) *Atomic Commit In SQLite*. Continuously updated official documentation. See §1, §2, §3, and §9. The explanation here concerns rollback mode and cannot be read as WAL implementation details. [SQLite documentation](https://www.sqlite.org/atomiccommit.html)

<a id="ref-12-9"></a>

[9] Python Software Foundation (n.d.) *subprocess — Subprocess management*. Official Python 3.11 documentation. The retrieved page displayed 3.11.18. See the run timeout and Security Considerations. [Python 3.11](https://docs.python.org/3.11/library/subprocess.html)

<a id="ref-12-10"></a>

[10] SQLite (n.d.) *Transaction*. See read and write transactions and IMMEDIATE in §2.1–2.2 and error handling within transactions in §3 of the official documentation. [SQLite documentation](https://www.sqlite.org/lang_transaction.html)

<a id="ref-12-11"></a>

[11] Python Software Foundation (n.d.) *sqlite3 — DB-API 2.0 interface for SQLite databases*. Official Python 3.11 documentation. See Connection.backup, the connection context manager, and transaction control. [Python 3.11](https://docs.python.org/3.11/library/sqlite3.html)
