# Aurixa

**Commissioned client delivery · ~2 weeks**

[← Portfolio overview](../README.md) · [Interactive showcase](https://aurixa.digitalprodigy.dev)

![Aurixa showcase capture](https://raw.githubusercontent.com/ProdigyProjectStudios/aurixa-luxury-real-estate-intelligence/main/docs/screenshots/home-hero.png)

## Engineering scope

### Product and data model

React frontend and Strapi/PostgreSQL backend organize property listings and inquiries using structured schemas.

### Media and AI

Media delivery, AI enrichment routes and automation handoff support the product workflow.

### Delivery boundary

Commissioned work is presented as an engineering case study; client source, credentials and non-public data are not included here.

## Architecture at a glance

The diagram summarizes documented system boundaries; it is not a deployment topology or a publication of proprietary implementation details.

```mermaid
flowchart TD
    A[React interface] --> B[Strapi service]
    B --> C[Property and inquiry data]
    B --> D[Media and AI enrichment]
    D --> E[Automation handoff]
```

## Technology

React · Strapi · PostgreSQL

## Review and verification

This case study consolidates the implementation evidence previously published in the portfolio overview. The linked showcase is the place to inspect the available product experience. It does not publish the complete source tree, credentials, private customer data or development history. Production access, deployment claims and deeper implementation review are subject to appropriate permissions. For a qualified technical discussion, contact Aaron through the [portfolio](https://digitalprodigy.dev).
