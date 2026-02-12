# RAG Evaluation Cookbooks (Langfuse + RAGAS)

A collection of Jupyter notebook cookbooks demonstrating RAG evaluation patterns using **Langfuse** and **RAGAS**. These notebooks provide:

- End-to-end RAG evaluation workflows
- **RAGAS** metrics (Faithfulness, Answer Relevancy, Context Precision)
- **Langfuse** integration for tracing and experiment tracking
- **LangChain** callback support via `langfuse.langchain.CallbackHandler`

## Notebooks

| Notebook                                                                         | Description                                                                                                                                                                      |
| -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [experiment_ragas_metrics.ipynb](cookbooks/experiment_ragas_metrics.ipynb)       | **Langfuse Experiments with RAGAS** — Run structured experiments using `langfuse_client.run_experiment()` with RAGAS metrics on the FIQA dataset. Ideal for CI/CD quality gates. |
| [trace_evaluation_with_ragas.ipynb](cookbooks/trace_evaluation_with_ragas.ipynb) | **Offline Trace Evaluation** — Retrieve existing Langfuse traces and evaluate them with RAGAS metrics after-the-fact. Useful for production trace analysis.                      |

## Quickstart

### Prerequisites

- Linux, macOS, or WSL on Windows
- Git or GitHub CLI (to clone this repository)
- Python 3.11+ (via [pyenv](https://github.com/pyenv/pyenv) recommended)
- [uv](https://github.com/astral-sh/uv) package manager
- VS Code (recommended for notebooks and debugging)

### One-time Computer Setup

```bash
# Install pyenv (if not already installed)
curl https://pyenv.run | bash

# Add pyenv to your shell (add to ~/.bashrc or ~/.zshrc)
export PYENV_ROOT="$HOME/.pyenv"
[[ -d $PYENV_ROOT/bin ]] && export PATH="$PYENV_ROOT/bin:$PATH"
eval "$(pyenv init -)"

# Restart your shell or run:
exec "$SHELL"

# Install Python 3.12
pyenv install 3.12
pyenv global 3.12

# Install uv (if not already installed)
curl -LsSf https://astral.sh/uv/install.sh | sh
```

### First Time Project Setup

```bash
# Set Python version and create virtual environment
pyenv local 3.12
uv venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate

# Install dependencies with notebook support
uv sync --extra notebook

# Configure environment variables
cp .env.example .env  # fill in your API keys
```

### Running Notebooks

In VS Code:

1. Open a notebook from `cookbooks/`
1. Click "Select Kernel" in the top-right
1. Choose "Python Environments" → `.venv (Python 3.12)`
1. Run cells sequentially

## External Services

| Service      | Required | Setup Guide                           | Description                             |
| ------------ | -------- | ------------------------------------- | --------------------------------------- |
| **Langfuse** | ✅ Yes    | [Setup Guide](docs/setup-langfuse.md) | Observability, experiments, and scoring |
| **OpenAI**   | ✅ Yes    | [Setup Guide](docs/setup-openai.md)   | LLM for generation and RAGAS evaluation |

### Required Environment Variables

```bash
# Langfuse (required)
LANGFUSE_PUBLIC_KEY=pk-...
LANGFUSE_SECRET_KEY=sk-...
LANGFUSE_BASE_URL=https://cloud.langfuse.com

# OpenAI (required for notebooks)
OPENAI_API_KEY=sk-...
```

## VS Code Integration

### Recommended Extensions

This repository includes recommended VS Code extensions in `.vscode/extensions.json`. When you open the project, VS Code will prompt you to install them.

### Context7 MCP Server

The repository includes a [Context7 MCP](https://mcp.context7.com/) configuration for enhanced Copilot assistance with up-to-date library documentation.

**Setup:**

1. Open VS Code in this workspace
1. The MCP configuration is in `.vscode/mcp.json`
1. Start the MCP server:
   - Press `Ctrl+Shift+P` (or `Cmd+Shift+P` on macOS)
   - Type "MCP: List Servers" and select it
   - Click "Start" next to the Context7 server
1. When prompted, enter your Context7 API key (cached securely for future sessions)

**Usage:**

- Context7 provides Copilot with current documentation for libraries like LangChain, RAGAS, and Langfuse
- Use `/context7` in Copilot Chat to explicitly query library documentation

### Debug Configurations

Pre-configured debug settings are available in `.vscode/launch.json`:

- **Python: Current File** — Debug the active Python file
- **Python Debugger: Jupyter** — Debug Jupyter notebooks
- **Attach to Kernel** — Attach to a running Jupyter kernel

## License

MIT
