# 🤖 Mini-AutoGPT: Autonomous AI Agent

> **A Revolutionary Autonomous AI Agent Powered by Local Large Language Models**

[![Python 3.11](https://img.shields.io/badge/Python-3.11+-blue.svg)](https://www.python.org/downloads/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Telegram](https://img.shields.io/badge/Telegram-Bot-blue.svg)](https://core.telegram.org/bots/)
[![Local LLM](https://img.shields.io/badge/Local-LLM-green.svg)](https://github.com/features)

## 🚀 Overview

**Mini-AutoGPT** is a cutting-edge autonomous AI agent that demonstrates the future of artificial intelligence. Built with sophisticated architecture and powered by local Large Language Models, this project represents a breakthrough in autonomous AI systems that can think, decide, and act independently.

### 🌟 Key Features

- **🧠 Autonomous Thinking Engine**: Advanced reasoning and decision-making capabilities
- **💬 Real-time Communication**: Seamless Telegram integration for human-AI interaction
- **🔍 Web Intelligence**: Dynamic web search and information gathering
- **🧩 Memory Management**: Sophisticated conversation and thought history tracking
- **⚡ Multi-LLM Support**: Compatible with LM Studio, Ollama, and Oobabooga
- **🛡️ Local Processing**: Complete privacy with local LLM deployment
- **🎯 Action-Oriented**: Structured command execution with JSON-based decision making

## 🏗️ Architecture

### Core Components

```
Mini-AutoGPT/
├── 🧠 think/           # Cognitive processing engine
│   ├── think.py       # Autonomous thinking mechanism
│   ├── memory.py      # Advanced memory management
│   └── prompt.py      # Intelligent prompt engineering
├── ⚡ action/          # Action execution system
│   ├── action_decisions.py  # Decision-making logic
│   └── action_execute.py    # Command execution engine
├── 🔧 utils/           # Utility systems
│   ├── llm.py         # Multi-LLM interface
│   ├── simple_telegram.py   # Communication layer
│   ├── web_search.py  # Web intelligence gathering
│   └── log.py         # Advanced logging system
└── 🎯 main.py         # Orchestration engine
```

### 🧠 Cognitive Architecture

The system implements a sophisticated **Think → Decide → Act** cycle:

1. **Thinking Phase**: Advanced reasoning with context awareness
2. **Decision Phase**: JSON-structured action planning
3. **Execution Phase**: Command execution with error handling
4. **Memory Phase**: Intelligent history management and summarization

## 🚀 Quick Start

### Prerequisites

- **Python 3.11+** with pip
- **Telegram Bot Token** ([Get from @BotFather](https://t.me/BotFather))
- **Local LLM Server** (LM Studio, Ollama, or Oobabooga)

### Installation

```bash
# Clone the repository
git clone https://github.com/yourusername/mini-autogpt.git
cd mini-autogpt

# Run automated setup
./setup.sh

# Start the autonomous agent
./run.sh
```

### Configuration

Create your `.env` file with the following configuration:

```env
# LLM Configuration
LLM_SERVER_TYPE=lmstudio  # Options: lmstudio, ollama, oobabooga
API_URL=http://localhost:1234/v1/
LMSTUDIO_MODEL=llama-3.1-8b-instruct

# Telegram Configuration
TELEGRAM_API_KEY=your_telegram_api_key
TELEGRAM_CHAT_ID=your_chat_id

# Advanced Settings
TEMPERATURE=0.8
MAX_TOKENS=4000
DEBUG=false
EXTENDED_THINKING=false
```

## 🧪 Supported LLM Models

### Verified Compatible Models

| Model | Provider | Size | Performance |
|-------|----------|------|-------------|
| **Llama 3.1 8B Instruct** | Meta | 8B | ⭐⭐⭐⭐⭐ |
| **Hermes-2-Pro-Mistral-7B** | NousResearch | 7B | ⭐⭐⭐⭐⭐ |
| **CapybaraHermes-2.5-Mistral-7B** | Argilla | 7B | ⭐⭐⭐⭐⭐ |
| **Neural-Chat-7B-v3-1** | Intel | 7B | ⭐⭐⭐⭐ |
| **Starling-LM-7B-beta** | Nexusflow | 7B | ⭐⭐⭐⭐ |
| **Mixtral-8x7B-Instruct-v0.1** | Mistral AI | 8x7B | ⭐⭐⭐⭐⭐ |

### LLM Server Setup

#### LM Studio
```bash
# Download and install LM Studio
# Load your preferred model
# Start server on localhost:1234
```

#### Ollama
```bash
# Install Ollama
curl -fsSL https://ollama.ai/install.sh | sh

# Pull and run model
ollama pull llama3.1:8b-instruct
ollama serve
```

#### Oobabooga
```bash
# Clone and setup Oobabooga
git clone https://github.com/oobabooga/text-generation-webui
cd text-generation-webui
pip install -r requirements.txt
python server.py --api
```

## 🎯 Capabilities

### 🤖 Autonomous Actions

- **User Interaction**: Intelligent questioning and response handling
- **Web Research**: Dynamic information gathering and synthesis
- **Conversation Management**: Context-aware dialogue maintenance
- **Memory Operations**: Sophisticated history tracking and retrieval

### 🧠 Advanced Features

- **Context Awareness**: Maintains conversation context across sessions
- **Error Recovery**: Robust error handling and retry mechanisms
- **Memory Optimization**: Intelligent summarization and token management
- **Multi-Modal Communication**: Text-based interaction with future extensibility

## 🔧 Advanced Configuration

### Environment Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `LLM_SERVER_TYPE` | LLM server type | `lmstudio` |
| `API_URL` | LLM API endpoint | Required |
| `TEMPERATURE` | Response creativity | `0.8` |
| `MAX_TOKENS` | Maximum response length | `4000` |
| `DEBUG` | Debug mode | `false` |
| `EXTENDED_THINKING` | Enhanced reasoning | `false` |

### Performance Tuning

```env
# For faster responses
TEMPERATURE=0.7
MAX_TOKENS=2000

# For more creative responses
TEMPERATURE=0.9
MAX_TOKENS=6000

# For debugging
DEBUG=true
```

## 🧪 Usage Examples

### Basic Interaction

```python
# The agent autonomously:
1. Analyzes user input
2. Generates contextual thoughts
3. Makes intelligent decisions
4. Executes appropriate actions
5. Maintains conversation flow
```

### Advanced Scenarios

- **Research Assistant**: Web search and information synthesis
- **Conversation Partner**: Context-aware dialogue management
- **Task Automation**: Structured action execution
- **Knowledge Management**: Intelligent memory operations

## 🔍 Technical Deep Dive

### Memory Management System

The agent implements a sophisticated memory architecture:

- **Thought History**: Tracks reasoning processes
- **Response History**: Maintains conversation context
- **Conversation History**: Long-term dialogue memory
- **Intelligent Summarization**: Token-optimized context management

### Decision-Making Engine

```python
# JSON-structured decision format
{
    "command": {
        "name": "action_type",
        "args": {
            "parameter": "value"
        }
    }
}
```

### Error Handling

- **Connection Resilience**: Automatic retry mechanisms
- **JSON Validation**: Robust response parsing
- **Graceful Degradation**: Fallback strategies
- **Debug Logging**: Comprehensive error tracking

## 🤝 Contributing

We welcome contributions from the AI community! Please see our [Contributing Guidelines](CONTRIBUTING.md) for details.

### Development Setup

```bash
# Clone and setup development environment
git clone https://github.com/yourusername/mini-autogpt.git
cd mini-autogpt
pip install -r requirements.txt
python -m pytest tests/
```

### Code Style

- Follow PEP 8 guidelines
- Include comprehensive docstrings
- Add unit tests for new features
- Update documentation for API changes

## 📊 Performance Metrics

### System Requirements

| Component | Minimum | Recommended |
|-----------|---------|-------------|
| **RAM** | 8GB | 16GB+ |
| **Storage** | 10GB | 50GB+ |
| **CPU** | 4 cores | 8+ cores |
| **GPU** | Optional | NVIDIA RTX 3060+ |

### Performance Benchmarks

- **Response Time**: 2-5 seconds (depending on model)
- **Memory Usage**: 4-8GB RAM
- **Token Processing**: 2000-4000 tokens/second
- **Concurrent Sessions**: 1 (single-user design)

## 🔮 Roadmap

### Upcoming Features

- [ ] **Multi-Modal Support**: Image and audio processing
- [ ] **Plugin Architecture**: Extensible action system
- [ ] **Web Interface**: Browser-based interaction
- [ ] **API Endpoints**: RESTful API for integration
- [ ] **Multi-User Support**: Concurrent user management
- [ ] **Advanced Memory**: Vector-based memory storage

### Research Areas

- **Enhanced Reasoning**: Chain-of-thought improvements
- **Memory Optimization**: Advanced compression techniques
- **Action Planning**: Multi-step task execution
- **Context Understanding**: Deeper semantic analysis

## 📚 Documentation

- [API Reference](docs/API.md)
- [Architecture Guide](docs/ARCHITECTURE.md)
- [Deployment Guide](docs/DEPLOYMENT.md)
- [Troubleshooting](docs/TROUBLESHOOTING.md)

## 🏆 Acknowledgments

This project builds upon the groundbreaking work of:

- **Auto-GPT Community**: Inspiration and architectural concepts
- **LM Studio Team**: Local LLM deployment solutions
- **Telegram Bot API**: Communication infrastructure
- **Open Source AI Community**: Continuous innovation and support

## 📄 License

This project is licensed under the **MIT License** - see the [LICENSE](LICENSE) file for details.

## 🌟 Support

- **Issues**: [GitHub Issues](https://github.com/yourusername/mini-autogpt/issues)
- **Discussions**: [GitHub Discussions](https://github.com/yourusername/mini-autogpt/discussions)
- **Documentation**: [Wiki](https://github.com/yourusername/mini-autogpt/wiki)

---

<div align="center">

**Mini-AutoGPT**: *Empowering the future of autonomous AI, one conversation at a time.* 🚀

[⭐ Star this repository](https://github.com/yourusername/mini-autogpt) | [🐛 Report issues](https://github.com/yourusername/mini-autogpt/issues) | [💬 Join discussions](https://github.com/yourusername/mini-autogpt/discussions)

</div>
