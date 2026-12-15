# MiraAI / GPTWORKPRO — AI Knowledge & Workflow Platform

**Project area:** AI integration, knowledge management and workflow automation  
**Implementation context:** Node.js / Express backend, SQLite application data, LLM API integration and WhatsApp Cloud API  
**Public evidence level:** Sanitised case study only. The source repository is private and is not linked from this public portfolio.

## 1. Project overview

MiraAI is the AI assistant and workflow layer within the broader GPTWORKPRO platform concept. The project is intended to help a business organise operational knowledge and use it consistently across conversations and repeatable workflows.

The design principle is **Knowledge First, API Second**: check approved business knowledge before deciding whether an LLM call is needed. The system should use a direct-answer path when an approved answer is sufficient, and use an LLM only when a response needs contextual composition or when an approved answer is unavailable. This is a target design principle; it should not be mistaken for a fully implemented knowledge-first decision engine.

## 2. Business problem

Business information is often scattered across documents, FAQs, service details, procedures, customer conversations and staff experience. This creates inconsistent answers, repeated manual work and unnecessary dependence on ad hoc searching.

The project explores a modular way to:
- bring relevant knowledge into a managed workflow;
- process supported document content, including OCR-assisted extraction;
- make useful information available to conversational workflows;
- connect incoming WhatsApp messages to an AI-assisted reply path; and
- define a controlled process for reviewing and approving reusable knowledge.

## 3. High-level workflow

The following is a conceptual view of the intended knowledge-assisted conversation. It is not a claim that every stage is already implemented.

```text
Knowledge Sources
(documents, FAQs, SOPs, approved learnings)
          |
          v
Import / OCR-assisted Processing
          |
          v
Knowledge Review and Approval
          |
          v
Managed Knowledge Store
          |
          v
Incoming Conversation -> Relevant Knowledge Lookup
                              |
                 +------------+------------+
                 |                         |
          Approved answer             Needs composition /
          is sufficient                no approved answer
                 |                         |
          Direct response             LLM / fallback /
          without LLM                  human handoff
                 |                         |
                 +------------+------------+
                              |
                         Reply channel
                    (including WhatsApp)
```

## 4. Functional areas and status

| Area | Documented work / current evidence | Target or remaining work |
|---|---|---|
| Backend and chat | Node.js / Express backend with a `POST /chat` route using a messages-based request structure; LLM Responses API integration | Continue validation, monitoring and deployment hardening |
| Knowledge loading | Existing service reads Markdown files under the backend knowledge directory and supplies loaded content to the AI prompt | Structured central knowledge database, metadata, provenance, versioning and controlled retrieval |
| Document ingestion | Import and OCR-assisted processing work has been explored and documented | Harden supported formats, extraction checks, review queue and ingestion error handling |
| WhatsApp integration | Webhook verification, signature validation, incoming message handling, conversation history and outbound reply path are present in the codebase | Verify live end-to-end Meta webhook and production configuration in the hosted environment |
| Direct-answer path | Defined as a core cost and response-efficiency requirement | Implement and test approved-answer responses that can bypass the LLM call |
| Knowledge governance | Requirements documented for review and approval | Implement approval lifecycle, source provenance, consent, retention and deletion controls |
| Pok Awie Closing DNA | Conversation and closing methodology documented as a design requirement | Implement as a governed knowledge/workflow capability and evaluate with approved examples |
| MCP | Integration boundary and future direction discussed | No completed MCP server or production MCP integration is claimed |

## 5. Knowledge design principles

The intended knowledge base may include business FAQs, products and services, approved prices, SOPs, reviewed conversation learnings, and customer testimonials where there is appropriate permission to use them.

Key controls:
- Raw conversations must not automatically become approved reusable knowledge.
- Knowledge should retain its source and review status.
- Personal or sensitive customer details should not be copied into general knowledge records without a valid purpose and appropriate consent.
- Users must have a suitable way to request correction or deletion where applicable.
- Testimonials are customer-reported experiences, not proof of outcomes or guarantees.
- The assistant must not invent prices, availability, testimonials or results.

## 6. Pok Awie Closing DNA — intended conversational capability

A specific design requirement is to help MiraAI learn a consultative, natural conversation approach rather than merely copy fixed phrases. The intended stages are:

1. Opening and rapport.
2. Pain or need discovery.
3. Qualification and context.
4. Recognition of emotional cues and buying signals.
5. Trust-building using approved, accurately represented information.
6. Respectful objection handling.
7. Clear offer presentation.
8. Booking invitation and confirmation.
9. Appropriate follow-up.
10. Natural conversational Malay, including local phrasing when suitable.

This is a planned capability, not a claim that a complete automated closing engine is already deployed. The approach must remain respectful: no pressure tactics, fabricated claims, medical diagnosis or cure promises, or follow-up after an opt-out.

## 7. Technology and integration concepts

**Documented technologies and components:** Node.js, Express, SQLite, OpenAI Responses API, REST endpoints, webhooks, WhatsApp Cloud API and OCR-assisted document processing.

**Architecture boundary:** The MiraAI Node.js / Express backend is the intended single production application backend. Future MCP connectivity is intended as a separate integration layer that calls approved backend capabilities; MCP is not a replacement backend. No completed MCP deployment is claimed.

## 8. My contribution

- Defined the product direction and modular functional boundaries.
- Translated business needs into knowledge, import, conversation and workflow requirements.
- Specified the Knowledge First, API Second principle and the need for a direct-answer path.
- Documented knowledge governance and the Pok Awie Closing DNA requirements.
- Directed AI-assisted implementation using coding agents.
- Reviewed available backend structure, API behaviour and workflow implementation against requirements.

Implementation has used AI coding assistance. My contribution is focused on business understanding, requirements, workflow and solution direction, implementation coordination, review and validation. This case study does not claim that I personally wrote every line of source code.

## 9. Verification, limitations and claims boundary

The repository has documented a prior test run of **47 passing tests** in a commit note. This is a historical repository-reported result, not a claim that the tests were rerun for this public case study or that live production behaviour is verified.

The following distinctions are important:
- The backend codebase contains a chat route, LLM service, Markdown knowledge loader and WhatsApp webhook/reply components.
- A structured central knowledge database, approved-answer direct response path, full knowledge governance lifecycle and Closing DNA engine remain target capabilities.
- Live end-to-end WhatsApp production connectivity and current deployment status must be verified separately.
- No production-grade RAG implementation or completed MCP product is claimed.
- No public live demo URL is provided here.

## 10. Confidentiality and interview review

The GPTWORKPRO source repository is **private** and will remain private to protect project intellectual property. This public case study intentionally describes the business problem, high-level design, technology areas, contribution and implementation boundaries without publishing source code, internal prompts, proprietary workflows, credentials, customer records, private configuration or sensitive implementation details.

For a serious interview, I can provide a controlled walkthrough using sanitised diagrams, selected screenshots or a prepared demonstration that does not expose the private source repository. Access to the source code is not included in the public portfolio.

## 11. Sanitised demo visuals

See the [MiraAI / GPTWORKPRO Sanitised Demo Gallery](./MIRAAI-DEMO-GALLERY.md) for illustrative UI reconstructions and a target workflow diagram. These are explicitly labelled as illustrations, not runtime screenshots. They are provided for recruiter review without exposing the private source repository.

## 12. Suggested interview walkthrough

A 10–15 minute discussion can cover:
1. The business problem and why knowledge governance matters.
2. The current backend and WhatsApp message flow.
3. The difference between the existing Markdown knowledge loader and the planned structured knowledge database.
4. Why an approved-answer direct path can reduce unnecessary LLM calls.
5. How privacy, consent and knowledge approval should work.
6. Which components are implemented, which remain planned, and how they would be tested.

**Confidentiality:** Do not publish credentials, API keys, private user data, internal prompts, private source code, proprietary business rules or client-sensitive material.
