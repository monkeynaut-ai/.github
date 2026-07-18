# Monkeynaut

**Engineering reliable agentic systems for real software work.**

Monkeynaut is an applied research and open-source engineering initiative focused on a practical question:

> What does it take to move AI agents beyond impressive demos and into software systems that are observable, testable, adaptable, and safe to operate?

The projects here grew out of hands-on work building an autonomous software-development system. Rather than treating prompting as the architecture, Monkeynaut explores the infrastructure around AI agents: orchestration, typed boundaries, validated communication, isolated execution, evaluation, observability, failure recovery, and human oversight.

## What We Are Exploring

Agentic systems introduce a different class of engineering problems. Their behavior is probabilistic, their outputs may be structurally inconsistent, and their failures are often difficult to detect from the final result alone.

Monkeynaut focuses on the system around the model:

* How should specialized agents divide work and exchange context?
* Which decisions belong to models, and which guarantees belong to deterministic code?
* How can agent-generated artifacts remain readable by humans and verifiable by software?
* How should systems handle retries, escalation, cancellation, provider failure, and resource cleanup?
* How can real execution evidence drive architectural improvements?

## Project Map

### [Archipelago](https://github.com/730alchemy/archipelago)

An experimental system for autonomous software development.

Archipelago coordinates specialized AI agents, humans, services, and deterministic programs across a software-engineering workflow that includes investigation, design, review, decomposition, TDD planning, testing, implementation, and pull-request creation.

It is the primary proving ground for the ideas and infrastructure developed across the Monkeynaut ecosystem.

### [Agent Foundry](https://github.com/monkeynaut-ai/agent-foundry)

Typed orchestration and execution infrastructure for agentic systems.

Agent Foundry provides composable control flow, model and agent execution, isolated runtimes, human gates, lifecycle events, observability, and evaluation support. It is designed to keep durable process definitions separate from volatile choices such as model providers, prompts, agent harnesses, and workflow backends.

### [Archetype](https://github.com/monkeynaut-ai/archetype)

Schema-driven Markdown contracts for communication between agents.

Archetype uses typed models to generate instructions, render documents, parse agent output, and validate structure. It preserves the flexibility and readability of Markdown while giving downstream systems a machine-verifiable contract.

## How the Projects Fit Together

```mermaid
flowchart LR
    A[Archipelago<br/>Autonomous software-development system]
    F[Agent Foundry<br/>Orchestration and execution]
    R[Archetype<br/>Validated agent artifacts]

    F --> A
    R --> A
    A -. real-world failures and requirements .-> F
    A -. communication and contract needs .-> R
```

Archipelago exposed recurring system problems. Agent Foundry and Archetype were extracted from those concrete needs, then validated against the original application.

This creates a continuous engineering loop:

> Build the system, observe failures, identify reusable concerns, extract durable abstractions, and test them again under real workloads.

## Engineering Principles

### Prompts express intent; architecture enforces guarantees

Instructions can guide model behavior, but they cannot reliably enforce completion criteria, state transitions, security boundaries, or operational policy. Those responsibilities belong in deterministic host systems.

### Typed boundaries reduce ambiguity

Agents should receive only the state they need and return outputs that can be validated before the next stage proceeds.

### Human oversight should be explicit

Human intervention is most effective when the system defines where judgment, approval, or escalation is required rather than treating humans as an unstructured fallback.

### Observability is part of the product

Agentic systems must expose latency, retries, token usage, intermediate artifacts, execution paths, failures, and resource consumption. Without that evidence, improvement becomes guesswork.

### Agent topology should reflect competing objectives

Design, criticism, decomposition, testing, and implementation often optimize for different outcomes. Separating those responsibilities can produce better results than asking one general-purpose agent to reconcile every tension internally.

### Abstractions should be earned

Reusable infrastructure should emerge from repeated application needs and observed failure modes, not speculative framework design.

## Findings From Real Runs

Early experiments have reinforced several lessons:

* A single full workflow is inefficient for every task; agent topology should adapt to complexity and risk.
* Agent self-reports are not reliable completion signals; deterministic gates should verify outcomes directly.
* Better prompts can reduce failure rates, but structural enforcement is required for durable reliability.
* Intermediate artifacts make agent work easier to inspect, review, replay, and improve.
* Operational failures such as redundant work, timeouts, provider errors, and leaked resources are first-class architecture concerns.
* Effective AI-assisted engineering still requires human ownership of problem framing, system boundaries, validation, and quality.

## Where to Start

* Start with **[Archipelago](https://github.com/730alchemy/archipelago)** to see the autonomous software-development system and the experiments motivating the broader work.
* Explore **[Agent Foundry](https://github.com/monkeynaut-ai/agent-foundry)** for the orchestration, execution, and observability infrastructure.
* Explore **[Archetype](https://github.com/monkeynaut-ai/archetype)** for typed, validated communication between agents.

## Status

These projects are active engineering experiments and open-source tools. They are intended to make the design tradeoffs, failure modes, and emerging practices of agentic software development visible—not to suggest that autonomous software engineering is a solved problem.
