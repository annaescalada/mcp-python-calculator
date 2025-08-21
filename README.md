# 🧮 MCP Python Calculator

A minimal **Model Context Protocol (MCP)** server in Python.
This server exposes:

* A tool `add(a, b)` to sum two integers.
* A resource `greeting://{name}` that returns a personalized greeting.

Useful as a starting point to learn how to build MCP servers.

---

## 🚀 Setup

1. Clone the repo and move into it:

```bash
git clone https://github.com/your-user/mcp-python-calculator.git
cd mcp-python-calculator
```

2. Create and activate a virtual environment:

```bash
python3 -m venv venv
source venv/bin/activate   # macOS/Linux
venv\Scripts\activate      # Windows (PowerShell)
```

3. Install dependencies:

```bash
pip install -r requirements.txt
```

---

## ▶️ Run the server

```bash
mcp run -t sse server.py
```

This starts the MCP server on:

```
http://127.0.0.1:8000/sse
```

---

## 🔎 Test with curl

### Add two numbers

```bash
curl http://127.0.0.1:8000/sse
```

(you will see streaming events)

### Greeting resource

```bash
# Example resource
python -c 'from server import get_greeting; print(get_greeting("Anna"))'
```

---

## 🛠 VS Code integration (optional)

Create `.vscode/mcp.json`:

```json
{
  "servers": {
    "calculator": {
      "command": "/absolute/path/to/venv/bin/mcp",
      "args": ["run", "-t", "sse", "server.py"],
      "transport": "sse"
    }
  }
}
```

When MCP support is enabled in Copilot, it will detect this server and expose the `add` tool.

---
