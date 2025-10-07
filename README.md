# n8n AI Agents Workflow Collection

This repository contains a collection of advanced n8n workflows that demonstrate the power of AI automation, including a research assistant and an Agentic RAG (Retrieval-Augmented Generation) system. These workflows showcase how to integrate various AI services, vector databases, and document processing tools to create intelligent automation solutions.

## 📋 Table of Contents

- [Overview](#overview)
- [Workflows](#workflows)
- [Installation](#installation)
- [Configuration](#configuration)
- [Usage](#usage)
- [Architecture](#architecture)
- [Technologies Used](#technologies-used)
- [Contributing](#contributing)
- [License](#license)

## 🌟 Overview

This repository contains three interconnected n8n workflows that demonstrate enterprise-grade AI automation:

1. **Research Assistant Workflow** - An AI-powered research and newsletter generation system
2. **RAG AI Agent** - A smart employee assistant with document retrieval capabilities
3. **Document Upload Agent** - A document processing workflow that uploads content to vector storage

The workflows leverage multiple AI services, vector databases, and document processing tools to create intelligent automation solutions that can research topics, answer questions, and process documents.

## 🛠️ Workflows

### 1. Research Assistant Workflow
**File:** `Research Asistant Workflow n8n.json`

This workflow creates an AI-powered research assistant that can:
- Take a user input query and research current news and topics
- Plan content with structured output using AI agents
- Generate newsletter sections using multiple data sources
- Create HTML-formatted emails with structured content
- Draft emails to Gmail based on the generated content

**Key Features:**
- Uses Tavily API for web research
- Integrates with Google Gemini for content generation
- Implements structured output parsing for consistent results
- Generates HTML email content with proper formatting
- Connects to Gmail for email drafting

**Workflow Visualization:**
![Research Assistant Workflow](Research%20Asistant%20Workflow%20n8n.png)

### 2. RAG AI Agent (Employee Assistant)
**File:** `RAGAIAgent.json`

This workflow implements a Retrieval-Augmented Generation (RAG) system:
- Acts as an intelligent employee assistant
- Connects to a company handbook stored in Pinecone vector database
- Uses conversation memory to maintain context
- Answers questions based on company documents
- Handles complex queries using vector search

**Key Features:**
- Vector store tool for semantic search in company documents
- Window buffer memory for conversation context
- OpenAI GPT-4o for natural language understanding
- Pinecone vector database for document storage
- Embeddings for accurate document retrieval

**Workflow Visualization:**
![RAG AI Agent](Agentic%20RAG.png)

### 3. Document Upload Agent
**File:** `UploadDocumenttoPineconeAgent.json`

This workflow handles document ingestion:
- Downloads documents from Google Drive
- Processes and splits text into manageable chunks
- Generates embeddings using OpenAI
- Stores documents in Pinecone vector database
- Prepares documents for RAG system usage

**Key Features:**
- Google Drive integration for document access
- Text splitting for optimal vector storage
- OpenAI embeddings for semantic search
- Pinecone vector storage for RAG system
- Automated document processing pipeline

## 🚀 Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/yourusername/n8n-agents-workflow.git
   ```

2. **Import workflows into n8n:**
   - Open your n8n instance
   - Go to the "Workflows" section
   - Import each JSON file by clicking the import button
   - For each workflow, you'll need to configure the necessary credentials

3. **Set up required credentials:**
   - Tavily API (for Research Assistant)
   - Google Gemini API (for Research Assistant)
   - OpenAI API (for RAG Agent and Document Processing)
   - Pinecone API (for vector storage)
   - Gmail OAuth2 (for email functionality)
   - Google Drive OAuth2 (for document access)

## ⚙️ Configuration

### Required Credentials

To use these workflows, you'll need to set up the following credentials in n8n:

#### 1. OpenAI Credentials
- Create an OpenAI account
- Generate an API key
- In n8n, create a new credential of type "OpenAI API"
- Add your API key

#### 2. Pinecone Credentials
- Sign up for Pinecone
- Create an index (e.g., "reprisehandbook")
- Generate an API key
- In n8n, create a Pinecone API credential
- Set the namespace to "Company Data" or your preferred namespace

#### 3. Tavily API Credentials
- Register for a Tavily API key
- In n8n, create a Tavily credential with your API key

#### 4. Gmail Credentials
- Set up OAuth2 credentials in Google Cloud Console
- In n8n, create a Gmail OAuth2 credential

#### 5. Google Drive Credentials
- Set up OAuth2 credentials in Google Cloud Console
- In n8n, create a Google Drive OAuth2 credential

### Workflow-Specific Configuration

- **Research Assistant**: Configure the webhook ID in the chat trigger node
- **RAG Agent**: Ensure the Pinecone index name matches "reprisehandbook" (or update in the workflow)
- **Document Upload**: Update the Google Drive file ID to point to your document

## 📖 Usage

### Research Assistant Workflow
1. Activate the workflow
2. Send a chat message to the webhook URL
3. The system will research the topic, generate content, and draft an email
4. Check your Gmail drafts folder for the generated content

### RAG AI Agent (Employee Assistant)
1. Add documents to your Pinecone vector database using the Document Upload workflow
2. Activate the RAG Agent workflow
3. Send queries via the chat trigger to ask questions about your documents
4. The agent will retrieve relevant information and provide answers

### Document Upload Agent
1. Update the workflow with the correct Google Drive file ID
2. Activate the workflow
3. Run the workflow manually to upload documents
4. The documents will be processed and stored in Pinecone for RAG system use

## 🏗️ Architecture

The workflows are designed with the following architecture in mind:

```
Research Assistant: 
User Input → Web Research → Content Planning → Section Writing → Email Generation → Gmail Draft

RAG Agent:
User Query → Conversation Memory → Vector Search → Context Retrieval → Response Generation

Document Processing:
Document Source → Text Splitting → Embedding Generation → Vector Storage
```

Each workflow follows a modular design pattern where different AI services and tools work together to achieve the desired output. The system is designed to be scalable and maintainable.

## 🛠️ Technologies Used

- **[n8n](https://n8n.io/)** - Workflow automation platform
- **[OpenAI](https://openai.com/)** - GPT-4o model for natural language processing
- **[Google Gemini](https://gemini.google.com/)** - AI model for content generation
- **[Tavily API](https://tavily.com/)** - AI-powered search engine for research
- **[Pinecone](https://www.pinecone.io/)** - Vector database for semantic search
- **[Google Drive](https://drive.google.com/)** - Cloud storage for documents
- **[Gmail API](https://developers.google.com/gmail)** - Email functionality
- **[LangChain n8n nodes](https://langchain.com/)** - AI/ML workflow components

## 🤝 Contributing

Contributions are welcome! Here's how you can help:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Make your changes
4. Commit your changes (`git commit -m 'Add some amazing feature'`)
5. Push to the branch (`git push origin feature/amazing-feature`)
6. Open a Pull Request

Please make sure to update tests as appropriate and follow the existing code style.

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🆘 Support

If you encounter any issues or have questions:

1. Check the [Issues](https://github.com/yourusername/n8n-agents-workflow/issues) section
2. Create a new issue if your problem isn't addressed
3. Provide detailed information about your setup and the problem
4. Include screenshots if relevant

## 🙏 Acknowledgments

- Thanks to n8n for providing an excellent workflow automation platform
- Thanks to OpenAI, Google, Tavily, and Pinecone for their powerful AI services
- Thanks to the LangChain team for the n8n integration