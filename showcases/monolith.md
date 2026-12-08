# MONOLITH — Continuous Intelligence

**Process discovery, investigation and automation design · Independent engineering build · Initial build ~3–4 days**

[← Portfolio overview](../README.md) · [Interactive showcase](https://monolith.digitalprodigy.dev/)

![MONOLITH — Continuous Intelligence showcase capture](../assets/showcase/monolith-overview.jpg)

## Engineering scope

### Process reconstruction

Canonical case events, source-linked intervals, process variants and observation windows provide the evidence model. Observed intervals derive from business events, rather than a model's estimated timing.

### Investigation

Six-stage investigations produce typed findings, tool receipts, replay and independent verification. Evidence-linked findings distinguish observation from inference.

### Simulation and decisions

Per-case simulations and competing designs compare proposed interventions under explicit assumptions. Decision memory and human approval retain control with the operator.

### Runtime and reliability

The project includes portable Python through a browser WebAssembly worker and a persistent FastAPI runtime using PostgreSQL, Redis/RQ, leases, retries and resumable event streams.

### Evaluation implementation

The evaluation layer is part of the engineering implementation. The demonstration uses synthetic events; projected improvements are simulations, not measured customer outcomes.

## Architecture at a glance

The diagram summarizes documented system boundaries; it is not a deployment topology or a publication of proprietary implementation details.

```mermaid
flowchart TD
    A[Canonical case events] --> B[Process and interval reconstruction]
    B --> C[Evidence-linked investigation]
    C --> D[Competing intervention designs]
    D --> E[Per-case simulation]
    E --> F[Human decision]
```

## Technology

Next.js/React · Python/FastAPI · PostgreSQL/pgvector · Redis/RQ · Pyodide

## Investigation interface

![Evidence-linked investigation](../assets/showcase/monolith-investigation.jpg)

## Review and verification

This case study consolidates the implementation evidence previously published in the portfolio overview. The linked showcase is the place to inspect the available product experience. It does not publish the complete source tree, credentials, private customer data or development history. Production access, deployment claims and deeper implementation review are subject to appropriate permissions. For a qualified technical discussion, contact Aaron through the [portfolio](https://digitalprodigy.dev).
