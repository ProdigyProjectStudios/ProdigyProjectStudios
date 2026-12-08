# Syntra

**AI consultation showcase**

[← Portfolio overview](../README.md) · [Interactive showcase](https://syntra.digitalprodigy.dev)

## Engineering scope

### Consultation API

Express advisor routes support structured consultation and voice-session endpoints.

### Persistence

PostgreSQL and Drizzle provide conversation and brief persistence.

### Operational boundary

The showcase demonstrates consultation and voice interfaces, not autonomous service delivery.

## Architecture at a glance

The diagram summarizes documented system boundaries; it is not a deployment topology or a publication of proprietary implementation details.

```mermaid
flowchart TD
    A[Consultation interface] --> B[Advisor and voice-session routes]
    B --> C[Conversation persistence]
    C --> D[Structured brief]
```

## Technology

Express · PostgreSQL/Drizzle · Structured consultation · Voice sessions

## Review and verification

This case study consolidates the implementation evidence previously published in the portfolio overview. The linked showcase is the place to inspect the available product experience. It does not publish the complete source tree, credentials, private customer data or development history. Production access, deployment claims and deeper implementation review are subject to appropriate permissions. For a qualified technical discussion, contact Aaron through the [portfolio](https://digitalprodigy.dev).
