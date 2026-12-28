# Healthcare Agentic Assistant

A healthcare-focused chatbot application using Streamlit and LangChain.

![Alt text](assets/ai-healthcare-assistant.jpg "Optional title")


## Installation

Clone the repository:

```git clone https://github.com/oladimeji-balogun/rag-healthcare-assistant.git```<br />
```cd rag-healthcare-assistant```

Install requirements:

```pip install -r requirements.txt```

## Usage

Run the Streamlit app:

```streamlit run deploy/app.py```

Interact with the healthcare assistant through the web interface.

## How it works

1. A medical reference book (`data/Medical_book.pdf`) is split into chunks and embedded with
   `sentence-transformers/all-MiniLM-L6-v2` into a FAISS index (`vector_store/faiss_db/`);
   see `main.ipynb`.
2. The Streamlit app (`deploy/app.py`) takes a question, retrieves the most relevant passages
   and answers with GPT-4 through LangChain's `ConversationalRetrievalChain`, keeping the
   conversation history in memory.
3. Set `OPENAI_API_KEY` in a `.env` file before running the app.

This is a learning project and not a source of medical advice.

## Features

Conversational AI with memory.

Semantic search using FAISS vector store.

## Requirements

Ensure you have Python 3.8 or higher installed.
