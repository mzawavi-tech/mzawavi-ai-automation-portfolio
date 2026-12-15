# System Architecture & Technical Evidence

**Portfolio:** MZawavi Tech Studio  
**Purpose:** Provide an honest technical walkthrough for recruiters and interviewers.

> Status discipline: diagrams below describe documented project structure and workflow intent. A diagram is not proof that every component is deployed or production-ready. Refer to each project's case study and current repository evidence before describing implementation status.

## 1. MiraAI — AI Knowledge & Workflow Platform

**Documented technologies:** Node.js, Express, SQLite, LLM APIs, WhatsApp Cloud API and OCR.

### Documented knowledge workflow

```mermaid
flowchart LR
    A[Document / Knowledge Input] --> B[Import Workflow]
    B --> C[OCR / Text Extraction]
    C --> D[Knowledge Storage - SQLite]
    D --> E[Retrieval Workflow]
    E --> F[LLM API]
    F --> G[Response]
    H[WhatsApp User] --> I[WhatsApp Cloud API Webhook]
    I --> J[Node.js / Express Backend]
    J --> E
    G --> J
    J --> I
```

**Documented contribution:** Modular platform definition; knowledge import and OCR-assisted ingestion workflow; knowledge storage and retrieval workflow; WhatsApp Cloud API webhook integration work; implementation review.

**Evidence to attach before claiming production readiness:** Sanitised screenshots, API request/response examples with secrets removed, OCR test samples, retrieval evaluation examples, error-handling tests, deployment URL or deployment record.

**Status in this portfolio:** Project work documented. This file does not independently certify production deployment, retrieval quality, uptime or scale.

## 2. Referly — B2B Referral & Affiliate SaaS

**Documented technologies:** Next.js, TypeScript, Supabase / PostgreSQL and Puck CMS.

### Business workflow

```mermaid
flowchart TD
    A[Customer Registration] --> B[Referral Code Resolution]
    B --> C[Member / Agent Status]
    C --> D[Booking]
    D --> E[Reward Calculation]
    E --> F[Admin Review / Dashboard]
```

**Documented contribution:** Business-process mapping, workflow requirements, referral attribution and booking-to-reward behaviour, and review of AI-assisted implementation.

**Evidence to attach:** Sanitised UI screenshots, database ERD, representative SQL schema, test cases for referral attribution and reward calculation, role/permission matrix.

**Status in this portfolio:** Project work documented. Do not imply live commercial usage, transaction volume or measured business results unless separately verified.

## 3. Aviation Bowser Maintenance — PPM / CM Workflow

**Documented technologies:** Browser-based application, Google Calendar reminders and VPS deployment.

### Documented operational workflow

```mermaid
flowchart TD
    A[Bowser Record] --> B[PPM Schedule / CM Record]
    B --> C[Checklist Review]
    C --> D[Advance Calendar Reminder]
    C --> E[Stock Gap Identification]
    E --> F[Procurement Follow-up]
```

**Documented contribution:** Operational workflow definition, PPM and CM tracking requirements, advance reminder requirements, procurement-readiness alerts, AI-assisted implementation direction, workflow review and VPS deployment support.

**Important boundary:** This is schedule- and checklist-driven workflow automation. It is not predictive maintenance AI.

**Evidence to attach:** Sanitised screenshots, sample schedule, calendar reminder example, checklist-to-procurement alert example and deployment proof. Exclude client identifiers, confidential records and credentials.

## 4. MiraAI SHO Tutor — AI Learning Workflow

**Documented scope:** AI-assisted learning and assessment concept, tutor interactions, evaluation logic, learning/attempt tracking and MCP integration exploration.

### Conceptual learning workflow

```mermaid
flowchart TD
    A[Learner Question / Task] --> B[Tutor Workflow]
    B --> C[Learning Content / Context]
    C --> D[LLM-assisted Response]
    D --> E[Answer Evaluation]
    E --> F[Attempt Record]
    F --> G[Weak-topic Review]
```

**Status:** Project concept and workflow work documented. MCP integration is described as exploration; do not claim a completed production MCP server or end-to-end MCP deployment without new evidence.

## 5. Architecture, integration and quality evidence expected

For each project, collect only evidence that can be safely shared:

- Context and component diagram.
- Data-flow diagram and database ERD where applicable.
- API endpoint inventory and sanitised request/response samples.
- Authentication, permissions and secrets-handling explanation.
- Validation, exception and retry behaviour.
- Test cases, test results and known limitations.
- Deployment method, environment separation and rollback approach.
- Screenshots or demo link verified immediately before sharing.

## 6. Skills and claims boundary

| Area | Current portfolio wording | Evidence needed for stronger claim |
|---|---|---|
| JavaScript / TypeScript, Node.js / Express | Used in project work | Code walkthrough, tests and deployment evidence |
| REST APIs / webhooks | Integration work documented | Endpoint specs and sanitised payloads |
| LLM workflows | Workflow concepts and project work | Evaluation set, grounding tests and failure handling |
| OCR | OCR-assisted ingestion work | Sample documents and extraction accuracy review |
| RAG | Do not claim production-grade RAG yet | Chunking, embeddings/vector store, retrieval evaluation and citations |
| MCP | Integration concepts/exploration | Working MCP server/client demo and tool-call tests |
| PHP | Not listed as a verified skill | Demonstrable code sample and practical assessment |
| Software architecture | Modular solution and workflow design | Component decisions, trade-offs, security and deployment evidence |

## 7. Interview walkthrough format

1. Explain the business problem and users.
2. Draw the AS-IS and TO-BE process.
3. Walk through the component and data-flow diagrams.
4. Identify your own contribution and AI-assisted contribution.
5. Demonstrate one real workflow or test.
6. Explain limitations, failures and next improvements.

**Confidentiality:** Never publish credentials, customer data, client-owned source code, internal asset identifiers or confidential operational documents.
