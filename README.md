# BharatGen Embeddathon 2026

An India-focused, multilingual semantic retrieval product using BharatGen Param 2 Embedding as the only AI model inside the runtime application.

## Current status

This repository contains the approved project brief, competition guideline, and exact supplied UI component bundle. The exact problem statement, dataset, technology stack, deployment target, and official Param 2 API contract are still pending confirmation. No product runtime, mock AI path, or invented API integration has been added.

## Runtime compliance

Param 2 Embedding must be the only AI model used inside the submitted product. The application must not use an LLM, alternate embedding model, reranker, translation model, moderation model, or hidden inference service.

API credentials must remain server-side and must never be committed. Copy `.env.example` to a local environment file only after receiving the official API details.

## Supplied UI components

The exact source bundle is stored at `components/UI-UXCodeSnippets.txt`. It currently contains LightRays, AgentRelay, OptionWheel, TextType, and TextLoop source sections. The source must be preserved and integrated without silent substitution. `gsap` and the referenced OptionWheel sound asset must be assessed during implementation.

## Project documents

- `docs/competition-guideline.md` — governing competition and engineering requirements.
- `docs/product-brief.md` — approved high-level product scope.
- `components/UI-UXCodeSnippets.txt` — supplied UI source bundle.

## Pending before runtime implementation

- Final problem statement and narrowed target users.
- Approved dataset/content source with provenance and licence.
- Official Param 2 endpoint, model identifier, authentication and request/response contract.
- Approved framework, database, and deployment target.
- Multilingual evaluation cases and acceptance criteria.
