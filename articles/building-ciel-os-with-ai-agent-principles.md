# Building CIEL OS Around a Practical Agent Formula

*By George Zoumplias*

When I began developing CIEL, I was not trying to put a conversational interface on top of a language model and call it an operating system. I wanted a working layer that could preserve project history, interpret incomplete requests, select the right workflow, use tools safely, and show evidence before declaring a task complete.

Li Bojie's open-source book, [*深入理解 AI Agent：设计原理与工程实践* (*Deep Understanding of AI Agents: Design Principles and Engineering Practice*)](https://github.com/bojieli/ai-agent-book), gave me a useful way to describe that engineering problem:

> **Agent = Model + Context + Tools**

This article is my interpretation and application of that principle to CIEL OS. It is not a translation of Li Bojie's book, and it does not attempt to reproduce the book's chapters or examples.

## The problem I am solving

A capable model can reason well and still be a poor long-term collaborator. It may not know which repository contains the current implementation. It may overlook a constraint agreed several sessions earlier. It may treat an architectural proposal as shipped code, or confidently announce that a change works without running the relevant checks.

Those failures matter in my projects. Ashen Crown has state, progression, timed activities, persistence, and future Steam integration that must agree on where authority lives. DungeonMasterOS combines campaign history, real-time play, authentication, persistence, and an external AI service. In either project, a plausible answer is not enough. The answer must fit the actual codebase, preserve previous decisions, and survive contact with a build, test, runtime, or repository history.

CIEL is my attempt to make that surrounding discipline reusable.

## What CIEL OS is today

CIEL OS is currently an OS-like agent system that runs on top of existing platforms. It is not a kernel, bootloader, or standalone operating-system distribution. The name describes the coordinating role I am building: a layer for reasoning, continuity, specialised procedures, tool use, and controlled execution.

The current project has several distinct surfaces:

- A published CIEL agent currently implements the main interactive experience. Its configuration defines CIEL's role, retrieval order, evidence rules, continuity behaviour, and access to attached tools and specialised skills.
- A private `ciel-brain` repository currently implements a durable external knowledge archive. It contains structured preferences, research, indexes, active context, campaign canon, session records, and open questions. It is a knowledge source, not the entire CIEL application.
- CIEL's attached core-routing skill currently implements a model-guided preflight for non-trivial requests: mode detection, continuity framing, intent hardening, contradiction and risk review, and selection of a direct or specialised workflow.
- Project-specific skills currently implement focused working procedures for repositories including Ashen Crown and DungeonMasterOS.
- A separate local Python prototype partially implements CIEL's planned runtime architecture through a PC Improvement Mode. It includes read-only profiling, deterministic recommendation rules, risk classification, approval gates, audit logging, reviewable memory candidates, restricted tools, and FastAPI route definitions.

That last prototype is deliberately conservative. Its model-provider interfaces are present, but Ollama and OpenAI-compatible calls are not wired. Its chat route reports that orchestration is not implemented. Approved write actions are audited non-mutating operations, arbitrary shell execution is disabled, and administrator-level actions are blocked. During this review, its nine unit tests passed; that verifies the tested planner, memory-promotion, action-risk, and policy-gate behaviour, not an entire autonomous operating system.

A future Linux-based CIEL distribution is planned, but it remains future work. Apparently building a kernel from scratch was not already enough of a scheduling problem.

## Model: reasoning without pretending the model is the system

The model supplies interpretation, reasoning, synthesis, and language. In the published CIEL agent, it applies the configured operating instructions and skills. In the local runtime prototype, model access is represented by provider interfaces but is not yet implemented.

This separation is important. I do not want safety-critical decisions in the PC operator to depend on persuasive model output. The prototype currently uses deterministic rules for recommendations and policy decisions. For example, low disk headroom can trigger a storage-cleanup review; a missing development dependency can produce an installation plan; and medium-, high-, or administrator-risk work can trigger a restore-point recommendation. The model may eventually explain or contextualise those results, but it is designed not to be the authority that silently grants itself permission.

The practical lesson is that a better model improves CIEL, but it does not replace the surrounding architecture.

## Context: continuity has to be engineered

CIEL currently implements a two-level memory approach in its published agent workflow.

The first level is compact persistent memory for high-value recall: stable preferences, concise project summaries, recurring constraints, and pointers to deeper material. The second level is the GitHub knowledge archive for detailed, dated records. Its structure separates active context, decisions, preferences, projects, research, raw captures, indexes, and fictional worlds.

This is not merely an empty folder plan. The archive currently contains real preference records, programming research, context-window guidance, campaign canon, an active-campaign index, a session log, and unresolved questions. The records distinguish user preferences, verified facts, working interpretations, open questions, and raw captures so that a tentative idea does not quietly mature into “fact” because nobody checked its identification.

The retrieval design is equally important. CIEL is configured to start with the current conversation, then use compact memory, then retrieve deeper GitHub material, and only widen to external research when the existing context is insufficient. A stored preference also directs CIEL to retrieve targeted excerpts rather than flooding the active context with entire source documents. That is a practical response to a real constraint: more context is not automatically better context.

The local PC prototype implements a narrower memory mechanism. It can create candidates for stable hardware details, preferred optimisation goals, successful or failed changes, and user constraints. Promotion requires review. The candidate store is currently in memory, however, so durable local persistence and broader retrieval remain designed rather than completed in that prototype.

## Intent hardening and constraint preservation

Requests such as “fix this”, “make it better”, or “continue from where we stopped” omit much of the information needed for reliable work. CIEL's core-routing skill currently implements intent hardening as an internal task frame:

- the objective;
- the verified current state;
- the desired result;
- constraints that must remain intact;
- available and missing evidence;
- the condition for completion.

The same preflight builds a continuity frame from established facts, active goals, hard constraints, softer preferences, unresolved questions, recent decisions, and relevant repository or file evidence. It also instructs CIEL to distinguish implementation reality from design intent and to retrieve evidence before making technical claims.

This capability is implemented as agent configuration and a reusable skill, not as a separate symbolic planning engine. It therefore depends on the model following the procedure, and it has not yet been backed by a formal evaluation suite. I describe it as currently implemented at the workflow level and partially implemented as a fully measurable orchestration subsystem.

## Contradictions should be preserved, not politely erased

CIEL's routing and knowledge skills currently implement an explicit contradiction-handling procedure. When sources disagree, CIEL is instructed to identify the conflict, separate confirmed evidence from assumption, explain why the conflict matters, prefer better-grounded current evidence, and retain enough history to understand the change.

The knowledge design supports this with separate categories for canon, decisions, active context, and open questions. The populated archive currently demonstrates canon, active-context, session-log, and open-question records; a fuller decision log remains part of the designed structure rather than a mature body of stored decisions. This separation makes uncertainty visible. It is especially useful for campaign continuity, where an unresolved rule should remain unresolved until play or an explicit decision establishes it.

For software systems, the same principle becomes a hostile review of state ownership, permission checks, stale interfaces, duplicate actions, race conditions, progression shortcuts, and conflicts between a specification and the code that actually runs. CIEL currently applies these checks through instructions and specialised workflows. Automated contradiction detection across every repository and memory source is planned; it is not a completed standalone service.

## Routing to specialised skills

CIEL currently implements task routing through an attached core router and a set of specialised skills. A specialist is not necessarily another autonomous agent. It can be a focused procedure containing project conventions, inspection order, risk checks, output requirements, and verification steps.

This keeps project-specific rules close to the work that needs them. The published agent currently has dedicated workflows for Ashen Crown and DungeonMasterOS, alongside broader technical, research, knowledge, and skill-building procedures. The core router classifies a request, assembles relevant context, and chooses whether to answer directly, inspect connected evidence, or use a specialist.

The routing is real configuration, but the current route table is not perfectly synchronised with the attached skill set: it still names an older group of specialists and does not explicitly enumerate the newer Ashen Crown and DungeonMasterOS workflows. The platform can still select those skills from their descriptions, but I regard routing as partially implemented until that configuration is unified and evaluated. Dynamic multi-agent decomposition, automatic routing metrics, and a general-purpose planner that can prove it selected the optimal workflow are not currently implemented.

## Project-aware assistance in Ashen Crown

Ashen Crown provides a concrete example of why project context and constraints matter.

The current Unity repository is a migration target for a browser prototype. It currently implements part of the new runtime spine: a versioned root save model, encrypted persistence with integrity checking, an authoritative game manager, typed travel definitions, a travel database, persistent task data, player-status state, and a travel runtime system. Education, broader combat, world presentation, and Steam integration remain incomplete or planned.

The attached Ashen Crown skill is designed around the verified project direction: Unity 6, ScriptableObjects for authored content, serialisable DTOs for player state, thin Unity-facing components, controlled state mutation, and explicit validation. It also preserves the honest boundary that local anti-tamper measures can deter and detect manipulation but cannot make an offline save unbreakable.

Recent repository history shows the value of this context. The save model and runtime were refactored toward a single authority for player resources and long-running activities. Travel was then pointed at the unified persistent-task authority instead of a legacy duplicated field. A generic coding assistant could easily add another convenient state flag and reintroduce drift. CIEL's project-specific workflow preserves the architectural constraint and directs work back to the actual authority.

That is what I mean by project-aware assistance: not merely knowing that Ashen Crown is a game, but knowing which implementation decisions must survive the next change.

## Project-aware assistance in DungeonMasterOS

DungeonMasterOS presents a different problem. It is a full-stack TypeScript application with campaign messages, persistent world state, WebSocket updates, authentication, billing, an AI Dungeon Master pipeline, and campaign snapshots. Its attached repository-guardian skill prioritises campaign-breaking failures, runtime and AI-pipeline problems, real-time state drift, permissions, and persistence before cosmetic work.

A recent implementation change is a useful example of evidence-based behaviour. When the external AI service is unavailable because of configuration, authentication, model access, or account-credit problems, the application now creates an explicit system-status message instead of disguising the outage as generated story narration. It also avoids marking the campaign as started when the opening scene was not generated.

That small decision reflects several CIEL principles at once: preserve the true system state, distinguish evidence from fiction, make failure visible, and do not claim completion when the required external action did not occur. The DungeonMasterOS skill currently provides the specialised review procedure; it does not turn CIEL into the application's runtime Dungeon Master or prove that every campaign-state problem is solved.

## Tools: where reasoning becomes accountable action

The published CIEL agent currently has connected repository tooling and specialised procedures that can inspect files and history, update project artefacts when authorised, and use external research when local knowledge is insufficient. These tools are supplied by the platform around CIEL; they are not implemented by `ciel-brain`.

The local PC prototype implements a much smaller tool surface on purpose. It has a bounded read-only file tool and a shell interface that refuses arbitrary execution. Read-only collectors can gather a conservative profile with source and confidence metadata. Several collectors remain placeholders or low-confidence adapters, including deeper GPU, service, network, and power-profile inspection.

This is the “Tools” term in the formula with its less glamorous but essential companion: permissions. A tool should not gain authority simply because the model found a confident verb.

## Human oversight, rollback, and auditability

CIEL is designed to keep consequential decisions visible to me.

The PC operator currently implements explicit risk levels, approval requirements for writes, default refusal of administrator actions, and an append-only audit trail for blocked, approved, and read-only attempts. Each recommendation includes the expected benefit, evidence, proposed action, risk, rollback plan, and verification plan. Approved writes remain non-mutating until platform-specific executors can provide real rollback and verification.

The published agent's workflows also instruct CIEL not to invent repository facts or claim that an action succeeded without verification. This is a procedural safeguard rather than a mathematically enforced guarantee, so human review remains essential—particularly for repository writes, security-sensitive changes, and creative decisions that define the projects themselves.

I set the objectives, approve consequential actions, and decide which trade-offs are acceptable. CIEL helps me carry the state and discipline of those decisions forward.

## Verification is part of the result

CIEL currently implements verification in several practical forms.

The PC planner attaches evidence and a verification plan to every recommendation. The policy layer records attempted actions and refuses unsupported authority. Its current automated tests cover the deterministic planner, memory review, shell refusal, action risk, approval gating, and audit logging.

The project skills define verification appropriate to their domains: inspect the repository before editing, preserve established contracts, run relevant checks, account for migration impact, and report deployment or runtime limitations honestly. The DungeonMasterOS outage handling demonstrates the same principle in product behaviour: an unavailable AI service is reported as unavailable, not converted into counterfeit success.

CIEL partially implements this end-to-end because the quality of verification still depends on the tools and tests available in each project. A universal evaluation harness, routing benchmarks, and automated regression suites for CIEL's own agent behaviour are planned.

## Learning without retraining the model

CIEL currently learns operationally without changing model weights. Useful experience is preserved as:

- compact memory;
- detailed archived knowledge;
- dated decisions and rationale;
- project rules and constraints;
- reusable skills;
- specialist review checklists;
- verification and rollback procedures.

The knowledge workflow is designed to retrieve before inventing, preserve detailed records outside the context window, and keep provisional interpretations separate from verified facts. The model can change between sessions while much of the project's working intelligence remains available in the surrounding system.

This is not autonomous self-improvement. CIEL does not currently train itself, rewrite its own model, or automatically validate every stored belief. It becomes more useful because I curate durable knowledge and procedures, and because the system can retrieve and apply them later.

## Current status, without the fog machine

At the time of writing:

- CIEL **currently implements** a published agent configuration with persistent memory, a GitHub knowledge connector, a core routing skill, evidence-oriented operating rules, and project-specific specialist skills.
- CIEL **currently implements** a populated external knowledge archive with structured preferences, research, indexes, campaign continuity, session records, and explicit open questions.
- CIEL **currently implements** intent hardening, constraint preservation, and contradiction review as model-guided workflows.
- CIEL **partially implements** specialist routing because the skills are attached and selectable, while the explicit core route table still needs to be brought into line with the current skill set.
- CIEL **partially implements** a local runtime through PC Improvement Mode, including deterministic planning, safety policy, audit logging, reviewable memory candidates, restricted tools, API routes, and passing unit tests.
- CIEL **partially implements** end-to-end context management and verification because retrieval quality and checking still depend on the available platform, project evidence, and model compliance.
- CIEL **is designed to** connect model reasoning, focused context, specialist procedures, and controlled tools without allowing model output to become unquestioned authority.
- CIEL **is planned to** add real model-provider integration to the local runtime, durable local memory persistence, broader collectors, safe platform-specific executors, stronger evaluations, and more measurable routing behaviour.
- A packaged Linux-based CIEL operating-system distribution **is planned**, not implemented.

## Applying the formula

Li Bojie's formula maps cleanly onto the system I am building:

- **Model:** the reasoning engine that interprets, compares, explains, and plans.
- **Context:** the current conversation, compact memory, external archive, repository evidence, project constraints, and decision history selected for the task.
- **Tools:** repository access, research, tests, restricted local inspection, approval mechanisms, audit logs, and future controlled executors.

CIEL OS is the engineering around those three terms: deciding what the model should know, what it is allowed to do, which procedure fits the work, and what evidence is required before an answer becomes a result.

That is the standard I use to judge the project. Not whether CIEL sounds autonomous, but whether it can help me continue real work with more continuity, fewer invented assumptions, safer actions, and clearer proof.

---

### Inspiration and attribution

This case study is my own interpretation and application of ideas from Li Bojie's open-source book [*深入理解 AI Agent：设计原理与工程实践* (*Deep Understanding of AI Agents: Design Principles and Engineering Practice*)](https://github.com/bojieli/ai-agent-book), especially its central framework **Agent = LLM + Context + Tools**. It is not a translation. The original book, examples, and licence information are available in the linked repository.
