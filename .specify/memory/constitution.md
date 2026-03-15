<!-- Sync Impact Report
- Version change: 1.0.0 → 1.1.0
- List of modified principles:
  - Added: I. Zero-Cost Cloud Infrastructure (POC)
  - Added: II. RAG & GenAI Core
  - Added: III. Strict Role Segregation
  - Modified: IV. Serverless & Stateless
  - Modified: V. Simplicity & Clarity
  - Removed: II. Test-Driven Framework (TDD) (merged)
  - Removed: III. Component-Based Architecture (merged)
  - Removed: IV. Clear Contracts & API Boundaries (merged)
  - Removed: V. Observability & Logging (merged)
- Added sections: Technology Stack Constraints
- Templates requiring updates (✅ updated):
  - ✅ .specify/templates/plan-template.md
  - ✅ .specify/templates/spec-template.md
  - ✅ .specify/templates/tasks-template.md
- Follow-up TODOs: None
-->

# ClassNotes RAG Chatbot Constitution

## Core Principles

### I. Zero-Cost Cloud Infrastructure (POC)
The project MUST be built using entirely zero-cost, cloud-hosted services. No local hosting is permitted. Every architectural decision MUST fit within the free-tier limits of cloud providers.

### II. RAG & GenAI Core
The core value proposition is Retrieval-Augmented Generation. The system MUST use **Gemini Embedding 2** for converting unstructured data to vectors, **Pinecone** for vector storage and similarity search, and **Gemini 2.5 Flash** as the core LLM for generating responses.

### III. Strict Role Segregation
The system MUST rigidly separate user flows:
- **Teacher Flow**: Select Subject -> Add Notes (PDF, Text) -> View -> Release (triggers embedding pipeline).
- **Student Flow**: Select Subject -> Query -> Similarity Search -> Generate Response.
Students MUST NOT have access to ingestion, and Teachers MUST explicitly "Release" notes before they become accessible to Students.

### IV. High-Quality UI/UX & Animations
The web application MUST WOW the user. It MUST feature modern, dynamic designs with rich aesthetics, smooth gradients, glassmorphism (if applicable), and extensive micro-animations for enhanced user experience. The interface must feel premium and state-of-the-art.

### V. Role-Based Mock Login (POC)
Authentication for the POC MUST be a simple role-based mock login. Users will explicitly select their role (Teacher or Student) to access their respective flows without requiring legitimate credentials or OAuth setups.

### VI. Serverless & Stateless
To comply with the zero-cost cloud requirement, the architecture MUST be stateless, capable of scaling to zero, and rely on serverless functions or edge compute where possible.

### VII. Simplicity & Clarity
Code MUST be easy to read and understand. Avoid over-engineering. Favor predictable, straightforward solutions over "clever" but complex ones. YAGNI (You Aren't Gonna Need It) principle applies strictly to fast-track the POC.

## Technology Stack Constraints

- **LLM**: Gemini 2.5 Flash
- **Embedding Model**: Gemini Embedding 2
- **Vector Database**: Pinecone
- **Hosting**: Zero-cost cloud provider (e.g., Vercel, Netlify)
- **Database (Metadata)**: Zero-cost cloud DB (e.g., Supabase free tier, MongoDB Atlas free tier) if needed beyond Pinecone's metadata.

## Governance

This Constitution supersedes all other general development practices. 
- Amendments to this constitution REQUIRE team discussion, documented rationale, and an explicit version bump.
- All Pull Requests must verify compliance with these core principles.
- Complexity lacking justification will be rejected.

**Version**: 1.1.0 | **Ratified**: 2026-03-15 | **Last Amended**: 2026-03-15
