# MiraAI — AI Knowledge & Workflow Platform

**Project area:** AI integration, knowledge management and workflow automation  
**Implementation context:** Node.js / Express backend with SQLite, LLM APIs and WhatsApp Cloud API  
**Public evidence level:** Sanitised project case study; underlying implementation repository/source access is not linked here.

## Problem and objective

Operational knowledge can be spread across documents and conversations. The project explores a modular platform for importing knowledge, processing document content, storing structured knowledge and making relevant information available through AI-assisted responses and connected workflows.

## Workflow

```text
Document / Knowledge Input
        |
        v
Import Engine -> OCR / Text Extraction
        |
        v
Knowledge Storage (SQLite)
        |
        v
Knowledge Retrieval -> LLM Response
        |
        v
Conversational Interface / WhatsApp Cloud API
```

## Functional areas

- **Import Engine:** accepts knowledge inputs for processing.
- **OCR-assisted ingestion:** extracts text from supported document/image inputs for downstream knowledge handling.
- **Knowledge Engine:** organises and retrieves stored knowledge.
- **Workflow Engine:** provides a place to define repeatable process steps.
- **Agent Engine:** supports AI-assisted task and response workflows.
- **Connector Hub:** provides the integration boundary for external services.
- **WhatsApp Cloud API:** webhook and message-sending workflow connected to the existing chat-reply path.

## Technology

- Node.js and Express
- SQLite
- LLM API integration
- OCR-assisted document processing
- REST endpoints, webhooks and WhatsApp Cloud API

## My contribution

- Defined the modular product and functional boundaries.
- Translated use cases into import, knowledge, retrieval and messaging workflows.
- Specified integration behaviour and how incoming WhatsApp messages should reach the existing chat-reply service.
- Directed AI-assisted implementation using coding agents.
- Reviewed API and workflow behaviour and checked implementation against requirements.

The implementation work has used AI coding assistance. My role is requirements, workflow and solution direction, implementation coordination, review and validation—not a claim that I personally typed every line of source code.

## Verification and limitations

A WhatsApp pipeline implementation was reported with **31 automated tests passing and 0 failing** at the time of that implementation check. That result does not establish a completed live WhatsApp production deployment: the real end-to-end Meta webhook flow had not yet been verified at that point because the hosted public HTTPS endpoint and production Meta configuration were not available.

No public live demo URL is provided in this case study. Do not treat the project as a fully production-launched SaaS unless a current deployment and end-to-end test are separately demonstrated.

## Interview walkthrough

A useful walkthrough can cover:
1. The business use case and modular architecture.
2. Document import and OCR-to-knowledge flow.
3. Retrieval and LLM response path.
4. WhatsApp webhook-to-response flow.
5. What was tested, what remained environment-dependent, and how production readiness would be verified.

**Confidentiality:** This case study intentionally excludes credentials, private user data, internal records and client-sensitive material.
