
# RAG AI Assistant | Intelligent Knowledge Retrieval System

[English](README.md) | [العربية](README.ar.md)

An AI-powered system based on **Retrieval-Augmented Generation (RAG)**, built using **n8n**.

The project aims to build an integrated system capable of processing PDF documents, extracting information from them, storing it in a vector database, and retrieving relevant information to answer user questions based on the knowledge base content.

The system consists of two main workflows:

1. **Knowledge Ingestion Pipeline:** Automates the process of receiving, processing, and storing documents in the knowledge base.
2. **RAG AI Agent:** An intelligent assistant that retrieves information from the knowledge base and uses it to generate contextually relevant answers.

---

## 🎯 Project Objectives

- Build a RAG system using n8n to understand its components and how it works.
- Automate the ingestion of PDF files from Google Drive.
- Extract and process text from documents.
- Split text into smaller chunks (Text Chunking).
- Convert text into numerical representations using Embeddings.
- Store documents and their Embeddings in Supabase Vector Store.
- Implement Semantic Search to retrieve information based on meaning.
- Connect the Vector Store to the AI Agent as an external tool.
- Use Memory to maintain conversation context.
- Generate answers based on information retrieved from the knowledge base.
- Reduce unsupported answers through clear instructions for the AI Agent.

---

## 🏗️ System Architecture

The system consists of two interconnected workflows:

### 1. Knowledge Ingestion Pipeline

Responsible for converting PDF documents into data that can be searched semantically.

### 2. RAG AI Agent

Responsible for retrieving relevant information from the knowledge base and generating answers to user questions.

### Workflow Architecture

**Workflow 1: Knowledge Ingestion Pipeline**

```text
Google Drive
    |
Google Drive Trigger
    |
Edit Fields
    |
Download File
    |
Extract From File
    |
Default Data Loader
    |
Recursive Character Text Splitter
    |
OpenAI Embeddings
    |
Supabase Vector Store
    |
Knowledge Base
```

**Workflow 2: RAG AI Agent**

```text
User Question
    |
Chat Trigger
    |
AI Agent
    |
    |------ Google Gemini Chat Model
    |
    |------ Simple Memory
    |
    |------ Supabase Vector Store Tool
                   |
            OpenAI Embeddings
                   |
            Similarity Search
                   |
            Relevant Chunks
                   |
                AI Agent
                   |
            Generated Answer
```

---

## ⚙️ Workflow Details

### Workflow 1: Knowledge Ingestion Pipeline

This workflow processes PDF files added to a specific Google Drive folder and converts them into searchable knowledge.

**Execution Steps:**

1. **Google Drive Trigger**
   - Monitors a specific folder in Google Drive.
   - Detects file-related changes and triggers the workflow.

2. **Edit Fields**
   - Extracts and organizes the File ID.
   - Prepares the required data for downloading the file.

3. **Google Drive Download**
   - Downloads the PDF file using its File ID.
   - Provides the file in Binary format for further processing.

4. **Extract From File**
   - Extracts text from the PDF file and converts it into processable text.

5. **Default Data Loader**
   - Converts the extracted text into Document Objects.
   - Preserves the content and metadata.

6. **Recursive Character Text Splitter**
   - Splits the document into smaller text segments (Chunks).
   - Uses Overlap to maintain context continuity between chunks.

7. **OpenAI Embeddings**
   - Converts each Chunk into a numerical representation (Vector).
   - Uses the `text-embedding-3-small` model.

8. **Supabase Vector Store**
   - Stores the text, Embeddings, and Metadata.
   - Prepares the data for semantic search operations.

### Workflow 2: RAG AI Agent

This workflow allows users to interact with the knowledge base through an intelligent assistant.

**Execution Steps:**

1. **Chat Trigger**
   - Receives user messages and questions.

2. **AI Agent**
   - Understands the user's request.
   - Determines whether a search in the knowledge base is needed.
   - Selects the appropriate tool to retrieve information.

3. **Google Gemini Chat Model**
   - Understands questions.
   - Processes retrieved information.
   - Generates the final answer.

4. **Simple Memory**
   - Maintains conversation context.
   - Helps the Agent understand follow-up questions related to previous conversations.

5. **Supabase Vector Store Tool**
   - Makes the knowledge base available to the AI Agent as a search tool.
   - Retrieves the text chunks most relevant to the question.

6. **OpenAI Embeddings**
   - Converts the user's question into a Vector.
   - Uses the same Embeddings model used when storing the documents.

7. **Similarity Search**
   - Compares the question's representation with the stored Vectors.
   - Retrieves the 4 most relevant text chunks (**Top K = 4**).

8. **Response Generation**
   - Sends the retrieved information to the Agent.
   - Uses Google Gemini to generate an answer based on the question and retrieved context.

---

## 🗄️ Database Configuration

Data is stored in a table named `documents`, which includes:

| Field | Description |
|---|---|
| `id` | Record identifier |
| `content` | Text chunk content |
| `metadata` | Additional information about the content source |
| `embedding` | Numerical representation of the text |

The `match_documents` function is used to perform searches for text chunks that are most similar to the question.

**Note:** The dimensions of the Vector column must match the dimensions of the Embeddings model being used.

---

## 🧠 AI Agent Instructions (System Instructions)

Instructions were configured for the Agent to ensure it relies on the information available in the knowledge base:

- Use the `search_course_knowledge_base` tool whenever a question requires information from the knowledge base.
- Rely on retrieved information when formulating answers.
- Do not fabricate information that is not supported by the retrieved content.
- Clearly indicate when sufficient information is unavailable if the knowledge base does not contain the requested answer.

This helps reduce unsupported answers and improve the reliability of the intelligent assistant.

---

## 💡 Key Concepts

### 1. Retrieval-Augmented Generation (RAG)

An architecture that combines information retrieval and text generation, allowing a language model to use external knowledge sources when answering questions.

### 2. Document Chunking

Splitting large documents into smaller text segments to improve the accuracy of information retrieval.

### 3. Embeddings

Converting text into numerical representations that can be used to compare semantic similarity between texts.

### 4. Vector Database

A database designed to store numerical vectors and perform similarity search operations.

### 5. Semantic Search

Searching for information based on meaning and context rather than exact keyword matching.

### 6. Knowledge vs. Memory

- **Knowledge:** External information stored in the knowledge base.
- **Memory:** Conversation context and previous interactions with the user.

### 7. Retrieval vs. Generation

- **Retrieval:** Searching for and retrieving relevant information.
- **Generation:** Using the retrieved information to generate an answer.

---

## 🛠️ Technologies & Tools

| Technology | Purpose |
|---|---|
| **n8n** | Building and managing automation workflows and orchestrating AI operations. |
| **Supabase** | Data storage and vector knowledge base management. |
| **OpenAI Embeddings** | Converting text and questions into numerical representations. |
| **Google Gemini** | Understanding questions and generating answers. |
| **Google Drive** | Source of documents and files. |
| **LangChain Components** | Document processing, splitting, embedding, and retrieval. |

---

## 🧪 Testing & Validation

A set of scenarios was defined to validate the system's behavior:

| Test | Expected Behavior |
|---|---|
| Known Information | Retrieve available information and answer questions about it. |
| Semantic Search | Find information even when the question is phrased differently from the original text. |
| Unknown Information | Indicate that sufficient information is unavailable in the knowledge base. |
| Conversation Memory | Maintain conversation context when follow-up questions are asked. |

---

## 📸 Evidence

### Final Result

![Test 1](./Screenshots/Test1.png)

![Test 2](./Screenshots/Test2.png)

![Test 3](./Screenshots/Test3.png)

![Test 4](./Screenshots/Test4.png)

### Workflow

![Workflow 1](./Screenshots/workflow1.png)

![Workflow 2](./Screenshots/workflow.png)

---

## 🚀 Future Improvements

- Support additional document types beyond PDF.
- Add a mechanism for updating and deleting documents from the knowledge base.
- Use Metadata Filtering to improve retrieval accuracy.
- Experiment with different document-splitting strategies.
- Evaluate different Embeddings models.
- Add advanced techniques such as Reranking.
- Display the information sources used in generated answers.
- Integrate the system into larger AI and automation solutions.

---

## 📚 Learning Outcomes

Through implementing this project, the following concepts were applied and understood:

- Building a RAG system using n8n.
- Designing a Knowledge Ingestion Pipeline.
- Processing documents and extracting text.
- Understanding the relationship between Documents, Chunks, and Embeddings.
- Working with PostgreSQL and pgvector using Supabase.
- Implementing Semantic Similarity Search.
- Connecting a Vector Database to an AI Agent as an external tool.
- Distinguishing between Conversational Memory and External Knowledge.
- Designing an intelligent assistant that relies on external knowledge sources.
- Understanding the separation between Retrieval and Generation.
- Troubleshooting issues across different layers of a RAG system.

---

## 👩‍💻 Author

**Maha Alzenati**

[LinkedIn](https://www.linkedin.com/in/maha-alzenati-gamedev/) · [GitHub](https://github.com/mahaalzenati)
