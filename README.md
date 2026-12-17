# Moadian

**AI-assisted multi-tenant e-invoicing platform**

Commercial project · 2026 · 10 client companies

> **Public project showcase.** Moadian is proprietary software. This repository contains a high-level case study and conceptual diagrams only; application source code, customer records and credentials remain private.

## The problem

Accounting teams often receive invoices in inconsistent text and spreadsheet formats. Preparing structured records, checking product and service matches, and submitting electronic invoices across multiple taxpayer accounts introduces repetitive work and opportunities for error.

Moadian brings these steps into one accounting workflow, combining AI assistance with human review and external tax-system integration.

## What the product does

- Accepts incoming invoice data from text and spreadsheets.
- Structures the data into invoice records and assists with product/service catalog matching.
- Flags uncertain matches and incomplete information for review rather than silently accepting them.
- Enables accounting teams to review, correct and approve records before submission.
- Integrates with external tax APIs and tracks submission status.
- Organizes work by taxpayer account, supporting multiple client companies in a single workflow.

## Conceptual invoice workflow

```mermaid
flowchart LR
    A["Text / spreadsheet input"] --> B["Normalize and match catalog"]
    B --> C{"Human review"}
    C -->|Corrections needed| B
    C -->|Approved| D["Tax API submission"]
    D --> E["Track status"]
```

## Multi-tenant design

```mermaid
flowchart LR
    A["Taxpayer A"] --> D["Accounting workspace"]
    B["Taxpayer B"] --> D
    C["Taxpayer …"] --> D
    D --> E["Tenant-scoped records"]
    E --> F["Invoice service"]
    F --> G["External tax system"]
    G --> F
```

These diagrams illustrate the product's high-level workflow. They omit implementation details, internal interfaces and customer information.

## Technology

| Layer | Technologies |
| --- | --- |
| Application | React, TypeScript, Electron |
| Backend | NestJS |
| Data | PostgreSQL, SQLite |
| Integration | External tax APIs and AI-assisted data processing |

## My contribution

I worked across product design, frontend and backend development, relational data modeling, invoice processing workflows and the integration of human approval with AI-assisted matching.

The project was also the subject of my bachelor's project in Computer Science.

## Project availability

This is a documentation-only repository. The commercial implementation is closed source and is not distributed here. No open-source license is granted for the underlying software.

For project inquiries or a high-level discussion: [Portfolio](https://sina-rezghian.github.io/#projects) · [LinkedIn](https://www.linkedin.com/in/sina-rezghian-7637b1191/)
