⚡ RAG PipelineA lightweight, modular Retrieval-Augmented Generation (RAG) pipeline that lets you chat with your own documents using grounded, source-cited LLM responses.✨ HighlightsDocument Ingestion — Load and chunk PDFs, Markdown, or text files with smart overlap.Semantic Search — Convert text to vector embeddings for fast top-$k$ retrieval.Grounded Answers — Minimize hallucinations with strict context-only prompting and source references.Modular Setup — Swap out LLMs, embedding models, or vector stores effortlessly.🏗 How It Worksflowchart LR
    A[Documents] --> B[Chunk & Embed] --> C[(Vector DB)]
    D[User Query] --> E[Similarity Search]
    C --> E --> F[LLM] --> G[Grounded Answer]
🚀 Quick Start# 1. Clone the repo
git clone https://github.com/Maitri1403/RAG-pipeline.git
cd RAG-pipeline

# 2. Install dependencies
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt

# 3. Set your API key
cp .env.example .env  # Add OPENAI_API_KEY or your preferred provider key
Run# Index your documents
python src/ingest.py --source ./data

# Ask a question
python app.py --query "Summarize the key points."
📂 StructureRAG-pipeline/
├── data/               # Your source documents
├── src/                # Ingestion, retrieval & generation logic
├── app.py              # CLI / App entrypoint
└── requirements.txt    # Dependencies
🛠 Built WithPython • LangChain / LlamaIndex • FAISS / ChromaDB • OpenAI / Gemini / Ollama (edit to match your stack)📄 LicenseMIT License — see LICENSE for details.
