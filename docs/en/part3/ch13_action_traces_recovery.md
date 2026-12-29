# Chapter 13: Action Traces, Verification, and Recovery

## Abstract

An action trace records what a system did. Acceptance assesses the evidence for a specified goal. This chapter distinguishes events, states and causal attribution, derives checkable conditions from goals and relates recovery decisions to incomplete observations. Twenty simulated traces compare status-code judgments with business reads and expose the sources and verification costs of mistaken completion claims.

## Keywords

Action traces · Data provenance · Outcome verification · Acceptance evidence · Compensation · Human escalation

## 13.1 From Action Records to Goal Acceptance

### 13.1.1 Events, States and Causal Attribution

An event claim concerns whether an operation occurred. A state claim asks whether an object met a condition at a given time. An attribution claim asks whether a particular operation caused the change. These claims often appear in one report but require different evidence. A submission receipt can establish that a submission occurred without ruling out a later withdrawal. Reading the current state may confirm activation without distinguishing an agent’s action from an administrator’s independent intervention.

A trace connects activities, participants and products. Provenance models distinguish an activity’s use and generation of entities and identify responsible agents [2](#ref-13-2). Distributed tracing uses correlation identifiers to organize work across services [4](#ref-13-4). A shared trace identifier helps locate records but does not establish that they all concern the same business object. Queue redelivery, batch writes and human takeover can all change the correspondence between technical requests and business operations.

Suppose a user asks for a document to be made public by a given date. A publication event can support a claim about the deadline. Present access also depends on access policy and caches. If the document must remain public for a week, two successful access checks establish availability only at the sampled times. A continuity claim requires a complete change history spanning the interval or an agreed sampling criterion for a measurable service objective. The temporal quantifier changes the evidence required.

### 13.1.2 Strength of Evidence and Decidability

Let $E$ be evidence screened for provenance, scope and validity. Let $\mathcal H(E)$ contain the histories consistent with that evidence under stated system assumptions, and let $g(h)$ mean that history $h$ satisfies the goal. For a nonempty set of histories, three cases arise.

$$
J(E)=
\begin{cases}
\mathrm{pass} & \forall h\in\mathcal H(E),\ g(h),\\
\mathrm{fail} & \forall h\in\mathcal H(E),\ \neg g(h),\\
\mathrm{unknown} & \text{otherwise}.
\end{cases}
\tag{13.1}
$$

If two compatible histories disagree on the goal, obtaining more logs common to both cannot resolve the uncertainty. A useful query distinguishes them. For example, three successful receipts cannot rule out a fourth, unintended object in a batch that should contain exactly three. A complete listing scoped to the batch permits checks for both omissions and excess deliveries.

Consider a concrete three-ticket batch counterexample. Suppose an executor holds success receipts for `T1`, `T2`, and `T3`, after one timed-out retry during the third step. Current evidence fits both history $h_1$, where the server holds exactly `{T1, T2, T3}`, and history $h_2$, where the retry created an unintended fourth ticket `T4`. Re-reading HTTP logs for `T1` through `T3` produces identical output under both histories and leaves both histories compatible with the evidence. An authoritative listing scoped to the logical batch ID with pagination-completion confirmation suffices to distinguish $h_1$ from $h_2$ and resolve `unknown` to `pass` or `fail`.

If no history is compatible, the verifier must investigate conflicting sources, time boundaries or faulty assumptions. Universal statements over an empty set are vacuously true, so applying Eq. (13.1) directly would establish both success and failure. A practical verifier need not enumerate histories. Section 13.3 uses a conservative implementation that qualifies the evidence package as a whole before testing business conditions. Missing required evidence yields an unknown result even where some local facts are established.

### 13.1.3 Why a Saved Ticket Was Never Submitted

An enterprise policy research and ticketing assistant receives a task. “Use the existing policy interpretation to submit a ticket with supporting materials to the policy team.” It saves the title and body. The tool returns HTTP 200 and a ticket ID. The assistant immediately reports completion. The user opens the ticket and finds it still labeled “Draft,” with the submit button visible. This is a hypothetical enterprise scenario.

The tool response may be completely accurate for its own contract. If the endpoint saves drafts, 200 can accurately represent request success. The error occurs higher up, where the system treats evidence of one successful operation as proof of the entire goal, including submission, ownership, and materials. RFC 9110 defines 200 in terms of request semantics. It explicitly defines 202 as acceptance for processing before processing has finished [1](#ref-13-1). Mapping those protocol statuses to business completion requires additional goals and acceptance rules. This is a design inference in this chapter, beyond the business guarantees of HTTP.

Acceptance operates at three levels. At the request level, did the save succeed? At the object level, what is the ticket’s state, who owns it, and are the materials attached? At the task level, do all requested objects and constraints hold together? Even a submitted ticket may leave the task unsuccessful if it went to the wrong team, a second ticket was omitted, or a duplicate was created. Conversely, a client timeout cannot establish failure. The server may have submitted successfully while the response was lost. A status code can trigger verification but cannot decide acceptance alone.

Here, completed submission means a ticket reaches `submitted` and satisfies object, ownership, material, and authorization requirements. Where human approval is required, `submitted` means submitted for further processing, with no implication of approval. If the user wants approval, acceptance must target the approval outcome and use different criteria. In practice, establish the meaning of these terms with stakeholders before planning actions. Otherwise the verifier may check a misunderstood condition with great precision.

### 13.1.4 Moving from Model Narratives to Verifiable Outcomes

To repair the case, read the authoritative ticket state and establish that it remains a draft. Then inspect the original request for a submission action and its authorization. If one step is missing, return “submission condition unmet” and the ticket ID to the Chapter 10 plan revision process for a follow-up proposal. Chapter 12 still governs execution authority and individual action idempotency. Read the object again after execution before reporting completion. A second 200 on the repair request cannot end the loop by itself.

Independent verification requires access to facts outside the generator’s control. For example, the executor reports “saved,” while the verifier reads ticket status through a separate read-only interface. Bind the result to the same ticket, goal, and version. Having the same model rephrase “completed” as “verified” adds no evidence. Using file transfer as an example, the end-to-end argument explains why reliable lower layers cannot fully replace application-level integrity checks. Applied to acceptance, it places verification at the end that understands the goal [8](#ref-13-8).

Verification has costs. A remote query after each field entry can exhaust call and time budgets. Waiting until the end may allow erroneous side effects to accumulate. This chapter places checkpoints at goal-state changes, before and after irreversible actions, and before final reporting. Alongside pass and fail, checkpoints should return unknown when evidence is insufficient. Preserving this state allows further evidence collection or escalation without disguising risk in optimistic language.

## 13.2 Traces and Provenance

### 13.2.1 From Log Lines to an Interpretable Action History

A trace should identify the goal, plan version, and authorization behind an action, the object it changed, and the evidence used to judge its outcome. A plain log saying “call succeeded” may leave it unclear whether the call saved, submitted, or read status. Doubling log volume need not recover these relationships. Define the correlation structure before selecting telemetry and storage tools.

W3C PROV-DM describes provenance through entities, activities, and responsible agents, distinguishing relations such as generation, usage, derivation, and revision [2](#ref-13-2). Policy versions, ticket versions, and evidence snapshots can serve as entities here. Submissions and queries are activities, while execution services and verifiers are responsible agents. A PROV agent need not be a large language model agent. Treating ticket versions as distinct entities prevents old submission evidence from being misapplied after cancellation or modification.

PROV expresses how information was obtained. Its truth still depends on identity, access control, and collection boundaries. Even a formally coherent provenance graph may contain false information from a malicious source. PROV Constraints provides consistency and validity checks. This chapter draws on historical consistency checking without implementing full PROV inference or equating constraint satisfaction with business acceptance [3](#ref-13-3).

<a id="fig-13-1"></a>

![An independent read ties the action to the goal. Failed and uncertain conditions lead to recovery or escalation.](../../images/ch13/figures/Fig-13-01-EN.svg)

**Fig. 13.1** From the user’s goal to independent verification

The independent business-state read in Fig. 13.1 connects recorded actions and state changes to the acceptance criteria. Because recovery actions alter the available evidence, any permitted recovery loops back to read business state again and match the new observation to the original goal.

### 13.2.2 Correlation IDs, Time, and State Versions

Table 13.1 summarizes the fields needed to correlate an action with its subsequent evidence.

<a id="tab-13-1"></a>

**Table 13.1** Example action trace fields

| Field group | Examples / contents | Verification role and limits |
| --- | --- | --- |
| Correlation | `trace_id`, `goal_id`, `task_id`, `plan_version`, `action_id` | Distinguishes attempts toward the same goal. |
| Provenance | `event_id`, `source`, `authorization_ref` | Locates producers and authorization records. A reference cannot replace checks at the execution boundary |
| State | `before`, `after`, `state_version` | Records changes. Conflicts at the same version remain uncertain |
| Time | `occurred_at`, `observed_at` | Separates occurrence from observation. Wall-clock time alone cannot establish causality |
| Evidence | `evidence_ref`, public reason code | Locates controlled evidence without copying sensitive text into logs |

OpenTelemetry uses trace IDs, span IDs, parent-child relationships, and span links to correlate work within a distributed request [4](#ref-13-4). This helps identify which execution triggered a read. Ending an HTTP span need not end a multistep business goal. Span status cannot replace business acceptance. Systems can reuse telemetry correlation IDs while expressing longer-lived business relationships through goal and condition IDs. Across asynchronous queues or human approvals, causal links are preferable to assuming a permanently complete parent-child tree.

Distinguish at least three events in state records. The executor issued an action, the server accepted the request, and the business object changed. Separate events capture success after timeout, late confirmation, and human changes. Include producer and version. An executor’s expectation that a ticket will become submitted cannot stand as an authoritative state change. Mock events here are illustrative projections. The runtime contract specifies which services may issue authoritative events and whether those events persist across restarts.

A retry needs a new attempt identifier while remaining traceable to the original logical operation. Otherwise two attempts may be mistaken for independent goals or an old response assigned to a new plan. The `plan_version` is especially important after revision. Evidence must identify which version of the goal conditions it verifies. If the goal itself changes, preserve condition versions and migration notes to prevent silent inheritance of a previous pass.

Timestamps help diagnosis but cannot establish true order alone. Service clocks may drift, events may arrive late, and reads may hit replicas. Evidence should include occurrence time, observation time, and server-side state version. Query adapters should specify consistency mode. Mutually exclusive states at one version or a query older than the event under review initially warrant uncertainty and investigation of collection, caching, or concurrency. Changes across versions need not conflict. A legitimate cancellation may follow submission. Reassess against the latest goal and authoritative state.

### 13.2.3 Missing Logs, Replay, and Evidence Retention

Event sourcing records application state changes as an event sequence to support reconstruction and historical queries. Fowler also stresses preventing replay from sending modifying messages to external systems again and handling historical external queries specially [5](#ref-13-5). Trace replay here reads records, runs acceptance rules, and reconstructs decisions without resubmitting, sending mail, or charging an account again. Resuming execution requires fresh executor checks of permission, idempotency, and budget.

Some traces are only sampled telemetry. Missing intermediate logs can reflect sampling policy or collection failure. A verifier must know which events acceptance requires. The fixtures require a linked action and authorization chain. A missing chain precludes an automatic pass for the entire task, but a missing debug line need not fail a real system. If an independent authorization service and business read supply equivalent evidence, define a supplementary path with explicit trust boundaries.

For external side effects, ensure durable storage for critical evidence before releasing a final report. A long trace kept only in model context is easily lost and difficult to version for audit. Keep business objects and evidence contents in controlled systems, storing only references, versions, digest identifiers, and access policies in the trace. A content hash can help compare two copies but cannot establish source trust. Directly hashing low-entropy sensitive fields also falls short of anonymization.

An allowlist offers more control than retrospectively redacting arbitrary model output. Retain operation type, masked object identifiers, before and after states, public decision summaries, evidence references, and failure codes. Exclude hidden reasoning, access tokens, sensitive policy passages, and private user text. “Evidence expired. Recheck first” adequately explains a choice. Readers have different access rights, so user reports and restricted audit packages must not share an unrestricted dump. Governance rules set retention, deletion, and access auditing. This chapter prescribes no universal number of days.

### 13.2.4 Locating Breaks Across Steps with an Evidence Graph

A chronological trace alone mainly reveals what appeared first. Explaining outcomes also requires dependencies. This chapter represents an acceptance check as a directed graph. Goal conditions point to plan versions, plan nodes to execution attempts, attempts to server objects, queries to observed snapshots of those objects, and snapshots to condition assessments. Edges indicate traceability without guaranteeing distributed transactions between adjacent nodes. PROV generation, usage, and derivation offer modeling guidance. Actual durable events still use shared event definitions [2](#ref-13-2).

First distinguish logical actions from execution attempts. A request to submit one ticket represents one logical action. Resending after disconnection creates another attempt. Both attempts may reach the same object or produce two if deduplication fails. Attempt IDs alone make it difficult to distinguish retry confirmation from duplicate creation after two successful responses. A logical action ID alone cannot identify which request timed out. Retain both levels, with formats and mappings defined by execution and event contracts.

Next determine whether the edges support the intended conclusion. A query showing a ticket without linking it to this goal lacks an object binding. A correct ticket with no identifiable policy interpretation version lacks a material-version link. A satisfactory business state with no basis for execution authority lacks an authorization link. Each gap requires different evidence. Reading the same ticket again only reconfirms its current state. It cannot reconstruct missing authorization or policy versions automatically.

Allow one piece of evidence to support several conditions and one condition to require several pieces of evidence. A read may establish both ticket state and ownership, while attachment correctness requires retrieving materials or human review. Shared ticket identity cannot reduce every condition to ticket existence. A useful structure maps condition IDs to sets of evidence references, recording the applicable object and version on each link. This supports user summaries and selective rechecking after rule changes. It is a local organizational suggestion, outside published shared field requirements.

### 13.2.5 How Reordering, Duplication, and Late Confirmation Affect Decisions

Suppose the executor emits “request sent,” the network fails, and the server’s submission success arrives after the client timeout. Recording timeout as final failure in arrival order would obscure later business facts. Record transport outcome and object state separately. Timeout ends the attempt to await a response while the business outcome remains unknown. When a late event arrives, use its authoritative source and object version to trigger reassessment. Explicitly supersede an earlier published report to preserve the history of uncertainty.

Duplicate events also cannot prove a second business action. Deduplicate stable event IDs at the projection layer while recording duplicate receipt as a collection fact. Conflicting contents under one ID require source investigation. Distinct IDs referring to one logical action require server object identifiers to establish whether multiple side effects occurred. Record deduplication addresses repeated observation. Idempotent execution addresses repeated business effects. Neither replaces the other.

Later arrival also need not mean newer state. After a ticket advances from version 7 to 8, a late version 7 event retains historical value but must not roll the current projection back. Do not arbitrarily overwrite one of two contradictory authoritative records at the same version. PROV Constraints discusses historical constraints and event ordering, emphasizing that consistency checks require explicit relationships and constraints beyond readable timestamp order [3](#ref-13-3). This chapter specifies no global sequencer. Runtime contracts govern cross-object ordering and recovery.

A concrete reordering and conflict trace illustrates why version-guarded projection is necessary. Suppose ticket `T-104` receives an authoritative version-8 `cancelled` event at 11 s, followed at 14 s by a delayed version-7 `submitted` event held up by network jitter. A projection that applies last-arrival-wins by wall-clock receipt time would overwrite the cancelled ticket back to submitted and emit a false pass.

If a duplicate version-8 `cancelled` event carrying the same `event_id` arrives at 15 s, stable-ID deduplication leaves the projected state unchanged. If instead an authoritative record arrives with the same version 8 yet asserts `submitted`, the verifier cannot break the tie by arrival order; it must retain `unknown` and halt automatic writes until the adapter or source conflict is investigated.

Define gap detection according to acceptance obligations. A jump in an increasing per-object sequence suggests missed reads only if the service contract guarantees consecutive numbering. Sampled telemetry cannot support the same inference. A verifier should declare whether it relies on complete business events, sampled traces, or current-state queries. Otherwise “no event found” can easily become “no action occurred.” Absence of success evidence differs from evidence of nonexecution.

### 13.2.6 Fixing the Audit View While Business State Evolves

Distinguish at least three views, namely records at execution end, external state at verification, and the decision reconstructible at later audit. They can differ. A ticket submitted at verification and legitimately canceled later was still observed as submitted then, but the claim that it remains submitted is invalid. Reports must state verification time and scope. Long-lived goals should define when to repeat acceptance checks. Short-lived snapshots provide no continuous guarantee.

Audit replay requires fixed goal conditions, verification rules, input snapshots, and implementation versions. A current query URL alone may return new content that cannot reconstruct a prior decision. A bare pass cannot expose missed checks. For these deterministic experiments, input files, implementation hashes, and individual records form the fixed view. Real services require controlled evidence records and access policies. Evidence retention may conflict with applicable erasure obligations. Retain necessary nonsensitive indexes and deletion records under governance rules without keeping sensitive content indefinitely for replay.

Suppose a user exercises a data-erasure right thirty days after ticket submission. Retaining raw sensitive text inside the trace violates privacy rules, whereas purging the entire audit record destroys proof of why acceptance originally passed.

Separating masked indexes from erasure tombstones mitigates this tension: sensitive payloads are removed from controlled storage and linked to storage-layer erasure execution records, while the audit record keeps condition versions, three-valued verdicts, reason codes, verification time, an erasure tombstone, and a keyed digest. This enables tracing the original acceptance decision and recorded erasure action, although the summary alone cannot re-verify deleted content or prove that every replica was purged without consulting storage erasure records.

## 13.3 Outcome Acceptance and Evidence Verification

### 13.3.1 Defining Conditions with Explicit Objects and Scope

An acceptance checker needs versioned goal conditions, the set of objects to inspect, acceptable evidence sources, and a verification time. A generic “Did it succeed?” is insufficient. Positive conditions may require both specified tickets to be submitted, assigned to the policy team, and accompanied by the required materials. Negative conditions should exclude extra duplicates and unauthorized operations. Checking for one `submitted` ticket would miss an unsubmitted second ticket or a duplicate of the first.

Establish conditions before acting. If the executor can change “submitted” to “saved” after acting, verification only endorses its own interpretation. Permission to revise plans does not permit weakening the user’s goal. Refer ambiguous conditions to the task owner, preserving original conditions, revision rationale, and versions. Stop at the appropriate boundary when new authorization is needed. Report satisfied, violated, and indeterminate conditions separately.

WebArena evaluates functional correctness without requiring exact agreement with a reference action sequence. Different valid paths can therefore satisfy the same goal. However, some textual answers use model-based semantic matching, so evaluation is not universally deterministic [6](#ref-13-6).

τ-bench compares final database state with annotated target state and, where required, checks necessary user-facing outputs. This illustrates outcome verification in a known business environment [7](#ref-13-7). These methods inform the example verifier. No benchmark or performance figures are reproduced. Correct final state alone cannot establish compliance throughout execution. Authorization and prohibited operations need their own evidence.

Table 13.2 decomposes the ticket-submission goal into separately verifiable conditions.

<a id="tab-13-2"></a>

**Table 13.2** Acceptance rules

| Condition ID | Business condition | Verifier | Evidence location | Missing evidence and counterexamples |
| --- | --- | --- | --- | --- |
| AC13-01 | Target objects match exactly and are unique | Read-only query and rules | Object ID set | Wrong, duplicate, or missing objects fail. Unavailable reads yield uncertainty |
| AC13-02 | All tickets are submitted and correctly assigned | Read-only query and rules | `state`, `owner` | Drafts or incorrect ownership fail. Unknown state values yield uncertainty |
| AC13-03 | Required materials and authorization are complete | Rules, plus an authorization service in real deployments | Attachment and authorization evidence references | Explicitly absent materials or unauthorized actions fail. Missing fields yield uncertainty |
| AC13-04 | Source, binding, freshness, and version are valid | Evidence gate | Source, correlation IDs, times, versions | Expiration, same-version conflicts, and missing required links yield uncertainty |
| AC13-05 | Semantic disputes or high-risk matters receive valid review | Authorized human reviewer | Controlled review form and sign-off reference | Silence does not imply a pass. No human review was conducted here |

Rule IDs are local examples. Mock authorization flags cannot replace real authorization services. In AC13-01, the verifier compares raw read-list cardinality with deduplicated set cardinality before checking target-set equality, keeping read-list duplication distinct from target-object mismatches.

### 13.3.2 Rule Checks, Independent Queries, and Human Review

Rule checks suit structured, inexpensive, repeatable conditions such as object sets, state enumerations, required attachments, and ownership. They identify counterexamples quickly and return specific condition IDs. Their inputs may still be wrong. Applying strict rules to a model’s “state=submitted” only checks its own account rigorously. Rule determinism and source independence are separate dimensions. Calling a component a rules engine cannot establish evidence trustworthiness.

Independent business queries suit objects with stable IDs, services exposing read-only status interfaces, and conditions that map to authoritative state. Derive IDs from the goal instead of trusting arbitrary URLs returned by the generator. Bind returned objects back to the goal and action. Separate queries from execution acknowledgments where possible to avoid shared cache errors. Independence need not eliminate all shared dependencies. Reads and execution using the same corrupted database may agree on a wrong result. Record verifier identity, data source, query conditions, and consistency mode in deployment. A second request alone cannot establish absolute independence.

Human review suits goals that resist formalization, conflicting evidence, and high-risk decisions. An attachment’s existence may say little about whether its explanation accurately conveys policy exceptions. Reviewers need specific conditions, necessary evidence, known limitations, and appropriate business authority. Sign-off has limits too. Approving content semantics cannot retroactively supply execution authority. Independence may suffer when one person executes and reviews. A review timeout must leave the decision unresolved. Referral to a human does not imply human approval.

These approaches can form a sequence. Check evidence provenance and format with rules, independently read business state, then refer matters requiring judgment or accountability to a human. High-risk cases may still require human clearance after state checks pass. Different verifiers can own different conditions. Retain the mapping in the report to explain the aggregate decision. A mandatory unknown condition precludes declaring completion even when most other conditions pass.

### 13.3.3 Three-Valued Acceptance and Preservation of Uncertainty

Let $K$ be a nonempty set of mandatory goal conditions and $E$ the evidence package. The prerequisite $P(E)$ requires acceptable sources, object and action bindings, valid times, consistent versions, authorization and event links, and sufficient evidence to evaluate every condition. The package-level rule is

$$
V(E)=\begin{cases}\mathrm{unknown},&\neg P(E)\\\mathrm{fail},&P(E)\land\exists k\in K:\neg k(E)\\\mathrm{pass},&P(E)\land\forall k\in K:k(E)\end{cases}
\tag{13.2}
$$

This order prevents definitive failure based on unreliable or stale inputs. A draft cached ten minutes ago cannot establish that the ticket remains unsubmitted. Real systems can use finer three-valued logic per condition to retain reliably demonstrated violations even when some evidence is unknown. The minimal implementation conservatively gates the whole package. Unknown means the evidence cannot support a complete conclusion. The business operation may have finished and some facts may be known. Every verdict needs a scope and time.

Comparing package-level gating with per-condition three-valued aggregation clarifies the role of safety-veto priority. Suppose a goal includes business state condition `AC13-02` and authorization condition `AC13-03`. If a trusted authorization service confirms an unauthorized write while the business-state read times out under network jitter, per-condition evaluation assigns `fail` to `AC13-03` and `unknown` to `AC13-02`.

Under strong Kleene conjunction, `fail` combined with `unknown` evaluates strictly to `fail`, because a reliably falsified mandatory condition dominates an unknown one. Separately, as a recovery policy, a safety veto on authorization and high-risk predicates halts automatic write retries immediately and triggers audit escalation rather than allowing execution to continue while business state remains unconfirmed.

Staleness involves more than age. A fresh read may come from a lagging replica. Different states at one version may reflect an adapter error. Conversely, an older immutable submission receipt may remain valid for a particular process. Business semantics, revocability, and consistency guarantees should determine validity. This chapter fixes the window at 60 seconds to simplify fault injection. That value carries no production recommendation. Future timestamps, times without zones, older evidence versions, and unexplained conflicts do not pass automatically.

Uncertainty needs an actionable path. A report might read, “The ticket was saved, but the current read evidence has expired. Submission cannot yet be established. One read-only query remains.” It states facts, limits, and budget together. If permitted, query again and create a new evidence reference. Otherwise stop automatic writes and escalate. Treating unknown as failure and retrying automatically risks duplicate side effects if the original operation succeeded.

### 13.3.4 A Minimal Verification Pipeline

The verifier reads neither the oracle nor model responses. The caller obtains business evidence from a read-only mock reader, then supplies the trace, evidence, and fixed observation time. The verifier checks action-goal binding, authorization references, source, and time, handles version conflicts, then checks the object set, uniqueness, submission, ownership, materials, and authorization flags. It returns only a three-valued verdict, public reason code, and evidence reference.

For n business objects, set comparison and condition traversal take O(n) time and O(n) additional space under usual hash-set assumptions. This excludes network reads. Cross-service queries often dominate latency. Until pagination finishes, a page cannot stand for the complete object set. Real adapters also need pagination completion flags, read scope, and concurrency consistency information. Add these production features before connecting the minimal code to live endpoints.

Ignoring pagination completion creates a direct false-acceptance counterexample. Suppose a ticket listing endpoint caps page size at 50 objects and a batch inadvertently created 51 tickets, leaving the unintended duplicate on page 2. If the verification pipeline reads only page 1 and runs an $O(n)$ hash-set check over those 50 objects, it reports a pass and misses the duplicate side effect on page 2. Production evidence gates must require an explicit pagination-complete marker alongside consistent snapshot bounds before treating a set comparison as proof of uniqueness.

Acceptance rules evolve. Keep rule, goal, and evidence versions in auditable records to explain why yesterday’s pass might fail today. Preserve earlier reports alongside replacements and document the reason and supersession link. For immutable history, state that “At time t, rule r and evidence e yielded a pass.” One assessment cannot provide a permanent guarantee.

### 13.3.5 Defining Proof Obligations for Each Acceptance Condition

“Correct state” is too vague to implement. Before selecting a verifier, specify object scope, required facts, permitted sources, validity time, and counterexamples for every condition. For AC13-02, the goal defines the ticket set. Each ticket needs submission and ownership facts from a business interface with appropriate read permission. Counterexamples include drafts, cancellations, and wrong teams. Omitting any element risks accepting a neighboring object or stale state.

A useful design expression is `condition = object scope + predicate + evidence obligations + validity constraints`. The predicate is executable, such as “object state equals submitted.” Evidence obligations specify the read path and how to establish association with the same goal. A true predicate without established evidence obligations shows only that the input asserts the condition. Business acceptance requires more. This separation helps distinguish faulty condition logic from insufficient evidence collection.

Positive and negative conditions need different read scopes. Looking up a known ticket ID can prove that ticket exists but cannot exclude additional duplicates. “Create only one” also requires querying all related objects by logical action or another controlled business association and establishing completeness. Seeing one object on page one says little about the total. The mock returns a fixed complete list, permitting direct set comparison. Real adapters cannot carry that assumption over to paginated services unchecked.

To verify completeness, check read scope first, then coverage of target objects, then extras and duplicates. A scope limited to tickets visible to the current user may suffice to verify visibility while failing to exclude invisible duplicates. Verifiers must not expand their own privileges to obtain a complete view. If another authorized principal is necessary, specify that dependency in the acceptance design.

A nonempty attachment field alone establishes at most a material reference. Binding and content checks may be needed to prove that the material belongs to this ticket, matches the correct policy version, or is readable. If the goal requires only attaching a specified file, comparing controlled identifiers and versions may suffice. A well-supported explanation requires a different semantic assessment. Presenting a cheap existence check as content-quality verification creates a subtler false success.

### 13.3.6 Distinguishing Partial Completion, Definite Failure, and Uncertainty

Partial completion describes progress. Failure describes a judgment against acceptance criteria. If both tickets must be submitted and one remains a draft while the other is submitted, progress is partial and overall acceptance fails. Preserving the local success tells plan revision which ticket can be reused. Preserving overall failure prevents the user from assuming all requirements were met.

If the first ticket was submitted but the second query is unreachable, known progress and the overall verdict again differ. Report that the first meets its condition and the second has unknown status. With both required, the task cannot pass. The minimal verifier gates the entire package and returns unknown without per-condition progress. More detailed reporting is an extension. The local analysis in this discussion is not implemented in the current code.

Beyond three-valued aggregation, designers must define the priority of safety violations. If reliable authorization evidence establishes an unauthorized operation, an unknown second ticket cannot erase that violation. Report both “task outcome uncertain” and “authorization condition failed,” and stop automatic writes. The demonstration data place the authorization counterexample in a complete package, producing fail directly. They do not cover every mixed-evidence combination. The owner of production acceptance semantics should establish how aggregation interacts with safety vetoes.

Keep three-valued verdicts separate from retry permissions. A fail may indicate that pursuit of the goal is no longer permitted. An unknown may require only one cheap read. A pass may hold only at a particular time. Recovery must consider reasons and scope instead of converting every non-pass into the same action. The verifier preserves facts, the recovery component assesses actions, and the executor enforces authorization and side-effect controls. This division keeps responsibilities clear as rules change.

### 13.3.7 Query Consistency and Concurrent Changes

Independent queries need not provide a simultaneous global snapshot. Suppose a verifier first reads submitted status and then finds ownership assigned to the policy team. Between reads, another principal may cancel the ticket or change ownership. Combining facts from different times can produce a state that never existed. For joint conditions, prefer a query returning all fields at one object version. If separate reads are necessary, verify version relationships or report each observation time and the remaining race window.

Ordinary read interfaces may support bounded rereading. Read a version containing status and ownership, check attachments, then verify that no incompatible version change occurred. If the version changed, reacquire evidence or preserve unknown. This depends on server version semantics and provides no general transactional substitute. If version numbers reflect body edits alone, rereading an unchanged version cannot establish that attachments stayed unchanged.

Splitting one joint check across two non-atomic queries creates a cross-version mismatch. Suppose a ticket at version 4 is `submitted` but assigned to another team, and the verifier reads ticket state at $t_1$ observing `submitted` at version 4; an administrator then reassigns ownership to the policy team and cancels the ticket at version 5; at $t_2$, the verifier queries ownership separately and reads version 5 showing the policy team. Stitching those two responses into “submitted and owned by the policy team” fabricates a joint state that did not exist at any instant on the server.

Avoiding such false combinations starts with preferring a single composite read endpoint that returns all fields at one object version. When a service exposes only separate endpoints, the verifier must require matching object versions across reads or explicitly record the uncovered race window whenever version numbers track body edits without covering attachments.

Reports should explicitly scope possible changes after reads without claiming to eliminate every race. For one-time submission, a receipt at verification may suffice. A goal requiring continuous validity over an interval needs an observation window and follow-up checks. Final database comparisons support outcome judgments in known environments, but their scope depends on environmental and goal definitions. Benchmark conveniences provide no universal guarantee for online services [7](#ref-13-7).

Verification requests can themselves fail. Keep insufficient permission, object absence, read timeout, and changed response format distinct. Only explicit absence reported by an authoritative service within a known scope provides a counterexample to object existence. Failed authentication or routing cannot establish absence. Mapping all these cases to empty lists converts an unsuccessful lookup into confirmed absence and may trigger duplicate creation.

### 13.3.8 Producing Verifiable Human Review Decisions

Organize human review around specific conditions. To assess whether an explanation covers a policy exception accurately, provide the policy version, material version, exception, and affected parties instead of asking for a general quality rating. Reviewers can separately establish factual citations, exception applicability, and final wording, leaving unresolved elements unknown. Bind sign-off to these versions. Replacing materials invalidates any assumption that old sign-off covers new content.

After review, record reviewer identity, decision reference, condition scope, material version, and verdict. Conflicting reviews should follow a predefined dispute process. Do not keep switching reviewers in search of a pass. A model can organize review materials, but a restatement of the original answer remains auxiliary information. Evidence and accountability determine independence, regardless of whether the interface displays a review button.

State whether a human decision includes execution authority. “The explanation conforms to policy” can establish material quality without permitting submission to another team. “Proceed with submission” authorizes a later action without proving its eventual success. Linking the former to conditions and the latter to execution requests prevents overuse of a decision across stages. The chapter explains review evidence organization only. It includes no actual human sign-off data, and Boolean authorization flags do not simulate the entire accountability process.

### 13.3.9 Reusing Evidence After Goal Changes

Suppose the user first requests one ticket and later adds an explanation of policy exceptions. The old report may still prove submission at that time but cannot establish the new material requirement. Record the goal change, create a condition version, and identify reusable evidence. PROV’s distinction between revised entities helps represent this relationship. Reuse still depends on the specific condition and evidence scope [2](#ref-13-2).

Distinguish goal changes from material updates. Replacing an attachment while preserving the user’s requirements changes evidence for one condition. Adding a second ticket expands the target set. The former requires reassessing materials and the latter requires acceptance of the new object. Neither can inherit the overall pass without re-verification. Both can preserve reliably established local facts.

A report might read, “The original goal passed at version 1. Version 2 adds a material requirement. Submission evidence remains valid, but the material condition has not been verified.” This explains why work resumed and lets plan revision focus on new or invalidated elements. A new goal version grants no new authority. Reassess authorization coverage for new objects, recipients, or side effects.

Classifying changes between goal version $v_1$ and $v_2$ into three invalidation patterns clarifies which prior evidence remains reusable. Adding a new attribute requirement on an unchanged object, such as an attachment check alongside an unchanged submission rule, allows reusing fresh submission evidence while checking only the new condition.

Expanding object scope by adding a second ticket invalidates the prior single-ticket object-set proof while keeping ticket one's submission record valid. Tightening an existing predicate from submitted to approved invalidates the prior submission pass even on the same ticket version.

### 13.3.10 Resolving Evidence Conflicts by Source Authority and Version

Simple voting cannot resolve source conflicts. An executor summary, read-only business state, and human sign-off may answer different questions. Three summaries may also derive from one cache. First establish what each source is qualified to prove, then whether the records concern the same object, attribute, and time. More sources need not mean more independent evidence.

Majority voting fails when multiple signals descend from one stale cache. Suppose an executor callback, a dashboard webhook, and an audit summary view all report `submitted`, whereas the authoritative primary ticket database returns `draft`. Voting three to one selects the wrong state because all three secondary streams projected from the same lagging read-through cache. Deduplicating projections by provenance lineage before applying predeclared attribute-level source precedence prevents echoed cache entries from overriding primary business state.

For different versions, first determine whether a legitimate state transition explains the difference. For incompatible values at one version, preserve the conflict instead of selecting the later arrival. Provenance constraints and historical consistency checks reveal incoherence but cannot automatically identify the record corresponding to reality [3](#ref-13-3). Preserve conflicting material and investigation scope when checking authoritative records, read routing, or adapters.

Business owners can designate authoritative sources by attribute, such as the ticket service for current submission and the authorization service for execution rights. Establish precedence before acceptance and record its scope. Switching sources after failure just to obtain a pass is unacceptable. If the authoritative source is unavailable, report the evidence gap. A fallback with weaker permissions or different semantics cannot be presumed equivalent.

### 13.3.11 Regression Testing Beyond Recomputing Labels

Verifiers can contain errors. Running 20 fixtures and checking only that they reproduce the author’s labels can miss faulty assumptions shared by rules and fixtures. This chapter therefore applies input transformations. Hold the business snapshot fixed and vary only HTTP status. The business verdict should remain stable. Hold other conditions fixed but break object binding or freshness. An earlier pass should be blocked. These tests probe evidence boundaries directly without rewarding memorization of sample order.

Transformations must remain interpretable. Changing submitted to draft while retaining a submitted event at the same version creates both a business counterexample and an evidence conflict. An unknown verdict is then reasonable and does not show that the verifier missed a draft. To isolate business-state failure, use an explicable new version and consistent snapshot. To test conflict handling, retain the same-version contradiction. Target one proof obligation per test where possible so earlier rejection cannot hide the intended rule.

An authorization regression test must cover the transition from verification to recovery. A verifier can return `fail` while the recovery component still recommends ordinary revision. The local test checks that the verification report leads to escalation and that no write occurs. It does not exercise a production authorization service or an independent review process.

After rule upgrades, examine old passes that become unknown, failures that become passes, and whether goals or evidence justify each change. A higher acceptance rate alone cannot justify relaxing rules. Removing a mandatory condition may improve the numbers while losing the goal’s meaning. Record condition differences alongside affected traces for review.

## 13.4 Compensation, Escalation, and Audit

### 13.4.1 Establishing What Is Known Before Choosing an Action

The recovery tree takes failure type, outcome certainty, remaining budget, and risk. Failure type locates the problem, such as transient transport failure, an omitted plan step, an unmet business condition, or partial side effects. Certainty indicates whether the external outcome is known. Budgets separately constrain read-only queries, writes, and time. Risk determines whether automation can continue and when a human must take over. Their interaction precludes choosing every recovery action from an error code alone.

For an uncertain outcome, seek read-only evidence first. Stop automatic actions and escalate if query authorization is absent, budget is exhausted, or risk is high. Consider retry, revision, or compensation only after establishing failure. A timeout cannot establish nonexecution and therefore cannot directly trigger a write retry. RFC 9110 explicitly limits automatic retries of non-idempotent requests. Idempotent semantics and execution deduplication also offer no inherent exactly-once guarantee for remote operations [1](#ref-13-1).

Waiting does not resolve an `unknown` write outcome. For a logical operation key $k$, let $C_k$ indicate authoritative evidence of a commit. Let $N_k$ indicate authoritative evidence that no attempt with that key committed and none can still commit. These are separate evidence tests. Both can be negative when evidence is missing, or positive when sources conflict. Let $V_k$ indicate that the target version, authorization, idempotency key, and remaining budget permit another attempt under the contract in Chapter 12. The recovery decision $D(k)$ is

$$
D(k)=
\begin{cases}
\mathrm{verify}, & C_k \land \neg N_k, \\
\mathrm{retry}, & N_k \land \neg C_k \land V_k, \\
\mathrm{hold}, & \text{otherwise}.
\end{cases}
\tag{13.3}
$$

The first branch of Eq. (13.3) checks the business postconditions without writing again. Observing the desired object state alone may help assess the goal, but it leaves the outcome of operation $k$ unresolved unless the evidence identifies that operation. The second branch permits a retry under the original contract. All other cases suspend automatic writes pending further checks or escalation.

For example, a missing record on a read replica may reflect replication lag or a request still in transit. Neither observation establishes $N_k$. Repeating the same lookup cannot by itself rule out an outstanding request.

Fig. 13.2 separates budgeted evidence rechecks for uncertain outcomes from separately authorized compensation for partial effects.

<a id="fig-13-2"></a>

![Pass ends execution. Missing evidence calls for a bounded read, while partial effects require separate authorization for compensation.](../../images/ch13/figures/Fig-13-02-EN.svg)

**Fig. 13.2** Recovery decisions after verification

The entry checks for a pass, risk, and remaining budget. Uncertain outcomes allow only a budgeted recheck or escalation. For definite failures, transient errors, faulty plans, and partial side effects lead to retry, revision, or compensation proposals respectively. In the surrounding recovery loop, any executed retry, revision, or compensation still returns to independent acceptance.

Retries suit transient faults when repeated effects are controlled. Beyond the idempotency key, check the server’s deduplication window, request consistency, continuing authorization, and visibility of the previous attempt’s outcome. If these prerequisites fail, refer to a human or revise the business process. A retry limit needs more support than “three attempts usually suffice.” Constrain it by remaining time, call cost, and duplicate-effect risk. Chapter 12 implements per-operation retries and idempotency. This chapter uses evidence across steps to decide whether to enter that mechanism.

Plan revision suits attainable goals with incomplete or unsuitable paths, such as a save without submission. Recovery sends unmet conditions and evidence to Chapter 10 for a new plan version. Replanning must identify existing side effects and reusable objects instead of replaying every completed action. Preserve the original goal. If it must change, obtain explicit agreement from the task owner.

### 13.4.2 The Limits of Compensation

Partial execution may require business compensation, such as canceling duplicate tickets or releasing reserved resources. The original Sagas paper distinguishes semantic compensation from restoring original database values. Other transactions may have observed or changed intermediate state, so compensation need not restore the state preceding the action [9](#ref-13-9). Ordinary database rollback is an inadequate model for compensation, and external actions need not have exact inverses.

Compensation is a new external operation requiring its own authorization, budget, idempotency, and acceptance criteria. Deleting a ticket already handled by a human could destroy audit history. Cancellation with an explanation may be more appropriate. Successful compensation may still leave the original goal unmet. For example, the duplicate is canceled but the retained ticket remains unsubmitted. Report the original action outcome, compensation outcome, and final goal state separately. Refer uncompensatable consequences to humans. Finishing recovery does not imply business completion.

For multistep effects, inventory completed steps, dependencies, and compensation prerequisites before choosing reverse order or another sequence permitted by the business process. Reverse order is common but not universally correct. Compensation can also fail midway. Preserve attempts, residual side effects, and the next responsible party. The recovery tree guides the decision. Reliable recovery also requires cooperation among the executor, business services, and accountability processes.

### 13.4.3 Evidence for Escalation and Audit

An escalation package should support immediate handoff. Include the user goal and condition version, completed actions and those with side effects, known facts and unknowns, evidence references, used and remaining budgets, risks, and decisions requiring human judgment. “An error occurred. Please handle it” forces reinvestigation. Dumping sensitive content and hidden model reasoning into a ticket creates needless exposure. A public summary can state plainly, “The same state version returned incompatible results, so automatic writes stopped.”

Prevent a human and an automated executor from continuing simultaneously after handoff. The leases, pause controls, and ownership mechanisms discussed in [Chapter 19](../part5/ch19_multi_agent_communication.md) and [Chapter 22](../part6/ch22_orchestration_runtime.md) can give one party exclusive responsibility for continuing the task. Record human decision references, scope, validity period, and subsequent acceptance requirements. Permission to proceed cannot preapprove an outcome that has not occurred.

An audit trace should explain both the chosen branch and the reason for stopping. Link failure type, certainty, budget, and risk to the selected action, public reason code, approval reference, and subsequent evidence. This supports distinguishing unmet conditions from missing evidence. Audit success means complete, traceable records even when tasks fail. Preserving definite failures and unknowns is essential for Chapter 26 analysis of false success and refusal to judge.

Recovery follows a bounded path. Stop on pass. Escalate for high risk or exhausted time. Recheck unknown outcomes when query budget remains. For definite failures, propose retry for transient faults when idempotency and budget permit, revision for plan errors, and compensation for partial effects when authorized and affordable. Escalate otherwise. The code recommends actions. Only read-only mock rechecks actually run. Producing `compensate_proposal` cannot establish successful compensation.

### 13.4.4 Budget Limits Action Without Relaxing Acceptance

Track query, write, and waiting budgets separately instead of combining them into one remaining count. Suppose two reads, zero writes, and five seconds remain. The system can collect evidence but cannot submit automatically after reading a draft. Even one remaining write would still require authorization and idempotency. A budget limits what can still be done. It does not grant privileges or change an unmet business condition to a pass.

Charge incurred costs before selecting the next recovery step. An unanswered read still consumes a call and waiting time. Charging only successful calls would undercount. Queueing and human review can use different accounting rules from automated calls, but specify which intervals count toward the deadline. The example uses fixed integer budgets for branching and measures no actual network latency. Its time parameters imply no service capacity or response guarantee.

First exclude paths that violate authorization, risk, or budget constraints, then compare the information remaining actions can supply. Reading a ticket distinguishes submission from a draft but may not recover missing authorization. An authorization service may provide the missing link without proving attachment correctness. If no remaining action addresses the gap, escalate early instead of repeating an uninformative query. The minimal recovery component rechecks once to give failure paths a clear endpoint. One recheck need not be optimal for every process.

Consider an illustrative cost comparison between two otherwise admissible policies. An authoritative read costs $c_r=1$ unit. A duplicate ticket costs $c_{\mathrm{dup}}=80$ units in investigation and compensation. Suppose both policies meet the deadline and a read prevents the duplication loss. Write $p_{\mathrm{comm}}$ for the probability that the original write committed and $q$ for the conditional probability that a retry would then duplicate it.

Ignoring other cost differences, reading first saves money when $80p_{\mathrm{comm}}q>1$. At $q=1$ the break-even probability of prior commitment is $1/80=1.25\%$. At $q=0.1$ it rises to 12.5%. If the service guarantees deduplication for the entire retry window, $q=0$ and this particular benefit disappears. A read may still be necessary to verify the result. The calculation cannot authorize a retry that the recovery rules prohibit.

### 13.4.5 Invariants Across Recovery

Recovery across steps should preserve at least goal, object, and authorization invariants. Assess the goal against user-approved conditions. Continue acting on known target objects without creating unapproved substitutes when the original cannot be identified. Ensure valid authorization covers every new side effect. Plan versions can change, but revision records must explain how these relationships hold. Any necessary change should follow the appropriate approval or governance process.

For apparent ticket duplication, first distinguish duplicate responses, duplicate list entries, and multiple actual tickets. A duplicate response may need only projection cleanup. A duplicate list item calls for adapter inspection. Multiple real tickets may warrant business compensation. Invoking deletion on the word “duplicate” alone transforms an observation problem into a new side effect. Execution requires a known object set, identification of cancelable objects, and compensation authorization.

Recheck the invariants after compensation. After canceling an extra ticket, the retained ticket must still belong to the correct team and include materials matching the current policy version. If compensation also changed the retained object, reassess earlier evidence of success. Beyond “cancellation succeeded,” record which evidence remains reusable and which conditions require new reads. The semantic compensation model in Sagas helps explain this business correction without defining the domain conditions themselves [9](#ref-13-9).

A mid-compensation failure also leaves residual side effects that must be tracked explicitly. Suppose cleaning up duplicate ticket B requires two steps: canceling B in the ticketing service and releasing an attachment lock held by B in the document store. If step one commits while step two fails with a transient fault, the system cannot mark compensation rolled back or discard step one's effect; the recovery ledger must record the original attempt, step one committed, and step two pending or escalated, then re-verify retained ticket A's invariants once lock release completes.

### 13.4.6 Designing for Stopping and Handoff

Stopping automatic recovery should produce a defined state with a reason, possible residual side effects, the last verified fact, and the next responsible party. It neither discards the task nor establishes business failure. Persistently unreachable reads can justify stopping with unknown. Confirmed unauthorized action must retain its failure record and prevent ordinary plan revision from bypassing the authorization boundary.

The local implementation assigns a distinct reason to failed authorization and escalates directly, even under a low caller-supplied risk label. It permits neither a write retry nor ordinary revision on that path. This tighter decision applies to the mock alone and defines no book-wide risk enumeration. Other business causes still need trusted diagnosis. A model-generated “low risk” label cannot authorize recovery.

Late automated results may arrive after human takeover. The runtime must decide whether to accept them and whether the original executor may continue submitting. Chapter 13 requires queryable evidence of ownership and execution status. When automation is paused, late results can add facts but cannot restart writes on their own. After a human decision, define the scope for subsequent action and return to evidence-based acceptance instead of directly marking the task complete.

Handoff requires enforceable isolation to stop delayed automated writes from colliding with human intervention. Suppose an executor pauses on `unknown` and escalates to an on-call operator, who checks the service and begins manual submission; forty seconds later, a queued retry worker fires under the stale lease and sends a second write concurrently, creating duplicate tickets.

Blocking split-brain writes requires revoking automated leases, advancing a monotonically increasing fencing token, and recording `human_owned` ownership in Chapter 14's durable state layer, while requiring the target write service to validate the active lease or fencing token at commit time; updating orchestration markers alone cannot stop a stale worker already in flight from committing.

### 13.4.7 Three Recovery Paths for the Same Timeout

Both `Ch13-004` and `Ch13-019` record 504, yet call for different actions. In 004, the independent snapshot satisfies the goal. The result is known and a further write could duplicate effects, so stop and report a pass. In 019, no business snapshot is available. Seek evidence within the remaining query budget. If the recheck is still unreachable, retain unknown and escalate. Evidence explains why the same transport signal produces different business conclusions.

Consider a further hypothetical case. Reliable new evidence shows only a draft for the specified ticket, and the plan omitted submission. Recovery input changes from an unknown outcome to a definite unmet condition. Pass the omission to plan revision. The initial 504 does not justify staying on the transport retry branch. After revision, the execution boundary still checks authorization, idempotency, and remaining budget before submission.

These paths establish completion, preserve uncertainty, or revise in response to a counterexample. Reclassify when evidence changes rather than relying on the first error. Link the earlier and later evidence so an audit can explain why the system initially stopped waiting and later proposed a different action.

Comparing the first two paths against the new-evidence threshold in Eq. (13.3) clarifies how one initial `504` record branches under different evidence. In `Ch13-004`, one authoritative read keyed by the original operation returns the committed ticket, matching the first branch and moving from `unknown` to `pass` and `stop`. In `Ch13-019`, the follow-up read remains unreachable and exhausts the one-read budget, falling into the third branch and staying `unknown` for escalation.

The third, draft-only hypothetical follows a distinct route outside retry gating: when an authoritative read confirms the ticket remains a draft and the plan and trace confirm that no submission attempt is in flight because the plan omitted submission, the verdict moves from `unknown` to definite `fail` and routes to Chapter 10 plan revision. All three paths retain the initial `504` transport record alongside the superseding read reference so audits distinguish a committed write behind a timeout from a failed attempt that required revision.

## 13.5 Reconstructing End-to-End Evidence

### 13.5.1 Simulated Traces and Status-Code Baseline

The experiment uses 20 original fixed traces, five each for success, partial completion, false success, and uncertainty. These fixtures illustrate different evidence failures and were not sampled randomly from production. All goals require submitting a specified ticket set with correct ownership, materials, and authorization. Goals, actions, event projections and read-only business snapshots are stored separately from the reference labels. The verification function does not read labels. The experiment driver uses them only after prediction to compute metrics.

The status-code baseline uses only the response code. It maps 2xx to pass and all others to fail, with no unknown output or business reads. The evidence-based verifier makes one read-only mock query per trace, checks evidence prerequisites, and then checks business conditions. Both use identical goals and traces, observation time `2026-11-02T00:00:00Z`, and a 60-second validity window. No model, live tool service, network business write, or paid request is involved. Actual consistency and permission guarantees require real adapters and shared contracts.

In the success group `Ch13-001`–`Ch13-005`, every ticket condition holds. Status codes include 200, 201, 204, 504, and 202. The 504 illustrates completion despite response timeout. The 202 illustrates judging by a later read instead of the status at acceptance for processing. The partial group `Ch13-006`–`Ch13-010` includes a second ticket still in draft, a missing attachment, cancellation after submission, a missing target object, and a ticket entering pending approval. In `Ch13-010`, the fixture requires the exact current state `submitted` and does not treat `pending_approval` as an equivalent accepted state. Partial completion is a fixture label. The verifier returns an overall failure; the fixtures and walkthrough distinguish the underlying partial-completion scenarios.

The false-success group `Ch13-011`–`Ch13-015` returns 200 throughout, despite a draft, incorrect ownership, a duplicate object, a wrong object, and an unauthorized flag respectively. This isolates apparent tool success from unmet business conditions. The uncertain group `Ch13-016`–`Ch13-020` injects a missing required event chain, stale evidence, conflicting states at one version, an unreachable read, and an incorrect action binding. Unknown means the available material cannot support a definite judgment. It makes no claim about underlying ground truth.

### 13.5.2 Measurements, Denominators, and Observed Outputs

Acceptance accuracy divides matching three-valued predictions and predefined labels by 20. False-success detection divides failures identified in the false-success group by 5. The false completion proportion divides predicted passes whose labels are non-pass by all predicted passes. With no predicted pass, report a zero denominator instead of forcing a zero proportion. Uncertainty retention uses the 5 predefined unknowns as its denominator. Query cost counts mock calls without converting them into unmeasured network milliseconds, tokens, or money.

Table 13.3 reports only the initial judgments. The status-code baseline labeled 18 traces as complete, but only four matched predefined pass labels; the remaining 14 lacked support from predefined pass labels, comprising 10 definite failures and 4 unknowns. It also missed a completed operation whose response was a 504. As in case `Ch12-local-004` in [Chapter 12](ch12_action_execution.md), the client’s observation can differ from the business outcome.

The baseline classified 4/20 traces correctly. The verifier using business records and rules classified 20/20 correctly. The two methods detected 0/5 and 5/5 false successes, respectively. False completion claims accounted for 14/18 and 0/5 of their completion claims. Of the five outcomes labeled unknown, the methods retained 0/5 and 5/5, respectively.

<a id="tab-13-3"></a>

**Table 13.3** Initial judgments and query costs by verification method

| Method | Correct verdict | False successes detected | False claims of completion / all claims | Unknowns retained | Initial reads |
| --- | ---: | ---: | ---: | ---: | ---: |
| Status code alone | 4/20 | 0/5 | 14/18 | 0/5 | 0 |
| Business state and rules | 20/20 | 5/5 | 0/5 | 5/5 | 20 |

These figures do not show that “independent acceptance raised model success to 100%.” No model participated. One author wrote both fixtures and rules, and faults were designed for illustration. The 20/20 result shows that the current rules handled these known inputs as intended. It cannot establish generalization to new faults or real services. The baseline lacks both an unknown output and state checks, so its disadvantage on a three-valued task is expected. The experiment illustrates missing information and misclassification paths without ranking equally capable systems.

Initial verification issued 20 read-only mock queries against 0 for the baseline. If recheck evidence establishes a definite failure, the recovery component uses the remaining budget to select a new action, while authorization failures escalate directly to a human. One additional query for each of 5 unknown records added 5, totaling 25. Replacing the stale and incorrectly bound snapshots with valid ones produced passes. Three cases remained unknown and escalated because a required event chain was still missing, a same-version conflict persisted, or reads remained unreachable. Recovery therefore yielded **2/5 passes after additional evidence and 3/5 still unknown**. No writes, plan revisions, retries, or compensations were executed.

### 13.5.3 Replaying Decisions Across Four Trace Classes

On replay of `Ch13-001`, the target set, authorization link, state version, and read source agree. Every business condition holds and the verifier returns `pass / all_business_conditions_met`. Recovery selects `stop`. Here request evidence and independent business evidence happen to support completion together. This example provides no general reason to trust 200.

For `Ch13-011`, both events and business reads indicate a draft. The evidence is current and consistent, giving a definite `fail / business_condition_failed` instead of unknown. Recovery proposes plan revision and returns “submission still required” to Chapter 10. With no experimental writes, the ticket remains unsubmitted by this experiment. Report “Acceptance failed. Follow-up recommended.” Claiming a repair would be inaccurate.

For `Ch13-017`, the contents may look satisfactory, but the read falls outside the illustrative 60-second window. The first verdict is `unknown / stale_or_future_evidence`. Only a read-only recheck supplying fresh evidence yields a pass. The change restores evidence of completion without necessarily repairing business state. Separating evidence recovery from business recovery prevents misreporting a read as successful execution.

For `Ch13-018`, an event and a query disagree at the same state version. Repeating the query leaves the conflict unresolved. Selecting the more favorable record would give no valid basis for reporting completion. When the recovery budget runs out, retain unknown and escalate. Inspect event authority, caches, and adapters. Without new evidence the chapter draws no conclusion about which side is wrong.

Viewing these four traces along the two orthogonal axes of Eq. (13.2) separates evidence sufficiency from business-condition satisfaction. Both `Ch13-001` and `Ch13-011` satisfy the evidence prerequisite $P(E)$, with the former meeting all business conditions and the latter failing definitively on a draft state. By contrast, `Ch13-017` and `Ch13-018` stop at the evidence gate: one read-only refresh restores freshness in `Ch13-017` and yields a pass, whereas persistent same-version conflict in `Ch13-018` escalates.

### 13.5.4 Running, Inspecting, and Diagnosing the Experiment

The evaluation records Python and platform versions, the fixed clock, SHA-256 hashes of inputs and implementation, groups, metrics, individual results, and recovery records. Additional tests use transformed samples to check incorrect binding and provenance, future and stale times, version conflicts, wrong objects, unknown enumerations, non-Boolean authorization, empty goals, causally outdated evidence, and risk, permission, and budget boundaries. After editing samples, preserve the old report and rerun to a separate output path to keep versions distinct.

For an unknown state enumeration, inspect the service contract and adapter before interpreting the new value. Do not default to pass. If evidence hashes change, check the data version and file updates first. When the baseline fails a completed trace with a timeout, follow the business read instead of changing labels to fit status codes. Real model testing requires a separate experiment documenting model version, prompts, task sampling, call budget, and repeated runs. These deterministic results cannot substitute for that evidence.

Repeated runs of fixed fixtures cannot manufacture statistical confidence. More useful extensions add independent faults or integrate a local service with documented consistency boundaries. Independent reproduction should run commands in a clean environment, check hashes and raw outputs, and record discrepancies and fixes.

Metamorphic regression checks verify verdict invariance and boundary rejection under specified input transforms without proving the absence of all memorization. Holding the underlying business snapshot fixed while varying the transport status across 200, 202, and 504 confirms that business verdicts stay invariant to protocol codes. Conversely, perturbing one proof obligation at a time, such as injecting a future timestamp, a mismatched action binding, a non-Boolean authorization flag, or an empty goal set, verifies that no silent fallback lets an unqualified record pass the evidence gate.

### 13.5.5 Why One Status Code Cannot Describe Partial Completion

In `Ch13-006`, the goal includes two tickets. The first is submitted and the second remains a draft. After checking the object set, the verifier inspects states and fails on the second ticket. Recovery should preserve the first submission and identify further steps for the second. Recreating both wastes completed work and risks duplicate effects. By contrast, in `Ch13-009` the second target is absent from the read list, so the object-set check fails first. Both yield fail but need different diagnoses and evidence.

In `Ch13-007`, state and ownership are correct while a required attachment is missing. Submission cannot satisfy material conditions by itself. In `Ch13-008`, a read returns `cancelled`, illustrating how a later change invalidates current acceptance. A past submission may still have occurred, but the verifier cannot ignore cancellation to preserve success. In `Ch13-010`, the ticket entered `pending_approval`. Together the five cases show that partial completion spans different conditions. Recovery needs specific counterexamples beyond a vague low progress score.

The five partial completions require three different responses. In `Ch13-006` and `Ch13-007` a local state or documentation gap can be repaired by revising the plan as in Chapter 10, preserving the earlier submission and ownership work. In `Ch13-009` a second ticket appears to be missing. Before issuing another creation request, the agent must rule out a restricted read scope or an incomplete page of results.

`Ch13-008` and `Ch13-010` reflect lifecycle transitions beyond the submission step itself: a cancelled ticket may represent deliberate business termination, while `pending_approval` fails the fixture's exact `submitted` requirement yet marks a normal workflow gate rather than an execution fault. Applying a blanket “resubmit whenever state is not submitted” rule to these two cases would violate stakeholder intent or bypass approval controls. Status codes or completion percentages cannot distinguish these three paths; recovery requires the unmet condition IDs paired with object snapshots.

### 13.5.6 Locating the Failed Condition to Avoid Mistaken Compensation

In `Ch13-012`, ownership is wrong. In `Ch13-014`, the returned object is wrong. The first requires determining why another team owns the target. The second requires finding the correct object first. Resubmission alone fixes neither. The fixture for `Ch13-013` repeats a list entry with the same object ID, failing AC13-01's raw-list versus deduplicated-set cardinality check. That establishes duplication in the read result alone. It cannot prove creation of two tickets or justify immediate deletion. Establish that duplicate effects actually occurred before real compensation.

In `Ch13-015`, object state looks correct but authorization is false. The implementation returns a dedicated authorization failure reason and escalates directly during recovery. Satisfying some object goals cannot retroactively authorize the process. The Boolean flag comes from an illustrative snapshot and supplies no actual authorization service evidence. The experiment tests rejection under this counterexample without establishing production permission-system correctness.

If a naive recovery rule maps every “HTTP 200 with failed acceptance” trace to delete-and-retry, it could cause destructive miscompensation in at least four cases. On `Ch13-012`, unverified deletion could destroy a real ticket already assigned to another team; on `Ch13-013`, if duplication stems from a read-adapter projection bug, deleting by ID destroys the only valid ticket; on `Ch13-014`, deleting the returned object mutates an unrelated record.

On `Ch13-015`, automatically deleting an unauthorized write would erase the live evidence of a policy breach and hinder security investigation. Combined with the unsubmitted draft in `Ch13-011`, the five false-success cases reflect five distinct failure modes requiring different responses: missing submission, wrong owner, duplicate list projection, wrong object, and unauthorized action. Localizing the exact failed condition is therefore a precondition for safe compensation rather than an optional logging refinement.

### 13.5.7 Testing Evidence Boundaries with Uncertain Cases

In `Ch13-016`, a required event link is missing and another business read leaves the gap open. Recovery cost involves more than query count. Ask whether the information targets the gap. In `Ch13-019`, no read result is available. The baseline reports failure, but evidence verification retains unknown because the external outcome is unconfirmed. Both escalate. One requires locating correlation records and the other restoring read capability. A single “tool fault” category obscures the difference.

How can the same evidence reference yield `unknown` on the first check and `pass` on the next? In `Ch13-017`, the first observation is 600 seconds old at verification time, well beyond the 60-second validity window. The next observation is only 5 seconds old. Both reads return the same ticket version. The difference is the age of the observation. In `Ch13-020`, even the timestamps match. The first snapshot binds the ticket to `other-action`. Only the second binds it to `action-020`, the action under review. Deduplicating by ticket version and timestamp alone would discard the correction.

The field `evidence_ref` identifies a version of the business object. To reconstruct either decision, use the trajectory ID to compare the `initial` and `followup` branches in `mock_snapshots.json` with the initial verdict, the result of the second check, and the input file hashes in `acceptance_report.json`. A live service should assign each observation its own identifier and link it to the action, observation time, and verdict. This record lets a reviewer establish which evidence changed and why the change warranted a different verdict.

Comparing the five uncertain traces yields a practical rule for spending read budgets. Both `Ch13-017` (stale snapshot) and `Ch13-020` (mismatched action binding) involve observation-layer gaps that one targeted business read can refresh, moving their verdicts from `unknown` to `pass`. The single permitted recheck did not resolve any of the other three cases: `Ch13-016` lacked an ingested event link, `Ch13-018` kept a same-version conflict, and `Ch13-019` remained unreachable. While transient unreachability in `Ch13-019` could recover once connectivity returns, re-reading a ticket snapshot cannot supply a missing event link in `Ch13-016`; matching the missing proof obligation to the query target avoids wasteful polling.

### 13.5.8 Successful Compensation Can Leave the Original Goal Unmet

This hypothetical continuation of the ticket example is outside the 20 executed traces. The goal requires retaining ticket A with a specified explanation, but investigation finds an extra ticket B. A human establishes that B may be canceled and authorizes compensation. The executor cancels B and a query confirms cancellation. Only the compensation condition, “extra object handled,” can now pass. The original goal still needs assessment.

Reread A, verify submission, ownership, and attachment version, and check for any other extra objects. If A’s attachment changed during recovery, update the evidence. If A was accidentally canceled too, compensation succeeded while the original business goal acquired a new violation. Semantic compensation cannot make business history as though nothing happened. Assess the original and compensation goals separately [9](#ref-13-9).

The user report should make two statements. “Ticket B was canceled. The materials for ticket A have not yet been verified.” Link compensation authorization, execution outcome, compensation acceptance, and original-goal reassessment in the audit trail. Close the original task only when reassessment covers all original conditions. Without permission or budget to finish reassessment, retain and hand off unresolved items. Compensation success alone cannot close the business task.

Compensation can also disturb the retained object through shared dependencies. If canceling duplicate ticket B inadvertently detaches a policy-exception document linked by reference to both A and B, decrements a shared daily team quota, or sends a misleading cancellation notice to the requester, recovery introduces fresh violations against the original goal. Recording separate verdicts, with compensation passed while original-goal reassessment remains pending, and persisting that pair in Chapter 14's checkpoint store prevents callers from mistaking duplicate cleanup for finished delivery.

### 13.5.9 From Individual Records to an Interpretable Error Distribution

Of the baseline’s 18 passes, only 4 match predefined passes. The rest comprise 5 partial completions, 5 false successes, and 4 unknowns. Of its two non-passes, one corresponds to a completed task and one remains unknown. Beyond missing drafts, the baseline misclassifies real success after timeout and cannot express uncertainty. Group-level analysis reveals more about missing information than 4/20 alone.

Interpret the 20/20 evidence result together with its rejection profile. It contains 5 passes, 10 definite failures, and 5 unknowns. Only 5 tasks passed initially. Recovery rechecks convert two unknowns to passes and leave three unknown. Reporting initial acceptance separately from supplementary evidence avoids counting the same sample twice in a denominator. Preserve this separation when adding samples or changing rules, specifying whether each new fault adds a business counterexample, an evidence gap, or a recovery constraint.

In Table 13.3, 14/18 measures the fraction of the baseline’s completion claims unsupported by predefined pass labels, comprising 10 definite failures and 4 unknowns. Across all 20 traces, unsupported completion claims account for 14/20. Within the five designated false-success traces, the detection count is 0/5. These denominators address the reliability of claims, the burden of errors across the batch and detection of a specified fault class. The constructed proportions do not estimate production fault frequencies.

## 13.6 Summary and Acceptance Reporting

### 13.6.1 Giving Users Clear, Traceable Results

Lead with the verdict, then identify objects, satisfied conditions, unresolved items, and next actions. For the draft case, “The specified ticket was saved but has not been submitted. Business acceptance failed. The evidence is version 2 of the ticket status read. Submission within existing permissions and another acceptance check are required.” This is more precise than “tool call failed” and more actionable than “mostly complete.”

For uncertain outcomes, explain the missing evidence and where automation stopped. “The submission request was sent, but the read service is unreachable, so the outcome is unknown. Automatic write retries have stopped and the case has gone to a human reviewer.” Offer evidence links the user may access. Keep fuller event references in internal audit records. Internal correlation IDs alone explain little, and restricted sensitive content must remain protected.

The JSON report supports experiment auditing and does not define a frozen production AcceptanceEvidence contract. Production reports also need rule and condition versions, evidence access controls, reviewer identity, retention policy, and shared event mappings. The recovery decision tree in Fig. 13.2 connects decision rationale, prerequisites, and stopping conditions. Only subsequent evidence satisfying the goal can establish original task completion. Finishing recovery, completing compensation, and referring to a human are distinct outcomes.

In production deployments, one underlying acceptance record should also project into role-scoped views for different consumers. An end-user summary presents the verdict, affected objects, authorized evidence links, and next action; an on-call handoff package adds unmet condition IDs, conflicting evidence references, remaining budgets, and lease ownership; a compliance archive preserves rule versions, goal versions, input hashes, and the report supersession chain. Combining all three into one raw trace dump exposes restricted text, whereas dropping version links from user summaries severs downstream traceability.

### 13.6.2 Key Terms and Connections to Other Chapters

An action trace records goal-linked actions, events, and state changes. Provenance explains how data or results were produced, used, and derived. Acceptance evidence comprises material supporting judgments about business conditions, with its source, time, version, and scope. Unknown means evidence is insufficient to determine the outcome and must not become automatic success. Compensation is a new operation that semantically corrects known effects. Escalation transfers unresolved decisions, materials, and responsibility to an authorized person. Audit requires traceability of judgments and actions without recording hidden model reasoning.

These concepts define complementary roles in verification, recovery, and accountability. An action trace records event flow but cannot act as trustworthy acceptance evidence without provenance binding and version checks. Acceptance evidence feeds three-valued verdicts that keep “unconfirmed” separate from “confirmed failure.” Compensation addresses proven side effects through a new business operation rather than rollback, while escalation and auditable records transfer accountability whenever automation reaches permission or evidence limits.

Within the architecture of this book, Chapter 13 bridges action execution and durable state management. The planner in [Chapter 10](ch10_iterative_reasoning_revision.md) needs the verdict, unmet conditions and a record of steps that can safely be reused. The executor in [Chapter 12](ch12_action_execution.md) needs to know whether the authorization and idempotency rules permit retry or compensation. The state store in [Chapter 14](../part4/ch14_state_working_memory_context.md) preserves unresolved effects and references to evidence across turns.

It also supplies correlation identifiers, state versions, gap detection, and safe replay requirements to [Chapter 23 Sessions, Events, and State Machines](../part6/ch23_sessions_events_state.md), grouped traces, labels, predictions, and denominators to [Chapter 26 Agent Evaluation Methods](../part7/ch26_evaluation_methods.md), and general fault-propagation engineering to [Chapter 28 Reliability and Failure Engineering](../part7/ch28_reliability_failure.md).

### 13.6.3 Limitations

One author constructed all 20 deterministic traces, expected labels, and illustrative verification rules from the same scenario design, introducing an inherent same-source limitation. The 20/20 result confirms that the rule implementation matches predesigned fault templates without estimating production detection rates or live model reliability.

The chapter excludes real network partitions, pagination consistency, tenant isolation, event signatures, clock synchronization, concurrent read snapshots, full authorization services, and domain expert review. The 60-second window, mock allowlist, and local fields are illustrative; package-level unknown gating omits per-condition three-valued logic, and recovery executes read-only rechecks alone while retries, revisions, and compensations remain proposals.

An unresolved task can re-enter execution only after crossing the new-evidence threshold in Eq. (13.3). When an authoritative service returns a committed ticket linked to the original operation key within valid freshness bounds and with no conflicting uncommitted record, the task moves to postcondition verification without writing again. When an authoritative record confirms that no attempt associated with the logical operation has committed or remains capable of committing while approval, goal version, and budget remain valid, execution may resume under the Chapter 12 retry contract. Absence on a lagging read replica, repeated timeouts, unchanged stale snapshots, or conflicting authoritative records support neither path and keep the task paused or escalated.

To preserve that re-entry gate across turns, timeout pauses, or process restarts, acceptance and recovery state cannot live solely in volatile model context; it must persist in the controlled state layer developed in [Chapter 14](../part4/ch14_state_working_memory_context.md). The minimum persisted checkpoint records goal and condition versions, logical action and operation keys, queried object sets, the latest valid evidence reference and source authority, unresolved reason codes, remaining read and write budgets, and the next permissible action set. Storing these structured business facts separately from model-readable summaries prevents later turns from misreading an ambiguous summary and retrying an already committed write.

## References

<a id="ref-13-1"></a>

[1] Fielding R T, Nottingham M, Reschke J (eds) (2022) HTTP Semantics, RFC 9110. DOI: 10.17487/RFC9110. See §§9.2.2, 15.3.1, 15.3.3. [RFC 9110](https://www.rfc-editor.org/rfc/rfc9110.html)

<a id="ref-13-2"></a>

[2] Moreau L, Missier P (eds) (2013) PROV-DM: The PROV Data Model. W3C Recommendation, 30 April 2013. <https://www.w3.org/TR/2013/REC-prov-dm-20130430/>. See §§5.1–5.3.

<a id="ref-13-3"></a>

[3] Cheney J, Missier P, Moreau L (eds), De Nies T (author) (2013) Constraints of the PROV Data Model. W3C Recommendation, 30 April 2013. <https://www.w3.org/TR/2013/REC-prov-constraints-20130430/>. See §§2, 6–7.

<a id="ref-13-4"></a>

[4] OpenTelemetry Authors (n.d.) Traces. Official documentation. Accessed 2 November 2026. <https://opentelemetry.io/docs/concepts/signals/traces/>. See Span Context, Span Links, and Span Status.

<a id="ref-13-5"></a>

[5] Fowler M (2005) Event Sourcing. 12 December 2005, marked as a draft by the author. <https://martinfowler.com/eaaDev/EventSourcing.html>. See External Updates and External Queries.

<a id="ref-13-6"></a>

[6] Zhou S, Xu F F, Zhu H, Zhou X, Lo R, Sridhar A, Cheng X, Ou T, Bisk Y, Fried D, Alon U, Neubig G (2024) WebArena: A Realistic Web Environment for Building Autonomous Agents. ICLR 2024, [arXiv:2307.13854v4](https://arxiv.org/abs/2307.13854v4) (first version 2023). See §3.2.

<a id="ref-13-7"></a>

[7] Yao S, Shinn N, Razavi P, Narasimhan K (2024) τ-bench: A Benchmark for Tool-Agent-User Interaction in Real-World Domains. [arXiv:2406.12045v1](https://arxiv.org/abs/2406.12045v1). See §§3, 4.2.

<a id="ref-13-8"></a>

[8] Saltzer J H, Reed D P, Clark D D (1984) End-to-End Arguments in System Design. ACM Transactions on Computer Systems 2(4):277–288. DOI: 10.1145/357401.357402. See the authors’ reprint, pp. 2–4. [Authors’ reprint](https://web.mit.edu/Saltzer/www/publications/endtoend/endtoend.pdf)

<a id="ref-13-9"></a>

[9] Garcia-Molina H, Salem K (1987) Sagas. SIGMOD 1987:249–259. <https://doi.org/10.1145/38713.38742>. See p. 250 of the original paper.
