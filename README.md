# AI Course Assistant (n8n Multi-Tech RAG Workflow)

An AI-powered Course Assistant built using **n8n** that combines **OCR / PDF Extraction**, **Speech-to-Text (Whisper)**, and **Retrieval-Augmented Generation (RAG)** to answer student questions directly from uploaded course notes.

## Tech Stack
- **Workflow Automation:** n8n
- **LLM (Chat Model):** OpenAI `gpt-4o-mini`
- **Embeddings:** OpenAI `text-embedding-3-small`
- **Vector Store:** In-Memory Vector Store (`vector_store_key`)
- **OCR / PDF Extraction:** PDF.co (`Upload File to PDF.co` + `Convert From PDF`) / n8n `Extract from File`
- **Speech-to-Text:** OpenAI Whisper (`Transcribe a Recording`)

## Workflow Architecture

### 1. Load Data Flow (Indexing & OCR)
`Upload File Trigger` → `OCR / PDF Extractor` → `Default Data Loader` → `Embeddings OpenAI (text-embedding-3-small)` → `Insert Data to Store (vector_store_key)`
- Accepts course PDFs and scanned notes.
- Extracts plain text (with OCR support for scanned pages).
- Splits text into chunks, generates embeddings, and stores them in the in-memory vector store.

### 2. Retriever Flow (Voice / Text Chat + RAG)
- **Text Input:** `When chat message received` → `AI Agent`
- **Voice Input:** `Webhook / Form Trigger` (audio file) → `OpenAI Whisper (Transcribe a Recording)` → `AI Agent`
- **AI Agent:** Uses `gpt-4o-mini` connected to the `knowledge_base` Query Data Tool to retrieve relevant context and generate grounded answers.

## Hallucination Control
Instead of a separate Output Validator node, the workflow uses a strict **System Message** inside the **AI Agent** to ensure answers come only from the uploaded notes:
> *"You are an AI Course Assistant. Answer the student's question using ONLY the information returned by the `knowledge_base` tool. Explain concepts clearly and offer brief, practical study suggestions. If the tool does not return supporting information for the question, reply only: 'The provided materials do not support this answer.'"*

## Setup & Usage
1. Import the workflow JSON file into your **n8n** instance.
2. Configure your credentials:
   - Add your **OpenAI API** (or n8n **Gateway credits**) credential to:
     - `OpenAI Chat Model` (`gpt-4o-mini`)
     - `Embeddings OpenAI` (`text-embedding-3-small`)
     - `OpenAI (Transcribe a Recording)` (Whisper)
   - Configure `PDF.co` credentials (or use n8n's built-in `Extract from File` node).
3. Run the **Load Data Flow** and upload your course notes PDF.
4. Once `Insert Data to Store` completes, click **Open chat** (or send an audio file to the voice trigger) to ask questions.

> **Note:** Because the workflow uses an in-memory vector store (`vector_store_key`), refreshing or restarting n8n will clear the indexed notes. Re-run the **Load Data Flow** after a restart.

## Status
- [x] Load Data Flow (Indexing & Vector Store)
- [x] Retriever Flow (RAG Chat Agent)
- [x] System Message Hallucination Guardrail
- [ ] Full OCR / PDF.co & Whisper Voice Integration (In Progress)
