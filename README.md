# Sidekick — Agentic AI Desktop Assistant

Sidekick is an agentic AI assistant built with Python, LangChain, LangGraph, and Google Gemini. It can understand user requests, plan tasks, interact with web browsers, retrieve information, and work with files inside a controlled sandbox.

The project explores how AI agents can perform multi-step tasks using tools, maintain execution state, and involve humans when decisions require review.

## Features

- **Agentic task execution:** Processes user requests through an AI agent.
- **Task planning:** Uses a todo system to organize multi-step tasks.
- **Web browsing:** Interacts with websites using Playwright MCP.
- **Web search:** Retrieves information using Google Serper.
- **Wikipedia integration:** Looks up background information.
- **File operations:** Reads, creates, edits, and organizes files in the configured sandbox.
- **Human-in-the-loop:** Supports approval and rejection of configured actions.
- **Execution feedback:** Evaluates task completion against user-defined success criteria.
- **Gradio interface:** Provides a web-based chat interface and task progress panel.

## Technology Stack

| Component | Technology |
|---|---|
| Language | Python |
| AI model | Google Gemini |
| Agent framework | LangChain |
| Agent orchestration | LangGraph |
| User interface | Gradio |
| Browser automation | Playwright MCP |
| Tool integration | Model Context Protocol (MCP) |
| Web search | Google Serper |
| Validation | Pydantic |

## Project Structure

```text
Sidekick/
├── app.py
├── sidekick.py
├── sidekick_tools.py
├── styles.py
├── sidekick.ipynb
├── requirements.txt
├── .env.example
├── .gitignore
└── sandbox/
```

## Prerequisites

- Python 3.13
- Node.js and npm
- Google Gemini API key
- Google Serper API key

Node.js is required for the MCP servers launched through `npx`.

## Installation

### 1. Clone the repository

```bash
git clone https://github.com/PRANEESHKNK/Sidekick.git
cd Sidekick
```

### 2. Create a virtual environment

```bash
python -m venv .venv
```

Activate it on Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

### 3. Install dependencies

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### 4. Configure environment variables

Create a local `.env` file using the example:

```powershell
Copy-Item .env.example .env
```

Add your API credentials:

```env
GEMINI_API_KEY=your_gemini_api_key
SERPER_API_KEY=your_serper_api_key

PUSHOVER_TOKEN=
PUSHOVER_USER=
```

Never commit your actual `.env` file or expose API credentials.

### 5. Run Sidekick

```bash
python app.py
```

Open the local Gradio URL displayed in your terminal.

## Human-in-the-Loop

Sidekick includes a human-in-the-loop mechanism using LangChain middleware.

Configured actions can interrupt execution and request human review. The interface provides approval and rejection controls so the user can decide whether the pending action should proceed.

## Security and Limitations

- File operations are configured around a dedicated sandbox directory.
- API credentials are stored in environment variables.
- Human approval is currently configured for selected actions, including push notifications and human-help requests.
- Not every browser or filesystem operation currently requires approval.
- Browser automation and external integrations should be tested carefully before use with sensitive data.
- This is an actively developed portfolio project, not a fully production-hardened application.

## Future Improvements

- Risk-based approval policies for sensitive tool operations.
- Improved execution logging and observability.
- Persistent conversation memory.
- Better error handling and recovery.
- Automated testing.
- More robust security controls and deployment configuration.

## Author

**Kolachana Praneesh**

B.Tech — Computer Science and Engineering  
VIT-AP University

GitHub: [PRANEESHKNK](https://github.com/PRANEESHKNK)

---

*Sidekick is an independent project exploring practical agentic AI systems and human-controlled automation.*
