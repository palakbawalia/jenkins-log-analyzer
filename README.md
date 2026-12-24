# AI-Powered Jenkins Log Analyzer

An AI-powered Python CLI tool designed to automate the initial analysis of Jenkins CI/CD build failures using Large Language Models (LLMs) and LangChain.

The application classifies build failures, identifies potential root causes, and recommends corrective actions to help developers troubleshoot CI/CD pipelines.

## Problem Statement

Manually analyzing lengthy Jenkins build logs can be time-consuming. This project demonstrates how AI can assist developers in identifying build failures and generating actionable troubleshooting recommendations.

## Key Features

- AI-powered build failure classification.
- Category-specific root cause analysis.
- Suggested fixes for build failures.
- Local LLM integration using Ollama and Llama 3.2.
- Alternative LLM provider integration using Anthropic Claude.
- Structured prompt engineering using LangChain.
- LLM response normalization and validation.
- Error handling for missing files, empty logs and unavailable LLM services.
- Automated testing using pytest.
- Secure API key management using environment variables.

## Supported Failure Categories

| Category | Description |
|---|---|
| Compile Error | Compilation and source code errors |
| Test Failure | Failed unit or integration tests |
| Dependency Issue | Missing or unresolved dependencies |
| Timeout | Build or service execution timeouts |

Unrelated inputs and unexpected classification responses are handled separately.

## System Architecture

```text
Jenkins Build Log
        |
        v
Log Reader and Validation
        |
        v
LLM Failure Classification
        |
        v
Category-Specific Prompt
        |
        v
LLM Root Cause Analysis
        |
        v
Root Cause + Suggested Fix
```

## Technology Stack

| Component | Technology |
|---|---|
| Programming Language | Python 3.13 |
| LLM Framework | LangChain |
| Local LLM | Ollama, Llama 3.2 |
| Cloud LLM | Anthropic Claude API |
| CI/CD Platform | Jenkins |
| Testing | pytest |
| Configuration | python-dotenv |
| Version Control | Git and GitHub |

## Project Structure

```text
jenkins-log-analyzer/
├── main.py
├── llm_client.py
├── requirements.txt
├── pytest.ini
├── .gitignore
├── README.md
├── sample_logs/
└── tests/
    └── test_main.py
```

## Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/palakbawalia/jenkins-log-analyzer.git
cd jenkins-log-analyzer
```

### 2. Create a virtual environment

```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure the local LLM

Install Ollama from https://ollama.com and download the model:

```bash
ollama pull llama3.2
```

Ensure Ollama is running before executing the application.

## Usage

Analyze a Jenkins build log:

```bash
python main.py sample_logs/jenkins_real_compile_error.log
```

Analyze a timeout failure:

```bash
python main.py sample_logs/jenkins_real_timeout.log
```

The application generates a report containing:

- Failure category
- Potential root cause
- Suggested corrective action

## LLM Provider Configuration

The application supports two LLM providers, configured through `LLM_PROVIDER` in `llm_client.py`.

### Ollama (Default)

- Runs locally.
- No API key required.
- Used for development and analysis testing.

### Anthropic Claude

Set the provider to `claude` and create a `.env` file containing:

```env
ANTHROPIC_API_KEY=your-api-key
```

Never commit the `.env` file to GitHub.

The Claude integration is implemented, and the original project documentation reports successful API connectivity and authentication. Full end-to-end analysis testing with Claude remains pending.

## Testing

Run the automated test suite:

```bash
pytest
```

The test suite covers:

- Valid log file reading
- Missing and empty files
- Classification response validation
- Unexpected LLM responses
- Unrelated input handling

LLM calls are mocked during automated testing.

## Technical Design Decisions

- **Modular architecture:** Separates LLM communication from application logic.
- **Provider abstraction:** Allows switching between local and cloud LLMs.
- **Prompt engineering:** Uses category-specific prompts for targeted analysis.
- **Deterministic classification:** Uses temperature 0 to reduce classification variability.
- **Output validation:** Validates model responses before further processing.
- **Human-in-the-loop:** Suggested fixes require human review and are never applied automatically.

## Sample Logs

The repository includes handwritten examples and anonymized Jenkins console logs generated using simulated build failures.

These logs demonstrate compilation errors, dependency issues, test failures and timeouts without requiring access to production CI/CD systems.

## Limitations

- Currently supports four build failure categories.
- LLM-generated explanations may be inaccurate.
- Large log files may exceed the model's context window.
- Claude end-to-end testing remains pending.
- Sensitive information should be removed from logs before sending them to external LLM providers.

## Disclaimer

This project is intended for educational and demonstration purposes. AI-generated recommendations should be reviewed by a developer before implementation.