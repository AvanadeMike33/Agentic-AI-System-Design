# Multi-Agent Technical Issue Analysis and Decision Support System

**Author:** Michele Giammarini  

## 1. Project Overview

This project implements a semi-autonomous multi-agent AI system
designed to investigate software engineering issues using real
GitHub data and Large Language Models (LLMs).

The system combines LLM-based reasoning, external API access,
persona-aware agent coordination, session memory, and operational
safety controls.

The workflow operates in read-only mode and does not perform
automated repository modifications or external publishing.

## 2. Research Question

Can LLM-powered agents support evidence-based technical
decision-making while maintaining transparent coordination,
controlled tool access, and human oversight?

## 3. System Architecture

The system consists of the following components:

### ClassifierAgent
- Uses an LLM to classify user requests.
- Identifies the request sector and language.
- Produces structured JSON output.
- Supports technical requests.

### TechAgent
- Uses an LLM to analyze real GitHub issues.
- Identifies potentially relevant issues.
- Generates technical summaries and reasoning.
- Reports limitations and uncertainty.
- Validates referenced issue numbers against retrieved data.

### Orchestrator
- Coordinates the multi-agent workflow.
- Performs persona-aware agent routing.
- Authorizes external tool access.
- Records workflow decisions.

### GitHubTool
- Retrieves public GitHub issues through the REST API.
- Excludes pull requests.
- Operates in read-only mode.

### SafetyGuard
- Validates incoming requests.
- Blocks unauthorized operations.
- Prevents automated publishing.

### MemoryManager
- Stores session-level interaction records.
- Tracks processing status and issue references.
- Supports workflow traceability.

## 4. Technologies

- Python
- OpenAI-compatible API
- Udacity LLM proxy
- GPT-4o-mini
- GitHub REST API
- Requests
- Jupyter Notebook

## 5. Installation

Install the project dependencies:

```bash
pip install openai requests
```

The exact dependency versions should be recorded in
`requirements.txt`.

## 6. API Configuration

The project uses the Udacity OpenAI-compatible endpoint:

https://openai.vocareum.com/v1

Configure the API key as an environment variable.

For Windows PowerShell:

```powershell
$env:UDACITY_OPENAI_API_KEY = Read-Host "Enter Udacity API key"
```

Never hardcode API credentials in the notebook.

## 7. Running the Project

1. Install the required dependencies.
2. Configure the Udacity API key.
3. Open `agentic_system.ipynb` in Jupyter Notebook.
4. Select **Kernel → Restart & Run All**.
5. Review the generated technical analysis and decision log.

The workflow requires network access to the Udacity LLM
endpoint and the public GitHub REST API.

## 8. Example Request

```text
Why does pandas groupby rolling correlation return incorrect values?
```

The workflow:

1. Validates the request.
2. Classifies the request using an LLM.
3. Selects TechAgent through persona-aware routing.
4. Authorizes read-only GitHub retrieval.
5. Retrieves real GitHub issues.
6. Generates an LLM-assisted technical analysis.
7. Saves the result in session memory.
8. Returns the response and decision log.

A recorded execution completed successfully and identified
GitHub issue #73279 as relevant.

## 9. Testing and Evaluation

The notebook includes tests for:

- LLM connection.
- LLM request classification.
- Real GitHub issue retrieval.
- LLM-powered technical analysis.
- Persona-aware routing.
- Input validation.
- Unauthorized action blocking.
- Session memory.
- End-to-end execution.
- Controlled GitHub API failure.

The recorded tests demonstrate functional execution but
do not constitute a formal accuracy or reliability benchmark.

## 10. Safety and Human Oversight

The system follows a controlled-autonomy approach.

- GitHub access is read-only.
- Unsupported requests receive controlled fallback responses.
- Unauthorized external actions are blocked.
- Tool failures are handled without fabricating issue evidence.
- Consequential external actions require human approval.

## 11. Limitations

- LLM classifications may be incorrect.
- GitHub retrieval covers a limited sample of recently updated issues.
- Retrieved issues may not be semantically relevant.
- LLM-generated reasoning is not independently verified.
- Session memory is not persistent.
- API availability may affect execution.
- Production reliability has not been established.

## 12. Future Improvements

Potential improvements include:

- Semantic GitHub issue search.
- Systematic relevance evaluation.
- Stronger JSON schema validation.
- Persistent memory and audit logging.
- Additional specialized agents.
- Human approval workflows.

## 13. References

Yao, S., Zhao, J., Yu, D., Du, N., Shafran, I.,
Narasimhan, K. R., & Cao, Y. (2023).
ReAct: Synergizing reasoning and acting in language models.
International Conference on Learning Representations.
https://mlanthology.org/iclr/2023/yao2023iclr-react/

GitHub REST API documentation:
https://docs.github.com/en/rest/issues/issues

Python documentation:
https://docs.python.org/3/
