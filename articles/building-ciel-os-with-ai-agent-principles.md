# Applying Practical AI Agent Principles to CIEL

*By George Zoumplias*

Large language models are impressive, but a capable model alone does not create a dependable AI system. While studying Li Bojie's open-source book, [*Deep Understanding of AI Agents: Design Principles and Engineering Practice*](https://github.com/bojieli/ai-agent-book), one idea stood out to me:

> **Agent = Model + Context + Tools**

This framework has helped me think more clearly about **CIEL**, a system I am actively developing to support continuity and AI-assisted work across my creative and software projects.

## Current Status

CIEL is a work in progress, not a finished autonomous platform.

The part currently represented in my private `ciel-brain` repository is an **external knowledge archive for research, preferences, projects, and long-term memory**. Its purpose is to preserve useful information beyond a single conversation so that future work can begin with relevant history instead of repeatedly starting from zero.

Alongside that archive, I am designing CIEL's broader operating behaviour: how it should interpret requests, preserve constraints, identify contradictions, select an appropriate specialist workflow, and verify work. Those capabilities describe the direction and operating specification of CIEL; they should not be mistaken for a claim that every element already exists as a standalone, fully implemented application.

## The Model Is the Brain, Not the Whole System

The language model supplies reasoning: it can interpret a request, analyse a problem, compare options, and suggest or carry out a course of action when suitable tools are available.

However, intelligence alone is insufficient. A capable model can still produce a poor result when it receives incomplete information, overlooks an earlier decision, uses the wrong workflow, or declares success without checking its work.

My aim with CIEL is therefore to improve the system surrounding the model rather than assume that a larger model will automatically solve every reliability problem.

## Context: The Foundation Already Being Built

My projects accumulate decisions over time: gameplay systems, technical constraints, worldbuilding canon, preferences, unresolved problems, and lessons from previous attempts.

The `ciel-brain` knowledge archive is intended to preserve four broad categories:

- research;
- personal and working preferences;
- project information;
- long-term memory.

This directly supports the **context** part of the book's formula. The better CIEL can retrieve relevant, trustworthy project information, the less likely it is to treat every request as though the project began five minutes ago.

For **Ashen Crown**, continuity matters because systems are interdependent. A change to crafting can affect city identity, resource distribution, travel, trade, progression, and the reasons players have to visit other locations.

For **DungeonMasterOS**, continuity includes campaign history, character motives, faction relationships, injuries, promises, and the consequences of earlier decisions. In both cases, memory is not decoration. It affects whether the next output is consistent and useful.

## From Stored Knowledge to a Continuity Layer

My broader design for CIEL is to turn stored knowledge into an active continuity layer.

Before substantial work, the intended process is to assemble a focused view of:

- established facts;
- the current objective;
- constraints that must not be broken;
- relevant preferences;
- unresolved questions;
- recent decisions;
- known contradictions;
- available project or repository evidence.

This is a design goal rather than a claim that the repository currently implements a complete automated context engine. The knowledge archive provides part of the foundation; retrieval, prioritisation, contradiction handling, and integration with other workflows remain areas of continuing development.

## Intent Hardening

Requests such as “fix this,” “make this better,” or “add this feature” are often shorter than the real problem behind them.

CIEL's operating design includes **intent hardening**: translating an ambiguous request into a clearer internal task frame containing the objective, current state, desired outcome, constraints, evidence, missing information, and a condition for success.

The purpose is not to respond to every request with an interrogation. It is to avoid solving the wrong problem confidently—a talent computers inherited from humans with remarkable efficiency.

In software work, this means distinguishing the visible symptom from the subsystem that actually owns the fault. In game design, it means evaluating not only whether an idea sounds attractive, but also how it affects balance, incentives, exploit risks, and maintainability.

## Specialist Routing

Another part of CIEL's design is to recognise different kinds of work and apply suitable specialist guidance.

The planned routing model distinguishes areas such as:

- software and repository work;
- game-system design;
- campaign continuity and worldbuilding;
- agent or reusable-skill design;
- mixed requests that require more than one perspective.

This does not necessarily mean launching a separate AI agent for every task. A specialist can be a focused set of instructions, a reusable workflow, a tool, or—where genuinely beneficial—another agent. The goal is to apply the right constraints and methods without loading every possible rule into every interaction.

## Tools: Turning Reasoning into Action

The **tools** part of the formula defines what an agent can actually do.

Across my projects, AI-assisted development can involve capabilities for:

- inspecting repositories and files;
- searching and editing code;
- running builds and tests;
- checking interfaces in a browser;
- working with GitHub;
- maintaining documentation;
- reviewing security and exploit risks.

These tools are provided by the environments in which CIEL operates; they are not all implemented inside `ciel-brain`. CIEL's intended role is to help select and coordinate relevant capabilities while respecting permissions and project constraints.

A model may suggest that a defect is fixed. A properly equipped workflow can inspect the code, apply the change, run the application, observe failures, test again, and provide evidence. That difference—between producing an answer and completing verified work—is central to the system I want CIEL to support.

## Contradiction and Risk Review

CIEL's design also includes checking proposals against established constraints and known risks before accepting them.

For stateful game systems, useful checks include:

- client/server trust failures;
- duplicate rewards or double spending;
- race conditions;
- stale interfaces or desynchronised state;
- progression shortcuts;
- missing permission checks;
- unclear ownership of authoritative data;
- exploitable rules;
- conflicts with previous design decisions.

For narrative work, equivalent risks include lore drift, implausible character behaviour, forgotten consequences, and convenient retcons.

These are operating principles and review criteria currently being developed around CIEL. They should be understood as the intended behaviour of the wider system, not as functionality proven solely by the present knowledge-archive repository.

## Verification Is Part of Completion

One principle I am already applying across my projects is that a confident answer is not evidence of a completed task.

For software work, a claim that something is fixed should be supported where possible by:

- a successful build;
- passing automated tests;
- a verified user flow;
- inspection of the rendered interface;
- confirmation that related behaviour still works.

A compiler error, failed test, runtime log, or screenshot supplies new information that the model did not possess when it produced its first answer. External feedback is therefore more valuable than repeatedly asking the same model whether it still agrees with itself.

CIEL's long-term design is intended to make this evidence-based approach consistent across projects.

## Learning Without Training a New Model

CIEL does not need to retrain the underlying language model to become more useful.

Experience can instead be preserved as:

- knowledge in the external archive;
- project rules;
- structured checklists;
- reusable skills;
- specialist workflows;
- architectural decisions;
- verification procedures.

The model may remain unchanged, while the surrounding system becomes more familiar with the project and less likely to repeat old mistakes. The existing `ciel-brain` repository represents an early and practical part of that approach: preserving knowledge that would otherwise disappear with the conversation.

## Human Direction Remains Essential

CIEL is not intended to remove human ownership from my projects.

I define the objectives, make the important creative and product decisions, approve consequential actions, and decide what the finished work should represent. AI helps me retain context, explore trade-offs, identify risks, execute technical work, and verify results.

The ambition is not an infallible autonomous machine. It is a more consistent and accountable working relationship between a human creator, an AI model, accumulated project knowledge, and the tools available to both.

## Applying the Formula Honestly

The formula **Agent = Model + Context + Tools** maps onto CIEL as follows:

- **Model:** reasoning, interpretation, planning, and decision support.
- **Context:** the developing knowledge archive, project history, preferences, constraints, and relevant evidence.
- **Tools:** external capabilities for repository work, testing, browser inspection, documentation, and controlled actions.

What exists today is part of that foundation—most clearly, the external knowledge archive. What I am designing around it is a broader continuity and routing layer intended to make AI-assisted work more reliable across real projects.

CIEL remains under active development. Its progress should be judged by what is implemented and verified, not by how impressive the description sounds.

---

### Inspiration and attribution

This article is my own interpretation of principles I am applying while developing CIEL and my other projects. It was inspired in part by Li Bojie's open-source book [*深入理解 AI Agent：设计原理与工程实践* (*Deep Understanding of AI Agents: Design Principles and Engineering Practice*)](https://github.com/bojieli/ai-agent-book), particularly its framework **Agent = LLM + Context + Tools**.

The original book and its accompanying examples are available under the Apache License 2.0. This article is not a translation of the book and does not reproduce its chapters.
