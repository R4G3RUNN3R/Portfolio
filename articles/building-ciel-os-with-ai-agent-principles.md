# Building CIEL OS with Practical AI Agent Principles

*By George Zoumplias*

Large language models are impressive, but a capable model alone does not create a dependable AI system. While studying Li Bojie's open-source book, [*Deep Understanding of AI Agents: Design Principles and Engineering Practice*](https://github.com/bojieli/ai-agent-book), one idea stood out to me:

> **Agent = Model + Context + Tools**

This simple framework closely reflects the approach I am taking while developing **CIEL OS**—an AI orchestration and continuity system designed to help me manage complex creative and software projects without losing their history, rules, or original intent.

## The Model Is the Brain, Not the Whole System

The language model provides CIEL's reasoning capability: it can understand a request, analyse a problem, compare possible actions, and produce a response. However, intelligence without reliable context or controlled ways to act is not enough.

A powerful model can still give a poor answer if it receives incomplete information, follows the wrong workflow, overlooks an earlier decision, or claims success without verifying the result. CIEL OS is therefore designed around the system surrounding the model, rather than assuming that a larger model will solve every problem automatically.

## Context: Preserving Continuity

My projects contain decisions that accumulate over months: gameplay systems, worldbuilding canon, technical constraints, design preferences, unresolved problems, and lessons from previous attempts.

CIEL treats this context as an active part of the system. Before responding to a substantial request, it builds a continuity frame containing:

- established facts;
- the current objective;
- hard constraints that must not be broken;
- preferences that should guide the result;
- unresolved questions;
- recent decisions;
- known contradictions;
- relevant project or repository evidence.

This is particularly important for projects such as **Ashen Crown**, where a new mechanic cannot be considered in isolation. A change to crafting may affect city identity, resource distribution, travel, trade, progression, and the reasons players have to visit other locations. CIEL is intended to preserve those relationships instead of treating every new request as though the project began five minutes ago.

The same principle applies to **DungeonMasterOS**, where campaign history, character motives, faction relationships, injuries, promises, and prior consequences must remain consistent. Continuity is not decorative memory; it directly affects whether the next output is believable and useful.

## Intent Hardening: Understanding the Real Task

User requests are often shorter than the problem behind them. “Fix this,” “make this better,” or “add this feature” may leave important questions unanswered.

CIEL internally hardens the intent by identifying:

- the real objective;
- the current state;
- the desired outcome;
- available evidence;
- constraints;
- missing information;
- the condition that would prove success.

This does not mean turning every request into an interrogation. The purpose is to make reasonable progress while recognising when a missing decision would materially change the outcome.

For software work, this means separating the visible symptom from the subsystem that actually owns the problem. For game design, it means separating an attractive idea from its effects on balance, player incentives, exploits, and long-term maintainability.

## Routing Work to the Right Specialist

A general AI can discuss many subjects, but complex work benefits from specialised operating rules.

CIEL acts as an executive routing layer. It determines whether a request concerns:

- software or repository work;
- game-system design;
- campaign continuity and worldbuilding;
- agent or skill design;
- a mixed problem requiring several perspectives.

It can then apply the appropriate specialist workflow while preserving the shared objective and constraints.

This follows another principle from agent engineering: tools are not limited to external APIs or terminal commands. A specialised workflow, a reusable skill, or another agent can also function as a tool when it provides a clearly defined capability.

## Tools: Turning Reasoning into Action

A model can suggest a code change. An agent with suitable tools can inspect the repository, edit the relevant files, run the application, examine errors, test the result, and revise the implementation.

Across my projects, AI-assisted development may involve tools for:

- repository and file inspection;
- code search and editing;
- build and test execution;
- browser-based interface verification;
- GitHub operations;
- documentation and continuity records;
- security and exploit analysis.

CIEL's role is not merely to expose as many tools as possible. Too many poorly described or unnecessarily powerful tools can create confusion and risk. The system must select capabilities relevant to the task, preserve permission boundaries, and require additional care before potentially destructive actions.

## Contradiction and Risk Checks

A response can sound convincing while quietly violating an established rule. CIEL therefore checks for contradictions and risks before committing to a direction.

For stateful game systems, this includes looking for:

- client/server trust failures;
- duplicate rewards or double spending;
- race conditions;
- stale interfaces or desynchronised state;
- progression shortcuts;
- missing permission checks;
- unclear ownership of authoritative data;
- rules that players could exploit;
- changes that contradict established design decisions.

For narrative work, it checks for lore drift, implausible character behaviour, forgotten consequences, and convenient retcons.

The goal is not to make the system permanently pessimistic. It is to prevent an appealing answer from surviving merely because nobody asked the unpleasant second question.

## Verification Is Part of the Work

One of the most important lessons in reliable agent design is that producing an answer and completing a task are not the same thing.

For my software projects, a claim that something is fixed should be supported by evidence such as:

- a successful production build;
- passing automated tests;
- a verified user flow;
- inspection of the rendered interface;
- confirmation that related systems still behave correctly.

Independent feedback gives the agent new information. A compiler error, failed test, runtime log, or screenshot can reveal a problem that further speculation cannot. This is why effective review is grounded in external evidence rather than simply asking the same model to reconsider its own answer several times.

## Learning Without Retraining the Model

CIEL OS is also intended to improve through accumulated project knowledge without requiring me to train a new language model.

When a recurring process proves useful, it can be preserved as:

- a project rule;
- a structured checklist;
- a reusable skill;
- a specialist workflow;
- a documented architectural decision;
- a verification procedure.

The underlying model may remain unchanged, but the overall system becomes more experienced because previous work changes how future work is approached. In practical terms, this is the difference between an AI that is clever in isolation and one that becomes increasingly familiar with the way a project actually works.

## Human Direction Remains Essential

CIEL OS is not intended to remove human ownership from my projects. I define the objectives, make the important creative and product decisions, approve consequential actions, and decide what the finished work should represent.

The AI helps me retain context, examine trade-offs, identify risks, execute technical work, and verify results. That collaboration allows me to work across projects that would otherwise demand several specialised roles, while keeping the underlying direction and responsibility with me.

## Applying the Principle

The formula **Agent = Model + Context + Tools** provides a useful way to understand CIEL OS:

- **Model:** reasoning, interpretation, planning, and decision support.
- **Context:** continuity, project state, constraints, memory, evidence, and current intent.
- **Tools:** specialised skills, repository operations, testing, browser inspection, documentation, and controlled external actions.

CIEL adds an executive layer around those elements: it stabilises context, strengthens ambiguous requests, checks contradictions, routes work appropriately, and expects evidence before declaring completion.

I am still developing and refining CIEL OS. Its value will not come from presenting AI as magic, but from making AI-assisted work more consistent, accountable, and useful across real projects.

---

### Inspiration and attribution

This article is my own interpretation of principles I am applying in my projects. It was inspired in part by Li Bojie's open-source book [*深入理解 AI Agent：设计原理与工程实践* (*Deep Understanding of AI Agents: Design Principles and Engineering Practice*)](https://github.com/bojieli/ai-agent-book), particularly its framework **Agent = LLM + Context + Tools**.

The original book and its accompanying examples are available under the Apache License 2.0. This article is not a translation of the book and does not reproduce its chapters.
