# RAG-LLM-Pipeline

An end-to-end Retrieval-Augmented Generation (RAG) pipeline that combines a locally hosted, fine-tuned Small Language Model (SLM) with a relational database to query, analyze, and visualize live tabular data without hallucinations

## Project Overview

Large Language Models often struggle with live factual recall and complex SQL generation. This project solves that by fine-tuning an SLM (e.g., Qwen / Llama 3) via QLoRA to act as a highly specialized Text-to-SQL agent

Instead of relying on the model's internal weights for facts, the fine-tuned model translates natural language into optimized SQL queries, retrieves the exact metrics from a live PostgreSQL database, and serves the results to a dynamic frontend dashboard

## Proposed Architecture

This project is built using a decoupled, multi-tier architecture:

1. **Frontend (Streamlit):** An interactive UI where users can ask natural language questions and view dynamically generated statistical dashboards (charts, graphs, data frames)
2. **Backend API (Django / Django REST Framework):** The central orchestrator. It manages the business logic, handles schema injection, and coordinates data flow between the UI, the database, and the local AI inference engine
3. **Database (PostgreSQL):** A live relational database housing the continuously updated tabular data.
4. **AI Inference & Fine-Tuning (Unsloth / vLLM):** * **Training:** The SLM is fine-tuned using Unsloth (QLoRA) on a custom dataset of `[Schema + Natural Language]` $\rightarrow$ `[SQL Query]` pairs
   * **Serving:** The merged `.gguf` model is hosted locally via vLLM/Ollama, providing an OpenAI-compatible endpoint for the Django backend

## Proposed Key Features

* **Parameter-Efficient Fine-Tuning (PEFT):** Custom QLoRA adapters trained on specific database schemas to drastically improve Text-to-SQL accuracy over base models
* **Zero-Hallucination Tabular RAG:** By executing queries against a live database rather than relying on LLM memory, all visualized statistics are 100% deterministic and factually grounded
* **Local, Private Inference:** The entire stack, including the AI model, runs locally without relying on expensive or privacy-invasive third-party APIs
* **Automated Data Processing:** Retrieves SQL output via Django, processes it using Pandas/NumPy, and passes clean data structures to the frontend for visualization

## Tech Stack

* **Machine Learning:** PyTorch, Unsloth, Hugging Face Transformers, LoRA/QLoRA
* **Model Serving:** vLLM / Ollama
* **Backend:** Python, Django, Django REST Framework, LangChain
* **Frontend:** Streamlit, Pandas, Matplotlib/Plotly
* **Database:** PostgreSQL

## Getting Started

*(Instructions to be added: Environment setup, database migration commands, and scripts to initialize the Unsloth training loop and Django server.)*

1. Clone the repository.
2. Set up the virtual environment and install `requirements.txt`
3. Initialize the PostgreSQL database and run Django migrations
4. (Optional) Run the `src/train.py` script to fine-tune the model using Unsloth
5. Start the local inference server (vLLM/Ollama)
6. Launch the Django backend and Streamlit frontend

## Future Work

* Implement query caching to reduce inference latency for commonly asked questions
* Expand the training dataset to handle complex `JOIN` statements across multiple database tables
* Implement an automated pipeline to scrape and update the PostgreSQL database daily