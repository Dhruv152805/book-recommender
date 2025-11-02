# 📚 Book Recommender System

A **Book Recommender System** powered by **semantic search**, **zero-shot classification**, and **sentiment analysis** using **LLMs (Large Language Models)**.  
The system allows users to find books similar to a query, classify them as fiction or non-fiction, and even sort them by emotional tone — all through a **Gradio web app**.

---

##  Project Components

### 1.  Text Data Cleaning
- Implemented in **`data-exploration.ipynb`**
- Cleans and prepares book text data for further processing.

### 2.  Semantic (Vector) Search
- Implemented in **`vector-search.ipynb`**
- Uses embeddings to build a **vector database**.
- Enables users to find similar books to natural language queries such as:
  > “A book about a person seeking revenge.”

### 3.  Zero-Shot Text Classification
- Implemented in **`text-classification.ipynb`**
- Uses **LLMs** for **zero-shot classification** to label books as:
  - `Fiction`
  - `Non-Fiction`
- Helps users filter results based on category.

### 4.  Sentiment Analysis & Emotion Extraction
- Implemented in **`sentiment-analysis.ipynb`**
- Extracts emotions and tones from text (e.g., joyful, suspenseful, sad).
- Allows sorting books by **sentiment or emotional tone**.

### 5.  Gradio Web Application
- Implemented in **`gradio-dashboard.py`**
- Provides an interactive interface for users to:
  - Search for books
  - Filter by type or sentiment
  - Explore recommendations visually

---

##  Setup Instructions

###  Python Version
- Developed using **Python 3.11**

###  Required Dependencies
Install all dependencies using:

```bash
pip install -r requirements.txt
