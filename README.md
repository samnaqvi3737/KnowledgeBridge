# QA-with-RAG: KnowledgeBridge

[![Python](https://img.shields.io/badge/Python-3.10%2B-blue)](https://www.python.org/)
[![Docker](https://img.shields.io/badge/Docker-Supported-blue)](https://www.docker.com/)
[![Streamlit](https://img.shields.io/badge/UI-Streamlit-FF4B4B)](https://streamlit.io/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

**QA-with-RAG** is an open-source, containerized framework designed for privacy-focused document interrogation. Leveraging **Retrieval-Augmented Generation (RAG)**, the application allows users to extract precise insights from local PDF documents using state-of-the-art Small Language Models (SLMs).

---

## 🔍 Overview

Traditional LLMs often hallucinate or lack access to your specific private data. This tool bridges that gap by:
1.  **Indexing:** Converting your PDF documents into searchable vector embeddings.
2.  **Retrieval:** Finding the exact context needed to answer a specific query.
3.  **Generation:** Using localized SLMs to synthesize an answer based *only* on the retrieved data.

### Key Features
- **Local & Private:** Designed to run in containers; your data stays on your machine.
- **Model Choice:** Switch between Google's Gemma2 and Microsoft's Phi-3 Mini.
- **Adjustable Precision:** Fine-tune the number of context chunks retrieved for complex queries.
- **Plug-and-Play:** Fully orchestrated with Docker for one-command deployment.

---

## 🛠️ Tech Stack

| Component | Technology |
| :--- | :--- |
| **Orchestration** | Docker, Docker Compose |
| **Frontend** | Streamlit |
| **Language Models** | Google Gemma2 (2B), Microsoft Phi 3 Mini (3.8B) |
| **Embeddings** | HuggingFace `all-MiniLM-L6-v2` |
| **Vector Store** | Meta Faiss (Facebook AI Similarity Search) |
| **Environment** | Poetry (Dependency Management) |

---

## 🚀 Getting Started

### Prerequisites
- [Docker & Docker Compose](https://www.docker.com/get-started)
- [Poetry](https://python-poetry.org/docs/#installing-with-pipx) (for local development)

### Installation & Deployment

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/your-username/qa-with-rag.git
    cd qa-with-rag
    ```

2.  **Initialize the environment:**
    ```bash
    poetry install
    ```

3.  **Launch the application:**
    ```bash
    docker compose up
    ```
    > **Note:** The initial launch may take several minutes as the system pulls the necessary Docker images and downloads the embedding models.

4.  **Access the UI:**
    Open your browser and navigate to: `http://localhost:8501`

---

## 📖 Usage Guide

Follow these steps to start chatting with your data:

1.  **Ingest Documents:** Select the directory containing your PDF files via the sidebar.
2.  **Configure Parameters:** 
    *   **Model Selection:** Choose between `Gemma2-2B` or `Phi-3-Mini`.
    *   **Chunk Sensitivity:** Adjust the retrieval count. Higher numbers provide more context but require more compute.
3.  **Query:** Type your question in the chat interface.
4.  **Analyze:** Review the generated answer along with the source citations retrieved from your documents.

---

## 🖼️ Preview

<div align="center">
  <img width="90%" height="auto" alt="QA-with-RAG Interface Preview" src="https://github.com/user-attachments/assets/d3010bd6-bc6e-46e7-85cb-8fe090441c38" style="border-radius: 10px; box-shadow: 0 4px 8px rgba(0,0,0,0.1);" />
</div>

---

## 🤝 Contributing

Contributions are welcome! Whether it's adding new models, improving retrieval logic, or refining the UI, please feel free to:
1. Fork the Project
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3. Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the Branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📄 License

Distributed under the MIT License. See `LICENSE` for more information.
