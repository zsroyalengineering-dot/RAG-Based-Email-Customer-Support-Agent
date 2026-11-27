# RAG-Based Email Customer Support Agent

## 1. Project Overview

The **RAG-Based Email Customer Support Agent** is an AI-powered customer
support automation workflow built with **n8n**.

The system receives customer emails through Gmail, extracts and cleans
the email information, retrieves relevant company information from a
**Supabase Vector Database** using Retrieval-Augmented Generation (RAG),
and generates a professional response using an AI Agent.

The workflow uses a confidence and risk check to decide whether the
response can be sent automatically or requires human approval through
Slack.

### Main Objectives

-   Automatically process incoming customer emails.
-   Retrieve relevant information from company documentation.
-   Generate context-aware customer support responses.
-   Reduce unsupported or invented information.
-   Automatically reply to high-confidence, low-risk emails.
-   Send uncertain or sensitive cases for human approval.
-   Mark processed emails as read.

------------------------------------------------------------------------

## 2. System Workflow

The workflow contains two major sections:

### A. Knowledge Base Ingestion

``` text
Manual Trigger
      ↓
Google Drive - Document Loader
      ↓
Default Data Loader
      ↓
Mistral Embeddings
      ↓
Supabase Vector Database
```

A company PDF document is downloaded from Google Drive, processed by the
data loader, converted into vector embeddings, and stored in the
Supabase Vector Database.

### B. Customer Email Processing

``` text
Gmail Trigger
      ↓
Extract & Clean Email
      ↓
RAG Support Agent
      ↓
Company Knowledge Base
      ↓
Structured Output
      ↓
High Confidence & Low Risk?
       ↙              ↘
     YES               NO
      ↓                 ↓
Send Reply (Auto)   Request Human Approval
      ↓                 ↓
Mark as Read       Approved?
                   ↙       ↘
                 YES        NO
                  ↓          ↓
          Send Reply      Stop / Do Not Send
          Human Approval
                  ↓
          Mark as Read
```

------------------------------------------------------------------------

## 3. Tool & Platform Selection

  -----------------------------------------------------------------------
  Tool / Platform                     Purpose
  ----------------------------------- -----------------------------------
  **n8n**                             Main workflow automation and
                                      orchestration platform

  **Google Drive**                    Stores the company PDF/document
                                      used as the knowledge source

  **Default Data Loader**             Loads and prepares document content

  **Mistral Embeddings**              Converts document content into
                                      vector embeddings

  **Supabase Vector Database**        Stores embeddings and retrieves
                                      relevant knowledge

  **Gmail Trigger**                   Detects incoming customer emails

  **AI Agent**                        Understands customer questions and
                                      generates responses

  **Groq Chat Model**                 Provides the language model used by
                                      the AI Agent

  **Slack**                           Provides human approval for
                                      low-confidence or sensitive cases

  **Gmail**                           Sends the final response to the
                                      customer

  **Structured Output Parser**        Ensures the AI response follows a
                                      defined JSON structure
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 4. Email Processing Explanation

The email-processing branch starts with the **Customer Email** Gmail
Trigger.

When a new unread customer email arrives, the workflow receives the
email and sends it to **Extract & Clean Email**.

This node extracts the important information:

-   Message ID
-   Customer email address
-   Email subject
-   Email body

The cleaned information is then passed to the **RAG Support Agent**.

The agent analyzes the customer's question and determines what
information is needed to create an appropriate response.

### Email Processing Flow

``` text
Customer Email
      ↓
Gmail Trigger
      ↓
Extract & Clean Email
      ↓
RAG Support Agent
```

------------------------------------------------------------------------

## 5. Information Retrieval (RAG) Process

RAG stands for **Retrieval-Augmented Generation**.

Instead of depending only on the AI model's built-in knowledge, the
system first retrieves relevant information from the company's knowledge
base and uses that information as context for generating the response.

### Knowledge Base Creation

The company document is stored in Google Drive.

The workflow downloads the document and processes it using the Data
Loader.

The document content is then converted into vector embeddings using
**Mistral Embeddings**.

These embeddings are stored in the **Supabase Vector Database**.

``` text
Company PDF
    ↓
Data Loader
    ↓
Mistral Embeddings
    ↓
Supabase Vector Database
```

### Knowledge Retrieval

When a customer asks a question, the **Company Knowledge Base** tool
searches the vector database for relevant information.

The retrieved context is provided to the RAG Support Agent.

``` text
Customer Question
       ↓
Company Knowledge Base
       ↓
Supabase Vector Search
       ↓
Relevant Context
       ↓
RAG Support Agent
```

This approach helps the agent generate responses based on the available
company documentation.

------------------------------------------------------------------------

## 6. Response Generation & Delivery Process

The **RAG Support Agent** combines:

1.  Customer email information
2.  Retrieved knowledge-base context
3.  Support instructions
4.  The selected language model

The agent then generates a structured response.

### Example Structured Output

``` json
{
  "reply": "Thank you for contacting us. We are happy to assist you...",
  "category": "technical_support",
  "confidence": 0.92,
  "needs_human": false,
  "reasoning": "The available company documentation clearly supports the response."
}
```

### Important Fields

-   **reply** --- The response that will be sent to the customer.
-   **category** --- The type of customer request.
-   **confidence** --- The AI's confidence level.
-   **needs_human** --- Indicates whether human review is required.
-   **reasoning** --- Explains the response decision.

### Confidence & Risk Decision

The workflow checks:

``` text
confidence >= 0.8
AND
needs_human = false
```

### High Confidence / Low Risk

If both conditions are satisfied:

``` text
RAG Support Agent
       ↓
High Confidence & Low Risk?
       ↓ YES
Send Reply (Auto)
       ↓
Mark as Read (Auto)
```

The response is automatically sent through Gmail.

### Low Confidence / High Risk

If the conditions are not satisfied:

``` text
High Confidence & Low Risk?
       ↓ NO
Request Human Approval
       ↓
Approved?
```

The proposed response is sent to Slack for human review.

If approved:

``` text
Approved?
    ↓ YES
Send Reply Human Approval
    ↓
Mark as Read Human Approval
```

If rejected, the response should not be sent to the customer.

------------------------------------------------------------------------

## 7. Real-World Use Cases

### Use Case 1: Technical Customer Support

A customer can send a question about a technical procedure or device
configuration.

The RAG agent searches the available technical documentation and creates
a response using the retrieved information.

### Use Case 2: Company Service Information

Customers can ask questions about company services, procedures, or other
information contained in the company's knowledge base.

The AI retrieves the relevant information and generates a professional
email response.

### Use Case 3: Customer Complaints and Sensitive Requests

When a customer sends a complicated, uncertain, or sensitive request,
the workflow can route the AI-generated draft to a human reviewer
through Slack.

The human can approve the response before it is sent.

### Additional Possible Use Cases

-   FAQ automation
-   Technical troubleshooting
-   Product/service information
-   Internal support documentation
-   Customer inquiry classification
-   Email response automation

------------------------------------------------------------------------

## 8. Challenges & Limitations

### 1. Knowledge Base Quality

The AI response depends on the quality and completeness of the documents
stored in the knowledge base.

If the required information is not present, the system may not be able
to provide a complete answer.

### 2. Retrieval Accuracy

The vector search may not always retrieve the exact information required
for a particular customer question.

Good document preparation, meaningful chunking, and suitable retrieval
settings are therefore important.

### 3. Duplicate Document Ingestion

The knowledge-base ingestion workflow uses a manual trigger. If the same
document is repeatedly inserted into the vector database, duplicate
records may be created.

For production use, document IDs, versioning, or duplicate detection
should be considered.

### 4. AI Model Limitations

An AI model may misunderstand ambiguous customer questions or generate
an unsuitable draft.

The confidence threshold and human approval process provide an
additional safety layer.

### 5. Human Review Dependency

Some requests require human intervention. Therefore, the system does not
completely eliminate the need for customer-support staff.

------------------------------------------------------------------------

## 9. Workflow Architecture Diagram

``` text
                         KNOWLEDGE BASE
                              │
                              ▼
                       Google Drive PDF
                              │
                              ▼
                       Document Loader
                              │
                              ▼
                       Data Processing
                              │
                              ▼
                      Mistral Embeddings
                              │
                              ▼
                    Supabase Vector DB
                              │
                              │
                              ▼
CUSTOMER EMAIL ───────► Gmail Trigger
                              │
                              ▼
                     Extract & Clean Email
                              │
                              ▼
                       RAG Support Agent
                         /           \
                        /             \
                       ▼               ▼
               Support Model    Company Knowledge Base
                        \             /
                         \           /
                          ▼         ▼
                       Structured Output
                              │
                              ▼
                  High Confidence & Low Risk?
                         /             \
                       YES              NO
                        │                │
                        ▼                ▼
                 Send Reply Auto   Human Approval
                        │                │
                        ▼                ▼
                 Mark as Read       Approved?
                                    /       \
                                  YES         NO
                                   │           │
                                   ▼           ▼
                            Send Reply      Do Not Send
                            Human Approval
                                   │
                                   ▼
                            Mark as Read
```

------------------------------------------------------------------------

## 10. Bonus Task (Optional)

Possible bonus improvements include:

-   Adding more company documents to the knowledge base.
-   Adding document version control.
-   Adding duplicate-document detection.
-   Adding customer/order information from a CRM or database.
-   Adding customer sentiment analysis.
-   Adding automatic email categorization.
-   Adding support-ticket creation.
-   Adding response analytics and reporting.
-   Adding conversation memory.
-   Adding automatic escalation based on business rules.

------------------------------------------------------------------------

## 11. Execution Video

The execution video should demonstrate the complete working workflow.

The recommended demonstration sequence is:

``` text
1. Show the n8n workflow
2. Show the knowledge-base document
3. Execute the document ingestion workflow
4. Show the incoming customer email
5. Trigger the email-processing workflow
6. Show Extract & Clean Email
7. Show the RAG Support Agent
8. Show knowledge retrieval
9. Show the structured AI response
10. Show the confidence/risk decision
11. Demonstrate automatic reply for a high-confidence case
12. Demonstrate human approval for a low-confidence/sensitive case
13. Show the final Gmail response
14. Show that the processed email is marked as read
```

------------------------------------------------------------------------

## 12. Expected Result

The completed system provides an automated RAG-based customer-support
pipeline:

``` text
Receive
   ↓
Understand
   ↓
Retrieve
   ↓
Generate
   ↓
Evaluate
   ↓
Auto Reply OR Human Approval
   ↓
Send Response
   ↓
Mark as Read
```

The workflow combines **n8n automation, RAG, vector search, AI-powered
response generation, Gmail, and human-in-the-loop approval** to automate
customer email support while maintaining a review process for uncertain
or sensitive cases.

------------------------------------------------------------------------

## 13. Conclusion

The RAG-Based Email Customer Support Agent demonstrates how AI and
workflow automation can be combined to process customer emails
efficiently.

The system retrieves relevant information from a company knowledge base
before generating responses. High-confidence and low-risk requests can
be handled automatically, while other requests can be reviewed by a
human before delivery.

This architecture provides a practical foundation for building an
AI-assisted customer support system that can be expanded with additional
documents, databases, CRM systems, ticketing platforms, and analytics.
