# 📄 LLM-Powered PDF Analyzer

An AI-powered document analysis chatbot that allows users to upload PDF documents and interact with their content through natural language conversations.

The application integrates the Llama Large Language Model (LLM) through Groq Cloud API and uses FAISS vector search for efficient document retrieval.

It follows a Retrieval-Augmented Generation (RAG) approach to generate context-aware responses based on uploaded PDF documents.

## ✨ Features

- 📁 Upload PDF documents.
- 📖 Automatic PDF text extraction.
- ✂️ Text chunking for document processing.
- 🧠 Sentence Transformer embeddings.
- 🔍 FAISS-based vector similarity search.
- 🤖 Llama LLM integration through Groq Cloud.
- 💬 Document-aware conversational chatbot.
- ⚡ Context-based question answering.
- 🎨 Simple and responsive web interface.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Backend development |
| Flask | Web application framework |
| Groq Cloud API | LLM integration |
| Llama | Natural language generation |
| FAISS | Vector similarity search |
| Sentence Transformers | Text embeddings |
| PyPDF | PDF text extraction |
| NumPy | Numerical operations |
| HTML | Frontend structure |
| CSS | UI styling |
| JavaScript | Chatbot interaction |

## 📂 Project Structure

```text
llm-powered-pdf-analyzer/
│
├── app.py
├── requirements.txt
├── README.md
├── .env.example
├── .gitignore
│
├── uploads/
│   └── .gitkeep
│
├── templates/
│   └── index.html
│
└── static/
    ├── style.css
    └── app.js
```

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/Cyphercall/llm-powered-pdf-analyzer
```

### 2. Open the Project

Open the project folder in Visual Studio Code.

### 3. Create a Virtual Environment

```bash
python -m venv .venv
```

### 4. Activate the Environment

Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

### 5. Install Dependencies

```bash
pip install -r requirements.txt
```

### 6. Configure Groq API

Create a Groq API key through the Groq developer console.

Copy `.env.example` and rename the copy to `.env`.

Add your API key:

```env
GROQ_API_KEY=your_groq_api_key_here

GROQ_MODEL=llama-3.3-70b-versatile

SECRET_KEY=your_secret_key
```

**Important:** Never upload your `.env` file or API key to GitHub.

### 7. Run the Application

```bash
python app.py
```

### 8. Open in Browser

```text
http://127.0.0.1:5000
```
## 🖥️ Dashboard preview

![llm powered pdf analyzer](Screenshot/llmscreenshot1.png)

![llm powered pdf analyzer](Screenshot/llmscreenshot2.png)



## 🔄 How It Works

The application follows a Retrieval-Augmented Generation (RAG) workflow.

1. 📁 User uploads a PDF document.
2. 📖 PyPDF extracts the document text.
3. ✂️ Extracted text is divided into smaller chunks.
4. 🧠 Sentence Transformers convert chunks into vector embeddings.
5. 🔍 FAISS indexes the embeddings for similarity search.
6. 💬 User submits a question about the document.
7. 📌 FAISS retrieves relevant text chunks.
8. 🤖 Retrieved context is passed to the Llama model through Groq API.
9. 📝 The LLM generates a context-aware response.

## 🏗️ Architecture

```text
       User
        |
        v
   Upload PDF
        |
        v
   PDF Text Extraction
        |
        v
     Text Chunking
        |
        v
 Sentence Transformer
        |
        v
    FAISS Vector Index
        |
        v
    User Question
        |
        v
  Similarity Retrieval
        |
        v
    Relevant Context
        |
        v
  Groq Cloud - Llama
        |
        v
  Contextual AI Answer
```

## ⚠️ Limitations

- The current implementation supports text-based PDFs.
- Scanned PDFs require OCR functionality.
- Document indexes are stored in memory and are cleared when the server restarts.
- A working Groq API key and internet connection are required.
- LLM-generated answers may contain inaccuracies and should be verified against the original document.

## 🚀 Future Enhancements

- Support for multiple PDF uploads.
- OCR integration for scanned documents.
- Persistent vector database storage.
- Conversation history.
- User authentication.
- Multi-user document management.
- PDF summarization and question generation.

## 🔐 Security Considerations

- API credentials are stored in environment variables.
- Uploaded PDFs are excluded from GitHub.
- File upload size is restricted.
- Uploaded documents should not contain confidential information when using this prototype.

## 👨‍💻 Author

Raman Zanwar



---

⭐ If you find this project useful, consider giving the repository a star!
