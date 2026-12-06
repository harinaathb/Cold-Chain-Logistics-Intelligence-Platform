# Cold Chain Logistics Intelligence Platform

![Python](https://img.shields.io/badge/Python-3.12-3776AB?style=flat-square&logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-Agentic_Workflows-1C3C3C?style=flat-square)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=flat-square&logo=openai&logoColor=white)
![Pinecone](https://img.shields.io/badge/Pinecone-Vector_DB-000000?style=flat-square)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-D71F00?style=flat-square)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

---

## Overview

An AI-powered platform for cold chain logistics operations. It combines retrieval-augmented generation (RAG), agentic workflows and structured data analysis so teams can query shipment and temperature data, search operational and compliance documents, and get actionable insights through an interactive Streamlit dashboard.

Cold chain operations depend on keeping temperature-sensitive goods within safe ranges from origin to destination. This project brings the data and documents behind those operations into one assistant that can answer questions, flag risks and support faster decisions.

---

## Features

- **Conversational assistant:** ask natural-language questions about shipments, routes and operations
- **Document RAG:** retrieval-augmented answers grounded in PDFs such as SOPs and compliance documents
- **Agentic workflows:** multi-step reasoning with LangGraph for complex operational queries
- **Semantic search:** embedding-based retrieval backed by a vector database
- **Structured data analysis:** query and analyse shipment and temperature data from SQL databases and Excel files
- **Risk prediction:** machine learning models to identify likely temperature excursions and spoilage risk
- **Interactive dashboard:** Streamlit interface with charts and visual summaries
- **LLM observability:** trace and debug AI workflows with LangSmith
- **Automated workflows:** GitHub Actions for continuous integration