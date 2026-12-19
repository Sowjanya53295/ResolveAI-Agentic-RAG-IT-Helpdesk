# ResolveAI – System Architecture

## High-Level Architecture

```text
Google Drive (IT Documents)
          |
          v
   n8n Ingestion Workflow
          |
          v
  Gemini Embeddings
          |
          v
    Pinecone Vector DB
          |
          v
      AI Agent
          |
    Google Gemini
          |
    +-----+------+
    |            |
    v            v
RAG Retrieval  Ticket Tool
    |            |
    v            v
IT Knowledge  n8n Ticket
   Context     Sub-workflow
    |            |
    v            v
AI Response  Google Sheets
             Ticket Tracker
