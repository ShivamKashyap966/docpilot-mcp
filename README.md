# DocPilot MCP

DocPilot MCP is a command-line interface application that enables interactive chat capabilities with AI models through the Anthropic API. The application supports document retrieval, command-based prompts, and extensible tool integrations via the MCP (Model Context Protocol) architecture.

## Prerequisites

- Python 3.10 to 3.13
- Anthropic API Key

## Setup

### Step 1: Configure the environment variables

1. Copy `.env.example` to `.env` in the project root and add your API key:

```bash
cp .env.example .env
```

```
CLAUDE_MODEL="claude-sonnet-4-20250514"
ANTHROPIC_API_KEY=""  # Enter your Anthropic API secret key
USE_UV=1              # Set to 0 if not using uv
```

### Step 2: Install dependencies

#### Option 1: Setup with uv (Recommended)

[uv](https://github.com/astral-sh/uv) is a fast Python package installer and resolver.

1. Install uv, if not already installed:

```bash
pip install uv
```

2. Create and activate a virtual environment:

```bash
uv venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate
```

3. Install dependencies:

```bash
uv pip install -e .
```

4. Run the project

```bash
uv run main.py
```

#### Option 2: Setup without uv

1. Create and activate a virtual environment:

```bash
python -m venv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate
```

2. Install dependencies, and set `USE_UV=0` in the `.env` file:

```bash
pip install "anthropic<1" python-dotenv prompt-toolkit "mcp[cli]>=1.8.0,<2" "certifi==2026.10.18"
```

3. Run the project

```bash
python main.py
```

## Usage

### Basic Interaction

Simply type your message and press Enter to chat with the model.

### Document Retrieval

Use the @ symbol followed by a document ID to include document content in your query:

```
> Tell me about @deposition.md
```

### Commands

Use the `/` prefix to execute prompts defined in the MCP server:

```
> /format deposition.md
> /summarize report.pdf
```

Commands will auto-complete when you press Tab.

## Implemented MCP Features

### Tools (`mcp_server.py`)
- `read_doc_contents`: Read the contents of a document by ID.
- `edit_document`: Replace text inside a document by ID.

### Resources (`mcp_server.py`)
- `docs://documents`: Returns the list of available document IDs as JSON.
- `docs://documents/{doc_id}`: Returns the plain-text contents of a specific document.

### Prompts (`mcp_server.py`)
- `format`: Rewrites a document in Markdown format using `edit_document`.
- `summarize`: Reads a document with `read_doc_contents` and produces a concise summary.

### Client (`mcp_client.py`)
- `list_tools`, `call_tool`, `list_prompts`, `get_prompt`, and `read_resource` connected over stdio transport.

## Development

### Adding New Documents

Edit the `mcp_server.py` file to add new documents to the `docs` dictionary.
