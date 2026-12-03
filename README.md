# 🩺 End-to-End Medical Chatbot

An AI-powered Medical Chatbot built using **Retrieval-Augmented Generation (RAG)**, **LangChain**, **Hugging Face**, and **Pinecone**. The application retrieves relevant information from medical documents and uses a Large Language Model (LLM) to generate context-aware responses to user queries.

## 📌 Project Overview

The objective of this project is to build an intelligent medical chatbot that can answer medical-related questions based on information retrieved from a knowledge base.

Instead of relying only on the LLM's internal knowledge, this application uses RAG to retrieve relevant document chunks and provide them as context to the language model.

### Key Features

- AI-powered medical question-answering system
- Retrieval-Augmented Generation (RAG) architecture
- PDF document loading and text extraction
- Text chunking and preprocessing
- Hugging Face embeddings for semantic search
- Pinecone vector database for vector storage and retrieval
- LangChain for building the RAG pipeline
- Context-aware responses using retrieved documents
- Environment-based API key management

## 🏗️ System Architecture

The application follows this workflow:

1. **Document Loading:** Load medical PDF documents.
2. **Text Splitting:** Divide documents into smaller chunks.
3. **Embeddings Generation:** Convert text chunks into vector embeddings using Hugging Face.
4. **Vector Storage:** Store embeddings in Pinecone.
5. **User Query:** Accept a medical question from the user.
6. **Semantic Retrieval:** Retrieve relevant document chunks from Pinecone.
7. **LLM Generation:** Pass retrieved context and user question to the LLM.
8. **Response:** Generate a context-aware answer.

### RAG Workflow

```text
Medical PDF Documents
        |
        v
   PDF Loader
        |
        v
   Text Splitter
        |
        v
Hugging Face Embeddings
        |
        v
  Pinecone Vector DB
        |
        v
    User Query
        |
        v
  Similarity Search
        |
        v
 Retrieved Documents
        |
        v
   LangChain + LLM
        |
        v
  Generated Answer
```

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| LangChain | RAG pipeline development |
| Hugging Face | Text embeddings and NLP models |
| Pinecone | Vector database |
| OpenAI | LLM-based response generation |
| PyPDF | PDF document processing |
| Python-dotenv | Environment variable management |
| VS Code | Development environment |
| Git & GitHub | Version control |

## 📂 Project Structure

```text
End-to-End-Medical-chatbot/
│
├── data/
│   └── Medical_Book.pdf
│
├── research/
│   └── trials.ipynb
│
├── src/
│   └── ...
│
├── templates/
│   └── ...
│
├── static/
│   └── ...
│
├── .env
├── .gitignore
├── app.py
├── requirements.txt
└── README.md
```

*Note: Update this structure according to the actual folders and files in your repository.*

## ⚙️ Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/End-to-End-Medical-chatbot.git
```

### 2. Navigate to Project Directory

```bash
cd End-to-End-Medical-chatbot
```

### 3. Create Virtual Environment

```bash
python -m venv medibot
```

### 4. Activate Virtual Environment

**Windows PowerShell:**

```powershell
.\medibot\Scripts\Activate.ps1
```

**Git Bash:**

```bash
source medibot/Scripts/activate
```

### 5. Install Dependencies

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

## 🔑 Environment Variables

Create a `.env` file in the root directory and add your API credentials:

```env
PINECONE_API_KEY=your_pinecone_api_key
OPENAI_API_KEY=your_openai_api_key
```

Make sure to replace the placeholder values with your actual API keys.

**Important:** Never upload your `.env` file or API credentials to GitHub.

## ▶️ Run the Application

After installing dependencies and configuring your environment variables, run:

```bash
python app.py
```

Open the local URL displayed in your terminal.

*The exact execution command may differ depending on your application entry point.*

## 🧠 How RAG Works in This Project

Retrieval-Augmented Generation combines information retrieval with language generation.

- **Retrieval:** Finds relevant information from the medical knowledge base.
- **Augmentation:** Adds retrieved information to the LLM prompt.
- **Generation:** Uses the LLM to generate an answer based on the retrieved context.

This approach helps ground responses in the available documents rather than relying exclusively on the model's pre-trained knowledge.

## 🚀 Future Improvements

- Add conversational memory for multi-turn conversations.
- Improve retrieval using hybrid search.
- Add source citations to generated answers.
- Implement chat history.
- Deploy the application to a cloud platform.
- Improve response evaluation and reliability.
- Add a user-friendly web interface.

## ⚠️ Disclaimer

This project is intended for educational and informational purposes only. It is not a substitute for professional medical advice, diagnosis, or treatment.

Users should always consult qualified healthcare professionals for medical concerns and decisions.

## 👨‍💻 Author

**Your Name**

- GitHub: [Your GitHub Profile](https://github.com/YOUR_USERNAME)

---

⭐ If you find this project useful, consider giving it a star!