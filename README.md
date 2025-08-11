
# DocuBot AI

A simple PDF chatbot app built with Streamlit and LangChain that lets you upload PDFs and ask questions about their content using OpenAI’s GPT-3.5-turbo model.

---

## Features

- Upload PDF files directly in the app
- Extract text and split it into manageable chunks
- Generate embeddings and perform semantic search using FAISS
- Answer questions based on the most relevant document sections
- Clean and interactive UI built with Streamlit

---

## Installation

1. Clone the repository:

```bash
git clone https://github.com/abhinavkeesari/DocuBot-AI.git
cd DocuBot-AI
```

2. Install the required Python packages:

```bash
pip install streamlit PyPDF2 langchain langchain-community openai faiss-cpu python-dotenv
```

> If `faiss-cpu` does not install properly on your system, refer to [FAISS installation docs](https://github.com/facebookresearch/faiss/blob/main/INSTALL.md).

---

## Setup

1. Create a `.env` file in the project root folder:

```
OPENAI_API_KEY="your_openai_api_key_here_inside_quotes"
```

Make sure **NOT** to commit this `.env` file to GitHub.

---

## Usage

Run the Streamlit app:

```bash
streamlit run chatbot.py
```

Open your browser at [http://localhost:8501](http://localhost:8501), upload your PDF, and start asking questions!

---

## Notes

- This app currently supports PDF file uploads only.
- The `.env` file with your API key must be present in the project root to authenticate OpenAI API requests.

---

## Contact

Created by [Abhinav Keesari](https://github.com/abhinavkeesari)
