# LangGraph Quickstart - Human-in-the-Loop Chatbot

A LangGraph-powered chatbot that demonstrates human-in-the-loop capabilities with Anthropic's Claude model. This project showcases how to build conversational AI systems that can request human assistance when needed.

## 🚀 Features

- **AI-Powered Chatbot**: Built with Anthropic's Claude 3.5 Sonnet
- **Human-in-the-Loop**: Can interrupt conversations to ask for human verification
- **Tool Integration**: Includes search capabilities via Tavily
- **Interactive CLI**: Command-line interface for testing and development
- **LangGraph Studio Support**: Compatible with LangGraph development tools

## 🔄 Application Flow

![LangGraph Studio Graph](assets/langgraph_studio_graph.jpeg)

*Flow diagram showing the conversation flow and human-in-the-loop interaction in LangGraph Studio*

## 📋 Prerequisites

- Python 3.8+
- [uv](https://docs.astral.sh/uv/) package manager
- Anthropic API key
- Tavily API key (optional, for search functionality)

## 🛠️ Installation

1. **Clone the repository**:
   ```bash
   git clone https://github.com/PaWeRe/langgraph-quickstart.git
   cd langgraph-quickstart
   ```

2. **Set up environment variables**:
   Create a `.env` file in the project root:
   ```bash
   ANTHROPIC_API_KEY=your_anthropic_api_key_here
   TAVILY_API_KEY=your_tavily_api_key_here  # Optional
   ```

## 🎯 Usage

### Running the Chatbot

1. **Start the interactive CLI**:
   ```bash
   python src/chat/chatbot.py
   ```

2. **Use the chatbot**:
   - Type your messages when prompted with "User: "
   - When the system needs human verification, you'll see "Expert: " prompt
   - Respond with "y" for yes or provide corrections as needed

### Example Conversation

```
User: What do you know about LangGraph?
[AI responds with information]

User: My name is John and my birthday is January 15, 1990
Expert: Is this correct? (y/n)
y
[System confirms the information]
```

### Using LangGraph Studio

1. **Start the development server**:
   ```bash
   langgraph dev
   ```

2. **Open LangGraph Studio** in your browser to visualize and debug the conversation flow

## 🏗️ Project Structure

```
langgraph_quickstart/
├── src/
│   └── chat/
│       ├── __init__.py
│       └── chatbot.py          # Main chatbot implementation
├── chatbot.py                  # CLI entry point
├── langgraph.json             # LangGraph configuration
├── pyproject.toml             # Project dependencies
├── uv.lock                    # Locked dependencies
└── README.md                  # This file
```

## 🔗 Resources

- [LangGraph Documentation](https://langchain-ai.github.io/langgraph/)
- [Anthropic API Documentation](https://docs.anthropic.com/)
- [Tavily Search API](https://tavily.com/)

---

**Happy coding! 🚀**
