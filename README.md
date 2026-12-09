# Jira LangChain Agent

A small command-line assistant that uses an LLM to choose among five Jira tools. The model sees business operations and their input schemas; the Jira client owns all REST API paths, authentication, and payloads.


## At a glance: the problem and the solution

**Problem:** Repeatedly searching for issues or creating routine Jira work items through a browser can slow down software-delivery workflows.

**What I built:** A Python command-line agent that uses Groq and LangChain tool calling to select between five Jira operations—read an issue, search with JQL, or create a Story, Bug or Task—while keeping authentication and Jira API requests inside a separate client layer.

**Evidence of work:** The repository includes mocked tests for the agent and Jira client, with passing GitHub Actions checks. **Live Jira/Groq execution and terminal screenshots are not yet verified**, and creating issues would require credentials and permission in a test Jira project.

**Why it matters:** Demonstrates agent tool selection, API abstraction and careful handling of actions that can change business records.

[Explore the five tools](#tools) · [Testing instructions](#tests) · [Demo guide](docs/PORTFOLIO_DEMO.md)

## Portfolio overview

**Application type:** Command-line Python agent with LLM-selected LangChain tools and Jira Cloud API integration.

**[Architecture and terminal demo guide](docs/PORTFOLIO_DEMO.md)** · **[Mocked test checks](https://github.com/Nhlaf/jira-langchain-tool-calling-agent/actions)**

**Verified:** The GitHub Actions workflow runs mocked Python tests without requiring Jira or Groq credentials. Live Jira execution and terminal screenshots have not yet been verified. This is a CLI agent, so a browser frontend is not required.


## Architecture

```text
User request
     |
     v
ChatGroq (tool-selection judge)
     | chooses a named tool and business-level arguments
     v
LangChain tool layer
     | calls a JiraClient method
     v
JiraClient (credentials, HTTP, endpoint paths, payloads, errors)
     |
     v
Jira Cloud REST API
     |
     v
Tool result -> LLM -> natural-language response
```

The LLM is responsible for interpreting intent and selecting a tool through LangChain's `bind_tools` interface. The agent executes the tool call requested by the model and returns its result to the model for a final explanation. There is no keyword-based router. The model does not construct Jira HTTP requests, endpoint paths, authentication headers, or Jira JSON payloads; those stay in `tools/jira_client.py`.

## Tools

- `get_issue_details(issue_key)`: retrieve details for an existing issue such as its summary, description, status, type, assignee, reporter, priority, and project.
- `search_issues(jql, max_results=50)`: search Jira with JQL and return up to 100 compact issue results.
- `create_story(project_key, summary, description)`: create a Jira Story.
- `create_bug(project_key, summary, description)`: create a Jira Bug.
- `create_task(project_key, summary, description)`: create a Jira Task.

Each create tool sets its Jira issue type internally. Descriptions are converted to Jira Cloud's Atlassian Document Format by the client.

## Project Structure

```text
jira-langchain-tool-calling-agent/
├── .env.example
├── .gitignore
├── .github/workflows/portfolio-checks.yml
├── requirements.txt
├── README.md
├── TOOLS_AND_QUESTIONS.md
├── docs/PORTFOLIO_DEMO.md
├── prompts/jira_agent_prompt.md
├── tools/
│   ├── __init__.py
│   ├── jira_client.py
│   └── jira_tools.py
├── agent/
│   ├── __init__.py
│   └── jira_agent.py
├── tests/
│   ├── test_agent.py
│   └── test_jira_client.py
└── main.py
```

`.env` is a local, ignored credentials file; it is **not** tracked in Git.

## Requirements and Setup

Python 3.11 or newer is required. The dependencies use LangChain's `ChatGroq.bind_tools` and `langchain_core.tools.tool` interfaces.

**GitHub Codespaces (Linux):**

```bash
git clone https://github.com/Nhlaf/jira-langchain-tool-calling-agent.git
cd jira-langchain-tool-calling-agent
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
cp .env.example .env
```

If the project is already open in Codespaces, skip `git clone` and change into the existing repository directory.

**Windows PowerShell:**

```powershell
git clone https://github.com/Nhlaf/jira-langchain-tool-calling-agent.git
cd jira-langchain-tool-calling-agent
py -3.11 -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
Copy-Item .env.example .env
```

Fill in your local `.env` file using the template copied above:

```env
JIRA_BASE_URL=https://your-domain.atlassian.net
JIRA_EMAIL=your-email@example.com
JIRA_API_TOKEN=your-api-token
GROQ_API_KEY=your-groq-api-key
GROQ_MODEL=llama-3.3-70b-versatile
```

Create `GROQ_API_KEY` in the Groq console. `GROQ_MODEL` is optional and defaults to `llama-3.3-70b-versatile`; select a model available to your Groq account that supports tool calling. The `.env` file is excluded from Git; never commit real credentials.

## Run

From the project directory with the virtual environment activated:

```bash
python main.py
```

Example requests:

```text
Tell me the details of SCRUM-123.
Search Jira for open tasks in SCRUM using JQL: project = SCRUM AND issuetype = Task AND statusCategory != Done
Create a story in SCRUM called "Payment history" with description "Show previous payments to customers."
Create a task in SCRUM called "Update payment validation" with description "Validate payment fields before submission."
Create a bug in SCRUM called "Payment button fails" with description "Submitting the payment form does not work."
```

For each model-selected operation, the CLI prints the selected tool name before the Jira operation runs. For example:

```text
User: Search Jira for open tasks in SCRUM using JQL: project = SCRUM AND issuetype = Task AND statusCategory != Done
Selected tool: search_issues
Executing Jira operation...
Assistant: Found 3 matching issues: SCRUM-12, SCRUM-9, SCRUM-3.
```

The assistant asks a follow-up when required information is missing rather than guessing. Tool arguments are generated by the model from the conversation; Jira confirms actual results.

## Tests

Tests mock HTTP and model responses; they do not require Jira credentials or an LLM API key. Run them before configuring external services:

```bash
python -m pytest
```

## Errors and Security

The CLI checks for `JIRA_BASE_URL`, `JIRA_EMAIL`, `JIRA_API_TOKEN`, and `GROQ_API_KEY` before starting and names missing settings. The Jira client translates authentication, permission, not-found, validation, network, and malformed-response failures into useful messages. Jira credentials are read only by the client layer; the model receives tool schemas and tool results, never secrets or HTTP implementation details.

The design intentionally separates intent from integration: LangChain gives the model callable business tools, while `JiraClient` alone knows how to communicate with Jira. Adding or changing an endpoint therefore does not require teaching the model Jira's REST API.