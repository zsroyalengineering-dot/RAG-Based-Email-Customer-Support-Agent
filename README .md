# RAG-Based Email Customer Support Agent (n8n)

An n8n workflow that reads incoming customer emails from Gmail, answers them with an AI agent grounded in your own company documents (RAG), and either **sends the reply automatically** or **routes it to a human on Slack for approval**, depending on how confident and how risky the answer is.

---

## Table of Contents

1. [What It Does](#what-it-does)
2. [Architecture](#architecture)
3. [Tech Stack](#tech-stack)
4. [Workflow Breakdown](#workflow-breakdown)
5. [Setup Guide](#setup-guide)
6. [How to Use](#how-to-use)
7. [Testing Checklist](#testing-checklist)
8. [Known Limitations and Improvements](#known-limitations-and-improvements)
9. [Troubleshooting](#troubleshooting)

---

## What It Does

- Ingests company knowledge (FAQs, policies, product docs) from **Google Drive** into a **vector database**.
- Watches a Gmail inbox for new customer emails.
- Cleans the email, then lets a **RAG Support Agent** search the knowledge base and draft a reply.
- Returns a **structured output** (reply plus confidence and risk signals) so the workflow can make a routing decision.
- **High confidence and low risk** : reply is sent automatically and the email is marked as read.
- **Low confidence or high risk** : a **Slack** approval request is sent. Only after a human approves does the reply go out.

---

## Architecture

The workflow has two independent flows on one canvas.

### Flow A: Knowledge Ingestion (manual)

```
Manual Trigger -> Google Drive (download file) -> Vector Database (insert)
                                                   |-- Embeddings Mistral Cloud
                                                   '-- Default Data Loader
```

### Flow B: Email Support (automatic)

```mermaid
flowchart LR
    A[Customer Email<br/>Gmail Trigger] --> B[Extract & Clean Email]
    B --> C[RAG Support Agent]
    C --> D{High Confidence<br/>& Low Risk?}
    D -- true --> E[Send Reply - Auto]
    E --> F[Mark as Read - Auto]
    D -- false --> G[Request Human Approval<br/>Slack send-and-wait]
    G --> H{Approved?}
    H -- true --> I[Send Reply - Human Approval]
    I --> J[Mark as Read - Human Approval]
    H -- false --> K((No action))

    M[Support Model] -.-> C
    N[Company Knowledge Base<br/>Vector Store Tool] -.-> C
    O[Reply Schema<br/>Output Parser] -.-> C
```

---

## Tech Stack

| Component | Purpose |
|---|---|
| **n8n** | Workflow orchestration |
| **Gmail** (Trigger, Reply, Mark as Read) | Receive customers' emails and send replies |
| **Google Drive** | Source of the knowledge documents |
| **Vector database** (Supabase vector store) | Stores document embeddings for retrieval |
| **Mistral Cloud Embeddings** | Converts documents and queries into vectors |
| **AI Agent + Chat Model ("Support Model")** | Reasons over retrieved context and drafts the reply |
| **Structured Output Parser ("Reply Schema")** | Forces the agent to return machine-readable JSON |
| **Slack** (Send and Wait for Response) | Human-in-the-loop approval |

> The vector database provider is identified from the node icon. If you use a different store (Pinecone, Qdrant, etc.), swap the node and credentials accordingly. Keep the same embedding model for ingestion and retrieval.

---

## Workflow Breakdown

### Flow A: Knowledge Ingestion

| Node | Type | Role |
|---|---|---|
| **When clicking 'Execute workflow'** | Manual Trigger | Starts ingestion on demand |
| **Document Loader** | Google Drive (Download File) | Pulls the knowledge file(s) from Drive |
| **Default Data Loader** | Document Data Loader | Splits file content into documents/chunks |
| **Embeddings Mistral Cloud** | Embeddings | Creates the vectors |
| **Vector Database** | Vector Store (Insert) | Saves vectors and metadata |

### Flow B: Email Support

| Node | Type | Role |
|---|---|---|
| **Customer Email** | Gmail Trigger | Fires on each new incoming email |
| **Extract & Clean Email** | Edit Fields (Set) | Extracts sender, subject, body, message ID and thread ID, and strips quoted text/signatures/noise |
| **RAG Support Agent** | AI Agent | Searches the knowledge base and writes the reply |
| **Support Model** | Chat Model | The LLM powering the agent |
| **Company Knowledge Base** | Vector Store Tool | Lets the agent retrieve relevant chunks (uses the same embeddings as ingestion) |
| **Reply Schema** | Structured Output Parser | Defines the agent's JSON output |
| **High Confidence & Low Risk?** | IF | Decides auto-send vs. human review |
| **Send Reply (Auto)** | Gmail (Reply) | Sends the reply automatically |
| **Mark as Read (Auto)** | Gmail (Mark as Read) | Closes out auto-handled emails |
| **Request Human Approval** | Slack (Send and Wait) | Posts the draft to Slack and pauses until a human responds |
| **Approved?** | IF | Checks the human's decision |
| **Send Reply Human Approval** | Gmail (Reply) | Sends the approved reply |
| **Mark as Read Human Approval** | Gmail (Mark as Read) | Closes out human-approved emails |

### Expected output of the Reply Schema

The routing IF node needs more than just text. Your schema should include at least:

```json
{
  "reply": "Draft email body for the customer",
  "confidence": 0.0,
  "risk": "low | medium | high",
  "reason": "Short explanation / which source was used"
}
```

Adjust field names to match what the `High Confidence & Low Risk?` condition actually reads (for example `confidence >= 0.8` AND `risk == "low"`).

---

## Setup Guide

### 1. Prerequisites

- An n8n instance (cloud or self-hosted)
- Gmail account (OAuth2)
- Google Drive access (OAuth2)
- Mistral API key
- Vector database project (Supabase or equivalent)
- LLM API key for the "Support Model"
- Slack workspace + app with permission to post to the approval channel/user

### 2. Create the credentials in n8n

| Credential | Used by |
|---|---|
| Gmail OAuth2 | Customer Email, Send Reply (x2), Mark as Read (x2) |
| Google Drive OAuth2 | Document Loader |
| Mistral Cloud API | Embeddings Mistral Cloud (both the ingestion and the tool nodes) |
| Vector DB (e.g. Supabase) | Vector Database, Company Knowledge Base |
| Chat model API | Support Model |
| Slack OAuth2 / API | Request Human Approval |

### 3. Prepare the vector database (Supabase example)

Mistral's embedding model produces 1024-dimension vectors. Use the same dimension in your table.

```sql
create extension if not exists vector;

create table documents (
  id bigserial primary key,
  content text,
  metadata jsonb,
  embedding vector(1024)
);

create function match_documents (
  query_embedding vector(1024),
  match_count int default null,
  filter jsonb default '{}'
) returns table (id bigint, content text, metadata jsonb, similarity float)
language plpgsql as $$
#variable_conflict use_column
begin
  return query
  select id, content, metadata,
         1 - (documents.embedding <=> query_embedding) as similarity
  from documents
  where metadata @> filter
  order by documents.embedding <=> query_embedding
  limit match_count;
end;
$$;
```

### 4. Import and configure the workflow

1. Import the workflow JSON into n8n.
2. Open every node with a warning icon and attach the matching credential.
3. **Document Loader**: select the Drive file (or folder) holding your knowledge base.
4. **Vector Database** and **Company Knowledge Base**: point both to the same table and query function.
5. **Embeddings Mistral Cloud**: make sure both the ingestion and retrieval sides use the same model.
6. **Request Human Approval**: choose the Slack channel or user, and set the approval type (approve/disapprove).
7. **Gmail Trigger**: set the polling interval and (optionally) a label or filter such as `INBOX`, `is:unread`, so only support emails are processed.

### 5. Ingest the knowledge base

Click **Execute workflow** on the manual trigger once. Confirm rows appear in your vector table.

### 6. Activate

Toggle the workflow to **Active** so the Gmail Trigger runs continuously.

---

## How to Use

1. Add or update documents in Google Drive, then re-run the ingestion flow.
2. Customers email your support address.
3. For confident, low-risk questions, the customer gets a reply within one polling cycle with no human involvement.
4. For everything else, a Slack message arrives with the draft. Approve to send it.

---

## Testing Checklist

| Test | Expected result |
|---|---|
| Question clearly answered in the docs | Auto-reply sent, email marked read |
| Question not covered by the docs | Routed to Slack, agent does not invent facts |
| Refund / legal / complaint / angry customer | Routed to Slack (high risk) |
| Approve in Slack | Reply sent, email marked read |
| Reject in Slack | Nothing is sent (see limitations) |
| Email with long quoted thread / signature | Cleaned correctly by Extract & Clean Email |
| Empty or attachment-only email | Handled gracefully, no crash |
| Non-English email | Reply in customer's language, or routed to human |

---

## Known Limitations and Improvements

These are the weak points in the current design. Fix them before putting this in front of real customers.

1. **Rejected drafts go nowhere.** The `false` output of **Approved?** is not connected. If a human rejects a reply, the email stays unread and nobody is told. Add a branch that marks it for manual handling (label it, notify a channel, or let a human write the reply).
2. **No memory on the agent.** Each email is handled in isolation, so a follow-up in the same thread loses context. Add thread-based memory (keyed on the Gmail thread ID) or pass the thread history to the agent.
3. **Self-reported confidence is weak.** An LLM saying "0.95" is not a calibrated probability. Strengthen the gate with objective checks: minimum retrieval similarity score, a keyword/topic blocklist (refunds, legal, payments, security), and a rule that the answer must be supported by a retrieved source.
4. **No error handling.** If Gmail, the vector store, or the LLM fails, the email is silently dropped. Add an Error Workflow that alerts you.
5. **Re-running ingestion can create duplicates.** The manual flow inserts again each time. Clear or upsert by document ID before re-ingesting.
6. **No loop protection.** Auto-replies, newsletters, and `no-reply` senders can trigger replies or reply loops. Filter them out right after the Gmail Trigger.
7. **Single-file ingestion.** The Drive node downloads a single file. For a real knowledge base, loop over a folder and add a scheduled re-sync.
8. **No audit log.** Log every email, retrieved sources, draft, decision, and who approved it (Google Sheets or a database) for quality review and accountability.

---

## Troubleshooting

| Problem | Likely cause / fix |
|---|---|
| Agent answers with generic or made-up info | Knowledge base is empty or the retrieval tool is misconfigured. Check the vector table and the match function. |
| "Dimension mismatch" error | Table vector size does not match the embedding model (use 1024 for Mistral embeddings). |
| Gmail Trigger never fires | Credential/scope issue, workflow not active, or the filter is too strict. |
| Every email goes to Slack | Threshold too strict, or the Reply Schema field names don't match the IF condition. |
| Every email is auto-sent | IF condition too loose, or the risk field is always "low". Tighten the prompt and the rules. |
| Slack approval never resumes | Check the Slack app permissions and the n8n webhook/base URL setting. |
| Output parser error | Model not returning valid JSON. Simplify the schema or use a stronger model. |

---

## License

Provided for internal automation and portfolio use. Adapt as needed.
