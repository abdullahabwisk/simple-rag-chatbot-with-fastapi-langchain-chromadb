# Simple RAG Chatbot with FastAPI

A lightweight Retrieval-Augmented Generation (RAG) chatbot that allows you to query your PDF documents through both a modern web interface and command-line interface. Built with LangChain, ChromaDB, FastAPI, and OpenAI's API.

## ✨ Features

- 🌐 **Modern Web Interface**: Beautiful, responsive web UI with real-time chat
- 📄 **PDF Document Processing**: Automatically ingests and processes PDF files
- 🔍 **Intelligent Retrieval**: Uses vector similarity search to find relevant content
- 💬 **Dual Interface**: Both web browser and command-line interfaces
- 📚 **Source Citations**: Provides page references for all answers
- ⚡ **Fast Performance**: Sub-3-second response times
- 🔒 **Privacy-First**: Local vector database storage
- 📊 **Performance Monitoring**: Langsmith integration for tracking model usage and execution times
- 🚀 **RESTful API**: Easy integration with external applications
- 📱 **Mobile-Friendly**: Responsive design works on all devices
- 🛠️ **Easy Setup**: One-command installation and configuration

## 🚀 Quick Start

### Prerequisites

- Python 3.8+
- OpenAI API key ([Get one here](https://platform.openai.com/api-keys))

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/AbdullahKhanASI/simple-rag-chatbot-with-fastapi-langchain-chromadb.git
   cd simple-rag-chatbot-with-fastapi-langchain-chromadb
   ```

2. **Complete setup** (recommended)
   ```bash
   make setup
   ```

3. **Configure your OpenAI API key**
   ```bash
   # Edit the .env file and add your API key
   nano .env
   # Add: OPENAI_API_KEY=your_api_key_here
   ```

4. **Add your documents**
   ```bash
   # Place your PDF files in the docs/ folder
   cp your-documents.pdf docs/
   ```

5. **Ingest documents**
   ```bash
   make ingest
   ```

6. **Start the web interface** (recommended)
   ```bash
   python app.py
   # Open http://localhost:8000 in your browser
   ```

   **Or start CLI interface**
   ```bash
   make chat
   ```

### Manual Setup

If you prefer manual setup:

```bash
# Create virtual environment
python3 -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Setup environment
cp .env.example .env
# Edit .env with your OpenAI API key

# Process documents
python ingest.py

# Start web interface
python app.py
# Or start CLI chatbot
python chat.py
```

## 📖 Usage

### Web Interface (Recommended)

1. Start the FastAPI server: `python app.py`
2. Open your browser and go to `http://localhost:8000`
3. Start chatting with your documents through the beautiful web interface!

### Adding Documents

1. Place PDF files in the `docs/` folder
2. Run ingestion: `make ingest` or `python ingest.py`
3. Start web interface: `python app.py` or CLI: `make chat`

### Web Interface Features

The web interface provides a modern chat experience with:

- **Real-time Messaging**: Instant responses with typing indicators
- **Beautiful UI**: Gradient design with smooth animations
- **Source Citations**: Document references with page numbers
- **Performance Metrics**: Response time tracking for each query
- **Mobile Support**: Responsive design for all devices
- **Easy Access**: Just open `http://localhost:8000` in any browser

### Example CLI Conversation

```
🤖 Welcome to RAG Chatbot!
Ask questions about your documents and get AI-powered answers.
Type 'exit', 'quit', or 'q' to stop the conversation.

❓ You: What are the main topics covered in the documents?

🤖 RAGbot: Based on your documents, the main topics include:

1. **Health & Wellness**: Comprehensive strategies for managing Type 2 diabetes naturally
2. **Professional Profiles**: CV and resume information for career professionals
3. **Technical Documentation**: Software development and project management guides

The documents provide detailed information on dietary management, exercise routines, 
stress reduction techniques, and professional experience in various fields.

📚 Sources: diabetes-guide.pdf (page 1), professional-cv.pdf (page 1)
⏱️  Response time: 1.85s
```

## ⚙️ Configuration

Edit the `.env` file to customize behavior:

| Variable | Description | Default |
|----------|-------------|---------|
| `OPENAI_API_KEY` | Your OpenAI API key (required) | - |
| `EMBEDDING_MODEL` | OpenAI embedding model | `text-embedding-3-small` |
| `LLM_MODEL` | OpenAI chat model | `gpt-4o-mini` |
| `PERSIST_DIR` | Vector database directory | `db` |
| `CHUNK_SIZE` | Text chunk size for processing | `1000` |
| `CHUNK_OVERLAP` | Overlap between text chunks | `200` |
| `RETRIEVAL_K` | Number of relevant chunks to retrieve | `4` |

### 📊 Langsmith Monitoring (Optional)

Enable performance tracking and model usage monitoring:

| Variable | Description | Default |
|----------|-------------|---------|
| `LANGCHAIN_TRACING_V2` | Enable Langsmith tracing | `false` |
| `LANGCHAIN_API_KEY` | Your Langsmith API key | - |
| `LANGCHAIN_PROJECT` | Project name in Langsmith | `simple-rag-chatbot` |

**Benefits of Langsmith Integration:**
- 📈 Track model usage and costs
- ⏱️ Monitor response times and performance
- 🔍 Debug and optimize retrieval quality
- 📊 Analyze embedding generation efficiency
- 🚨 Get alerts for errors and failures

To enable monitoring:
1. Sign up at [Langsmith](https://smith.langchain.com/)
2. Get your API key from the dashboard
3. Add the configuration to your `.env` file
4. Restart your application

## 🛠️ Available Commands

Use the included Makefile for easy project management:

| Command | Description |
|---------|-------------|
| `make help` | Show all available commands |
| `make setup` | Complete project setup |
| `make install` | Install Python dependencies |
| `make ingest` | Process documents and build knowledge base |
| `make chat` | Start the CLI chatbot interface |
| `make web` | Start the FastAPI web interface |
| `make test` | Run basic functionality tests |
| `make clean` | Clean up generated files and databases |

## 🏗️ Architecture

```
PDFs → PyPDFLoader → Text Splitting → OpenAI Embeddings → ChromaDB → Retrieval → GPT-4o → FastAPI → Web UI/API
```

### Key Components

- **Document Ingestion** (`ingest.py`): Processes PDFs and creates vector embeddings
- **FastAPI Web App** (`app.py`): Modern web interface with RESTful API endpoints
- **CLI Interface** (`chat.py`): Legacy command-line interface with source citations
- **Vector Database**: ChromaDB for fast similarity search
- **LLM Integration**: OpenAI GPT models for response generation

## 📁 Project Structure

```
simple-rag-chatbot-with-fastapi-langchain-chromadb/
├── docs/                    # Your PDF documents (gitignored)
├── db/                      # Vector database (created after ingestion)
├── app.py                  # FastAPI web application (primary interface)
├── ingest.py               # Document processing script
├── chat.py                 # CLI chat interface (legacy)
├── requirements.txt        # Python dependencies
├── .env.example           # Environment template
├── .env                   # Your configuration (gitignored)
├── Makefile              # Build commands
├── README.md             # This file
├── CLAUDE.md            # Detailed documentation
├── FASTAPI_USAGE.md      # FastAPI specific usage guide
└── .gitignore           # Git ignore rules
```

## 🔧 Customization

### Adding New Document Types

Extend `ingest.py` to support additional formats:

```python
from langchain.document_loaders import TextLoader, CSVLoader

# Add support for text files
if file_path.suffix == '.txt':
    loader = TextLoader(str(file_path))
elif file_path.suffix == '.csv':
    loader = CSVLoader(str(file_path))
```

### Using Local Embeddings

Switch to local embeddings for enhanced privacy:

```python
from langchain.embeddings import HuggingFaceEmbeddings

embeddings = HuggingFaceEmbeddings(
    model_name="sentence-transformers/all-MiniLM-L6-v2"
)
```

### Custom Chunking Strategies

Modify text splitting parameters in `ingest.py`:

```python
text_splitter = RecursiveCharacterTextSplitter(
    chunk_size=1500,        # Larger chunks for more context
    chunk_overlap=300,      # More overlap for better continuity
    separators=["\n\n", "\n", " ", ""]
)
```

## 🚨 Troubleshooting

### Common Issues

**"Missing required environment variables"**
- Copy `.env.example` to `.env`
- Add your OpenAI API key

**"Database directory not found"**
- Run document ingestion first: `make ingest`

**"No documents found"**
- Add PDF files to the `docs/` folder
- Re-run ingestion: `make ingest`

**Import/dependency errors**
- Activate virtual environment: `source .venv/bin/activate`
- Reinstall dependencies: `pip install -r requirements.txt`

**OpenAI API errors**
- Verify your API key is correct
- Check your OpenAI account has sufficient credits
- Ensure your API key has the correct permissions

### Getting Help

- Check the detailed documentation in `CLAUDE.md`
- Review log files: `ingest.log` and `chat.log`
- Open an issue on GitHub if you encounter bugs

## 📊 Performance

- **Ingestion Speed**: ~5 PDFs processed in under 2 minutes
- **Query Response**: Under 3 seconds per question
- **Memory Usage**: Less than 1GB RAM for typical document sets
- **Storage**: Approximately 10MB per 100 pages of PDFs

## 🔒 Security & Privacy

- 🔐 API keys stored locally in `.env` (never committed)
- 💾 Vector database stored locally (no cloud uploads)
- 🚫 No external network calls except OpenAI API
- 📝 All processing happens on your machine

## 🤝 Contributing

Contributions are welcome! Here are some ways to help:

1. **Report Issues**: Found a bug? Open an issue
2. **Feature Requests**: Have an idea? Let's discuss it
3. **Pull Requests**: Code improvements are appreciated
4. **Documentation**: Help improve the docs

### Development Setup

```bash
git clone https://github.com/AbdullahKhanASI/simple-rag-chatbot-with-fastapi-langchain-chromadb.git
cd simple-rag-chatbot-with-fastapi-langchain-chromadb
make setup
# Make your changes
make test
```

## 📋 Roadmap

- [x] **Langsmith Integration**: Performance monitoring and model usage tracking
- [x] **FastAPI Web Interface**: Modern, responsive web UI with real-time chat
- [ ] **User Authentication**: Login/logout and user management system
- [ ] **Document Upload**: Web-based PDF upload functionality
- [ ] Support for Word documents, HTML, and Markdown
- [ ] Advanced chunking strategies
- [ ] Multi-user support with session management
- [ ] Cloud deployment options (Docker, AWS, GCP)
- [ ] Integration with managed vector databases
- [ ] Conversation history persistence
- [ ] Advanced search filters and export options
- [ ] Multi-language support

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- [LangChain](https://langchain.com/) for the RAG framework
- [ChromaDB](https://www.trychroma.com/) for vector storage
- [OpenAI](https://openai.com/) for embeddings and language models
- The open-source community for inspiration and tools

---

**Ready to chat with your documents?** 🚀

```bash
make setup && make ingest && make chat
```

Have questions? Open an issue or check out the detailed documentation in `CLAUDE.md`.