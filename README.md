# 🕸️ Simple GraphRAG with Neo4j & LangChain

A proof-of-concept implementation of **Graph Retrieval-Augmented Generation (GraphRAG)**. Unlike traditional Vector RAG, this system builds a Knowledge Graph to understand **relationships** between entities for more accurate, grounded answers.

![Graph Visualization](graph_screenshot.png)

## 🚀 Features
* **Knowledge Graph Construction:** Extracts entities and relationships from unstructured text using LLMs.
* **Graph Storage:** Stores structured data in **Neo4j**.
* **Graph Retrieval:** Uses Cypher queries to fetch relevant subgraphs for reasoning.
* **Tech Stack:** Python, LangChain, Neo4j, OpenAI GPT-4o.

## 🛠️ Prerequisites
* **Python 3.10+**
* **Neo4j Desktop** (Must be installed and running locally)

## 📦 Installation

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/oyelurker/GraphRAG-Neo4j-LangChain.git
    cd GraphRAG-Neo4j-LangChain
    ```

2.  **Install dependencies:**
    ```bash
    pip install -r requirements.txt
    ```

3.  **Configure Environment:**
    Create a `.env` file in the root directory:
    ```env
    # Neo4j Local Configuration
    NEO4J_URI=neo4j://127.0.0.1:7687
    NEO4J_USERNAME=neo4j
    NEO4J_PASSWORD=your_password_here

    # OpenAI API Key
    OPENAI_API_KEY=sk-proj-....
    ```

4.  **Run the GraphRAG Pipeline:**
    ```bash
    python graphrag.py
    ```

## 🧠 How It Works
1.  **Ingestion:** The system reads raw text documents.
2.  **Extraction:** An LLM identifies entities (Nodes) and relationships (Edges).
3.  **Storage:** Data is merged into the Neo4j Graph Database.
4.  **Retrieval:** When a question is asked, the system queries the graph to find connected facts.
5.  **Answer:** The LLM generates a response based strictly on the retrieved graph context.

## 📚 Reference
This implementation is based on the architecture described in:
* **[GraphRAG Explained: Building Knowledge-Grounded LLM Systems with Neo4j and LangChain](https://pub.towardsai.net/graphrag-explained-building-knowledge-grounded-llm-systems-with-neo4j-and-langchain-017a1820763e).