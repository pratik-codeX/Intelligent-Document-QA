# Intelligent Document Question Answering System

A Retrieval-Augmented Generation (RAG) application that lets you ask questions about the contents of a PDF document. The application extracts text from an uploaded PDF, splits it into chunks, converts those chunks into vector embeddings, retrieves the most relevant chunks for a question, and sends the retrieved context to a locally running Ollama language model to generate an answer.

## Features

- Upload a PDF through a Streamlit interface.
- Extract text from the PDF.
- Split extracted text into overlapping chunks.
- Generate text embeddings using `sentence-transformers` (`all-MiniLM-L6-v2`).
- Store and search embeddings with FAISS.
- Retrieve relevant document chunks for a user's question.
- Generate answers using a local Ollama model.
- Keep document processing and LLM inference on your machine after the required models and packages have been downloaded.

## Technology Stack

| Component | Technology |
|---|---|
| User interface | Streamlit |
| PDF text extraction | PyPDF2 |
| Text embeddings | Sentence Transformers |
| Embedding model | `all-MiniLM-L6-v2` |
| Vector similarity search | FAISS (`faiss-cpu`) |
| Large language model runtime | Ollama |
| LLM used by default | `llama3.2:latest` |
| HTTP requests | Requests |
| Programming language | Python |

## How It Works

1. **Upload:** The user uploads a PDF file.
2. **Text extraction:** PyPDF2 extracts selectable text from the PDF.
3. **Chunking:** The extracted text is divided into smaller, overlapping text chunks.
4. **Embedding:** Sentence Transformers converts each chunk into a numerical vector.
5. **Indexing:** FAISS stores the vectors in an index for similarity search.
6. **Retrieval:** The user's question is embedded and FAISS finds the closest document chunks.
7. **Generation:** The retrieved chunks and question are sent to Ollama.
8. **Answer:** The local language model generates a response using the supplied document context.

```text
PDF Upload
    |
    v
Text Extraction (PyPDF2)
    |
    v
Text Chunking
    |
    v
Embedding Generation (all-MiniLM-L6-v2)
    |
    v
FAISS Vector Index
    |
    v
User Question
    |
    v
Question Embedding + Similarity Search
    |
    v
Relevant Document Chunks
    |
    v
Ollama (llama3.2:latest)
    |
    v
Generated Answer
```

## Prerequisites

Install the following before running the application:

- Python 3.10 or newer
- Git
- Ollama
- Sufficient disk space and memory for the embedding model and Ollama language model

## Setup and Installation

### 1. Clone the repository

```bash
git clone https://github.com/pratik-codeX/Intelligent-Document-QA.git
cd Intelligent-Document-QA
```

If your repository URL or folder name is different, use your actual repository URL and directory.

### 2. Create and activate a virtual environment

**Linux / macOS**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

**Windows PowerShell**

```powershell
python -m venv .venv
.venv\\Scripts\\Activate.ps1
```

### 3. Install Python dependencies

```bash
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

### 4. Install and prepare Ollama

Install Ollama from the official website:

https://ollama.com/

Download the model used by the application:

```bash
ollama pull llama3.2:latest
```

Confirm that it is available:

```bash
ollama list
```

The model name in the application must match the installed Ollama model name. The default configured model is `llama3.2:latest`. If you change the model in Ollama, update the `model` value in the application's `ask_llm()` function as well.

Ollama normally runs as a background service. If it is not running, start it in a separate terminal:

```bash
ollama serve
```

You can test the model with:

```bash
ollama run llama3.2:latest
```

Type `/bye` to exit the interactive model session.

### 5. Run the Streamlit application

From the project directory, run:

```bash
python -m streamlit run app.py --server.fileWatcherType none
```

Open the local URL printed in the terminal (usually `http://localhost:8501`) in your browser.

## Using the Application

1. Start the application.
2. Open the PDF upload section.
3. Select and upload a text-based PDF.
4. Wait for text extraction, chunking, embedding generation, and FAISS indexing to finish.
5. Enter a question about the uploaded document.
6. Review the retrieved context and generated answer.

For useful results, ask questions that can be answered from the uploaded document.

## Configuration

The following values may be configured in the source code:

- **Embedding model:** `all-MiniLM-L6-v2`
- **Ollama API endpoint:** `http://localhost:11434/api/generate`
- **Ollama model:** `llama3.2:latest`
- **Chunk size and overlap:** The values passed to the text chunking function.
- **Number of retrieved chunks:** The `top_k` value used during FAISS search.

If you change the Ollama model name, make sure that model has been downloaded with Ollama and that the same exact name is used in the API request.

## Project Structure

```text
Intelligent-Document-QA/
├── app.py              # Streamlit application and RAG workflow
├── requirements.txt    # Python dependencies
└── README.md           # Project documentation
```

The structure above describes the main files. Additional files or folders may exist in your local project.

## Troubleshooting

### Ollama returns a 404 model-not-found error

Check the installed model names:

```bash
ollama list
```

Make sure the model name in `app.py` exactly matches one of the listed names. For the default setup, use:

```python
"model": "llama3.2:latest"
```

Do not use `llama3` unless you have separately downloaded that exact model.

### Cannot connect to Ollama

Check whether the Ollama service is running. If it is not, start it:

```bash
ollama serve
```

The application expects the Ollama API at `http://localhost:11434`.

### No text is extracted from the PDF

The current PDF extraction workflow uses PyPDF2 to extract selectable text. Scanned PDFs that contain only page images generally need an OCR step, which is not included in this project.

### Application startup or dependency errors

Make sure the virtual environment is active, then reinstall the dependencies:

```bash
python -m pip install -r requirements.txt
```

## Current Limitations

- The application extracts selectable PDF text; OCR for scanned documents is not included.
- Answer quality depends on the extracted text, chunking strategy, retrieved context, and selected language model.
- The language model may produce an incorrect answer if the retrieved context is incomplete or ambiguous.
- The default setup uses a local Ollama model, so model download size and response speed depend on the machine.

## Future Improvements

- Add OCR support for scanned PDFs.
- Improve chunking with sentence-aware or token-aware splitting.
- Add source page references to retrieved chunks and answers.
- Cache embeddings and document indexes to avoid repeating processing on every interaction.
- Support multiple PDF documents and persistent vector storage.
- Add configurable model selection and retrieval settings.
- Add automated tests for PDF extraction, chunking, retrieval, and API communication.

## License

Add a license file and update this section if you intend to distribute the project under a specific open-source license.
