# MiraAI / GPTWORKPRO — Sanitised Demo Gallery

These portfolio visuals are provided to help recruiters understand the project without exposing its private source repository.

> **Important:** These are illustrative reconstructions and a conceptual workflow diagram, not screenshots captured from a running application. The UI illustrations are based on the screen structures documented in the private project's Flutter source. The workflow diagram distinguishes existing work from stages still in progress or planned.

## 1. Image import and OCR screen

![Illustrative image import screen](./assets/miraai-demo/image-import-screen.svg)

The documented Flutter screen provides an image-selection action, displays the selected image, and presents the OCR result. The illustration shows the empty state only; it does not invent OCR output.

## 2. Knowledge Engine screen

![Illustrative Knowledge Engine empty state](./assets/miraai-demo/knowledge-engine-empty-state.svg)

The documented screen loads knowledge records and displays source name, source type, extracted text, summary, key points, tags and category when records are available. The illustration deliberately shows the documented empty state rather than fabricated customer or knowledge records.

## 3. Knowledge import target workflow

![Knowledge import target workflow](./assets/miraai-demo/knowledge-import-workflow.svg)

This diagram represents the target flow recorded in the project's development state: Gallery → OCR → Knowledge Inbox → Knowledge Queue → Knowledge Processor → Knowledge Engine → MiraAI. The Inbox, Queue and Processor integration work must not be described as completed until verified.

## Confidentiality

The GPTWORKPRO source repository remains private. These visuals exclude source code, private prompts, credentials, customer information, internal configuration and proprietary implementation detail. A controlled interview walkthrough can use further sanitised material without granting source repository access.
