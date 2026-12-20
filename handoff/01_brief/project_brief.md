# Project brief: Internal Knowledge Assistant
Client: Halcyon Foods & Logistics Ltd (about 800 employees, Accra and Tema)
Sponsor: Head of People and Operations. Technical contact: Yaw Darko, IT.

## Problem
Our knowledge lives in thousands of PDFs, Word files and manuals. Staff phone HR, Finance and IT to ask things already written down. We want an assistant that answers from our own documents.

## Scope: what we asked for (Requirement IDs)
| ID | Requirement |
|---|---|
| R1 | Ingest PDF, DOCX and other common formats (we supplied TXT, MD, XLSX, PPTX samples) |
| R2 | Chunk documents and create embeddings |
| R3 | Vector AND hybrid (vector + keyword) retrieval |
| R4 | Reranking of candidates |
| R5 | Generate answers with an LLM |
| R6 | Citations that link back to the original document (and page where possible) |
| R7 | Role-based document access |
| R8 | Conversation context (follow-up questions work) |
| R9 | Log every question and response |

## Stack (agreed)
Python, FastAPI, LangChain or LlamaIndex (optional), PostgreSQL with pgvector, Docker, an LLM provider of your choice. We have not bought an LLM contract yet: the design must let us plug one in with a configuration change.

## Acceptance criteria (from the contract)
A. Answers are grounded in our documents.
B. Document permissions are respected everywhere (search, answer, citation, history).
C. When supporting information cannot be found, the system refuses instead of inventing an answer.

## Also in the package
Sample documents (some deliberately tricky: an old superseded policy, a draft, confidential files), employee directory, access rules, and a golden question set. We will judge the delivery by running that question set.

## Not in scope for the first delivery
Single sign-on integration (we will give you the identity provider details later; use a development login for now), OCR for scanned documents, document approval workflow, a mobile app.

## Open questions the client has NOT answered yet
1. Which LLM provider and region may we send document text to? (data-protection review pending)
2. How many documents in the real corpus and how often do they change?
3. Retention period for question logs.
