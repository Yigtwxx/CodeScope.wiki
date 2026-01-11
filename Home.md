# 🔭 Welcome to CodeScope Wiki

> **Your Privacy-First, Fully Local AI Coding Assistant**

CodeScope is a production-ready RAG (Retrieval-Augmented Generation) application that enables you to chat with your codebase using local LLMs without compromising privacy or security.

## 🌟 What is CodeScope?

CodeScope revolutionizes how developers interact with their codebases by combining:
- **Local LLM Processing** via Ollama
- **Vector Database Storage** with ChromaDB
- **Advanced RAG Pipeline** powered by LangChain
- **Modern Web Interface** built with Next.js 14 and React 19

Unlike cloud-based AI assistants that upload your proprietary code to remote servers, **CodeScope runs entirely on your machine**. Your code never leaves your local environment.

## 🎯 Key Features

### Privacy & Security
- ✅ **100% Local Processing** - No data sent to cloud servers
- ✅ **No API Keys Required** - No third-party dependencies
- ✅ **Offline Capable** - Works without internet connection
- ✅ **Full Data Control** - You own your data and embeddings

### Intelligence & Performance
- 🧠 **Semantic Code Search** - Understands context, not just keywords
- ⚡ **Real-time Streaming** - See responses as they're generated
- 📊 **Multi-language Support** - Python, JavaScript, TypeScript, Go, Rust, and more
- 🎯 **Context-Aware Answers** - Retrieves relevant code snippets automatically

### Developer Experience
- 🎨 **Modern UI** - Beautiful dark-mode interface with circuit board animations
- 📁 **File Explorer** - Navigate and view your codebase
- 💬 **Chat Interface** - Natural language conversations about your code
- 🔄 **Live Repository Switching** - Index multiple projects

## 📚 Documentation Structure

This Wiki provides comprehensive documentation organized by use case:

| Section | Description | Audience |
|---------|-------------|----------|
| **[[Getting Started]]** | Quick installation and first steps | New Users |
| **[[Installation Guide]]** | Detailed setup instructions | All Users |
| **[[Configuration]]** | Customization and settings | Advanced Users |
| **[[Architecture]]** | Technical design and internals | Developers |
| **[[User Guide]]** | Complete usage documentation | All Users |
| **[[API Reference]]** | Backend API endpoints | Developers |
| **[[Developer Guide]]** | Contributing and development | Contributors |
| **[[Troubleshooting]]** | Common issues and solutions | All Users |
| **[[FAQ]]** | Frequently asked questions | All Users |
| **[[Best Practices]]** | Recommended usage patterns | Advanced Users |
| **[[Deployment]]** | Production deployment guide | DevOps |

## 🚀 Quick Links

- [GitHub Repository](https://github.com/Yigtwxx/CodeScope)
- [Latest Release](https://github.com/Yigtwxx/CodeScope/releases/latest)
- [Report an Issue](https://github.com/Yigtwxx/CodeScope/issues/new)
- [CHANGELOG](https://github.com/Yigtwxx/CodeScope/blob/main/CHANGELOG.md)

## 💡 Quick Start

```bash
# Clone repository
git clone https://github.com/Yigtwxx/CodeScope.git
cd CodeScope

# Install Ollama (if not installed)
# Download from: https://ollama.com/

# Pull an LLM model
ollama pull llama3

# Backend setup
cd backend
python -m venv .venv
.venv\Scripts\activate  # Windows
pip install -r requirements.txt
uvicorn main:app --reload

# Frontend setup (new terminal)
cd frontend
npm install
npm run dev
```

Visit `http://localhost:3000` and start chatting with your code!

## 🤝 Community & Support

- **Questions?** Check the [[FAQ]] or [[Troubleshooting]] pages
- **Feature Requests?** Open an [issue](https://github.com/Yigtwxx/CodeScope/issues)
- **Want to Contribute?** Read the [[Developer Guide]]

## 📄 License

CodeScope is open-source software licensed under the [MIT License](https://github.com/Yigtwxx/CodeScope/blob/main/LICENSE).

---

**Last Updated**: January 2026 | **Version**: 0.1.0