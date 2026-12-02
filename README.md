# GreenCity

**AI-powered Green Infrastructure Management and Decision Support for Skopje, North Macedonia**

Independent two-member team proposal for the IEEE Humanitarian Technologies and UNDP GenAI for Good Challenge: Cities Edition.

> Status: Phase 1 proposal and architecture design. The prototype, integrations and performance targets described here are planned, not yet implemented or validated. GreenCity is not an official municipal or UNDP product.

## Problem

Municipal greenery information is fragmented across administrative documents, technical plans and spatial records. GreenCity aims to help authorized specialists reconcile these records with the existing Green Cadastre, track vegetation changes and monitor replacement-planting obligations.

## Proposed solution

- Multilingual document ingestion and evidence-grounded extraction.
- Spatial matching with existing tree and green-space records.
- A vegetation event ledger distinguishing proposed, authorized and verified changes.
- Expert review and approval before any official inventory update.
- Natural-language queries with citations and uncertainty indicators.

## Proposed system architecture

```mermaid
flowchart TD
  A["Authorized municipal permits, scans and plans"] --> B["Custom document adapters and validation"]
  B --> C["GENIE.AI Dataprep / embeddings"]
  C --> D[("ArangoDB: documents, vectors, graph")]
  B --> F[("Controlled original-file storage")]
  G["Existing Green Cadastre / approved exports"] --> H[("GreenCity PostGIS")]
  U["Authorized municipal staff"] --> I["GENIE.AI UI / identity layer"]
  I --> J["GENIE.AI ChatQnA orchestrator"]
  J --> K["GENIE.AI hybrid retriever / reranker"]
  K --> D
  K --> L["GENIE.AI model serving: TEI / vLLM"]
  L --> J
  J --> M["Custom structured extraction / evidence validation"]
  F --> M
  M --> N["Custom spatial reconciliation"]
  H --> N
  N --> O["GreenCity vegetation event ledger"]
  O --> P["GreenCity expert review dashboard"]
  P --> Q{"Authorized approval?"}
  Q -->|Approved| R["Controlled Cadastre connector / export"]
  Q -->|Needs correction| O
  R --> G
  classDef native fill:#dceaf9,stroke:#3066a0,color:#183451
  classDef custom fill:#fff0ce,stroke:#ac7927,color:#583900
  classDef newmod fill:#def1e4,stroke:#35845a,color:#16442a
  classDef ext fill:#eef0f3,stroke:#78838d,color:#323a42
  class C,D,I,J,K,L native
  class B,M,N custom
  class H,O,P,Q,R newmod
  class A,F,G,U ext
```

**Legend:** Blue = native GENIE.AI components; amber = customized services; green = proposed GreenCity modules; grey = inputs, users and external dependencies.

GENIE.AI provides the core retrieval-augmented generation pipeline. GreenCity proposes custom document adapters, deterministic geospatial reconciliation and human-reviewed event tracking. The integration method and model configuration will be confirmed with authorized municipal stakeholders.

## Responsible AI and security

Source traceability, role-based access, data minimization, uncertainty reporting, audit logs and human authorization are core design requirements. No autonomous permit approval or official record modification is intended. Optional heat and accessibility analytics depend on suitable authorized data.

## Delivery plan

1. Localize requirements with municipal specialists.
2. Develop document extraction, spatial matching and expert review prototype.
3. Measure extraction accuracy, citation validity, spatial matching and review time on authorized representative records.
4. Refine deployment, training and integration during the pilot.

## References

- [GENIE.AI documentation](https://genie-ai-7e342b.opensource.unicc.org/docs/core/project-overview/)
- [GENIE.AI architecture](https://genie-ai-7e342b.opensource.unicc.org/docs/architecture/architecture/)
- [Challenge overview](https://ieeeht.org/get-involved/funding-opportunities/genai-for-good/)

This public repository contains general proposal documentation only. Competition technical-assessment datasets, submissions, private evaluation code, credentials and personal CVs are excluded.
