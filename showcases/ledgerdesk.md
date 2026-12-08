# LedgerDesk AP — Evidence-Grounded Financial Intelligence

**Read-only financial evidence investigation · Standalone engineering project**

[← Portfolio overview](../README.md)

## Product walkthrough

<img src="../assets/showcase/commercial/ledgerdesk-investigation.webp" alt="LedgerDesk AP investigation desk" width="100%" />

<table><tr>
<td width="50%" valign="top"><img src="../assets/showcase/commercial/ledgerdesk-evidence.webp" alt="LedgerDesk AP evidence index" width="100%" /><br/><sub>Evidence index</sub></td>
<td width="50%" valign="top"><img src="../assets/showcase/commercial/ledgerdesk-review.webp" alt="LedgerDesk AP review queue" width="100%" /><br/><sub>Review queue</sub></td>
</tr></table>

<img src="../assets/showcase/commercial/ledgerdesk-quality.webp" alt="LedgerDesk AP quality report" width="100%" />

<sub>Quality report · classification and attachment coverage</sub>

## Engineering scope

### Intake and extraction

Streamed SQL snapshot ingestion, ZIP attachment parsing, bounded OCR and SHA-256 deduplication.

### Local retrieval

Layout-aware field extraction, local TF-IDF/logistic classification and latent-semantic retrieval.

### Reconciliation and uncertainty

Vendor/reference reconciliation preserves unresolved and conflicting matches. Bounded read-only server-side tools provide source-linked answers, abstention and visible exceptions.

### Confidentiality and evidence

Synthetic sample and source tests only; no claim of live accounting integration, production deployment or corpus-wide accuracy. Live demo publication remains subject to confidentiality and rights review.

## Architecture at a glance

The diagram summarizes documented system boundaries; it is not a deployment topology or a publication of proprietary implementation details.

```mermaid
flowchart TD
    A[SQL and document intake] --> B[Local extraction and classification]
    B --> C[Evidence index]
    C --> D[Deterministic query tools]
    D --> E[Bounded conversational model]
    D --> F[Source records and exceptions]
    E --> F
```

## Technology

Python · PyMuPDF/Tesseract · scikit-learn · Node.js · JavaScript

## Review and verification

This case study consolidates the implementation evidence previously published in the portfolio overview. It does not publish the complete source tree, credentials, private customer data or development history. Production access, deployment claims and deeper implementation review are subject to appropriate permissions. For a qualified technical discussion, contact Aaron through the [portfolio](https://digitalprodigy.dev).
