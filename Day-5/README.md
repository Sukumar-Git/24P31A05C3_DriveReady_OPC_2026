# Day 5 – Memory and RAG

## AI Agents Workshop – DriveReady OPC 2026

## Overview

Day 5 focuses on implementing conversation memory and Retrieval-Augmented Generation (RAG) in AI agents. The existing AI agent from Day 4 is enhanced to remember customer conversations, retrieve relevant business knowledge and generate context-based responses.

## Topics Covered

- Conversation Memory
- Customer Memory
- Thread IDs
- LangGraph InMemorySaver
- Text Chunking
- Vector Embeddings
- Semantic Similarity Search
- ChromaDB
- FAISS Vector Database
- Retrieval-Augmented Generation (RAG)
- Hallucination Prevention
- Automated Agent Testing

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Google Colab | Development environment |
| Groq API | Large Language Model integration |
| GPT-OSS 20B | AI model |
| LangChain | AI agent development |
| LangGraph | Conversation memory |
| ChromaDB | Business knowledge storage |
| FAISS | Vector similarity search |
| Sentence Transformers | Text embeddings |
| PyMuPDF | PDF text extraction |
| Pydantic | Data validation |
| Google Sheets | Customer order storage |

## Project 1 – Sweet Crumbs Home Bakery AI Agent

The bakery AI agent is enhanced with conversation memory and a searchable FAQ knowledge base.

### Features

- Remembers customer conversations.
- Maintains separate customer threads.
- Retrieves bakery policies using ChromaDB.
- Answers questions about delivery, payments, cancellations and discounts.
- Calculates product prices using tools.
- Records validated customer orders in Google Sheets.
- Handles unavailable information without inventing answers.

## Project 2 – Stationery Shop AI Agent

A customized AI agent designed to answer customer questions using a knowledge base containing 20 stationery shop business facts.

### Business Catalogue

| Product | Price |
|---|---:|
| Notebook | ₹50 |
| Pen | ₹10 |
| Pencil | ₹5 |

### Agent Tools

| Tool | Function |
|---|---|
| `stationery_price` | Calculates total product prices |
| `check_item` | Checks catalogue listings |
| `is_open` | Checks shop opening hours |
| `log_stationery_order` | Validates and saves customer orders |
| `search_stationery` | Retrieves relevant business policies |

### Features

- Conversation memory using InMemorySaver.
- Independent customer conversations using thread IDs.
- ChromaDB knowledge base containing 20 business facts.
- Semantic search and relevant information retrieval.
- Structured order validation using Pydantic.
- Google Sheets integration.
- Handling unknown customer questions.
- Automated testing using tests.csv.

## Project 3 – The Little Lantern PDF RAG Chatbot

A document-based question-answering chatbot that retrieves information from `The_Little_Lantern.pdf` using FAISS and generates context-based answers using the Groq API.

### Implementation Steps

1. Upload the PDF document.
2. Extract text using PyMuPDF.
3. Split extracted text into smaller chunks.
4. Generate embeddings using the all-MiniLM-L6-v2 model.
5. Store embeddings in the FAISS vector database.
6. Convert the customer question into an embedding.
7. Retrieve relevant document chunks.
8. Send the retrieved context to the language model.
9. Generate answers based on the PDF content.

### Sample Questions

- Who is the main character of the story?
- Who lived with Arjun?
- Why did his grandmother light a lantern?
- What happened during the stormy night?
- How did Arjun help the traveler?
- What is the moral of the story?

The chatbot is instructed to acknowledge when requested information is unavailable in the document.

## RAG Architecture

```text
Knowledge Documents
        |
        v
Text Extraction
        |
        v
Text Chunking
        |
        v
Embedding Generation
        |
        v
Vector Database
        |
        v
Semantic Search
        |
        v
Relevant Context Retrieval
        |
        v
Large Language Model
        |
        v
Final Response
```

## Installation

```bash
pip install langchain langchain-groq langgraph chromadb gspread pydantic pymupdf sentence-transformers faiss-cpu groq numpy
```

## How to Run

1. Open the notebook in Google Colab.
2. Install the required dependencies.
3. Configure GROQ_API_KEY using Colab Secrets.
4. Load the business knowledge base or PDF document.
5. Create the vector database.
6. Configure the AI agent and retrieval functions.
7. Test customer questions.
8. Run automated tests and verify the results.

## Testing and Evaluation

The tests.csv file contains test cases covering:

- Product pricing
- Opening hours
- Payment methods
- Return policies
- Delivery policies
- Invalid quantities
- Unavailable products
- Unknown information

The agent is also tested for conversation memory and customer thread isolation.

**Target pass percentage:** 80% or above.

**Actual pass percentage:** To be recorded after executing the tests.

## Project Structure

```text
Day-5/
├── task.py
├── README.md
├── tests.csv
├── business_facts.txt
├── little_lantern_rag.ipynb
└── The_Little_Lantern.pdf
```

## Learning Outcomes

- Understand different types of AI agent memory.
- Implement conversation memory using LangGraph.
- Maintain independent customer conversations.
- Generate vector embeddings from text.
- Store and retrieve information using ChromaDB and FAISS.
- Develop document-based RAG applications.
- Reduce hallucinations through knowledge-grounded responses.
- Evaluate AI agent performance using automated tests.

## Security

API keys are securely accessed using Google Colab Secrets. Sensitive credentials must not be uploaded to GitHub.

## Conclusion

Day 5 demonstrates how AI agents can combine conversation memory, external knowledge, semantic search and business tools to provide more accurate and context-aware responses. These concepts establish a foundation for developing multi-agent systems and advanced business automation workflows.

---

**Workshop:** DriveReady OPC 2026 – AI Agents Workshop

**Day:** 5

**Level:** Level 2 – Single Agent

**Platform:** Google Colab

**Topic:** Memory and Retrieval-Augmented Generation (RAG)
