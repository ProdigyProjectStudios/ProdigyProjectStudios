<p align="center">
  <img src="./assets/hero.svg" alt="Aaron at Digital Prodigy — AI systems and full-stack product engineering" width="100%" />
</p>

<h3 align="center">AI-native software engineering · infrastructure · premium digital product delivery</h3>

<p align="center">I design and implement the systems behind AI products and digital businesses: orchestration, evaluation, retrieval, durable execution, APIs, data and interfaces people can actually use. I work end-to-end or alongside existing technical leadership.</p>

<p align="center"><a href="https://digitalprodigy.dev"><b>Portfolio</b></a> · <a href="https://www.linkedin.com/in/aaron-g-990a23369/">LinkedIn</a> · <a href="https://github.com/ProdigyProjectStudios?tab=repositories">Repositories</a> · Ireland / remote</p>

<p align="center"><a href="#01--advanced-ai--engineering-infrastructure">01 — AI infrastructure</a> &nbsp; / &nbsp; <a href="#02--commercial-client-delivery--lead-engineering">02 — Client delivery</a> &nbsp; / &nbsp; <a href="#03--full-stack-product-engineering">03 — Product engineering</a> &nbsp; / &nbsp; <a href="#04--premium-frontend--creative-engineering">04 — Frontend</a></p>

---

## 01 — Advanced AI & Engineering Infrastructure

<sub><b>CONTROL PLANES / EVIDENCE SYSTEMS / DURABLE EXECUTION</b></sub>

### AgentOps Command Center

**Controlled multi-agent operations** · Independent engineering build · Initial build ~1 week

<img src="assets/showcase/agentops-dashboard.png" alt="AgentOps operator dashboard" width="100%" />

A typed specialist-agent state machine with retrieval, structured outputs, human decisions and inspectable execution. The operator surface brings the control plane, approvals, proof runs and evaluation results together.

- **Orchestration:** specialist-agent routing, typed envelopes, Zod contracts and OpenAPI service boundaries.
- **Evidence:** PostgreSQL/pgvector retrieval, recorded tool calls and audit history.
- **Evaluation:** golden scenarios and connected-proof benchmarks, citation checks and provider usage/cost reporting.
- **Control:** approval and rejection routes, explicit execution state and operator-facing traces.

`TypeScript` · `Node.js` · `Python / FastAPI` · `PostgreSQL / pgvector` · `OpenAI`

[Source](https://github.com/ProdigyProjectStudios/agentops-command-center) · [Showcase](https://agentops.digitalprodigy.dev) · [Engineering case study](https://github.com/ProdigyProjectStudios/ProdigyProjectStudios/blob/main/showcases/agentops.md) · [Evaluation design](https://github.com/ProdigyProjectStudios/agentops-command-center/blob/main/docs/connected-proof-and-evaluations.md) · [Agent implementation](https://github.com/ProdigyProjectStudios/agentops-command-center/blob/main/artifacts/api-server/src/lib/agents/base-agent.ts) · [Approval routes](https://github.com/ProdigyProjectStudios/agentops-command-center/blob/main/artifacts/api-server/src/routes/approvals.ts)

---

### MONOLITH — Continuous Intelligence

**Process discovery, investigation and automation design** · Independent engineering build · Initial build ~3–4 days

<img src="assets/showcase/supplied/monolith-overview.webp" alt="MONOLITH operational field, synthetic demo" width="100%" />

<table><tr>
<td width="50%"><img src="assets/showcase/supplied/monolith-business-map.webp" alt="MONOLITH business map and handoff atlas" width="100%" /><br/><sub>Business map and handoffs</sub></td>
<td width="50%"><img src="assets/showcase/supplied/monolith-process-explorer.webp" alt="MONOLITH process explorer" width="100%" /><br/><sub>Process explorer</sub></td>
</tr><tr>
<td width="50%"><img src="assets/showcase/supplied/monolith-agent-studio.webp" alt="MONOLITH specialist agent studio" width="100%" /><br/><sub>Specialist agent studio</sub></td>
<td width="50%"><img src="assets/showcase/supplied/monolith-sources.webp" alt="MONOLITH data sources and evidence" width="100%" /><br/><sub>Data sources and evidence</sub></td>
</tr></table>

MONOLITH reconstructs processes from business events, investigates delays and evaluates alternative interventions against explicit assumptions. It preserves evidence and keeps implementation decisions with people.

- Canonical case events, source-linked intervals, process variants and continuously compared observation windows.
- Six-stage investigations with typed findings, tool receipts, replay and independent verification.
- Per-case simulations, competing designs, decision memory and human approval.
- Two execution paths: portable Python in a browser WebAssembly worker; persistent FastAPI runtime with PostgreSQL, Redis/RQ, leases, retries and resumable event streams.

`Next.js / React` · `Python / FastAPI` · `PostgreSQL / pgvector` · `Redis / RQ` · `Pyodide`

[Source](https://github.com/ProdigyProjectStudios/MONOLITH) · [Showcase](https://monolith.digitalprodigy.dev/) · [Engineering case study](https://github.com/ProdigyProjectStudios/ProdigyProjectStudios/blob/main/showcases/monolith.md) · [Engineering overview](https://github.com/ProdigyProjectStudios/MONOLITH/blob/main/docs/engineering-overview.md) · [Evaluation implementation](https://github.com/ProdigyProjectStudios/MONOLITH/blob/main/apps/api/monolith/evaluation.py)

<details>
<summary><b>Inspect the investigation interface</b></summary>

<img src="assets/showcase/supplied/monolith-agent-studio.webp" alt="MONOLITH specialist investigation studio" width="100%" />

The demonstration uses synthetic business data. Observed intervals are measured from events; projected improvements are simulations, not customer outcomes.
</details>

---

### IntegrationOS — Workflow infrastructure, Document AI &amp; PropertyOps

**Durable execution across operational boundaries** · Independent engineering ecosystem · Public source repository

A SQL-backed workflow engine, document-review surface and property operations product share a versioned execution and evidence model.

![IntegrationOS public sandbox execution trace](assets/showcase/integrationos.webp)

<table><tr><td width="50%" valign="top"><img src="assets/showcase/document-ai.webp" alt="Document AI fictional lease evidence" width="100%" /><br/><sub>Document AI — review and evidence</sub></td><td width="50%" valign="top"><img src="assets/showcase/propertyops.webp" alt="PropertyOps synthetic visitor workspace" width="100%" /><br/><sub>PropertyOps — operational register</sub></td></tr></table>

<sub>Actual captures from the synthetic public sandbox; provider side effects are simulated.</sub>

| System | Implemented engineering |
| --- | --- |
| **IntegrationOS** | Validated DAGs, atomic queue claims, scoped idempotency, leases, bounded retries, node checkpoints, approval/resume and durable execution traces. |
| **Document AI** | Native document reading and OCR, evidence-linked renewal extraction, correction/rejection and versioned approved output. |
| **PropertyOps** | Reviewed document outputs feed lease records, work queues, inspection scheduling and property automation. |

**Failure semantics:** at-least-once execution, per-action outbox receipts and explicit uncertain-delivery review instead of blind retry. Persisted traces and an optional OpenTelemetry export path expose the actual execution. External provider delivery and AI require configuration; sandbox adapters are explicitly labelled.

`React Flow` · `TypeScript / JavaScript` · `Worker runtime` · `D1 / SQLite` · `OpenTelemetry`

[Source](https://github.com/ProdigyProjectStudios/integrations-os) · [Interactive ecosystem showcase](https://integrationos.digitalprodigy.dev/portfolio) · [Engineering case study](https://github.com/ProdigyProjectStudios/ProdigyProjectStudios/blob/main/showcases/integrationos.md)

---

### LedgerDesk AP — Evidence-Grounded Financial Intelligence

**Read-only financial evidence investigation** · Standalone engineering project · Public source repository

<img src="assets/showcase/commercial/ledgerdesk-investigation.webp" alt="LedgerDesk AP investigation desk" width="100%" />

<table><tr>
<td width="50%" valign="top"><img src="assets/showcase/commercial/ledgerdesk-evidence.webp" alt="LedgerDesk AP evidence index" width="100%" /><br/><sub>Evidence index</sub></td>
<td width="50%" valign="top"><img src="assets/showcase/commercial/ledgerdesk-review.webp" alt="LedgerDesk AP review queue" width="100%" /><br/><sub>Review queue</sub></td>
</tr></table>

<img src="assets/showcase/commercial/ledgerdesk-quality.webp" alt="LedgerDesk AP quality report" width="100%" />

<sub>Quality report · classification and attachment coverage</sub>

An accounts-payable investigation workspace that connects vendor correspondence, invoice documents and reconciliation evidence without inventing missing financial facts.

- Streamed SQL snapshot ingestion, ZIP attachment parsing, bounded OCR and SHA-256 deduplication.
- Layout-aware field extraction, local TF-IDF/logistic classification and latent-semantic retrieval.
- Vendor/reference reconciliation with explicit unresolved and conflicting matches.
- Bounded server-side read-only tools, source-linked responses, abstention and visible exceptions.
- Synthetic sample and source tests; no claim of live accounting integration, production deployment or corpus-wide accuracy.

`Python` · `PyMuPDF / Tesseract` · `scikit-learn` · `Node.js` · `JavaScript`

```mermaid
flowchart LR
    A[SQL and document intake] --> B[Local extraction and classification]
    B --> C[Evidence index]
    C --> D[Deterministic query tools]
    D --> E[Bounded conversational model]
    D --> F[Source records and exceptions]
    E --> F
```

[Source](https://github.com/ProdigyProjectStudios/ledgerdesk-ap) · [Engineering case study](https://github.com/ProdigyProjectStudios/ProdigyProjectStudios/blob/main/showcases/ledgerdesk.md)

---

### Syntra — AI consultation showcase

**Structured consultation and voice interfaces** · Independent engineering build

<img src="assets/showcase/supplied/syntra-discover.webp" alt="Syntra consultation discovery interface" width="100%" />

<table><tr>
<td width="50%"><img src="assets/showcase/supplied/syntra-solutions.webp" alt="Syntra solutions and consultation transcript" width="100%" /><br/><sub>Solutions and consultation</sub></td>
<td width="50%"><img src="assets/showcase/supplied/syntra-brief-demo.webp" alt="Syntra working brief demo" width="100%" /><br/><sub>Working brief · local-memory demo</sub></td>
</tr></table>

<img src="assets/showcase/supplied/syntra-voice-concept.webp" alt="Syntra simulated voice concept" width="100%" />

<sub>Voice concept · simulated</sub>

Syntra brings consultation, advisor routes and structured briefs into a single product experience. Its Express API supports conversation and voice-session endpoints, with PostgreSQL and Drizzle persistence for conversations and briefs.

`Express` · `PostgreSQL / Drizzle` · `Voice sessions`

[Source](https://github.com/ProdigyProjectStudios/Syntra) · [Showcase](https://syntra.digitalprodigy.dev) · [Engineering case study](https://github.com/ProdigyProjectStudios/ProdigyProjectStudios/blob/main/showcases/syntra.md)

The showcase demonstrates consultation and voice interfaces; it is not a claim of autonomous service delivery.

---

## 02 — Commercial Client Delivery & Lead Engineering

<sub><b>CLIENT DELIVERY / COMMERCIAL WORKFLOWS / PRODUCT ARCHITECTURE</b></sub>

### Scott Oldford ecosystem — Lead engineering across digital products

**Lead engineer · Cross-platform commercial delivery**

I worked as lead engineer across much of Scott Oldford’s digital product ecosystem, collaborating in a small team on digital products and AI-led experiences. My work on Online Scaling Agents included subscription experiences, scaling agents, and training and session flows. ScottOldford.com and Online Business Accelerator are presented as one platform here.

<table><tr>
<td width="50%" valign="top"><img src="assets/showcase/commercial/scott-new-support.webp" alt="Scott Oldford homepage" width="100%" /><br/><b>ScottOldford.com</b> · <a href="https://scottoldford.com">Visit platform</a></td>
<td width="50%" valign="top"><img src="assets/showcase/commercial/scott-new-hero.webp" alt="Scott Oldford AI agents landing page" width="100%" /><br/><b>Online Business Scaling Agents</b> · <a href="https://onlinebusinessscalingagents.com">Visit address</a><br/><sub>Currently redirects to an AI-agents landing page.</sub></td>
</tr></table>

[Explore the engagement](showcases/scott-oldford-ecosystem.md)

---

<table><tr>
<td width="50%" valign="top">
<a name="mysbs--ai-workspace-and-product-engineering"></a>
<h3>MySBS — AI workspace and product engineering</h3>
<p><sub><b>Commercial client delivery · Founder Steve Witt</b></sub></p>
<img src="assets/showcase/commercial/mysbs.webp" alt="MySBS AI workspace landing page" width="100%" />
<p>I helped take an early frontend through further implementation, owning feature architecture, AI and API integrations, and beta issue triage and fixes. MySBS is shown separately from the Scott Oldford ecosystem.</p>
<p><a href="https://thesmartbusinesssystem.com/my-sbs/">Visit MySBS</a> · <a href="showcases/mysbs.md">Engineering showcase</a></p>
</td>
<td width="50%" valign="top">
<a name="grovemade-os--sports-infrastructure-platform"></a>
<h3>Grovemade OS — Sports infrastructure platform</h3>
<p><sub><b>Commercial project · Selected contribution</b></sub></p>
<img src="assets/showcase/commercial/grovemade-os.webp" alt="Grovemade OS investor demo overview" width="100%" />
<p>A public-facing investor demo for a sports data platform. This visual documents the platform in context; the displayed figures are demo content and are not presented as verified outcomes. My work formed part of the wider project.</p>
<p><a href="https://grovemade-os.digitalprodigy.dev/">View Grovemade OS</a> · <a href="showcases/grovemade-os.md">Project showcase</a></p>
</td>
</tr></table>

---

### Aurixa — Luxury real estate intelligence

**Commissioned client delivery** · Initial build ~2 weeks

<img src="https://raw.githubusercontent.com/ProdigyProjectStudios/aurixa-luxury-real-estate-intelligence/main/docs/screenshots/home-hero.png" alt="Aurixa property platform homepage" width="100%" />

React + Strapi/PostgreSQL property platform. Structured property and inquiry schemas, media delivery, AI enrichment routes and automation handoff.

[Source](https://github.com/ProdigyProjectStudios/aurixa-luxury-real-estate-intelligence) · [Showcase](https://aurixa.digitalprodigy.dev) · [Engineering case study](https://github.com/ProdigyProjectStudios/ProdigyProjectStudios/blob/main/showcases/aurixa.md)

<img src="assets/showcase/commercial/aurixa-properties.webp" alt="Aurixa property discovery and filters" width="100%" />

<sub>Property discovery and filters</sub>

<details>
<summary><b>Explore the property experience</b></summary>
<table><tr><td width="50%"><img src="https://raw.githubusercontent.com/ProdigyProjectStudios/aurixa-luxury-real-estate-intelligence/main/docs/screenshots/property-discovery.png" alt="Aurixa property discovery" width="100%"/></td><td width="50%"><img src="https://raw.githubusercontent.com/ProdigyProjectStudios/aurixa-luxury-real-estate-intelligence/main/docs/screenshots/property-detail.png" alt="Aurixa property detail" width="100%"/></td></tr></table>
</details>

---

## 03 — Full-Stack Product Engineering

<sub><b>PRODUCT SYSTEMS / APPLICATIONS / WORKFLOW ENGINEERING</b></sub>

### PrestigeEdge — Property operations and deal room

<img src="assets/showcase/commercial/prestigeedge.webp" alt="PrestigeEdge property platform" width="100%" />

A property platform with JWT and role-based access, property operations and an NDA-gated Deal Room. The signature-provider boundary includes demo behaviour; production identity and storage are future work.

[Source and technical documentation](https://github.com/ProdigyProjectStudios/prestigeedge-proptech-platform) · [Live showcase](https://prestige-edge.digitalprodigy.dev)

---

### RPM Tuning Logic — Automotive calibration experience

<table><tr>
<td width="50%" valign="top"><img src="assets/showcase/commercial/rpm.webp" alt="RPM Tuning Logic automotive calibration homepage" width="100%" /></td>
<td width="50%" valign="top">
<p>A design-led automotive tuning experience with service, pricing and booking entry points. Source-level architecture will be documented when the code is available.</p>
<p><a href="https://rpmtuninglogic.digitalprodigy.dev">Visit RPM Tuning Logic</a> · <a href="showcases/rpm-tuning-logic.md">Project showcase</a></p>
</td>
</tr></table>

---

## 04 — Premium Frontend & Creative Engineering

<sub><b>CREATIVE DIRECTION / RESPONSIVE INTERFACES / MOTION SYSTEMS</b></sub>

### Mormac — Packaging website concept

**Design Studio Perth** · Initial homepage concept developed in one day

<img src="assets/showcase/mormac/hero.webp" alt="Mormac homepage concept with packaging machinery visual" width="100%" />

A packaging and machinery homepage concept developed through Design Studio Perth. The work brings product discovery, machinery browsing and enquiry pathways together in a distinctive industrial visual language. The one-day timeline refers to the initial homepage concept, with subsequent refinement separate from that initial build.

[View concept](https://mormac.designstudioperth.com.au)

<table><tr>
<td width="50%" valign="top"><img src="assets/showcase/mormac/product-range.webp" alt="Mormac packaging product range" width="100%" /><br/><sub>Packaging range</sub></td>
<td width="50%" valign="top"><img src="assets/showcase/mormac/machinery.webp" alt="Mormac machinery selection" width="100%" /><br/><sub>Machinery selection</sub></td>
</tr><tr>
<td width="50%" valign="top"><img src="assets/showcase/mormac/flute-selector.webp" alt="Mormac carton flute selector" width="100%" /><br/><sub>Carton flute specification</sub></td>
<td width="50%" valign="top"><img src="assets/showcase/mormac/service-record.webp" alt="Mormac service record section" width="100%" /><br/><sub>Service record</sub></td>
</tr><tr>
<td width="50%" valign="top"><img src="assets/showcase/mormac/demo-process.webp" alt="Mormac machinery demonstration process" width="100%" /><br/><sub>Demonstration process</sub></td>
<td width="50%" valign="top"><img src="assets/showcase/mormac/enquiry.webp" alt="Mormac enquiry section" width="100%" /><br/><sub>Enquiry</sub></td>
</tr></table>

This is a visual showcase of a homepage concept, not a claim of a completed full-site rebuild. Client source code is not included.

---

### HUMN — Cinematic scroll-film experience

<img src="assets/showcase/supplied/humn-hero.webp" alt="HUMN cinematic opening scene" width="100%" />

<table><tr>
<td width="50%"><img src="assets/showcase/supplied/humn-neural.webp" alt="HUMN neural visual" width="100%" /><br/><sub>Neural visual</sub></td>
<td width="50%"><img src="assets/showcase/supplied/humn-origin.webp" alt="HUMN origin chapter" width="100%" /><br/><sub>Origin</sub></td>
</tr><tr>
<td width="50%"><img src="assets/showcase/supplied/humn-judgment.webp" alt="HUMN judgment chapter" width="100%" /><br/><sub>Judgment</sub></td>
<td width="50%"><img src="assets/showcase/supplied/humn-evolve.webp" alt="HUMN evolve chapter" width="100%" /><br/><sub>Evolve</sub></td>
</tr></table>

React/Vite experience composed of film sequences and interactive sections, using GSAP, Lenis and Three.js for scroll-led motion and visual storytelling.

[Source](https://github.com/ProdigyProjectStudios/HUMN) · [Showcase](https://humn.digitalprodigy.dev/)

### Wattlebridge — Technical recruitment homepage concept

React/TypeScript delivery showcase with supplied brand artwork, locally served optimized imagery, responsive layouts and custom motion. The motion module includes reduced-motion detection, scroll interpolation and cleanup. A homepage concept, not a claim of a commissioned completed site.

[Source](https://github.com/ProdigyProjectStudios/wattlebridge-technical-recruitment) · [Showcase](https://wattlebridge.digitalprodigy.dev/) · [Motion implementation](https://github.com/ProdigyProjectStudios/wattlebridge-technical-recruitment/blob/main/src/motion.ts)


### MUA EVE — Creative beauty experience

<img src="assets/showcase/commercial/mua-eve.webp" alt="MUA EVE beauty website" width="100%" />

A visual showcase of the beauty and enquiry experience. Implementation details and technical stack are not asserted here.

[Visit MUA EVE](https://muaeve.digitalprodigy.dev) · [Project showcase](showcases/mua-eve.md)

---

### More full-stack product work

### FlowCraft AI

**Visual AI workflow automation** · Independent engineering build

<table><tr><td width="58%" valign="top">
<img src="assets/showcase/flowcraft-workflow.png" alt="FlowCraft visual workflow builder" width="100%" />
</td><td width="42%" valign="top">
<p>React Flow canvas backed by a server-side DAG executor with dependency ordering, multi-provider AI services and execution records. Custom agents and workflow composition are implemented; billing is not presented as a verified production service.</p>
<p><code>React Flow</code> · <code>Express</code> · <code>TypeScript</code> · <code>PostgreSQL / Drizzle</code></p>
<p><a href="https://github.com/ProdigyProjectStudios/flowcraft-ai">Source</a> · <a href="https://ai-workflow-master.digitalprodigy.dev">Showcase</a> · <a href="https://github.com/ProdigyProjectStudios/flowcraft-ai/blob/main/server/services/workflowEngine.ts">Executor</a></p>
</td></tr></table>

---

<table><tr>
<td width="50%" valign="top">
<h3>Altura</h3>
<p><sub><b>Independent hospitality prototype</b></sub></p>
<img src="assets/showcase/altura-admin.jpg" alt="Altura application screenshot" width="100%" />
<p>Express/PostgreSQL, staff sessions, booking context, structured AI operations, human approval and allowlisted actions with audited handoff. Booking and checkout remain demo-scoped.</p>
<p><a href="https://github.com/ProdigyProjectStudios/altura">Source</a> · <a href="https://altura.digitalprodigy.dev">Showcase</a></p>
</td>
</tr></table>

<table><tr>
<td width="50%" valign="top">
<h3>NEXUS AI Assets</h3>
<p><sub><b>Independent portfolio platform</b></sub></p>
<img src="assets/showcase/nexus-admin.png" alt="NEXUS AI Assets application screenshot" width="100%" />
<p>Express/MongoDB project and payment workflows, authenticated client/admin routes, real-time communication and an AI support endpoint grounded in project context.</p>
<p><a href="https://github.com/ProdigyProjectStudios/nexus-ai-assets">Source</a> · <a href="https://nexus-ai.digitalprodigy.dev">Showcase</a></p>
</td>
<td width="50%" valign="top">
<h3>Flow Analytics</h3>
<p><sub><b>Independent SaaS showcase</b></sub></p>
<img src="assets/showcase/flow-analytics-dashboard.png" alt="Flow Analytics application screenshot" width="100%" />
<p>Agency reporting and ROI tooling; Supabase schema and row-level policies for profiles, clients, analytics and subscription data. AI and billing integrations require configuration.</p>
<p><a href="https://github.com/ProdigyProjectStudios/flow-analytics">Source</a> · <a href="https://flow-analytics.replit.app/">Showcase</a></p>
</td>
</tr></table>



---

## Engineering approach

<p align="center"><img src="./assets/system-ownership.svg" alt="Product, API, data, AI, reliability and deployment responsibilities" width="100%" /></p>

| Discipline | Implementation focus |
| --- | --- |
| AI systems | Typed agents, bounded tools, retrieval, evaluation, citations and human oversight |
| Backend &amp; reliability | APIs, state transitions, leases, idempotency, recovery and traceability |
| Data &amp; integrations | PostgreSQL, pgvector, Supabase, MongoDB, webhooks, provider boundaries and operational workflows |
| Product &amp; experience | React, Next.js, TypeScript, dashboards, portals, responsive design and motion |

Build durations describe approximate initial implementation, not the entire subsequent refinement lifecycle. Public showcases and independent builds are distinct from commissioned work; demos are not claims of customer deployment or production readiness.

---

<div align="center">

### Build the hard part.

Available for AI-native implementation, technical product delivery and agency engineering partnerships.

[Explore the portfolio](https://digitalprodigy.dev) · [Connect on LinkedIn](https://www.linkedin.com/in/aaron-g-990a23369/)

</div>

