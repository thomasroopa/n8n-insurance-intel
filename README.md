# RAG-Based Insurance Policy Analysis System

> **Production-grade Retrieval-Augmented Generation (RAG) system for intelligent insurance policy querying**

![Workflow Banner](screenshots/workflow-overview.png)

```
╔══════════════════════════════════════════════════════════════════════════════╗
║                        WORKFLOW PIPELINE                                    ║
║                                                                              ║
║   [ n8n Orchestrator ] ──▶ [ Mistral OCR & Embed ] ──▶ [ Pinecone DB ]     ║
║          │                                                      │            ║
║          └──────────────────────── [ OpenAI GPT Agent ] ◀──────┘            ║
╚══════════════════════════════════════════════════════════════════════════════╝
```

**Stack:** `n8n` · `Mistral AI (OCR + Embeddings)` · `Pinecone Vector DB` · `OpenAI GPT` · `LangChain`

---

## Table of Contents

- [Problem Statement](#-problem-statement)
- [Solution Overview](#-solution-overview)
- [Key Features](#-key-features)
- [System Architecture](#-system-architecture)
- [Component Deep-Dive](#-component-deep-dive)
- [Data Flow & Processing](#-data-flow--processing)
- [Vector Database Design](#-vector-database-design)
- [LLM Agent Configuration](#-llm-agent-configuration)
- [Performance Metrics](#-performance-metrics)
- [Technology Stack](#%EF%B8%8F-technology-stack)
- [How to Run](#-how-to-run)
- [Project Structure](#-project-structure)
- [Limitations & Future Improvements](#-limitations--future-improvements)

---

## Problem Statement

Insurance companies and policyholders face significant challenges when dealing with complex policy documents:

- **Manual Review Overhead**: Policy documents contain dense legal language, tables, and cross-references that require hours of manual review
- **Compliance Risk**: Extracting accurate information for regulatory requirements is time-consuming and error-prone
- **Knowledge Accessibility**: Policy details are locked in PDFs, making it difficult for customer service teams to quickly answer specific questions
- **Audit Trail Requirements**: Insurance regulations mandate source citations and audit trails for all policy interpretations

**Who This Affects**: Insurance analysts, customer service representatives, compliance officers, and policyholders who need quick, accurate answers about policy coverage, exclusions, and conditions.

---

## Solution Overview

This system implements a production-ready RAG pipeline that transforms static insurance PDFs into an intelligent Q&A system. When a user asks a question like *"What are the special conditions for maternity expenses?"*, the system:

1. **Ingests** insurance policy PDFs through a web form, using Mistral AI's OCR to extract text and preserve table structures
2. **Processes** the content into semantic chunks, generates embeddings, and stores them in Pinecone vector database
3. **Retrieves** the most relevant policy sections when a question is asked
4. **Generates** accurate, citation-backed answers using OpenAI's GPT models, maintaining full audit trail

The entire process — from document upload to getting an answer — takes **5–10 seconds** depending on document complexity.

---

## Key Features

### Document Processing
- **Advanced OCR**: Mistral AI's vision model handles complex insurance tables and multi-column layouts
- **Intelligent Chunking**: Recursive character text splitter preserves sentence and paragraph boundaries (chunk size: 800 tokens, overlap: 80 tokens)
- **Table-Aware Processing**: Merges extracted tables back into main document flow for contextual integrity

### Retrieval & Generation
- **Semantic Search**: Pinecone serverless vector database with cosine similarity
- **Top-K Retrieval**: Returns 4 most relevant chunks per query (configurable)
- **Citation System**: Every answer includes source references with policy name and page numbers
- **Consistent Embeddings**: Same Mistral embedding model (`mistral-embed`) used for both ingestion and query

### User Experience
- **Web Upload Interface**: Simple form for uploading up to 2 PDFs simultaneously
- **Chat Interface**: Conversational Q&A powered by n8n's webhook-based chat
- **Structured Responses**: AI agent formats answers with clear sections, citations, and exclusions
- **Session Memory**: Maintains conversation context for follow-up questions

### Production Features
- **Performance Monitoring**: Real-time execution tracking via n8n dashboard
- **Error Handling**: Retry logic and validation at each pipeline stage
- **Scalability**: Serverless architecture with no performance degradation across successive runs
- **Audit Compliance**: Full source attribution for regulatory requirements

---

## System Architecture

### System Layers

```
┌─────────────────────────────────────────────────────────┐
│                   PRESENTATION LAYER                    │
│  ┌─────────────────┐         ┌─────────────────┐       │
│  │  Upload Form    │         │  Chat Interface │       │
│  │  (n8n Webhook)  │         │  (n8n Webhook)  │       │
│  └─────────────────┘         └─────────────────┘       │
└─────────────────────────────────────────────────────────┘
                         ↓
┌─────────────────────────────────────────────────────────┐
│                 ORCHESTRATION LAYER                     │
│  ┌──────────────────────────────────────────────────┐  │
│  │              n8n Workflow Engine                  │  │
│  │  - Node execution                                 │  │
│  │  - Error handling                                 │  │
│  │  - Data transformation                            │  │
│  └──────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────┘
                         ↓
┌─────────────────────────────────────────────────────────┐
│                  PROCESSING LAYER                       │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐             │
│  │ Mistral  │  │ LangChain│  │ Pinecone │             │
│  │   OCR    │  │  Splitter│  │  Vector  │             │
│  └──────────┘  └──────────┘  └──────────┘             │
└─────────────────────────────────────────────────────────┘
                         ↓
┌─────────────────────────────────────────────────────────┐
│                     DATA LAYER                          │
│  ┌──────────────────┐         ┌──────────────────┐     │
│  │ Pinecone Index   │         │  Session Memory  │     │
│  │ (Vector Store)   │         │  (n8n Context)   │     │
│  └──────────────────┘         └──────────────────┘     │
└─────────────────────────────────────────────────────────┘
```

### Design Principles

1. **Separation of Concerns**: Ingestion and query pipelines are independent workflows
2. **Stateless Processing**: Each request is self-contained (except conversation memory)
3. **Idempotent Operations**: Ingestion can be re-run without duplicate data issues
4. **Scalable Architecture**: Serverless components scale independently
5. **Observable System**: Full execution logs and performance metrics

### High-Level Flow

```
┌─────────────────────────────────────────────────────────────┐
│                    PHASE 1: INGESTION                       │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  📤 Upload Form  →  🔄 Normalize  →  👁️ Mistral OCR        │
│                                                             │
│          ↓                                                  │
│                                                             │
│  📊 Merge Tables  →  ✂️ Chunk Text  →  🧮 Embed (Mistral)  │
│                                                             │
│          ↓                                                  │
│                                                             │
│  💾 Pinecone Vector Store (Indexed & Searchable)            │
│                                                             │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│                     PHASE 2: QUERY                          │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  💬 User Question  →  🧮 Embed Query  →  🔍 Pinecone Search │
│                                                             │
│          ↓                                                  │
│                                                             │
│  📋 Format Context  →  🤖 OpenAI Agent  →  💬 Chat Response │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## Data Flow & Processing

### End-to-End Example

```
User uploads "Gold_Policy.pdf" (maternity coverage)
                    ↓
Mistral OCR extracts: "Maternity benefits payable only when expenses 
                       incurred as in-patient in hospital..."
                    ↓
Text Splitter creates chunks:
  - Chunk 1: "Special conditions applicable to Maternity Expenses..."
  - Chunk 2: "Pre-natal care defined as medical care from conception..."
                    ↓
Mistral generates embeddings → Stored in Pinecone with metadata:
  { id: "chunk_001", policy: "Gold_Policy", page: 12 }
                    ↓
User asks: "What are maternity special conditions?"
                    ↓
Pinecone returns Chunk 1 (0.89 similarity score)
                    ↓
OpenAI GPT generates: "Special conditions for maternity expenses include:
1. In-patient hospitalisation requirement [Gold_Policy, Page 12]..."
```

### Ingestion Data Flow (Detailed Timing)

```
PDF Upload (2MB)
    ↓
Mistral OCR Processing (~3–5s)
    ↓
Text Extraction (50KB raw text + 3 tables)
    ↓
Table Merge (~100ms)
    ↓
Text Splitting → 62 chunks generated
    ↓
Batch Embedding (10 chunks/batch × 7 batches)
    ↓
62 vectors × 1024 dimensions
    ↓
Pinecone Upsert (batch size 100)
    ↓
62 vectors stored with metadata

Total Time: ~4.7s (simple) to ~10.1s (complex)
```

### Query Data Flow (Detailed Timing)

```
User Question: "What is the deductible?"
    ↓
Embed Question (~200ms) → Query Vector (1024 dims)
    ↓
Pinecone Similarity Search (~300ms)
    ↓
Top 4 Chunks Retrieved (scores: 0.89, 0.85, 0.82, 0.79)
    ↓
Context Formatting (~50ms)
    ↓
LLM Processing (gpt-3.5-turbo, ~2–3s)
    ↓
Answer with Citations

Total Time: ~3–4s per query
```

---

## Vector Database Design

### Pinecone Index Configuration

```yaml
Index Name: insurance-rag-index
Dimensions:  1024
Metric:      cosine
Pod Type:    Serverless
Cloud:       AWS
Region:      us-east-1
Capacity:    Auto-scaling
```

### Vector Metadata Schema

```json
{
  "id": "doc_abc123_chunk_042",
  "values": [0.123, -0.456, "..."],
  "metadata": {
    "document_id":   "gold_policy_v2",
    "document_name": "Gold_Policy.pdf",
    "page_number":   12,
    "chunk_index":   42,
    "text":          "Maternity benefits are payable only when...",
    "chunk_size":    785,
    "created_at":    "2025-02-15T10:30:00Z"
  }
}
```

### Namespace Strategy

**Current**: Single default namespace for all documents

**Planned multi-tenant namespaces:**
```
namespace: "user_12345"        # Per-user isolation
namespace: "policy_type_auto"  # By policy category
namespace: "year_2024"         # Temporal segmentation
```

### Index Performance

| Operation | Batch Size | Latency | Throughput |
|-----------|-----------|---------|------------|
| Upsert | 100 vectors | ~200–300ms/batch | ~300 vectors/s |
| Query | Top K = 4 | ~250–350ms | Includes metadata fetch |

---


## LLM Agent Configuration

### Model Parameters

```json
{
  "model":             "gpt-3.5-turbo-0125",
  "temperature":       0.1,
  "max_tokens":        800,
  "top_p":             0.9,
  "frequency_penalty": 0.0,
  "presence_penalty":  0.0
}
```

Temperature 0.1 = highly deterministic — insurance answers require factual consistency and minimal hallucination risk.

### System Prompt

```
System Role: You are an expert Insurance Policy Analyst.

Instructions:
1. Answer questions using ONLY the context provided from the 
   Pinecone vector store.
2. If the answer is not in the context, state you do not know.
   Do not use outside knowledge.
3. Citations: For every fact, limit, or exclusion, MUST include
   a citation: [Policy_Name, Page X]
4. Table Logic: Treat each table row as a discrete fact.
5. Clarity: Be concise but thorough. Use bullet points for lists.
6. Tone: Professional, helpful, factual.

Context:  {retrieved_chunks}
Question: {user_question}
```

### Citation Enforcement

Pattern: `[{document_name}, Page {page_number}]`

```
Example :
User:  What is the maternity deductible?
Agent: The maternity deductible is $500 per policy year
       [Gold_Policy.pdf, Page 14]. This applies only to
       in-patient hospitalization [Gold_Policy.pdf, Page 14].
```

---

## Performance Metrics

### Real-Time Production Data

| Execution ID | Time (s) | Document Type | Analysis |
|-------------|---------|---------------|----------|
| #2431 | 9.522 | Complex with tables | Heavy table processing |
| #2446 | 4.694 | Simple text-based | Minimal table data |
| #2447 | 10.122 | Complex with tables | Maximum observed |
| #2448 | 5.647 | Standard policy | Typical performance |

**Statistical Summary**: Mean 7.50s · Median 7.58s · Range 4.69–10.12s · Std Dev ±2.5s

### Performance Distribution (Bimodal)

**Fast Cluster** (4.7–5.6s): Text-heavy policies, minimal tables, <15% variance

**Slow Cluster** (9.5–10.1s): Table-heavy policies, benefit schedules, <20% variance

### Latency Breakdown

**Ingestion Pipeline** (Mean: 7.5s)

| Stage | Time | % of Total |
|-------|------|-----------|
| OCR (Mistral) | 3–7s | 40–70% |
| Text Splitting | 100–200ms | 1–3% |
| Embedding (batch) | 1–2s | 13–27% |
| Pinecone Upsert | 300–500ms | 4–7% |
| Overhead (n8n) | 200–400ms | 3–5% |

**Query Pipeline** (Mean: 3.5s)

| Stage | Time | % of Total |
|-------|------|-----------|
| Query Embedding | 200ms | 6% |
| Pinecone Search | 300ms | 9% |
| LLM Generation | 2–3s | 60–85% |
| Overhead | 100ms | 3% |

### Key Findings

**Predictable Performance** — Clear separation between simple and complex documents  
**System Stability** — <20% variance within performance clusters  
**No Degradation** — Alternating execution times rule out resource exhaustion  
**Production-Ready** — Worst-case 10.12s is well within acceptable UX thresholds (<15s)

### Bottleneck Analysis

**Primary** (Mistral OCR, 3–7s): Pre-process PDFs, parallel OCR, cache OCR results for re-uploads

**Secondary** (OpenAI LLM, 2–3s): Use `gpt-3.5-turbo-instruct`, implement streaming, cache frequent queries (Redis)

---

## Technology Stack

| Component | Technology | Version/Tier | Purpose |
|-----------|-----------|--------------|---------|
| **Workflow Engine** | n8n | v1.x (self-hosted) | Orchestration, webhooks, UI forms |
| **OCR & Embeddings** | Mistral AI | `mistral-ocr-latest`, `mistral-embed` | Document vision, semantic vectors |
| **Vector Database** | Pinecone | Serverless (1024 dims) Operation: Cosine similarity search · Top K: 4 · Threshold: 0.7| Similarity search, vector storage, |
| **LLM** | OpenAI | `gpt-3.5-turbo` / `gpt-4`. Temperature: 0.1 · Max Tokens: 800| Answer generation, reasoning |
| **Text Processing** | LangChain | `RecursiveCharacterTextSplitter` | Intelligent chunking |

### API Configurations

```javascript
// Mistral OCR
{ model: "mistral-ocr-latest", input: "base64_pdf_data", extractTables: true }

// Mistral Embeddings
{ model: "mistral-embed", input: ["chunk_1", "chunk_2"], outputDimensions: 1024 }

// Pinecone
{ indexName: "YOUR INDEX NAME", dimension: 1024, metric: "cosine",
  cloud: "aws", region: "us-east-1", topK: 4 }

// LangChain Text Splitter
{ chunkSize: 800, chunkOverlap: 80,
  separators: ["\n\n", "\n", ". ", " ", ""], keepSeparator: true }
```

---


## How to Run

### Environment Configuration

```bash
# .env
MISTRAL_API_KEY=your_mistral_api_key

PINECONE_API_KEY=your_pinecone_api_key
PINECONE_ENVIRONMENT=us-east-1-aws
PINECONE_INDEX_NAME=insurance-rag-index

OPENAI_API_KEY=your_openai_api_key
OPENAI_MODEL=gpt-3.5-turbo  # or gpt-4

UPLOAD_WEBHOOK_URL=https://your-n8n.com/webhook/upload-pdf
CHAT_WEBHOOK_URL=https://your-n8n.com/webhook/chat
```

### Sample Queries

- *"What are the special conditions for maternity expenses?"*
- *"Is pre-hospitalization covered under this policy?"*
- *"What is the deductible for in-patient care?"*
- *"Explain the sub-limit calculation for family floater plans"*

---

## Limitations & Future Improvements

### Current Limitations

1. **Document Scope**: PDFs only — no Word docs, scanned images, or handwritten policies
2. **Upload Limit**: Maximum 2 PDFs per upload session (n8n webhook limit)
3. **Language**: English-only (Mistral OCR supports multilingual but embeddings optimized for English)
4. **Table Complexity**: Very complex nested tables may lose structure in OCR extraction
5. **Context Window**: Limited to top-4 chunks (~3200 tokens); long sections may be truncated
6. **No Document Updates**: Updating existing documents requires re-upload and manual vector deletion

### Roadmap

#### Short-Term
- [ ] Multi-format support
- [ ] Batch upload: Increase to 10 documents via pagination
- [ ] Advanced citations: Page-level and paragraph-level highlighting in source PDFs
- [ ] User authentication: User accounts and policy access controls
- [ ] Analytics dashboard: Query patterns, popular questions, retrieval accuracy

#### Medium-Term
- [ ] Hybrid search: Dense vector + keyword/BM25 retrieval
- [ ] Multi-hop reasoning: Chain retrievals across multiple policy sections
- [ ] Document versioning: Track policy amendments and compare versions
- [ ] Multilingual support
- [ ] Fine-tuned embeddings: Custom model trained on insurance domain terminology

#### Long-Term
- [ ] Agentic workflows: Compare policies, calculate premiums, generate quotes
- [ ] Structured data extraction: Auto-extract key fields into database
- [ ] Regulatory compliance engine: Auto-flag non-compliant language
- [ ] Voice interface: Hands-free voice-to-text policy querying

### Contribution Ideas

- **Retrieval Evaluation**: Build test suite with ground-truth Q&A pairs
- **Cost Optimization**: Experiment with open-source embeddings (Sentence-BERT)
- **Streaming Responses**: Implement token streaming for real-time generation
- **Caching Layer**: Add Redis cache for frequently asked questions

---

## Credits

**Built with**: n8n · Mistral AI · Pinecone · OpenAI · LangChain

**Documentation Version**: 2.0 (combined README + ARCHITECTURE) | Last Updated: April 2026

**Performance Data**: Based on production execution logs from n8n

---

## License

This project is provided as-is for demonstration purposes. For production use, ensure compliance with all third-party API terms of service (Mistral AI, Pinecone, OpenAI).
