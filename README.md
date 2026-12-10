# Blackout Factory

**Turn off the lights. Keep shipping.**

Blackout Factory is an open-source initiative exploring how software can be delivered autonomously, from business intent to production, using AI agents, configurable software delivery lifecycles, and explicit governance policies.

Inspired by industrial *lights-out factories*, the project investigates what it takes to build software factories that can operate without continuous human intervention, while remaining observable, accountable, and under human control.

## The vision

AI coding agents can already perform individual engineering tasks. Autonomous software delivery goes further: it requires a system capable of coordinating work across the entire software development lifecycle (SDLC).

Blackout Factory aims to provide the foundations for such a system, where:

- Business intents are tracked throughout their lifecycle.
- Agents perform engineering activities such as implementation, testing, and review.
- Policies determine which actions can proceed autonomously and which require human approval.
- Decisions, state transitions, and artifacts remain traceable.
- Delivery outcomes and production signals inform subsequent decisions.

The goal is not to eliminate human involvement, but to make it deliberate, risk-aware, and focused where human judgment matters most.

## A conceptual lifecycle

A simple factory might follow this lifecycle:

```mermaid
flowchart LR
    A["Business intent"] --> B["To do"]
    B --> C["In progress"]
    C --> D["In review"]
    D --> E["Deploying"]
    E --> F["Live"]
```

This is an illustrative workflow, not a prescribed process. Factories should be able to define their own states, transitions, execution hooks, and governance rules. Policies may require additional checks or human approval before work can progress.

## Design principles

| Principle | Intent |
| --- | --- |
| Autonomous by design | Treat autonomy as a property of the delivery system, not just of individual agents. |
| Policy-driven | Keep governance explicit and independent of the agents executing the work. |
| Agent-agnostic | Avoid coupling the factory to a particular model, agent, or execution provider. |
| Observable by default | Make lifecycle events, decisions, and execution outcomes inspectable. |
| Human oversight | Adapt the level of autonomy to risk, context, and organizational constraints. |

## About this repository

This repository is the public home of Blackout Factory's design documentation. It is intended to collect:

- Vision, terminology, and design principles.
- Architecture and technical specifications.
- Requests for Comments (RFCs) and Architecture Decision Records (ADRs).
- Governance patterns and policy design.
- Reference workflows and implementation guides.

The project distinguishes its architectural concepts and specifications from their concrete implementation.

## Project status

Blackout Factory is in its early design and prototyping phase. The capabilities described here represent the intended direction of the project, not a claim of production readiness or completed implementation.

Feedback, questions, and architectural discussions are welcome through this repository's issues.

---

*Blackout Factory — exploring the foundations of autonomous software delivery.*
