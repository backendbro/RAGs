# RAGS Workflow – Policy-Aware AI Workflow

This repository contains the example documents and automation workflow used in the RAGS demo shown in the article.

## What This Setup Does

This system demonstrates how an AI can answer questions based on internal organizational knowledge, rather than relying on generic model responses.

The workflow uses a Google Drive trigger to monitor a designated RAGS folder containing internal policy documents. When documents are added or updated, they are processed and prepared for retrieval.

## Knowledge Source

The policy documents used in this demo are stored as JSON files inside the folder:

**RAGS Organization Policy**

These documents represent internal organizational policies and serve as the authoritative source of information for the AI.

## How the Workflow Works (High Level)

- A Google Drive trigger watches the RAGS policy folder for documents  
- Documents are processed and embedded using OpenAI embeddings  
- Embeddings are stored in Pinecone for semantic retrieval  
- When a user asks a question, the system retrieves the most relevant policy content  
- The retrieved context is passed to the AI before a response is generated  

This ensures answers are grounded in the organization’s actual policies, not assumptions.

## AI Interaction

On the left side of the workflow, an AI agent is configured to handle user questions.  
Instead of responding immediately, the agent retrieves relevant information from the policy documents and then generates an answer based on that material.

## n8n Workflow

The entire automation is orchestrated using **n8n**, which manages:

- Document ingestion  
- Embedding and storage  
- Retrieval  
- Response generation  

