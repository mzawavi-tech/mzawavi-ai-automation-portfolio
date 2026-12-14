# MiraAI SHO Tutor — AI-Assisted Learning & Assessment Tool

**Project area:** AI learning workflows, grounded question answering and assessment feedback  
**Source repository:** [miraai-sho-tutor](https://github.com/mzawavi-tech/miraai-sho-tutor) — private repository; external reviewers cannot inspect its source without access.

## Objective

Build a personal study tool that uses an approved knowledge base to support question answering, practice, answer evaluation and learning-progress review. The current documented scope is a local, single-user study tool; subscription/SaaS functionality is deferred.

## Main workflow

```text
Approved Knowledge Base
       |
       v
Question / Study Prompt
       |
       v
Tutor Engine + LLM Provider
       |
       v
Grounded Response or Explicit Ungrounded Result
       |
       v
Answer Evaluation (where an Answer Schema exists)
       |
       v
Feedback -> Attempt History -> Weak-topic Review
```

## Implemented capabilities documented in the repository

- Knowledge-base foundation for study content.
- Tutor Engine orchestration for asking and practising.
- Structured Question and Answer Schema domain models.
- Answer evaluation with structured scoring and feedback.
- Attempt history and derivation of weak topics, weak question types and repeated misconceptions.
- CLI commands for `ask`, `practice`, `review` and `exam` practice simulation.
- Optional browser UI that uses the same service graph as the CLI.
- LLM provider abstraction, including mock and OpenAI-compatible provider implementations.
- Provenance rules for questions and answer schemas.
- Legal-status-aware retrieval that distinguishes current and historical legislation where linked records exist.

## Accuracy and learner-safety design

The tutor is designed not to invent authoritative answers when relevant approved knowledge is absent: it can return an explicit ungrounded response. Evaluation does not invent a score when a suitable Answer Schema is unavailable.

Original practice questions and answer schemas are not presented as official NIOSH questions or official marking schemes. The practice simulation is explicitly labelled as not an official NIOSH examination. The repository also documents that exam structure, marks and duration must not be invented where authoritative verification is absent.

## My contribution

- Defined the learning and exam-preparation use case.
- Directed the modular implementation of the knowledge, tutor, evaluation and learning workflows with AI coding assistance.
- Reviewed requirements around grounded answers, provenance, legal-status labels and assessment disclaimers.
- Coordinated iterative implementation and quality checks through the project repository.

## Current scope and limitations

- Personal/local single-user study tool; subscription/billing is deferred.
- A browser UI is documented as available for local/VPS use, with authentication required if exposed beyond localhost.
- No public demo URL is supplied here.
- This is a learning support tool, not an official NIOSH product or substitute for authoritative training/exam information.

## Interview walkthrough

A useful demonstration can cover:
1. Ask a question against the knowledge base.
2. Practise a question and inspect structured feedback.
3. Review attempt history and weak-topic tracking.
4. Explain how the system handles missing grounding and source provenance.
5. Explain why legal-status and official-exam disclaimers are part of the workflow.

**Confidentiality:** This public case study excludes private study records, credentials and unpublished internal materials.
