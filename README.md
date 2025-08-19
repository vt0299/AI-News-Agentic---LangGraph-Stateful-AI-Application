# 🤖 AI News Agentic - LangGraph Stateful AI Application

A comprehensive **LangGraph-based stateful agentic AI application** that provides three distinct use cases: Basic Chatbot, Web-Enhanced Chatbot, and AI News Summarizer. Built with modern AI technologies and featuring an intuitive Streamlit interface.

## 🌟 Features

### 📰 AI News Summarizer
- **Automated News Fetching**: Retrieves latest AI technology news from global sources
- **Intelligent Summarization**: Uses LLM to create concise, structured summaries
- **Multiple Time Frames**: Daily, Weekly, and Monthly news aggregation
- **Markdown Export**: Saves summaries in organized markdown format
- **Date-wise Organization**: News sorted chronologically with source links

### 💬 Chatbot Capabilities
- **Basic Chatbot**: Simple conversational AI using LLM
- **Web-Enhanced Chatbot**: Chatbot with real-time web search capabilities
- **Tool Integration**: Seamless integration with Tavily search API

### 🔧 Technical Features
- **Stateful Graph Architecture**: Built on LangGraph for complex workflow management
- **Multiple LLM Support**: Currently supports Groq models (llama3-8b-8192, llama3-70b-8192, gemma2-9b-it)
- **Modular Design**: Clean separation of concerns with dedicated modules
- **Error Handling**: Comprehensive exception handling and user feedback
- **Configuration Management**: Centralized configuration via INI files

## 🏗️ Architecture

### Project Structure
```
AI_NEWS_Agentic/
├── app.py                          # Main application entry point
├── requirements.txt                # Python dependencies
├── AINews/                         # Generated news summaries
│   ├── daily_summary.md
│   └── weekly_summary.md
├── images/                         # Application screenshots
├── src/langgraphagenticai/         # Core application modules
│   ├── main.py                     # Application orchestrator
│   ├── LLMS/                       # LLM configurations
│   │   └── groqllm.py             # Groq LLM implementation
│   ├── graph/                      # Graph builders
│   │   └── graph_builder.py       # LangGraph workflow definitions
│   ├── nodes/                      # Graph nodes
│   │   ├── ai_news_node.py        # AI news processing logic
│   │   ├── basic_chatbot_node.py  # Basic chatbot functionality
│   │   └── chatbot_with_Tool_node.py # Web-enhanced chatbot
│   ├── state/                      # State management
│   │   └── state.py               # Graph state definitions
│   ├── tools/                      # External tools
│   │   └── search_tool.py         # Tavily search integration
│   └── ui/                         # User interface
│       ├── uiconfigfile.py        # UI configuration loader
│       ├── uiconfigfile.ini       # UI settings
│       └── streamlitui/           # Streamlit components
│           ├── loadui.py          # UI loader
│           └── display_result.py  # Result display logic
└── venv/                          # Virtual environment
```

### Graph Architecture

#### AI News Workflow
```mermaid
graph LR
    A[fetch_news] --> B[summarize_news]
    B --> C[save_result]
    C --> D[END]
```

#### Chatbot with Tools Workflow
```mermaid
graph LR
    A[START] --> B[chatbot]
    B --> C{tools_condition}
    C -->|needs_tools| D[tools]
    C -->|no_tools| E[END]
    D --> B
```

## 🚀 Installation

### Prerequisites
- Python 3.8+
- pip package manager

### Setup Instructions

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd AI_NEWS_Agentic
   ```

2. **Create and activate virtual environment**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Set up API Keys**
   - **Groq API Key**: Get from [Groq Console](https://console.groq.com/keys)
   - **Tavily API Key**: Get from [Tavily](https://app.tavily.com/home)

## 🎯 Usage

### Running the Application
```bash
python app.py
```

This will launch the Streamlit interface accessible at `http://localhost:8501`

### Using Different Features

#### 1. AI News Summarizer
1. Select **"AI News"** from the use case dropdown
2. Enter your **Groq API Key** and **Tavily API Key**
3. Choose time frame: **Daily**, **Weekly**, or **Monthly**
4. Click **"🔍 Fetch Latest AI News"**
5. View the generated summary and find saved files in `./AINews/`

#### 2. Basic Chatbot
1. Select **"Basic Chatbot"** from the use case dropdown
2. Enter your **Groq API Key**
3. Type your message in the chat input
4. Receive AI-generated responses

#### 3. Web-Enhanced Chatbot
1. Select **"Chatbot With Web"** from the use case dropdown
2. Enter both **Groq API Key** and **Tavily API Key**
3. Ask questions that may require web search
4. Get responses enhanced with real-time web information

## 🔧 Configuration

### UI Configuration (`src/langgraphagenticai/ui/uiconfigfile.ini`)
```ini
[DEFAULT]
PAGE_TITLE = LangGraph: Build Stateful Agentic AI graph
LLM_OPTIONS = Groq
USECASE_OPTIONS = Basic Chatbot, Chatbot With Web, AI News
GROQ_MODEL_OPTIONS = llama3-8b-8192, llama3-70b-8192, gemma2-9b-it
```

### Supported Models
- **llama3-8b-8192**: Fast, efficient model for general tasks
- **llama3-70b-8192**: More powerful model for complex reasoning
- **gemma2-9b-it**: Instruction-tuned model for specific tasks

## 📊 Dependencies

### Core Dependencies
- **langchain**: LLM framework and utilities
- **langgraph**: Graph-based workflow orchestration
- **langchain_community**: Community tools and integrations
- **langchain_core**: Core LangChain functionality
- **langchain_groq**: Groq LLM integration
- **langchain_openai**: OpenAI compatibility layer
- **streamlit**: Web application framework
- **tavily-python**: Web search API client
- **faiss-cpu**: Vector similarity search

## 🔍 Key Components

### AINewsNode
- **News Fetching**: Retrieves AI news using Tavily API
- **Content Processing**: Filters and organizes news articles
- **LLM Summarization**: Generates structured markdown summaries
- **File Management**: Saves results to timestamped files

### GraphBuilder
- **Dynamic Graph Construction**: Builds different workflows based on use case
- **State Management**: Handles data flow between nodes
- **Error Handling**: Manages workflow exceptions

### Streamlit UI
- **Responsive Design**: Clean, intuitive interface
- **Real-time Feedback**: Loading indicators and error messages
- **Configuration Management**: Dynamic API key handling
- **Multi-format Display**: Supports markdown rendering

## 📈 Output Examples

### Daily AI News Summary Format
```markdown
# Daily AI News Summary

### 2025-06-09
- [AI helps detect rare diseases in adults](https://example.com) - Brief summary
- [AI protocol for future interactions](https://example.com) - Brief summary

### 2025-06-08
- [Smart Agriculture Market Trends](https://example.com) - Brief summary
```

## 🛠️ Development

### Adding New Use Cases
1. Create a new node in `src/langgraphagenticai/nodes/`
2. Add graph builder method in `graph_builder.py`
3. Update `uiconfigfile.ini` with new use case
4. Implement display logic in `display_result.py`

### Extending LLM Support
1. Create new LLM class in `src/langgraphagenticai/LLMS/`
2. Update configuration options
3. Modify UI to handle new API requirements

## 🚨 Error Handling

The application includes comprehensive error handling:
- **API Key Validation**: Checks for required credentials
- **Network Error Handling**: Manages API timeouts and failures
- **File System Errors**: Handles file creation and access issues
- **User Input Validation**: Ensures proper data formats

## 🔒 Security Considerations

- **API Key Protection**: Keys are handled securely and not logged
- **Input Sanitization**: User inputs are validated before processing
- **Error Message Safety**: Sensitive information is not exposed in error messages

## 📝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests if applicable
5. Submit a pull request

## 🤝 Support

For support and questions:
- Create an issue in the repository
- Check the documentation
- Review existing issues for solutions

## 🔮 Future Enhancements

- **Multi-language Support**: Expand beyond English news
- **Custom News Sources**: Allow user-defined news domains
- **Advanced Filtering**: Category-based news filtering
- **Export Options**: PDF and other format exports
- **Scheduling**: Automated periodic news generation
- **Analytics Dashboard**: Usage statistics and insights

---

**Built with ❤️ using LangGraph, Streamlit, and modern AI technologies**

## Output 

![Alt text](images/1.png)
![Alt text](images/2.png)
![Alt text](images/3.png)

