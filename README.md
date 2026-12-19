# ResolveAI – Agentic RAG-Powered IT Helpdesk

An AI-powered IT helpdesk built using **n8n, Google Gemini, Pinecone, Google Drive, and Google Sheets**. ResolveAI uses Retrieval-Augmented Generation (RAG) to retrieve relevant IT documentation, answer employee queries, troubleshoot common issues, and create support tickets automatically.

## Project Overview

ResolveAI is designed to simplify IT support by combining knowledge retrieval with AI-driven workflow automation.

Employees can interact with the AI helpdesk through a chat interface to:

- Ask IT-related questions.
- Get answers grounded in internal IT documentation.
- Receive troubleshooting guidance.
- Understand IT policies and escalation procedures.
- Raise IT support tickets through a conversational workflow.

## Architecture

```text
                 IT Knowledge Documents
                       |
                       v
                   Google Drive
                       |
                       v
              n8n Knowledge Ingestion
                       |
                       v
               Google Gemini Embeddings
                       |
                       v
                 Pinecone Vector DB
                       |
                       |
Employee ---> AI Helpdesk Chat
                       |
                       v
                 AI Agent (Gemini)
                       |
              +--------+---------+
              |                  |
              v                  v
        Pinecone RAG       Ticket Creation
        Retrieval             Tool
              |                  |
              v                  v
       Relevant IT Docs    n8n Sub-workflow
              |                  |
              v                  v
       Contextual Answer    Google Sheets
                             Ticket Tracker
```

## Key Features

### 1. Knowledge Base Ingestion
- Retrieves IT documentation from Google Drive.
- Processes documents using n8n.
- Generates vector embeddings using Google Gemini.
- Stores document vectors in Pinecone.
- Organizes knowledge using a dedicated Pinecone namespace.

### 2. Agentic RAG Helpdesk
- Uses an AI Agent powered by Google Gemini.
- Retrieves relevant information from Pinecone.
- Generates context-aware answers based on internal documentation.
- Uses conversation memory to maintain context.
- Provides troubleshooting and IT policy guidance.

### 3. Automated Ticket Creation
- Collects employee name and work email.
- Captures issue description, category, and priority.
- Calls a dedicated n8n ticket-creation sub-workflow.
- Generates a unique ticket ID.
- Stores ticket information in Google Sheets.
- Confirms ticket creation only after successful execution.

### 4. Ticket Tracking
- Maintains a centralized Google Sheets ticket tracker.
- Stores ticket ID, employee details, issue description, category, priority, assigned team, status, and resolution notes.

## Technology Stack

| Technology | Purpose |
|---|---|
| n8n | Workflow automation and AI orchestration |
| Google Gemini | LLM and embedding generation |
| Pinecone | Vector database |
| Google Drive | IT knowledge document storage |
| Google Sheets | IT support ticket tracking |
| RAG | Knowledge-grounded AI responses |

## Project Workflows

| Workflow | Description |
|---|---|
| Knowledge Base Ingestion | Loads IT documents into Pinecone |
| Agentic RAG Helpdesk | Answers employee questions using retrieved knowledge |
| Automated Ticket Creation | Creates and stores support tickets |

## Knowledge Base

The project includes sample IT documentation covering:

- VPN Troubleshooting
- Password Reset Policy
- Outlook and Email Troubleshooting
- Software Installation Policy
- Network Connectivity
- IT Security Incident Policy
- IT Support and Escalation Policy

## Example Use Cases

**Use Case 1: IT Troubleshooting**

Employee: "I cannot connect to the company VPN."

ResolveAI retrieves relevant VPN troubleshooting documentation and provides contextual guidance.

**Use Case 2: Password Support**

Employee: "How do I reset my company password?"

ResolveAI retrieves the password reset policy and explains the documented process.

**Use Case 3: Ticket Creation**

Employee: "Create a ticket for my VPN issue."

ResolveAI collects the required employee and issue details, invokes the ticket-creation workflow, and returns the generated ticket ID after successful execution.

## Setup and Configuration

1. Create an n8n instance.
2. Configure Google Drive and Google Sheets credentials.
3. Configure Google Gemini credentials.
4. Create a Pinecone index with compatible embedding dimensions.
5. Import the sanitized workflow JSON files into n8n.
6. Configure the required credentials and workflow connections.
7. Add IT knowledge documents to Google Drive.
8. Execute the knowledge ingestion workflow.
9. Activate the ticket-creation sub-workflow.
10. Test the AI helpdesk using the chat interface.

**Note:** Credentials and external service configurations must be supplied separately. Never commit API keys, access tokens, or private credentials to GitHub.

## Future Enhancements

- Human-in-the-loop ticket approval.
- Automated ticket status notifications.
- Ticket assignment based on issue category.
- Integration with Slack or Microsoft Teams.
- Ticket resolution workflows.
- Analytics dashboard for IT support operations.
- Improved retrieval evaluation and response quality monitoring.

## Learning Outcomes

Through this project, I explored:

- Agentic AI workflows
- Retrieval-Augmented Generation (RAG)
- Vector embeddings and semantic search
- Vector database integration
- LLM orchestration
- AI agents and tool calling
- Workflow automation using n8n
- API and third-party service integrations
- Automated ticket management

## Author

**Mandadapu Sowjanya**

GitHub: [@Sowjanya53295](https://github.com/Sowjanya53295)

---

*Built as a hands-on project exploring Agentic AI, RAG, and intelligent workflow automation.*
