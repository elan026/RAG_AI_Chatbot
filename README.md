# RAG_AI_Chatbot

This project is a Retrieval-Augmented Generation (RAG) chatbot built with [Streamlit](https://streamlit.io/), [LangChain](https://python.langchain.com/), [FAISS](https://github.com/facebookresearch/faiss), and [Ollama](https://ollama.com/). It allows you to upload a PDF, indexes its content using embeddings, and lets you ask questions about the document.

## Features

- Upload a PDF file
- Extracts and splits text from the PDF
- Embeds and stores text chunks in a FAISS vector store
- Uses Ollama's LLaMA model for question answering
- Interactive Streamlit UI

## Installation

1. Clone this repository.
2. Install dependencies:

    ```sh
    pip install -r requirements.txt
    ```

3. Make sure [Ollama](https://ollama.com/) is installed and running locally.

## Usage

1. Start the Streamlit app:

    ```sh
    streamlit run app.py
    ```

2. Upload a PDF file via the web interface.
3. Ask questions about the uploaded PDF.

## File Structure

- `app.py`: Main application code.
- `requirements.txt`: Python dependencies.

## Requirements

See [`requirements.txt`](requirements.txt) for the full list.

## License

MIT