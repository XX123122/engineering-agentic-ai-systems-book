# Chapter 9: Task Decomposition and Planning

## Abstract

Planning translates goals into actions that change state under specified conditions. This chapter introduces state-transition models, search strategies, and task decomposition, comparing sequential, partially ordered, and hierarchical plans. A ticket approval illustrates causal dependencies. Twenty synthetic instances distinguish candidate validity, goal reachability, and successful execution.

## Keywords

Task decomposition · Directed acyclic graph · Hierarchical task network (HTN) · Precondition · Plan validation · Acceptance evidence

## 9.1 Planning Problems and State Spaces

### 9.1.1 Actions, Goals and Reachability

A task description specifies a desired change. Planning identifies actions and orderings that can bring it about. A candidate solution in Chapter 8 might be a final arrangement satisfying all constraints. Planning also asks whether that arrangement is reachable from the current state. Identical goals may require different plans when starting points, available operations or restrictions on intermediate states differ.

In a finite, deterministic, fully observable model, let $\mathcal S$ be the state space, $s_0$ the initial state and $\mathcal G\subseteq\mathcal S$ the states satisfying the goal. The transition $T(s,a)$ is defined only where the preconditions of action $a$ hold. States as vertices and applicable actions as directed edges form the state-space graph. A sequential plan of length $m$ satisfies

$$
s_{i+1}=T(s_i,a_i)\quad(0\le i<m),\qquad s_m\in\mathcal G.
\tag{9.1}
$$

Safety conditions on intermediate states require stepwise checks. Inspecting only the final state can miss an earlier violation whose visible effects were subsequently overwritten. In the propositional representation used by STRIPS, actions can add and delete facts [1](#ref-9-1). A precondition true at the outset can disappear before the action that needs it.

For instance, one step may revoke a temporary approval, a subsequent write may submit a ticket without approval, and a later remediation step may restore the approval flag; inspecting only the terminal state shows all goal facts true even though an unauthorized write occurred mid-trace. Checking a dependency requires identifying the step that establishes a fact and testing whether any intervening action can invalidate it.

A state-space graph describes possible evolutions and may contain cycles. A task dependency graph describes the work in a particular plan and the orderings it must respect. Reworking an intermediate product can appear as a new attempt with a distinct identity in the task graph. Dependencies within the current version can then remain acyclic even as the process revisits a business state.

### 9.1.2 Search, Decomposition and Plan Quality

Forward search enumerates actions applicable to the current state. It suits a well-defined starting point with few applicable actions. Backward reasoning identifies actions that can establish a goal fact and treats their unmet preconditions as subgoals. Hierarchical task networks refine compound tasks through domain methods [3](#ref-9-3). A method library narrows the search but may exclude an otherwise feasible path. Exhausting its methods establishes a conclusion only within the permitted refinements.

In this chapter's six-action dependency graph, the three strategies exhibit distinct branching profiles. When the catalog includes dozens of unrelated read-only queries, forward search considers many irrelevant actions from the initial state. Backward chaining from the sole goal `verified` narrows directly to the six necessary actions yet still requires choice points when equivalent producers exist. Hierarchical methods expand "process an application" directly into a predefined subnetwork, though adding a new compliance check absent from the method library requires updating domain rules before replanning.

Consider two partial paths with incurred cost $g$ and estimated remaining cost $h$. For $(g,h)$ equal to $(2,8)$ and $(5,2)$, ordering by cost incurred favors the first path, whereas ordering by $g+h$ favors the second. Given a feasible solution costing 9 and a valid lower bound $h$, the first path cannot yield a cheaper solution.

An empirical model estimate with the same value can guide ordering, yet it cannot by itself justify pruning. Cost-based pruning is sound only when a valid lower bound on total cost is no better than the incumbent; treating an inflated estimate as a lower bound and pruning the first path misses any solution cheaper than 9 whenever the true remaining cost is below 7, breaking optimality even with an incumbent in hand.

Completeness means that the algorithm finds a solution whenever one exists under the stated assumptions, while optimality requires that no alternative improves on the returned solution under the specified objective. Exhaustive exploration of a finite reachable space can rule out solutions within the model, provided duplicate detection retains remaining budgets whenever resource balances affect action availability.

In an extended resource model with an optional extra query, suppose two paths establish the identical fact set `{policy, eligible, drafted}` while the remaining suffix (`approve`, `submit`, `verify`) costs 4 credits: the first path spent extra credits on an additional query and retains only 2 credits, whereas the second retains 4. Deduplicating on facts alone and keeping the first path discards the only continuation able to pay for submission and verification, misclassifying a solvable task as dead-end.

### 9.1.3 A Plan That Looks Complete but Crosses a Boundary at Execution Time

In a simulated application process, a user asks an assistant to consult an enterprise policy, confirm whether they satisfy the application conditions, organize the materials, and submit a ticket after the responsible person approves it. The model returns four steps: “query the policy; organize the materials; submit the application; check the status.” Each step sounds reasonable, and the last one is a check. An engineer passes the four lines in order to the tool-calling layer. The submission endpoint returns success, so the assistant reports, “The application is complete.”

The problem is not that the submission tool is unavailable. The plan has no traceable work units for “verify eligibility” and “obtain approval”, and it does not make them preconditions of submission. If the executor checks only parameter types, it can accept the submission before eligibility is verified or approval is obtained. Endpoint success describes request processing. It does not show that the business operation met its requirements, and it does not prove that the ticket reached the state specified by the user.

This incident exposes three gaps. First, the constraints in the goal did not enter the task graph. “After the responsible person approves it” is an execution gate and cannot be compressed into explanatory prose. Second, the plan does not say what observation would prove that eligibility and approval hold. Third, the system conflates a successful operation request with goal acceptance. Adding “ensure compliance” does not provide the data and evidence needed for boundary checks.

Diagnosis should trace each goal condition backward instead of first asking the model to explain why it considers the plan correct. Map “verify eligibility” to a trusted eligibility-check result, map “approval” to evidence with an actor, object, validity period, and authorization scope, and then inspect every predecessor of the submission node. If no step produces those conditions, the gap is established. There is no need to perform a real write and wait for an error.

In Fig. 9.1, approval must wait until both the eligibility check and document preparation paths complete. Before submission, the executor must also recheck the approval scope, validity period, and remaining budget.

<a id="fig-9-1"></a>

![Policy lookup precedes eligibility checks. Eligibility and documents must both be ready before approval. Permissions, approval, and budget are rechecked before submission, a failed check blocks submission, and the business outcome is verified independently after submission.](../../images/ch09/figures/Fig-09-01-EN.svg)

**Fig. 9.1** Two prerequisites for approval and independent verification after submission

### 9.1.4 What the Fix Must Change

The repaired candidate should contain at least six nodes: policy lookup, eligibility verification, material preparation, approval, submission, and status verification. Policy lookup and material preparation can proceed independently. Approval waits for both eligibility and materials. Submission waits for approval. Status verification reads the business state after submission. The diagram shows what should happen, not that any node has completed.

The accompanying mock deliberately retains runtime preconditions and the approval guard in every group. A candidate that omits approval is rejected by the static validator. If static gating is bypassed and the candidate is sent directly to the mock, it is still blocked before submission. This tests whether the two control layers can identify the gap. It does not reproduce a real privilege incident and does not submit an application to a real enterprise system. The hypothetical incident in Sect. 9.1.3 assumes parameter-only validation. The experimental mock, by contrast, enforces runtime preconditions and approval checks, and the later data are not production measurements under that hypothetical assumption.

Residual risks must also remain visible. Approval being valid during planning does not mean it will remain valid during execution. Policy versions can change, approvals can be revoked, and user identity can change, making a plan stale. The original Stanford Research Institute Problem Solver (STRIPS) paper already distinguishes planning-stage operators from actual action routines [1](#ref-9-1). Following that distinction, this chapter uses an engineering split: the plan constrains the candidate structure, the trusted execution boundary decides whether the current operation may occur, and independent business evidence decides whether the task is complete.

### 9.1.5 Representation, Generation, Validation and Selection

The missing approval exposes four distinct planning decisions.

1. **Representation.** How are goals, subtasks, preconditions, postconditions, dependencies, resources, and acceptance evidence represented?
2. **Generation.** How do linear plans, directed acyclic graphs, and hierarchical decomposition differ in expressiveness and cost?
3. **Validation.** Which checks are structural, which depend on a trusted capability model, and which require an observation from the external world?
4. **Selection and limits.** How should a system compare feasible plans, report infeasibility or unknown verification, and prevent a candidate from expanding its authority?

The policy-submission case provides one running example because it exposes missing dependencies and acceptance evidence. The same framework applies to software changes, data pipelines, research workflows, and other tasks with dependencies and bounded actions. The later sections therefore introduce the representation before comparing algorithms, then separate static validation from execution-time checks and business acceptance. The experiment is a deterministic test of these distinctions. It is not a survey of all planning algorithms or evidence that one planner is generally superior.

Whether explicit upfront planning pays off depends on task constraints rather than model preference. When a workflow involves irreversible writes, multi-step precondition dependencies, destructive delete effects, or tight end-to-end budgets, step-by-step reactive execution risks discovering downstream infeasibility after paying irreversible costs, so upfront modeling and checking catch gaps before dispatch. By contrast, high-uncertainty read-only troubleshooting or short, reversible single-tool tasks with ample budget usually carry lower overhead and adapt faster under reactive execution; Sect. 9.6.3 synthesizes this decision boundary alongside the chapter's experimental evidence.

## 9.2 Modeling Goals and Constraints

### 9.2.1 From Intent to Measurable Goals

A goal is the state and constraints that a user or business wants to achieve. A task is a work unit organized and tracked to achieve a goal. A subtask is a work unit further decomposed from a parent task. These are not arbitrary sentences in model output. “Understand the policy” may be only a direction. “Obtain the policy source at version v and record its applicability conditions” is specific enough to be a traceable subtask.

Goals and tasks are not in a one-to-one relationship. One goal may have several task decompositions, and one task may support several acceptance conditions. A request to “confirm whether the application was accepted” can be verified by reading the ticketing system state. “I submitted it” is only a description of an action. If the goal requires only a draft, the system should not add a submission action to appear complete. Planning must prevent both omission and overreach.

Represent each state in Eq. (9.1) by its true propositions. Let $S_0$ be the initial fact set and $G$ the required goal facts. Action $a$ has preconditions $\mathrm{Pre}(a)$, add effects $\mathrm{Add}(a)$ and delete effects $\mathrm{Del}(a)$. All preconditions must hold in the current fact set $S$.

$$
S'=(S\setminus\mathrm{Del}(a))\cup\mathrm{Add}(a),\qquad \mathrm{Pre}(a)\subseteq S.
\tag{9.2}
$$

Here $S$ is a model state. The symbols do not directly denote the real external world. For a sequential plan, simulate every action and then check whether $G\subseteq S_{\mathrm{final}}$, equivalently whether the final state belongs to $\mathcal G$. The original STRIPS model includes a world model, operators, and a goal description [1](#ref-9-1). The smaller propositional model used here omits the original first-order theorem prover. [Chapter 3](../part1/ch03_agent_architecture.md) introduces the underlying objects. [Appendix C](../appendix_c_schemas.md) distinguishes their local representations.

A planner needs a task definition that specifies the business goal and the meaning of each state transition. The experiments in this chapter reference a goal with `goal_ref` and carry sandbox predicates in `goal_conditions`. Local positive propositions and a closed-world assumption are not promoted to a book-wide fact standard. In this propositional model, under the closed-world assumption, a proposition absent from $S$ is false in the model. Its absence does not establish that the corresponding condition is false in the external system; in production, "no approval was found" should remain unknown or unsatisfied rather than implying approval did not occur or licensing an unverified write.

### 9.2.2 Preconditions, Postconditions, and Evidence

A precondition is a condition that must hold before an action is allowed or can execute. A postcondition is a condition that the action model promises should hold after successful execution. Both are testable assertions. “Input is correct” or “the result is good” is insufficient. Preconditions for submission might include verified eligibility, a fixed material version, and approval covering the current object. A postcondition might be the creation of a queryable ticket identifier.

Acceptance evidence is a record that an independent observer uses to determine whether an acceptance condition holds. It should link the goal, task, object, and condition, and state the source, time, and version. Writing `postconditions: [submitted]` in a plan expresses an expectation. It is not evidence that submission succeeded. The conclusion requires reading external state, validating a receipt, or observing the result through an independent test. Chapter 13 examines how to verify the source and freshness of this evidence.

“Independent” also needs a concrete meaning. The mock observer in this chapter does not trust a completion flag inserted into the candidate. It reads evidence from the state actually updated by the trusted action model, separate from the plan-generation path. However, both paths still share the same action model: if the model omits a necessary condition, planning and acceptance can both miss it. Moreover, the same authors designed the generator, simulator, and tests, so the separation applies only to the logical paths and cannot replace independent human review and reproduction in a clean environment.

Acceptance granularity should match task granularity. Policy lookup can accept a source identifier and version. Eligibility verification can accept the computed condition result. Submission can accept that a ticket exists. Final status verification can accept that the ticket reached the specified state. If one node simultaneously “looks up, decides, approves, writes, and confirms”, failure makes it almost impossible to know which conditions hold, and repeated writes become hard to avoid. Splitting every word into a task adds meaningless dependency and tracking costs. A boundary that can be observed, fail, and be accepted independently is usually a better starting point.

### 9.2.3 Hard Constraints, Preferences, and Resources

A constraint defines a boundary that a plan must satisfy. Approval, authority, prohibitions on writes, and a total budget cap are hard constraints. Preferring a tool, reducing wait time, and concise output are usually preferences. Preferences cannot override hard constraints. If a low-cost tool lacks authority, the planner should find another lawful path or state that the goal cannot be completed under the given conditions.

A resource is a capability or allowance consumed, occupied, or awaited during execution, such as call count, model tokens, monetary cost, processing time, concurrency slots, or human approval capacity. Resource fields must include units and scope. This chapter uses only integer `credit` values and serial estimates in `duration_ms`. `credit` is a simulated unit, not currency, and `duration_ms` is not measured network latency.

For a serial budget, add the trusted tool costs and compare the sum with the cap. For task costs $c_i$ and a budget $B$, the constraint is $C=\sum_i c_i\le B$. Real tool costs can vary with parameters, retries, and output length, so uncertainty ranges and remaining allowance must be retained during execution. A candidate cannot bypass the budget by setting a write cost to zero. The validator must use the cost definitions in the trusted capability snapshot.

Time and money cannot be treated as the same resource. Total resource use across parallel branches usually still adds up. If resource conflicts are ignored, the critical-path length provides a lower bound on completion time. In this chapter's six-action dependency graph, each action carries a 10 ms duration estimate with credits of 1, 1, 1, 1, 2, and 1: running material preparation in parallel with policy lookup and eligibility verification shortens the critical path from 60 ms to 50 ms across five serial actions, yet additive credit use stays at 7 credits.

Waiting for human approval is also not latency a model can remove. If a plan requires two people to use a single device at the same time, a DAG does not remove the capacity conflict. This chapter’s serial mock does not model that scheduling problem. Capacity allocation belongs to Chapter 22.

SayCan connects skill selection from language instructions with a robot’s ability to execute a skill in a particular state [7](#ref-9-7). The transferable principle for enterprise tool planning is that a semantically reasonable next step must also connect to a currently available capability. This chapter expresses that connection through a trusted tool catalog and snapshot. It does not port the robot value function or the paper’s success rates.

### 9.2.4 Subtask Fields and Constraints

A structured plan puts dependencies, preconditions, and acceptance criteria into checkable fields, but structure alone does not make a plan correct. JSON Schema keywords such as `type`, `required`, `minimum`, and `uniqueItems` express types, required fields, lower bounds, and array uniqueness [9](#ref-9-9). Rules such as unique node IDs, acyclic dependencies, and approval before submission still require semantic checks. Treating successful JSON parsing as completed planning replaces omissions in natural language with omissions hidden behind complete fields.

Table 9.1 lists the dependency, resource, and acceptance fields of a subtask.

<a id="tab-9-1"></a>

**Table 9.1** Example subtask schema

|Field | Type/example | Chapter semantics and checks | Limitations |
|---|---|---|---|
|`id`|String, `submit` | Unique within this plan and non-empty | No cross-chapter ID convention is assumed |
|`depends_on`|String array, `["approve"]` | Predecessors must exist, the graph must be acyclic, and necessary causal edges must not be omitted | Not a thread or queue definition |
|`tool` / `tool_version`|`submit` / `mock-1` | Stable capability reference and exact version | Chapter 11 covers version compatibility |
|`preconditions`|`eligible, drafted, approved` | Must match the trusted action model and be checked in every permitted serialization | This chapter uses positive propositions only |
|`postconditions`|`["submitted"]` | Expected add effect, not completion evidence | Actual effects must be confirmed by observation |
|`delete_effects`|String array | Facts removed by the action, used to check causal threats | Continuous effects are unsupported |
|`resources`|`credit=2, duration_ms=10` | Must match the catalog, and totals must not exceed plan and environment budgets | Concurrent capacity and real billing are not simulated |
|`acceptance`|Non-empty predicate array | Conditions declared by the candidate must be producible by the action, with separate evidence collected at execution | Complete evidence cards are covered in Chapter 13 |

The plan envelope also contains a goal reference, plan version, previous-version reference, tool and state snapshot IDs, goal predicates, mutex constraints, budget, and task array. Goal predicates and constraints must match trusted inputs. These fields let consumers reject stale or altered candidates. Appendix C maps these fields across representations.

For `submit`, the trusted catalog says that it consumes 2 credits, requires `eligible`, `drafted`, and `approved`, and adds `submitted`. If a candidate removes `approved`, static checking reports a mismatch with the action model. If it keeps the precondition but removes the approval predecessor, the validator reports a missing approval dependency or an unsupported causal condition.

A candidate that populates every required JSON field and sets `submit`'s credit cost to 0 can still pass this chapter's non-negative-integer shape check while tampering with resource cost or omitting the approval predecessor. The executor must also recheck approval and remaining allowance at execution time rather than admitting a call based on valid JSON syntax.

### 9.2.5 Turning a Request into a Verifiable Goal Record

Return to the request “look up the policy, submit the application after eligibility and approval, and confirm its accepted status.” The first pass should identify the object, desired result, required process, and missing information before generating a tool list. The object is a specific application. The result is an observable accepted status. The process constraint is that eligibility and approval precede submission. If the application object is unknown, the planner may continue looking up general policy but must not place a guessed object in a write branch.

The second pass records these elements in checkable form. A goal reference identifies this request rather than a generic “process an application” template. Acceptance criteria state which state of which object must be observed. The budget records the allowance for this task, and prohibitions identify actions that must not occur. “Organize only, do not submit,” for example, requires the graph to contain no unauthorized submission path. Strict tool semantics cannot repair a goal that was misinterpreted during extraction from natural language.

In this chapter’s sandbox, the request is reduced to the initial fact `request`, the final goal `verified`, and the mutually exclusive facts `verified/denied`. `request` only indicates that a request exists for the exercise and contains no real user identity. `verified` is also a simulated observation. A real system must carry the object identifier and computed conditions into its evidence. If approval for application A is incorrectly used for application B, both Boolean values may be true while the business evidence remains invalid.

The third pass checks whether every condition has a producer. `verified` is produced by `verify`, which requires `submitted`. `submit` requires `eligible`, `drafted`, and `approved`. `approved` is produced by `approve`, which in turn requires eligibility and materials. Tracing this chain back to the initial state reveals policy lookup and material preparation as the two starting points. “There should be approval” becomes a concrete question about who produces it, who consumes it, and which dependency is required.

The plan must also distinguish informational conditions from business conditions. Obtaining a policy does not mean that the applicant satisfies it. Finding that a responsible person may approve does not mean that the person has approved. The former supplies input for a decision, while the latter is the decision or authorization result. If a plan compresses evidence sources and conclusions into one node, the executor sees only an ambiguous “policy check complete” and cannot tell which precondition it supports.

Finally, check whether the acceptance condition is too strong or too weak. If the requirement is that a ticket has been accepted, verifying only that the ticket exists is too weak. If the user only asks for a ticket number, waiting for final business processing may be too strong. The goal record must use the user’s criterion. A condition that cannot be observed in the current tool domain should be reported as missing observation capability rather than replaced by a confident model statement.

### 9.2.6 The Budget Must Cover the Full Chain, Not Only the Write

The six actions in the complete plan cost 1, 1, 1, 1, 2, and 1 credits, for a total of 7. Submission itself costs only 2, but eligibility, materials, approval, and final status verification must also be budgeted. Under a 6-credit cap, executing the first five steps spends $1+1+1+1+2=6$ credits, leaving zero balance to pay the final 1 credit for status verification after an external write has already occurred. The system cannot claim completion or make the budget look better by deleting `verify`; budgeting the full necessary chain before dispatch prevents exhausting funds on an unverified write.

Resource estimates must state which process they constrain. This chapter adds the simulated estimates in `duration_ms`, so the complete chain has a 60 ms serial estimate. That is not the graph’s shortest parallel completion time. By dependencies alone, policy, eligibility, approval, submission, and verification form a five-action longest chain with a 50 ms lower bound. The bound ignores resource contention, approval waits, and network variation, so it is not a completion-time promise.

Distinguish the plan budget from the trusted environment budget. A candidate that requests 100 credits cannot turn an environment allowance of 6 into 100. If the candidate self-limits to 6, it must obey that limit even when the environment offers 10, unless a clear new version is submitted. The code uses the smaller of the two caps. This prevents both a candidate from expanding its allowance and a consumer from ignoring the plan’s own cost constraint.

In a real system, estimates usually reserve allowance for verification and failure handling. If tool costs are uncertain, provide a range and state which inputs determine the upper bound. Without a reliable bound, an average cannot be treated as a hard guarantee. This chapter uses fixed integers in a deterministic catalog so that budget rejections can be checked by hand. The 7-credit figure does not measure real call prices or include retry reserves, human capacity, or cancellation costs.

## 9.3 Decomposition Algorithms and Plan Validation

### 9.3.1 Linear Decomposition: Clear Order, Hidden Constraints

A linear planner takes a goal, initial information, and available actions and returns a sequence of steps in total order. This representation suffices and stays easy to explain and accept step by step when tools are few, dependencies form a single serial chain without delete-effect threats, external state is stable, and downstream optimizers will not reorder steps. For the application scenario, the complete chain is lookup, eligibility, materials, approval, submission, and verification.

The cost of an ordered list is unnecessary waiting. Material preparation may not need to wait for policy lookup. Forced serialization removes the opportunity to prepare early. A subtler problem is that list order hides why a dependency exists. Is approval before submission because it is required, or only because the author wrote it first? If an optimizer later reorders steps, a plan without explicit causal edges may fail.

Generating a list of length $n$ records $n$ items. Searching for an action sequence that reaches a goal may explore many branches, so a linear output must not be confused with linear planning complexity. Checking a given serial plan is more direct. Start at $S_0$, test each precondition, apply each effect, and check the goal at the end. The check is valid relative to the supplied model and can still miss conditions omitted from that model.

### 9.3.2 DAGs and Partial Orders: Fixing Only Necessary Ordering

A task DAG represents tasks as nodes and dependencies as directed edges. Acyclicity guarantees a topological order. DAGs express independent branches and join points well. Here, policy lookup → eligibility and material preparation are two branches, with approval as the join. The planner must output dependencies so the scheduler can choose ready tasks.

An acyclic graph only answers whether an order exists. It does not show that every permitted order succeeds. Suppose approval requires eligibility and materials, but the graph keeps only material preparation → approval. One run may verify eligibility first and pass. Another scheduler may finish materials and start approval while eligibility is absent. Checking one fortunate topological order does not prove that the graph constrains execution sufficiently.

Partial-order planning also tracks causal links. If action u produces condition p and action v uses p, the plan must protect p from being deleted between u and v. UCPOP treats unsupported preconditions and threats to causal links as problems to resolve [2](#ref-9-2). A small counterexample here has approval produce `approved`, a revocation action delete it, and submission require it. If revocation and submission both depend only on approval, the failing order approval → revocation → submission is allowed.

In partial-order planning, resolving such a threat relies on two ordering constraints: promotion places the threatening step after the consumer (`submit` → `revoke`), while demotion places it before the producer (`revoke` → `approve`). Because revocation itself requires prior approval here, only promotion is feasible. Encoding these causal links explicitly lets a scheduler reorder unrelated steps without violating intermediate preconditions.

A task DAG is a representation. Partial-order planning is a family of methods for establishing and protecting ordering constraints. They are not the same algorithm just because both use arrows. The accompanying validator does not implement UCPOP’s full ADL search. It enumerates serial topological orders in a small discrete model and requires every permitted serialization to be legal, which is more conservative than finding one executable order.

### 9.3.3 Hierarchical Decomposition: Encoding Domain Methods in Planning

Hierarchical decomposition starts from a compound task. “Process an application” can be decomposed into eligibility preparation, material preparation, approval and submission, and status verification, then into executable actions. HTNs usually use methods to describe how a compound task can be completed by a subtask network. Method selection must also satisfy conditions and constraints [3](#ref-9-3). When a domain already has maintainable processes, hierarchical methods can reuse that knowledge.

In an HTN, “process an application” differs from the final state “have an accepted ticket.” The latter describes the desired state, while the former may require a specified process. Creating an accepted state by bypassing approval does not satisfy that process. Erol and colleagues use the distinction between compound and goal tasks to explain the expressiveness issue [3](#ref-9-3). Acceptance can target an outcome or a required process condition.

An HTN problem needs at least an initial state, an initial task network, primitive actions, and decomposition methods. Solving repeatedly selects a compound task and an applicable method, replaces the task with its subnetwork, and combines constraints until only primitive actions remain with a legal execution order. Missing methods can make decomposition fail. Cyclic methods may produce infinite decomposition branches. Resource and state effects from branches can conflict. Maintaining a neat decomposition tree does not solve these problems automatically.

For instance, if a domain method re-expands a compound task such as "verify supplementary documents" into itself on failure without capping recursion depth or decreasing the count of remaining unverified items, decomposition may fail to terminate at planning time. Practical HTN deployments therefore pair recursive methods with a well-founded decreasing measure or an explicit expansion bound, and still run acyclicity and budget checks on the resulting primitive graph.

Hierarchical methods add domain structure and knowledge-maintenance responsibility. Original HTN complexity analyses depend on whether variables are allowed, whether tasks are totally ordered, and how nonprimitive tasks are restricted [3](#ref-9-3). It cannot be summarized as “hierarchy is faster.” The experiments here implement only flat task graphs. HTN planning is discussed here for comparison, and a nested JSON array is not presented as an HTN solver.

The three representations can be combined. Domain methods can first expand compound tasks into a DAG with causal constraints, after which the runtime selects an order that satisfies them. The choice should reflect maintainable domain knowledge, parallelism needs, and validation cost. Use a linear plan for a short serial task, a DAG when independent branches are clear, and hierarchical methods when many stable process families justify their maintenance.

### 9.3.4 Layered Static Checks

Static checking takes a candidate Plan and a trusted environment snapshot as input. It returns a status, structured diagnostics, the snapshots used, and optionally a failure witness. The candidate and trusted environment must be supplied separately. Otherwise, a model could define “submission requires no approval” as part of the plan and then have the validator verify the rule it invented.

The validator in this chapter has four layers ordered from lowest to highest computational cost. The first checks shape, including types, required fields, non-empty values, non-negative integers, and unknown fields. The second checks the graph and references, including unique nodes, existing predecessors, and acyclicity. The third compares tool versions, preconditions, effects, resources, and approval attributes. The fourth simulates permitted execution orders and checks preconditions, mutex invariants, and the final goal.

Layered short-circuiting eliminates cheap, explicit errors before spending enumeration budget on causal checks. For cyclic `CH09-SYN-08`, layer 2 reports `CYCLE` without invoking layer 4 order enumeration. For `CH09-SYN-10`, which understates submission cost, layer 3 catches `RESOURCE_ESTIMATE_MISMATCH` directly against the catalog. Only `CH09-SYN-09`, which is acyclic and catalog-consistent yet omits an edge, reaches layer 4 to reveal that `draft` → `approve` violates eligibility. Each diagnostic code therefore points directly to its corresponding check layer.

```python
report = validate(candidate_plan, trusted_environment, max_orders=1000)
if report["status"] == "VALID_UNDER_MODEL":
    # This only means that the plan may proceed to trusted pre-execution checks. It must not yet be recorded as completed.
    pass
```

The shape checker implements only the JSON Schema keywords used in the local plan. Migrating to a shared schema requires a validator for the corresponding dialect and an explicit version migration. Even a plan in which every field conforms to the schema can omit the dependency that forces approval to precede submission.

The checking budget is also an algorithmic boundary. A topological check using adjacency lists and an in-degree queue runs in $O(|V|+|E|)$ time for a graph with vertex set $V$ and edge set $E$. This chapter’s small implementation repeatedly scans ready nodes and has a higher worst-case bound, so it makes no performance promise. Enumerating all topological orders can yield up to $|V|!$ sequences, with action simulation for each. The code budgets 1,000 complete serializations and reports UNKNOWN when the limit is exceeded. For large task graphs, use targeted threat analysis, constraint solving, or model checking instead of reusing the example enumerator directly.

VAL grounds plan validation in explicit PDDL semantics and covers richer temporal and numeric effects than this chapter [4](#ref-9-4). The engineering lesson adopted here is to state the validation semantics explicitly. This serialized checker does not support action overlap, continuous quantities, stochastic effects, or concurrent writes to external systems. A separate analysis of resources, locks, and external-system consistency is still required before labeling a tool “parallel.”

Fig. 9.2 shows two distinct return paths: an explicit conflict returns the candidate to the planner for revision, whereas insufficient information requires gathering evidence first. Only candidates that pass static checks proceed to preflight review.

<a id="fig-9-2"></a>

![A candidate plan undergoes static validation, where invalid plans return for revision and unknown cases gather more evidence. Valid plans proceed to a separate preflight check of versions, permissions, and budget that blocks on failure, followed by logged execution and an independent outcome query.](../../images/ch09/figures/Fig-09-02-EN.svg)

**Fig. 9.2** Static validation, preflight review, execution, and independent verification of the outcome

### 9.3.5 Candidate Validation and Goal Feasibility Are Different Questions

Let $L(P)$ be the set of all topological orderings of an acyclic candidate graph $P$, and let $V(\pi)$ indicate that a sequence $\pi$ of trusted available actions satisfies all action preconditions, preserves the state invariants at every step, respects the resource limits, and reaches the goal from the given initial state. If the scheduler may choose any ready node, candidate acceptance requires $\forall \pi \in L(P), V(\pi)$. Goal feasibility requires only that there exists a valid sequence $\pi$ permitted by the action domain such that $V(\pi)$ holds, and that path need not even belong to $L(P)$.

For example, suppose both approval and submission depend on material preparation, with no edge between approval and submission. An ordering that runs approval first can succeed, whereas an ordering that runs submission first violates a precondition. Instance `CH09-SYN-09` in the experiment exhibits the same pattern: approval omits its incoming edge from eligibility verification, permitting `draft` → `approve` before eligibility exists while `policy` → `qualify` → `draft` → `approve` succeeds. One successful trace is enough to prove that the goal is feasible, yet one failing ordering is enough to refute an arbitrary-order execution guarantee for that graph. The resource scheduling discussed in Chapter 22 must also constrain concurrency separately, because serialization checking alone does not verify isolation for concurrent writes.

A validator result of INVALID proves only that the current candidate cannot be used under the stated rules. A plan that omits approval is invalid, yet another valid plan may exist as long as the environment still has an approval capability. If the system reports every candidate failure as “your goal cannot be completed,” it wrongly attributes a generator shortcoming to the user’s requirement.

This chapter also implements `search_feasibility`. Starting from the trusted initial state, it enumerates states produced by available actions and records cumulative credit and duration budgets. When it finds a state satisfying the goal, it returns SAT_MODEL and a witness action sequence. If it exhausts the reachable states in the finite model without finding the goal, it returns UNSAT_MODEL. If it exceeds the 10,000-state budget, it returns UNKNOWN. The search does not read a truth label from the candidate plan or modify the user goal.

This path is not a complete real-world feasibility decision. It assumes that actions, facts, effects, and budgets are known, discrete, and deterministic. Human negotiation, newly granted permissions, and substitute tools outside the model are outside its search domain. SAT_MODEL proves that a serial solution exists within the model. It does not prove that every schedule of the original candidate DAG is safe. UNSAT_MODEL must be explained together with the tool snapshot, constraints, and budget, without dropping those qualifiers.

With $F$ binary propositions and nonnegative integer credit and time budgets $B$ and $T$, the state space has at most $2^F(B+1)(T+1)$ elements. With $F=10$, $B=20$, and $T=10$, the bound is $2^{10}\times21\times11=236{,}544$. The search keys each state by the fact set and both costs already incurred. It discards actions that exceed a resource limit and skips actions that leave the facts unchanged. These rules rely on the absence of unmodeled benefits from waiting or repeating an action. If the search exceeds its separate limit on visited states, it reports `UNKNOWN`. Exhausting the admissible search space without reaching the goal supports `UNSAT_MODEL`.

In the LLM-Modulo framework, models propose plans, and external critics check hard constraints and assess soft preferences [6](#ref-9-6). This chapter likewise separates candidate generation from trusted checking: a candidate plan must pass all applicable hard-constraint checks, soft preferences evaluate feasible plans rather than offsetting hard-constraint failures, and any verdict covers only the conditions modeled by the critics. Whether a candidate comes from an LLM, a person, or a template, the basis and scope of hard-constraint checks must be stated independently.

### 9.3.6 Static Validity Can Still End in Execution Failure

The state VALID_UNDER_MODEL in this chapter must be read in full as “valid under the supplied trusted model, state snapshot, and serialization rules.” It does not guarantee that tools remain online after the snapshot, that human approval is not revoked, that an external interface has the exact semantics modeled, or that the business record has been persisted. These gaps can be reduced, but stronger status names cannot erase them.

Before execution, recheck tool versions, permissions, approval scope, and remaining budget. If any have changed, stop admission and retain the diagnostics. Plan updates belong to Chapter 10. If a timeout or uncertain result occurs after an operation has been sent, do not choose replay based only on the static plan. Chapter 12 handles actual side effects, idempotency, and retries, while Chapter 13 handles cross-step recovery and acceptance. A unique plan ID does not give a remote call exactly-once semantics by itself.

In the local experiments, CH09-SYN-14 takes submit offline after the snapshot, while CH09-SYN-15 returns HTTP 200 from submit without updating business facts. Static checks pass for both, while the actual mock fails for both. The first illustrates pre-execution capability snapshot drift and the second illustrates post-execution divergence between protocol status and business state; both lie outside static validation boundaries and cannot be eliminated by stricter static rules alone. These are code-injected examples, not production measurements.

### 9.3.7 Trace Backward from the Goal, Then Check State Forward

A decomposition that is easy to inspect manually works backward from the goal to its preconditions, then verifies the result forward from the initial state. Selecting the only `verify` action that produces `verified` creates a requirement for `submitted`. Selecting `submit` introduces `eligible`, `drafted`, and `approved`. Expand until every leaf condition is supported by an initial fact or an existing action. This follows the action-precondition/effect model [1](#ref-9-1). The selection rules below are a derivation for this small tool domain.

Backward tracing should maintain at least three objects: unsupported conditions, selected actions, and support relations. A plain to-do list can cause the same condition to be expanded repeatedly on different branches. For example, both `submit` and `approve` require `eligible`. In this chapter’s single-request, no-revocation model, one `qualify` action can support both consumers without verifying eligibility twice.

A shared producer is valid only under stated conditions. If `eligible` may be deleted between uses, or the consumers concern different objects, identical predicate names are insufficient grounds for merging. Likewise, two tasks called “prepare materials” need not use the same policy version or produce the same output. Merge work only when its semantics, object, version, and validity scope are compatible. Matching strings provide only a preliminary clue.

When multiple actions can establish a condition, keep the alternatives open. A policy may be available from a cache or an authoritative source, with different costs and freshness guarantees. If the cheapest tool cannot deliver the required version, return to the choice point and try another producer instead of relaxing the goal. The example has only one producer per key fact and therefore omits full backtracking. A larger tool domain would require an algorithm that handles these alternatives.

After backward expansion, run a forward simulation. Backward tracing shows only that each requirement appears to have a producer. Producers may still conflict in one execution. Two actions can each produce a required fact while deleting the other’s result, leaving no final state that satisfies all goals.

Suppose a workflow requires both archiving a document and applying an amendment: archiving adds `archived` while deleting `editable`, whereas amending requires `editable` and adds `amended`. Backward chaining finds a producer for each goal fact, yet forward simulation immediately reveals that archiving before amending breaks the precondition and forces the order amend → archive. If each action is the sole producer of its respective goal fact and deletes the other, neither ordering can establish both facts simultaneously. The backward pass identifies causal support; the forward pass checks state transitions, so neither can be omitted.

Cycles in decomposition graphs have different meanings. An executable candidate in which A depends on B and B on A must be rejected because neither can finish first. A domain method that calls itself poses a different problem. Termination may require a decreasing size measure or a depth limit. HTN methods can express repetitive structures [3](#ref-9-3), but the finite candidate ultimately passed to this validator must still obey the task graph rules.

### 9.3.8 How a Complete Candidate Is Checked Layer by Layer

In CH09-SYN-01, the root record supplies `plan-01`, version 1, a goal reference, and a snapshot ID. The task array contains six actions. Validation, feasibility diagnosis and simulated execution yield separate observations.

The first layer checks whether the object can be interpreted under the contract. An empty `acceptance` field gives no way to assess the subtask. Negative credit values undermine budget comparisons. Because Python treats bool as a subclass of int, the implementation explicitly requires an integer type and rejects `True` as a value of 1 credit. Type checks address input shape. They say nothing yet about the feasibility of the business goal.

Layers two and three check the graph and the trusted catalog. Duplicate node IDs can cause one dictionary entry to mask another task. A dependency on a nonexistent ID may leave a consumer waiting indefinitely. Comparing the preconditions, version, and cost of submit against the catalog prevents a candidate from presenting an internally consistent but false claim of “no approval required” or “zero cost.” The calling boundary must enforce the assumption that tool descriptions are trusted inputs. A candidate cannot supply its own editable environment as a substitute.

The last layer simulates from `{request}`. Because the two-node chain policy → eligibility runs in parallel with the single-node branch materials before approval, there are $\binom{3}{1}=3$ permitted prefixes: policy → eligibility → materials, policy → materials → eligibility, and materials → policy → eligibility. Approval, submission, and verification must follow each prefix. All three establish eligible and drafted and converge before approval. Only submission establishes submitted, and only verification establishes verified. The example passes all three serializations, beyond demonstrating a single successful trace.

In the report, `checked_orders` counts complete orderings covered by validation. It does not count executions. The simulation did not submit three applications. On failure, `witness` gives the prefix that produced the error and may end well before the goal. It helps locate the defect. Saving a counterexample as an execution trace would create a false record of a write that did not occur.

CH09-SYN-06 illustrates a different chain of events. The candidate retains the approval precondition for submit but removes the approve node. The catalog still requires approval for submit. The validator can report `APPROVAL_DEPENDENCY_MISSING` before simulating any ordering. A separate feasibility search can still find a solution using the approve tool available in the environment. Rejecting this candidate is consistent with the goal remaining feasible.

### 9.3.9 Why Validation Conclusions Need Semantic Scope

For a finite task graph, successive state updates explain the verdict. If the initial state is correct, each step’s preconditions hold at that point, and action effects describe transitions accurately, simulation yields the same states as executing those steps in the model. Checking invariants at every step and the goal at the end determines whether the ordering meets the model requirements. Graph-level admission requires establishing validity for every permitted ordering, whether by enumeration or by an equivalent analysis.

This argument rests on specific assumptions. If a tool can fail randomly, its effects are no longer guaranteed facts. If external actors delete facts, graph actions alone cannot determine the next state. If operations overlap, serial transitions may miss actual interleavings. Restricting the model keeps the checks complete and readable within their scope. These broader problems remain open in this implementation. VAL’s treatment of time and continuous effects illustrates how richer semantics demand corresponding validation mechanisms [4](#ref-9-4).

Goal feasibility search also depends on retaining the information needed for decisions. Deduplicating on facts alone can hide resource differences. Two paths reaching identical facts at costs of 2 and 5 credits may allow different continuations. The deduplication key therefore includes facts, cumulative credit, and cumulative duration. Seeing a fact set once does not eliminate all other resource combinations.

Keeping every resource combination can inflate the state space. Larger systems may prune paths once dominance has been proved. For identical facts, one path may safely replace another if it consumes no more of either nonnegative resource and the state captures all other path-dependent constraints. Omitting approval expiry, operation counts, or risk allowances could make this pruning discard a necessary path: a path that spends 1 extra credit to secure an approval with a longer validity window may become the sole viable continuation when later steps must wait. The example omits this optimization and makes no unmeasured speedup claims.

The validator also needs a defined outcome for its own failures. A concrete precondition counterexample warrants rejection. Running out of budget before covering the search space warrants only UNKNOWN. Consumers must preserve the distinction. Calling every nonpass “an impossible requirement” turns a computational limit into a business error. Treating UNKNOWN as a pass leaves the executor responsible for an unfinished proof.

## 9.4 Infeasible and Incomplete Plans

### 9.4.1 First Identify Where the Problem Lies

Incomplete plans, infeasible goals, and inconclusive diagnoses require different handling. An incomplete plan lacks required steps, conditions, or evidence and should normally be regenerated or completed. An infeasible goal has no solution under the stated model and constraints, so the conflict and permitted changes should be explained. An inconclusive diagnosis may reflect unknown state, missing tool descriptions, or an exhausted search budget. Preserve `UNKNOWN` and state what observation or computation is still needed.

These outcomes are not mutually exclusive (instances 16–20 are both `INVALID` as candidates and `UNSAT_MODEL` as goals), yet they route to distinct decision authorities. On receiving `INVALID`, the controller first checks goal feasibility: if `SAT_MODEL`, return the candidate to the planner for regeneration under the original goal and budget; if `UNSAT_MODEL`, return to the user or business owner to relax budget, add capabilities, or adjust objectives. When `UNKNOWN` appears, specify whether it arose from candidate validation or feasibility search, freeze writes, and gather observations or raise the relevant budget.

“Approval status is unknown” differs from “no approval path is available.” The former can be addressed with a read query, while the latter may be `UNSAT` in a fixed tool domain. If the user has not specified an application object, the planner must not invent one. It can prepare object-independent policy materials while keeping the write branch unready. Read-only work that can proceed independently should be separated from actions that require clarification.

Table 9.2 distinguishes revisable candidate defects from environmental limits by where each failure is detected.

<a id="tab-9-2"></a>

**Table 9.2** Plan defect matrix

| Defect | Observable signal | Detection point | Handling and evidence |
|---|---|---|---|
| Missing step / missing condition | No producer for approval, or eligibility unsupported | Action matching and causal simulation | Reject the current candidate and record a failure prefix. Do not automatically claim the goal is impossible |
| Dependency cycle | No complete topological order | Graph check, `CYCLE` | Return the dependency conflict and revise the candidate |
| Dangling dependency | Predecessor ID does not exist | Reference check | Return the missing ID and forbid dropping the edge unannounced |
| Missing / offline tool | Capability absent or snapshot unavailable | Trusted catalog comparison | Find a lawful replacement. Do not fabricate a successful call |
| Insufficient budget | Minimum cost of a required chain exceeds the limit | Resource accumulation / feasibility search | Preserve the cost trace and request a budget change or a smaller goal |
| Goal conflict | Mutually exclusive predicates are required together | Goal-invariant check | Explain the conflict and wait for the user to choose |
| Unordered causal threat | A topological order violates a precondition | Full serialization or dedicated threat analysis | Add the required constraint and retain the counterexample order |
| Validation budget exhausted | Not all allowed orders were covered | Validator budget | Return `UNKNOWN`, not pass or unsatisfiable |
| Runtime drift | Old snapshot passed, but the tool is unavailable at execution | Recheck before execution | Stop new actions and revise after observation in Chapter 10 |
| Missing independent business evidence | HTTP success without a state fact | Acceptance criteria from Chapter 13, checked by a simulated observer | Keep failure or unknown and do not fill in a completion flag |

### 9.4.2 Make Infeasibility Explanations Checkable

A useful infeasibility explanation points to concrete constraints. For example, “the goal requires `verified`; the only action producing it requires `submitted`; the only `submit` action is unavailable; and the initial state lacks `submitted`” helps more than “the system does not support this.” A budget counterexample should give the minimum cost of the necessary chain and the limit, rather than reporting only “insufficient resources.”

Each of the five infeasible instances isolates one cause. Case 16 lacks a trusted approval capability. In 17 the only submission tool is offline. In 18 the minimum required chain costs 7 credits against a budget of 6. Case 19 requires mutually exclusive `verified` and `denied`. Case 20 requires `archived`, which is absent initially and produced by no action. Each explanation can be checked against the small tool catalog.

In instances 16 and 17 a required capability is missing from the catalog or marked offline. In 18 even the cheapest valid chain exceeds the budget. Instance 19 contradicts an invariant and can be rejected before expanding the search. In 20 the required predicate occurs neither among the initial facts nor in any action’s add effects. Each cause demands a different remedy and cannot be collapsed into a generic failure label.

These cases distinguish a conflicting goal from a candidate missing a step. Adding an approval node can repair the latter. Adding steps cannot make mutually exclusive goals true at the same time. When a real hard-constraint conflict is found, ask the user to choose which goal or constraint may change. Do not delete half the request and report success. Preference conflicts may be resolved using an authorized priority, with the trade-off recorded.

Validation feedback should identify an actionable problem. `APPROVAL_DEPENDENCY_MISSING: submit` locates the gap at one node. A failing ordering shows which permitted sequence violates a precondition. Logs need only these explicit grounds, versions, and input hashes. There is no need to retain extraneous hidden reasoning. Chapter 10 explains how a reviser uses feedback and when iteration ends.

### 9.4.3 Changing Tool Capabilities and Approval

A tool-capability snapshot needs at least a stable ID, version, availability, input/output semantics, cost, and permission boundary. “Supports submission” in a catalog is a capability claim, not user authorization. A plan saying “approval required” cannot create approval. Real approval must cover the correct subject, object, and operation and remain valid. This chapter’s `approved` fact is limited to a single-request sandbox and cannot be applied directly to a multi-user or multi-tenant system.

The timing of tool withdrawal matters. If a tool is already offline at planning time, exclude it and look for an alternative. If it goes offline after validation, a pre-execution check must catch the change. Even a reachable tool may return a different data version. If policy v1 allowed an application but v2 governs at execution time, the system must recheck eligibility and the applicability of approval. Opening the URL alone proves little.

A static inventory limits the capabilities a candidate can cite and reduces the scope for inventing tools. The world can still change. SayCan distinguishes linguistic suitability from the feasibility of a skill in the current state of a particular robotic environment [7](#ref-9-7), illustrating the need to ground capabilities. The enterprise case is an analogy. Each domain must define its own permissions and policy validity.

### 9.4.4 What to Preserve When Resources Are Insufficient

A plan should retain the target budget, candidate estimate, and actual consumption during execution. When the budget is insufficient, first check units, scope, and the necessary chain. Verify that a per-call price was not treated as the end-to-end cost, that status verification was not omitted, and that retry allowance was not hidden inside a tool. A checker must not make the budget “pass” by accepting an understated candidate cost.

Possible responses include using a lower-cost capability with equivalent semantics, removing optional steps that the user has authorized the system to omit, saving a draft while waiting for more budget, or stating that the current model has no solution. Removing approval or final acceptance is generally not a legitimate cost reduction. If the user authorized only queries, complete those queries and return the evidence-backed partial result. A partial result must be distinguished from full goal completion.

Resource insufficiency can also arise from validation itself. With many independent candidate nodes, order enumeration may exhaust the computation budget first. The system then knows only that the proof is incomplete, not that the plan must fail. `UNKNOWN` should block automatic writes while allowing human review or a more suitable validator to continue. Mapping every timeout to infeasibility harms interpretability and makes evaluation confuse validator limits with goal limits.

### 9.4.5 From a Failure Witness to a Checkable Disposition

Diagnosis should first identify the layer where failure occurred, then decide whether the goal must change. For CH09-SYN-08, the error is a cycle in the candidate graph. Return the graph while retaining the original goal and tool snapshot. The user need not restate the entire request because of a modeling error. For CH09-SYN-18, the trusted cost of the necessary chain exceeds the budget. If the budget is hard, rephrasing cannot solve the problem. Both cases reject the current dispatch, but their next actions differ.

The budget example gives a short infeasibility argument. Starting with request alone, reaching verified requires the sole verify action, which in turn requires submit. Submission requires eligibility, materials, and approval. Tracing the catalog backward shows that all six actions are indispensable, summing itemized trusted costs to a lower bound of $1+1+1+1+2+1=7$ credits. Against a cap of 6 credits, every legal sequence satisfying the goal exceeds budget, ruling out a complete solution within the model.

This lower-bound proof also records the exact assumptions that could invalidate it. It relies on unique producers for each key fact and an initial state containing only `request`. If the environment already holds a trusted `submitted` fact, the necessary chain shrinks to a single `verify` step at 1 credit; if the catalog adds an authorized equivalent submission tool costing 1 credit, the lower bound drops to 6 credits. Recording these assumptions alongside the infeasibility report tells consumers when environmental changes warrant recomputing reachability.

Conflicting goals require a different basis. If an invariant forbids `verified` and `denied` from holding together while the goal requires both, no state satisfying the invariant can satisfy the goal. Trying more candidates will not help. The system must not choose which condition to retain for the user. The goal may contain an input error or require clarification of the negation or object scope. The diagnosis should identify the conflicting pair instead of dropping one condition without confirmation.

Evidence for an unreachable goal should also be specific. `archived` is absent initially, and no catalog action adds it, so no current action sequence can establish the fact. This explanation is limited to the current capability domain. An archive process may exist outside the integration. The next step is to add a trusted capability or adjust the requested scope, not to let the model invent an `archive` tool and continue.

`UNKNOWN` must state what is missing. If approval has not been queried, list the object and state that must be observed. If tool documentation is missing, identify the precondition or effect that cannot be verified. If enumeration only hit its limit, retain the checked scope and current budget. None should trigger an automatic write, but only the third directly points to increasing computation budget. A generic “the system is uncertain” does not guide remediation.

All these remedies share a limit. Plans may improve only within the user’s authorization. Adding a missing read-only check usually stays within scope. Raising the spending limit, extending the set of objects, or relaxing approval changes hard constraints and requires an external decision. A reviser must distinguish representation errors it can correct from business trade-offs someone else must resolve. Chapter 10 covers state management after execution. Here the distinction enters diagnostics before the first dispatch.

### 9.4.6 Record Diagnostic Basis and Constraint Changes Separately

A diagnostic should identify the object it rules out, the grounds for doing so, and the permissible remedy. `CYCLE` rejects the current dependency graph because the remaining nodes admit no topological ordering. `BUDGET_EXCEEDED` rejects the combination of current costs and cap based on itemized trusted catalog costs. UNSAT_MODEL rules out goal reachability within the modeled budget, which requires conflicting goals, a necessary cost bound, or exhaustive analysis of reachable states. A generic “plan failed” would lose these distinctions.

The validator stores codes and location details in `errors` and the relevant ordering prefix in `witness`. Feasibility search reports its own status, expansion count, and success witness. These fields support review but do not constitute an infeasibility certificate that a separate proof checker can verify independently. In particular, exhaustive search depends on a correct implementation and an accurate environment model. Independent reproduction must examine both assumptions beyond checking for the word UNSAT.

When errors coexist, avoid premature conclusions. A candidate might contain a dangling dependency and use a retired tool. The dangling reference alone warrants rejection but cannot explain every business constraint. After repairing the reference, recheck tools and budget. The implementation returns early on some errors, so its report records the first detected defect rather than all defects or a minimal unsatisfiable subset. Treat diagnostics as findings to date and rerun the relevant checks whenever the candidate changes.

Record the reasons for constraint changes separately. Raising the budget from 6 to 7 changes the problem inputs, whereas regenerating a candidate to fill a missing field can preserve the original budget. A budget change requires a record of who authorized it, which goal it covers, and the first version to which it applies. Otherwise, repeated attempts may gradually erode constraints until a “successful plan” bears little demonstrable relation to the original requirements.

Compare goals and trusted environments before comparing the task graphs of two versions. Changing verified to submitted can suddenly make a candidate that omits final verification acceptable. This narrows acceptance criteria without improving planning. Similarly, restoring a tool can make a goal reachable again without any improvement to the candidate generator. Evaluation and runtime logs must capture such changes to explain differences in outcomes.

### 9.4.7 State What Can Proceed When Information Is Missing

Incomplete information does not necessarily require stopping all work. If the user has not chosen an application object, general policy lookup and a list of required materials may still proceed. Eligibility judgment, approval, and submission should remain unready. The plan can separate these scopes, turning completed read-only work into a sourced intermediate artifact while stating that it does not yet support a write for a specific object.

Intermediate artifacts must retain their conditions of applicability. Suppose a materials checklist was compiled under policy v1 and both the object and policy version subsequently changed. The old checklist cannot lead directly to submission. Prior work offers traceable inputs, while a passed precondition can expire. Before execution, check that the artifact still covers the current object and version. The chapters on state and runtimes address how to persist those associations.

Clarification should target the smallest information gap blocking planning. If only the application object is missing, repeatedly asking whether the user still wants the task done adds little. If the approval authority and scope are missing, specify the authorization details needed. Minimality here is an interaction design goal. The example implements no formal algorithm for finding a minimum question set. The runnable examples use complete inputs, and the discussion of incomplete information provides design criteria.

Report partial progress in terms of evidence. “The policy source and materials checklist are available. Individual eligibility has yet to be verified, and nothing has been submitted.” The user can then decide how to proceed without mistaking planned actions for past events. Keep unready nodes in both the graph and business records rather than deleting them to produce a tidy completion status.

## 9.5 Plan Quality Evaluation

### 9.5.1 Define What Is Being Evaluated

Plan quality spans at least parseability, dependency validity, causal executability, goal feasibility classification, budget compliance, and evidence sufficiency. Each can fail independently. Complete, acyclic JSON may omit eligibility. A feasible goal may receive a bad candidate. A statically valid candidate may fail at runtime after a tool change. A single success rate obscures these differences unless it identifies the denominator and decision point.

Valmeekam and colleagues specify an action domain, problem descriptions, extraction rules, and external validation procedures, distinguishing autonomous generation from assisted planning [5](#ref-9-5). This chapter adopts their verifiable evaluation design without extrapolating findings on 2023 models to all current models. All inputs, candidates, and faults here are original synthetic examples. No language model was invoked.

The deterministic simulation input contains 20 business-goal instances with stable IDs and 6 shared tools. Of these goals, 15 are solvable under the given model and budget, and 5 are intentionally unsolvable. Instances include a complete plan, missing approval, missing eligibility, a dependency cycle, a precondition without an ordering constraint, underreported resources, execution-time drift, and missing evidence. This controlled demonstration uses data drawn largely from a single source. They cannot estimate failure probabilities in real business systems.

### 9.5.2 How the Three Groups Run

The free-text group uses the candidate’s list of tool names. Each line must follow the pattern `- 使用 <tool>。` (“use `<tool>`”), where `<tool>` is a registered tool name. The adapter rejects unknown or repeated names, constructs a serial chain in list order, and fills in preconditions, postconditions, and resources from the trusted catalog. It is neither a general natural language parser nor a model. The structured group uses the original candidate DAG and scores it offline without gating execution on the static report. The structured group with validation admits only VALID_UNDER_MODEL candidates and additionally runs bounded state-space search to diagnose goal feasibility in the model.

All three groups retain the same runtime approval, precondition, and budget guards. The experiment keeps write controls active throughout. All groups run offline validation for scoring. Only the third uses it for admission. That group neither repairs rejected candidates nor calls a model or drops failures. Measuring real models would require fixed model versions, prompts, budgets, extractors, and repetition protocols. This run includes no such measurements.

This reject-without-repair baseline is intentional because it separates static gating from candidate regeneration. Hypothetically, if all five rejected but solvable candidates were successfully repaired using their `SAT_MODEL` witnesses and structural error codes while the two runtime faults persisted, overall completion would rise from 8/20 to 13/20 (and from 8/15 to 13/15 over solvable goals) while keeping 5/5 infeasibility detection and zero wasted infeasible dispatches.

One confound is explicit. Converting a list into a chain removes original cycles or missing edges, and catalog normalization corrects understated resource requirements. The structured group retains these defects. The third group also adds feasibility search. The experiment therefore compares three specific local processing configurations and cannot isolate the causal effect of free text versus JSON.

### 9.5.3 Denominators and Computational Costs

The structural dependency validity rate is the fraction of the 20 candidates with no shape errors, duplicate IDs, dangling dependencies, or cycles. The text group is scored after conversion to a chain. Static validity requires every permitted serialization to satisfy preconditions, mutual exclusions, and the goal. Goal feasibility accuracy counts SAT/UNSAT diagnoses that match manually verifiable ground truth, with UNKNOWN reported separately. The first two groups assume feasibility by default. The third performs additional search.

Execution succeeds when the independent mock observer’s evidence satisfies the goal. The primary denominator remains 20, with rejected candidates counted as unsuccessful. Results also report successes on the 15 feasible goals and the conditional success rate among admitted candidates. Reporting only 8/10 after admission while omitting 8/20 overall would misrepresent a rejection policy as improved completion ability. Both figures matter because they answer different questions.

Planning cost comprises UTF-8 payload bytes, local adaptation, validation and search time, and the number of states expanded. Timing excludes execution and includes offline scoring for every group, so it does not measure generation latency alone. With no model calls, tokens are unmeasured (null) and billed cost is 0. Byte counts cannot stand in for unmeasured tokens. Mock execution credits are listed separately and have no monetary value.

The third group's 154 expanded search states across the 20 instances (counting popped states including goal-hit states) can also be checked case by case. The 12 solvable instances targeting `verified` (`01–10`, `14`, and `15`) expand 9 states each for 108 states. The three partial-scope goals (`11`, `12`, and `13`) expand 3, 5, and 8 states for 16 states. The five infeasible goals (`16–20`) expand 6, 7, 8, 0, and 9 states for 30 states, summing to 154: case 19 fails upfront on the goal mutex invariant with 0 expansions, while in the current forward-search implementation case 20 traverses all 9 reachable states before concluding `archived` is unreachable.

In the deterministic simulation, each of the 20 fixed inputs ran once in each of three configurations, yielding 60 records.

### 9.5.4 How to Interpret the Results

Table 9.3 reports results across all goals, feasible goals, and admitted candidates so outcomes before and after gating can be compared directly.

<a id="tab-9-3"></a>

**Table 9.3** Deterministic experiment results for three plan-processing configurations

|Metric|Adapted text chain|Structured DAG|DAG with validation/search|
|---|---:|---:|---:|
|Valid structure and dependencies|20/20|19/20|19/20|
|Statically valid candidates|13/20|10/20|10/20|
|Correct goal feasibility classifications|15/20|15/20|20/20|
|Infeasible goals identified|0/5|0/5|5/5|
|Admitted for execution|20/20|20/20|10/20|
|Rejected candidates for feasible goals|0/15|0/15|5/15|
|Execution successes / all goals|11/20|9/20|8/20|
|Execution successes / feasible goals|11/15|9/15|8/15|
|Execution successes / admitted candidates|11/20|9/20|8/10|

Across all goals, the three configurations succeeded on 11, 9, and 8 tasks, respectively. This progression does not reflect superiority of one syntax over another; rather, it arises from the combined effects of text-adapter normalization and reject-without-repair pre-dispatch gating across the 20 instances (feasibility search outputs diagnostics without altering admission).

The 20 instances divide into five structural blocks. First, eight valid solvable instances (five complete six-step plans `CH09-SYN-01–05` and three partial goals `11–13`) pass static checks and succeed in all three groups, accounting for 8 shared successes and 44 mock execution credits. Second, two statically valid runtime-fault instances (`14` and `15`) are admitted in all three groups and fail during execution after spending 10 credits, bringing the third group to 10/20 admitted, 8/10 conditional success, and 54 total mock credits.

Third, two missing-step solvable instances (`06` and `07`) score `INVALID` across all three groups. Without gating, the first two configurations still dispatch them and fail at runtime guards; across these two instances, the adapted text and ungated DAG configurations consume 5 and 4 credits, respectively. The third blocks both upfront at 0 execution credit while feasibility search labels them `SAT_MODEL`.

Fourth, three defective solvable instances (`08`, `09`, and `10`) drive the 11 vs 9 vs 8 split. Because the text adapter converts tool lists into serial chains and refills costs from the trusted catalog, it erases the cycle in `08`, imposes a `qualify` → `approve` ordering on `09`, and overwrites understated costs in `10`, lifting static validity from 10/20 to 13/20 and successes to 11/20 across 21 additional credits.

The ungated structured DAG preserves all three defects (19/20 acyclic because of `08`, 10/20 statically valid); `08` and `09` fail at runtime, while `10` succeeds because the environment budget suffices, yielding 9/20 successes across 9 credits. The gated DAG rejects all five defective solvable candidates (`06–10`, 5/15 rejected at 0 execution credit) while bounded search still marks all five `SAT_MODEL`.

The fifth block contains the five infeasible goals (`16`–`20`). The first two configurations assume feasibility, miss all five, and spend 27 credits each. The third blocks all five before dispatch and returns `UNSAT_MODEL`. The search reports 6, 7, 8, 0, and 9 visited states for these cases, respectively. The mutually exclusive goals of `19` are detected before the search starts. The five cases account for 30 of the 154 states reported across all 20 tasks.

Table 9.3 separates three effects. The text adapter changes the candidate itself, explaining the drop from 11 to 9 completions when the original graph is retained. The static gate rejects a defective candidate that happened to succeed, leaving 8 completions. On identical structured inputs, gating cuts execution costs from 94 to 54 credits. The 13-credit difference between text adaptation (107) and ungated graphs (94) comes from cases `08`–`10` (12 credits) and `06`–`07` (1 credit). Feasibility diagnosis improves from 15/20 to 20/20. A comparison of representations alone would have to hold the action graph and search budget fixed.

The third group rejects bad candidates for 5 solvable goals. This need not mean that the goals were misclassified as infeasible. Bounded search still returns SAT_MODEL for them. Admission tests whether the current graph is sufficiently correct. Feasibility diagnosis asks only whether some solution exists in the model. Users can therefore regenerate the candidate while keeping hard constraints intact.

The three group totals are 2,149, 33,401, and 33,401 bytes. The third group explores 154 states. These figures describe the current serialization and solving workload only. More explicit fields increase payload size, but do not imply proportional model cost. Single local nanosecond timings depend on machine state, so the raw records are retained without throughput or latency comparisons.

### 9.5.5 Failures, Non-execution, and Limits on Extrapolation

Two statically valid plans fail for different reasons at execution time. In `CH09-SYN-14`, the `submit` tool becomes unavailable, so the executor stops dispatching actions. In `CH09-SYN-15`, the service returns HTTP 200, but the business record does not reach `submitted`. Without evidence of the change, the verifier cannot mark the task `verified`. Records rejected by static gating have empty event and evidence arrays, and failed or unexecuted steps are not recorded as completed. Classifying both cases as tool failures would obscure the distinction between unavailable execution and missing evidence of an effect.

The gated and ungated DAG runs used identical structured candidates and cost 54 and 94 mock credits, respectively. Text adaptation cost 107. The 40-credit saving on structured input came from two sources. The gate blocked infeasible or failing paths, but it also withheld some candidates that succeeded without the gate. Converting the 5 rejected solvable goals into completions requires connecting static diagnostics to the revision loop in Chapter 10.

These records show that the chapter’s controls behave as specified under the injected faults. They cannot establish real model planning ability, human approval efficiency, or production reliability. The data, action model, and ground truth share the same authorship. Tests cover several independent logical paths but remain susceptible to common design bias.

Any later real-model evaluation should keep the goal, tool domain, budget, and acceptance conditions aligned, and report separate costs for candidate generation, parsing, validation, search, repair, and execution. A general text extractor needs fixed and tested rejection rules, and unparseable responses belong in the denominator. Repetitions should be fixed before execution, with model and endpoint versions, request settings, raw outputs, and failures retained.

### 9.5.6 How to Read the Three Evidence Types for an Instance

The summary table is useful for comparing configurations, but diagnosis requires per-case outputs. A diagnostic subset of 10 of the 20 instances records static reports, feasibility search, and direct-mock results separately. `direct_mock` means the trusted runtime guard was retained. It simulates the candidate with those guards active. By contrast, `gated_dispatch` records whether static gating admits the candidate. The two fields do not describe a single real external dispatch.

In CH09-SYN-01, the static checker accepts the candidate (`VALID_UNDER_MODEL`). The search procedure finds a sequence of actions that reaches the goal in the model (`SAT_MODEL`). The simulator records that the candidate actually reached the target facts in this run (`accepted_mock`). The search result alone says nothing about which actions ran. The successful simulation covers only one of the orderings the graph allows.

CH09-SYN-06 exposes a different combination. The candidate omits approval, so the checker returns `INVALID` and the direct mock blocks submission for a missing precondition. Search still returns `SAT_MODEL`. Restoring the approval step and its dependency can therefore repair this candidate without changing the goal. Neither the static report nor the blocked attempt counts as a submitted ticket.

The candidates in CH09-SYN-14 and CH09-SYN-15 both pass static checks, and both goals are feasible in the model. Neither run produces final `verified` evidence. In the first case, `submit` becomes unavailable after preparation. Diagnosis starts with the capability snapshot and the tool’s availability at dispatch. In the second, the tool returns HTTP 200 without a durable business effect. Diagnosis starts with the meaning of the response and a query to the authoritative store. A single “tool failure” category would obscure that distinction.

The 20-case denominator includes rejected candidates even when the gate dispatches no actions. Results for solvable goals are reported separately. These individual records and the aggregate results come from the same simulation with no model calls. Reading the individual records checks the accounting but provides no independent replication.

In Table 9.3, 8 of the 10 admitted candidates completed their tasks. Starting instead from the 15 solvable goals reveals 5 whose candidates were rejected before execution. For these five, the `SAT_MODEL` search witnesses and structural error codes directly guide candidate reconstruction. The two admitted candidates that did not finish crossed the static planning boundary and require comparing planning snapshots against runtime observations for Chapter 10 revision or Chapter 13 verification. Both groups count as uncompleted, yet they map to distinct ownership layers and repair entry points.

## 9.6 Summary and Task-Graph Contract

### 9.6.1 Who Receives the Deliverable and Which Boundaries Remain

A plan intended for downstream systems should deliver a goal reference, immutable candidate version, tasks and dependencies, trusted capability snapshot reference, resource estimate, constraints, acceptance conditions, and validation report. The report should state its validation semantics, coverage, failure witnesses, and reasons for `UNKNOWN`. A paragraph saying “I will do the following” forces consumers to guess these fields again at execution time.

[Chapter 10](ch10_iterative_reasoning_revision.md) uses the candidate and its diagnostics to revise the remaining plan while preserving actions already taken. [Chapter 11](ch11_tool_discovery_calling.md) supplies tool capabilities and authorization information. [Chapter 12](ch12_action_execution.md) examines external effects, [Chapter 13](ch13_action_traces_recovery.md) verifies outcomes across steps, and [Chapter 22](../part6/ch22_orchestration_runtime.md) covers scheduling. The handoffs specify responsibilities. An adapter must map the fields of each local implementation explicitly, as the task graph does not define a schema for the entire book.

Offline planning is one execution mode. ReAct interleaves actions and environmental observations with generation of subsequent steps [8](#ref-9-8), illustrating how plans adapt during interaction. It provides no automatic guarantee of full plan validation, access control, or independent acceptance. This chapter delivers a candidate that can be checked before the first execution. For decisions to continue, revise, stop, or escalate after an observation, see [Chapter 10](ch10_iterative_reasoning_revision.md). See [Chapter 11](ch11_tool_discovery_calling.md) for tool semantics, [Chapter 12](ch12_action_execution.md) for operations, [Chapter 13](ch13_action_traces_recovery.md) for outcome evidence, and [Chapter 22](../part6/ch22_orchestration_runtime.md) for scheduling.

The core judgment is whether the goal is measurable, tasks have explicit conditions, dependencies protect those conditions, resources have a cost trace, conclusions stay within the model, and completion claims have independent evidence. Linear, DAG, and hierarchical representations can all support these judgments, and all can produce unusable candidates.

### 9.6.2 Key Terms

Table 9.4 groups the chapter's eight core terms across two layers: the action model and post-execution evidence. Preconditions, postconditions, causal links, and model validity are structural and logical assertions evaluated against a static tool catalog and state snapshot; even a candidate that passes every permitted serialization check remains a proposal awaiting execution.

By contrast, actual subtask effects and acceptance evidence come from independent observation of the external world and cannot be replaced by postcondition fields in a plan or model self-reports. Keeping these two layers distinct maps planning defects, execution drift, and missing acceptance evidence to their respective responsibilities.

<a id="tab-9-4"></a>

**Table 9.4** Key terms and common confusions

|Term|Use in this chapter|Common confusion|
|---|---|---|
| goal | The desired business state and constraints | Plan prose is not proof of goal completion |
| subtask | A decomposed unit that can be tracked and accepted independently | Do not turn every word into a node |
| precondition | A condition required before an action executes | A description is not authorization evidence |
| postcondition | A condition the model says a successful action should establish | It is not an external observation |
| causal link | A protected condition relationship from producer to consumer | An ordinary ordering edge may omit the cause |
| HTN | A planning representation that decomposes compound tasks with methods | An ordinary directory tree is not a complete HTN |
| valid under model | Passes the specified checks relative to a given model | It does not mean real-world completion |
| acceptance evidence | An independent observation supporting an acceptance condition | Model self-report is not independent acceptance |

### 9.6.3 Limitations

The validator covers only the finite discrete propositions and serialization rules in this chapter. It does not implement full PDDL, HTN planning, or production scheduling. Shape checks cover only a local schema subset. Real resource uncertainty, scoped approvals, concurrency, and distributed consistency require additional system support. One deterministic simulation covered 20 synthetic instances from a common source with zero model calls; infeasibility is relative to the model and budget, and an inconclusive search can leave feasible paths unexplored.

Taken together, the chapter's analysis places explicit upfront planning on a concrete trade-off boundary. During high-uncertainty read-only incident triage, each log or metric query determines which service to inspect next: assembling a full upfront DAG spends planning effort that can break on the first unexpected finding, whereas reactive read-only probing narrows the fault with zero write risk. For short, reversible single-tool operations with ample budget, maintaining formal preconditions and order enumeration similarly adds catalog overhead with limited risk reduction.

Upfront explicit planning pays off when four constraint classes appear. The first is irreversible external writes gated by multi-step prerequisites and approvals, such as eligibility and sign-off before ticket submission, where reactive trial-and-error cannot undo an unauthorized write. The second is destructive delete effects or cross-step causal threats, such as revocation invalidating approval, where partial orders or causal links lock in safe ordering before dispatch.

The third is tight additive end-to-end budgets or parallel branches sharing a fixed quota, as when a 6-credit cap cannot cover a 7-credit chain including verification, so full-chain lower-bound checks halt exhaustion before partial writes occur. The fourth is the need to separate defective candidates, infeasible goals, and validator timeouts before invoking external tools, distinguishing modeling defects from business constraints.

These conditions delineate when structured representations, static validation, and feasibility search are warranted; even after a plan passes static checks, pre-execution rechecks, Chapter 10 online revision, Chapter 12 side-effect controls, and Chapter 13 independent acceptance remain indispensable.

## References

<a id="ref-9-1"></a>

[1] Fikes R E, Nilsson N J (1971) STRIPS: A new approach to the application of theorem proving to problem solving. In: *Proceedings of IJCAI*, pp 608–619. [Proceedings paper](https://ijcai.org/proceedings/1971/0063.pdf)

<a id="ref-9-2"></a>

[2] Penberthy J S, Weld D S (1992) UCPOP: A sound, complete, partial order planner for ADL. In: *Proceedings of KR*, pp 103–114. [Paper](https://www.cs.uky.edu/~sgware/reading/papers/penberthy1992ucpop.pdf)

<a id="ref-9-3"></a>

[3] Erol K, Hendler J, Nau D S (1994) HTN planning: Complexity and expressivity. In: *Proceedings of AAAI*, pp 1123–1128. [Proceedings paper](https://cdn.aaai.org/AAAI/1994/AAAI94-173.pdf)

<a id="ref-9-4"></a>

[4] Howey R, Long D, Fox M (2004) VAL: Automatic plan validation, continuous effects and mixed initiative planning using PDDL. In: *Proceedings of ICTAI*, pp 294–301. <https://doi.org/10.1109/ICTAI.2004.120>. [VAL project](https://github.com/KCL-Planning/VAL)

<a id="ref-9-5"></a>

[5] Valmeekam K, Marquez M, Sreedharan S, Kambhampati S (2023) On the planning abilities of large language models: A critical investigation. *Advances in Neural Information Processing Systems (NeurIPS)* 36. <https://doi.org/10.52202/075280-3320>

<a id="ref-9-6"></a>

[6] Kambhampati S, et al. (2024) Position: LLMs can't plan, but can help planning in LLM-Modulo frameworks. *Proceedings of the 41st International Conference on Machine Learning*, [PMLR 235:22895–22907](https://proceedings.mlr.press/v235/kambhampati24a.html). [arXiv:2402.01817v3](https://arxiv.org/abs/2402.01817v3), 2024-06-12.

<a id="ref-9-7"></a>

[7] Ahn M, et al. (2022) Do as I can, not as I say: Grounding language in robotic affordances. [arXiv:2204.01691v2](https://arxiv.org/abs/2204.01691v2), 2022-08-16.

<a id="ref-9-8"></a>

[8] Yao S, et al. (2023) ReAct: Synergizing reasoning and acting in language models. *ICLR 2023*. [arXiv:2210.03629v3](https://arxiv.org/abs/2210.03629v3), 2023-03-10.

<a id="ref-9-9"></a>

[9] Wright A, Andrews H, Hutton B (2022) JSON Schema Validation: A vocabulary for structural validation of JSON. Draft 2020-12 validation, draft-bhutton-json-schema-validation-01, 2022-06-16 (work in progress, not an RFC). [Specification](https://json-schema.org/draft/2020-12/json-schema-validation)
