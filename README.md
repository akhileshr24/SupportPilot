# SupportPilot — Agentic RAG with LangGraph

An experimental **Agentic Retrieval-Augmented Generation (RAG)** system that answers questions using a knowledge base first and falls back to web search when the retrieved evidence is insufficient.

Built with Python, LangGraph, LangChain, Groq, Pinecone, Hugging Face embeddings, and Tavily.

## Overview

SupportPilot follows a **Knowledge Base First** approach:

1. Routes the user's question.
2. Retrieves relevant chunks from the knowledge base.
3. Grades the retrieved evidence using an LLM.
4. Generates an answer from the knowledge base when the evidence is sufficient.
5. Uses Tavily web search when the knowledge base cannot answer the question.
6. Rewrites the query and retries once if web evidence is also insufficient.
7. Returns an insufficient-evidence response rather than guessing.

## Architecture

```mermaid
flowchart TD
    A([User Question]) --> B[Question Router]
    B -->|Simple message| C[Direct Answer]
    B -->|Knowledge question| D[Retrieve from Pinecone]
    D --> E[Grade KB Evidence]

    E -->|Sufficient| F[Generate from KB]
    E -->|Insufficient| G[Tavily Web Search]

    G --> H[Grade Web Evidence]
    H -->|Sufficient| I[Generate from Web]
    H -->|Insufficient and retry available| J[Rewrite Query]
    J --> D

    H -->|Retry limit reached| K[Insufficient Evidence Response]

    C --> L([Final Response])
    F --> L
    I --> L
    K --> L
```

## Tech Stack

| Component | Technology |
|---|---|
| Language | Python 3.12 |
| Agent workflow | LangGraph |
| LLM integration | LangChain |
| Language model | Groq |
| Vector database | Pinecone |
| Embeddings | `sentence-transformers/all-MiniLM-L6-v2` |
| Embedding dimensions | 384 |
| Web search | Tavily |
| Document loading | LangChain WebBaseLoader |
| Text splitting | RecursiveCharacterTextSplitter |
| Environment variables | python-dotenv |
| Notebook | Jupyter |

## RAG Workflow

### 1. Knowledge-base ingestion

- Loads the LangGraph Agentic RAG documentation page.
- Splits the document into chunks.
- Uses a chunk size of 1,000 characters with 150 characters of overlap.
- Generates 384-dimensional embeddings.
- Stores the vectors in Pinecone.

### 2. Retrieval and evidence grading

- Retrieves the top 4 relevant chunks.
- Uses an LLM to evaluate whether the retrieved evidence can answer the question.
- Generates an answer from the private knowledge base when evidence is sufficient.

### 3. Web search fallback

- Calls Tavily only when knowledge-base evidence is insufficient.
- Grades the web search results.
- Generates an answer when the web evidence is sufficient.

### 4. Query rewriting

- Rewrites the original question when web evidence is insufficient.
- Retries knowledge-base retrieval.
- Uses a retry limit of one to prevent an endless loop.
- Returns an insufficient-evidence response if the retry also fails.

## Project Structure

```text
SupportPilot/
│
├── SupportPilot.ipynb    # Complete Agentic RAG implementation
├── requirements.txt      # Python dependencies
├── .env.example          # Environment variable template
├── .gitignore            # Ignored files
└── README.md             # Project documentation
```

## Getting Started

### Prerequisites

- Python 3.12
- [uv](https://docs.astral.sh/uv/)
- VS Code with Python and Jupyter extensions
- Groq API key
- Pinecone API key
- Tavily API key

### 1. Clone the repository

```bash
git clone https://github.com/akhileshr24/SupportPilot.git
cd SupportPilot
```

### 2. Create a virtual environment

```bash
uv venv --python 3.12
```

### 3. Install dependencies

**Windows PowerShell:**

```powershell
uv pip install --python .venv\Scripts\python.exe -r requirements.txt
uv pip install --python .venv\Scripts\python.exe ipykernel
```

### 4. Configure the Jupyter kernel

```powershell
.venv\Scripts\python.exe -m ipykernel install --user --name supportpilot --display-name "Python (SupportPilot)"
```

Open `SupportPilot.ipynb` in VS Code and select **Python (SupportPilot)** as the notebook kernel.

### 5. Configure API keys

Create a local `.env` file using `.env.example` as a reference.

```env
GROQ_API_KEY=your_groq_api_key
TAVILY_API_KEY=your_tavily_api_key
PINECONE_API_KEY=your_pinecone_api_key
```

The notebook also prompts for missing API keys securely if they are not available in the environment.

**Important:** Never commit your real `.env` file or API keys to GitHub.

### 6. Run the notebook

Execute the notebook cells from top to bottom:

```text
SupportPilot.ipynb
```

The notebook loads the demo knowledge source, creates embeddings, connects to Pinecone, initializes the LLM and search tool, builds the LangGraph workflow, and runs example questions.

## Pinecone Configuration

The current notebook uses:

| Setting | Value |
|---|---|
| Index name | `industry-agentic-rag-kb` |
| Namespace | `langgraph-agentic-rag` |
| Embedding model | `sentence-transformers/all-MiniLM-L6-v2` |
| Vector dimension | `384` |
| Similarity metric | `cosine` |
| Retrieval top K | `4` |

The Pinecone index is created if it does not already exist.

## Example Questions

Try these questions in the notebook:

**Knowledge-base retrieval**

```text
What happens if retrieved documents are not relevant in Agentic RAG?
```

**Web search fallback**

```text
What is Tavily Search and why is it useful for AI agents?
```

**Direct response**

```text
Hello, how are you?
```

**External information**

```text
What is the current LangChain Tavily package used for Python web search integration?
```

## Current Scope and Limitations

This repository is a learning prototype focused on understanding Agentic RAG and LangGraph workflows.

- The demo knowledge base uses a LangGraph documentation webpage.
- It is not yet a multi-department enterprise knowledge base.
- It does not include a frontend or standalone FastAPI backend.
- It does not include authentication or user management.
- Retrieval sanity checks are included, but a comprehensive RAG evaluation framework is not yet implemented.
- The notebook's Groq model and Pinecone index settings are defined in its code and may need adjustment for your accounts.

## Future Improvements

- Support PDF document ingestion.
- Add multiple knowledge-base namespaces.
- Implement hybrid retrieval using dense search and BM25.
- Add reranking with a cross-encoder.
- Build a FastAPI backend.
- Add a React frontend.
- Implement RAG evaluation and monitoring.
- Add authentication and department-level access control.

## Author

**Akhilesh R**

- GitHub: [@akhileshr24](https://github.com/akhileshr24)
- Project: [SupportPilot](https://github.com/akhileshr24/SupportPilot)

---

If you find this project useful, consider giving the repository a ⭐ on GitHub.
