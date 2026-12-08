# FlowCraft AI

**Visual AI workflow automation · Independent engineering build**

[← Portfolio overview](../README.md) · [Interactive showcase](https://ai-workflow-master.digitalprodigy.dev)

![FlowCraft AI showcase capture](../assets/showcase/flowcraft-workflow.png)

## Engineering scope

### Workflow composition

React Flow canvas supports visual workflow composition and custom agents.

### Executor

A server-side DAG executor orders dependencies, uses multi-provider AI services and records execution.

### Service boundaries

Express and TypeScript provide the application/service layer; PostgreSQL with Drizzle provides persistence. Billing is not represented as a verified production service.

## Architecture at a glance

The diagram summarizes documented system boundaries; it is not a deployment topology or a publication of proprietary implementation details.

```mermaid
flowchart TD
    A[Visual workflow] --> B[Dependency ordering]
    B --> C[Server-side execution]
    C --> D[AI providers]
    C --> E[Execution records]
```

## Technology

React Flow · Express · TypeScript · PostgreSQL/Drizzle

## Review and verification

This case study consolidates the implementation evidence previously published in the portfolio overview. The linked showcase is the place to inspect the available product experience. It does not publish the complete source tree, credentials, private customer data or development history. Production access, deployment claims and deeper implementation review are subject to appropriate permissions. For a qualified technical discussion, contact Aaron through the [portfolio](https://digitalprodigy.dev).
