### From AGENTIC RAG to Reality: Building a Medical Knowledge Assistant with Streaming, Clinical Trials & Agentic Workflows

url: https://medium.com/@dharamai2024/from-agentic-rag-to-reality-building-a-medical-knowledge-assistant-with-streaming-clinical-96d77b51ff72

## medical knowledge assistant that combines:
    Agentic RAG pipeline (multi-step reasoning)
    Streaming responses via SSE
    Clinical trial integration
    Interactive Streamlit UI with workflow navigation

## Why Agentic RAG for Healthcare?
    Healthcare queries aren’t straightforward (“What’s the latest treatment for lung cancer in elderly patients?”).
    A single retrieval won’t cut it → need multiple agents/nodes (retrieve → rank → refine → explain → enrich with trials).
    Clinical trials are dynamic; integration makes the system useful for doctors, researchers, and patients.

## System Design
Here’s the architecture at a glance:

Query → Classify → Retrieve + Refine → Rank → Clinical Trials → Summarize → Explain → Answer

    AgentState: carries query, documents, trials, summaries, explanations
    LangGraph workflow: each node does one thing (classify, refine, retrieve, summarize, explain, fetch trials)
    Streaming API: FastAPI + SSE streams partial results step by step
    Streamlit UI: split-screen for workflow vs. final outputs

## Tech Stack
    Frontend: Streamlit for real-time UI (left–right panel, progress, markdown).
    Backend: FastAPI with SSE (streaming responses).
    Workflow: LangGraph (agentic state machine with custom nodes).
    Retrieval & LLM: PubMed retriever + ClinicalTrials.gov API + LLM for classification, summarization, explanation.
    Infra: Python 3.10+, httpx/requests for async calls.

## Prepare Working environment in vscode
    create a requirements.txt with dependency modules to be installed
    create a .env file with necessary credentials
    create a virtual environment with "python -m venv venv"
    activate venv with "venv/Scripts/activate"
    install dependencies with "pip install -r requirements.txt

## Modules to be created

config.py:
    SSL Fix: Applies a workaround using certifi to handle SSL certificate verification issues in HTTPS requests.
    Google Gemini Integration: Initializes the gemini-2.0-flash model via LangChain's ChatGoogleGenerativeAI with zero temperature for deterministic responses.
    PubMedRetriever: Configures a retriever to fetch up to 10 relevant biomedical research articles from PubMed.
    Ready for Pipeline: Sets up a foundation to build a biomedical QA or RAG system using PubMed + Gemini.

prompts.py:Create Prompts

graph.py:

