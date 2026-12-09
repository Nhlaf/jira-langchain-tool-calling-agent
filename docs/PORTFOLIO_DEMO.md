# Demonstration and visual evidence

## Architecture

```mermaid
flowchart LR
    Q[Command line user request] --> L[LLM tool selection]
    L --> T[LangChain tool schema]
    T --> J[JiraClient]
    J --> API[Jira Cloud API]
    API --> J
    J --> T
    T --> L
    L --> O[CLI answer]
```

## Screenshots to capture

Use a test Jira project and safe, fictional issues. Save real screenshots to `docs/screenshots/`:

1. `terminal-request.png` — CLI request and agent response.
2. `tool-selection.png` — selected tool name or trace, without API credentials.
3. `jira-result.png` — matching issue in a demo Jira project.
4. `tests.png` — passing pytest output or green GitHub Actions run.

A UI is not required for a command-line agent; demonstrate the tool-selection boundary, Jira API call, and result instead.

## Verification

```bash
python -m pip install -r requirements.txt
python -m pytest -q
```

The GitHub Actions workflow runs mocked unit tests with no Jira credentials. Full live integration requires your own test Jira site and LLM account. Do not commit Jira API tokens or show private project issue data in demos.
