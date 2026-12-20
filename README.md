# Agentic SOC Engine – AI-Powered Security Operations Platform

## AI-Powered Cybersecurity & Security Operations Platform

An AI-powered Security Operations Center (SOC) platform designed to assist organisations in analysing security alerts, investigating suspicious activities, assessing security risks, and managing security incidents through coordinated AI agents and intelligent tool execution.

The platform integrates a Streamlit security dashboard, FastAPI backend, specialized AI agents, security analysis tools, investigation workflows, SQLite-based memory, and a human approval mechanism into one project.

## Core Capabilities

- **AI Security Assistant:** Provides a chatbot interface for security-related questions and investigation support.
- **Security Alert Analysis:** Analyses security alerts and identifies potentially suspicious activities.
- **Login Activity Analysis:** Examines login activity for unusual or suspicious behaviour.
- **Email Analysis:** Analyses suspicious emails and identifies potential phishing indicators.
- **File Security Analysis:** Supports security analysis of submitted file information.
- **Threat Intelligence:** Checks available threat indicators against suspicious activity.
- **Risk Assessment:** Evaluates investigation findings and assigns risk levels.
- **Incident Management:** Stores and retrieves investigation records.
- **Human Approval:** Requires human approval before proceeding with supported response actions.
- **Incident Reporting:** Generates structured incident reports based on investigation findings.
- **Investigation History:** Maintains investigation information using SQLite-based memory.
- **Multi-Agent Workflow:** Coordinates seven specialized agents to process security investigations.
- **API and Monitoring:** Provides FastAPI endpoints for supported investigation, incident, monitoring, chat, and notification operations.

The current implementation uses synthetic security events and local investigation workflows. It is an academic project prototype, not a production real-time SOC monitoring system.

## System Architecture

```mermaid
flowchart TD
    A[Security Event] --> B[Streamlit SOC Dashboard]
    B --> C[Sentinel AI Assistant]
    C --> D[Coordinator Agent]

    D --> E[Security Triage Agent]
    E --> F[Threat Intelligence Agent]
    F --> G[Security Investigation Agent]
    G --> H[Risk Assessment Agent]
    H --> I[Security Decision Agent]

    I --> J{Human Approval Required?}

    J -->|Approved| K[Incident Response & Reporting Agent]
    J -->|Rejected| L[Investigation Closed]

    K --> M[Incident Storage]
    K --> N[Notification]
    K --> O[Incident Report]

    P[Security Tool Registry] --- D
    P --- E
    P --- F
    P --- G
    P --- H

    Q[SQLite Memory] --- M
    R[FastAPI Backend] --- D
    R --- C
    R --- M
```

### Workflow Explanation

1. **Security event input:** The application receives a supported security event, such as suspicious login activity, an email, a file, or a security alert.
2. **Request processing:** The AI assistant and Coordinator Agent process the request and identify the appropriate investigation workflow.
3. **Security triage:** The Security Triage Agent evaluates and classifies the available event information.
4. **Threat intelligence:** The Threat Intelligence Agent checks available threat indicators.
5. **Investigation:** The Security Investigation Agent gathers and evaluates relevant evidence using registered tools.
6. **Risk assessment:** The Risk Assessment Agent evaluates findings and determines the risk level.
7. **Security decision:** The Security Decision Agent formulates a recommended action.
8. **Human approval:** The proposed response is presented for human approval or rejection.
9. **Incident response:** When approved, the Incident Response & Reporting Agent handles supported response and reporting operations.
10. **Memory and reporting:** Investigation information is stored and can be retrieved for history and reporting.

## Multi-Agent Architecture

| Agent | Responsibility |
|---|---|
| Coordinator Agent | Coordinates security investigation workflows and tool execution. |
| Security Triage Agent | Classifies incoming security events and identifies investigation priorities. |
| Threat Intelligence Agent | Checks available threat indicators and related information. |
| Security Investigation Agent | Investigates suspicious activities and collects supporting evidence. |
| Risk Assessment Agent | Evaluates findings and determines security risk levels. |
| Security Decision Agent | Analyses investigation results and recommends response decisions. |
| Incident Response & Reporting Agent | Handles supported response operations and generates incident reports. |

The agents operate within the coordinated LangGraph investigation workflow. The application provides an integrated assistant and dashboard rather than requiring separate interfaces for individual agents.

## Integrated Tools

| Tool | Purpose |
|---|---|
| `analyze_security_alert` | Analyses security alerts and identifies suspicious indicators. |
| `analyze_login_activity` | Examines login activity for unusual behaviour. |
| `analyze_email` | Analyses suspicious emails and potential phishing indicators. |
| `check_threat_intelligence` | Checks available threat intelligence indicators. |
| `retrieve_security_logs` | Retrieves available security log information. |
| `analyze_file` | Performs supported file security analysis. |
| `score_risk` | Calculates and evaluates security risk. |
| `store_incident` | Stores investigation and incident information. |
| `retrieve_incidents` | Retrieves previously stored incident records. |
| `create_notification` | Creates notification requests. |
| `generate_incident_report` | Generates structured incident reports. |
| `execute_security_workflow` | Executes supported security workflow operations. |

The Tool Registry maintains the registered tools available to the Coordinator Agent. These tools support investigation, analysis, risk assessment, incident management, notification, and reporting operations.

## Milestone & Requirements Verification

### Milestone 1 — Agent Environment Setup & Foundation Development

**Work completed / project components:**

- Established the Python-based project structure.
- Configured the project environment and dependencies.
- Integrated Groq API connectivity for AI-assisted functionality.
- Developed the initial Streamlit application foundation.
- Established the foundational Coordinator Agent and security analysis tools.
- Created synthetic security data for investigation workflows.

**Evidence:** `src/agentic_soc_engine/`, `config.py`, `llm.py`, `ui/app.py`, and the initial agent and tool modules.

### Milestone 2 — Tool Integration & Intelligent Action Execution

**Work completed / project components:**

- Developed a centralized security Tool Registry.
- Integrated security alert analysis.
- Added suspicious email and login activity analysis.
- Integrated threat intelligence checking.
- Expanded the system with file analysis and security log retrieval.
- Added risk scoring, incident storage, and incident retrieval.
- Integrated notification, reporting, and workflow execution tools.
- Added automated tests for supported tool functionality.

**Evidence:** `src/agentic_soc_engine/tools/`, `agents/coordinator.py`, and the tool-related test modules.

### Milestone 3 — Agent Coordination & Memory Management

**Work completed / project components:**

- Developed seven specialized security agent roles.
- Implemented coordinated security investigation workflows using LangGraph.
- Added typed investigation state management.
- Integrated short-term investigation state handling.
- Implemented SQLite-based memory for supported investigation persistence and retrieval.
- Added investigation evidence, risk assessment, decision-making, and approval routing.
- Integrated human approval before supported response actions.

**Evidence:** `src/agentic_soc_engine/agents/`, `workflows/security_investigation_graph.py`, `memory/investigation_state.py`, and `memory/sqlite_memory.py`.

### Milestone 4 — Workflow Automation & Decision Intelligence + Enterprise API, Dashboard & Deployment

**Work completed / project components:**

- Developed the security investigation and response workflow.
- Added human approval and rejection handling.
- Integrated incident reporting and notification request functionality.
- Developed FastAPI endpoints for supported chat, investigation, incident, monitoring, and notification operations.
- Added investigation history and dashboard components.
- Integrated agent activity and investigation evidence views.
- Established API middleware and request validation components.
- Added automated testing and project verification.

**Evidence:** `src/agentic_soc_engine/api/`, `src/agentic_soc_engine/ui/`, `src/agentic_soc_engine/workflows/`, and `src/agentic_soc_engine/memory/`.

**Testing Status:** Automated tests have been developed and executed throughout the project milestones. Record the latest actual test results before final submission. Passing tests verify the tested cases and do not independently establish production readiness or live enterprise monitoring.

## Technology Stack

| Layer | Technology |
|---|---|
| Frontend | Streamlit |
| Backend | Python, FastAPI, Uvicorn |
| AI Model Integration | Groq API |
| Agent Framework | LangChain |
| Multi-Agent Workflow | LangGraph |
| Tool Integration | Python-based Tool Registry |
| Data Storage | SQLite |
| Data Validation | Pydantic |
| Testing | Pytest |
| Development | Python Virtual Environment, PowerShell, VS Code |
| Version Control | Git and GitHub |

## Repository Structure

```text
Agentic-SOC-Engine/
│
├── README.md
├── pyproject.toml
├── requirements.txt
├── .env.example
│
├── src/
│   └── agentic_soc_engine/
│       │
│       ├── agents/
│       │   ├── base.py
│       │   ├── coordinator.py
│       │   ├── decision.py
│       │   ├── investigation.py
│       │   ├── response_reporting.py
│       │   ├── risk_assessment.py
│       │   ├── threat_intelligence.py
│       │   └── triage.py
│       │
│       ├── api/
│       │   ├── app.py
│       │   ├── dependencies.py
│       │   ├── middleware.py
│       │   ├── schemas.py
│       │   └── routes/
│       │       ├── chat.py
│       │       ├── incidents.py
│       │       ├── investigations.py
│       │       ├── monitoring.py
│       │       └── notifications.py
│       │
│       ├── tools/
│       │   ├── alert_analysis.py
│       │   ├── email_analysis.py
│       │   ├── file_analysis.py
│       │   ├── incident_report.py
│       │   ├── incident_retrieval.py
│       │   ├── incident_storage.py
│       │   ├── login_analysis.py
│       │   ├── notification.py
│       │   ├── registry.py
│       │   ├── risk_scoring.py
│       │   ├── security_log_retrieval.py
│       │   ├── threat_intelligence.py
│       │   └── workflow_execution.py
│       │
│       ├── workflows/
│       │   ├── chat_graph.py
│       │   └── security_investigation_graph.py
│       │
│       ├── memory/
│       │   ├── investigation_state.py
│       │   └── sqlite_memory.py
│       │
│       ├── ui/
│       │   ├── app.py
│       │   ├── conversation.py
│       │   ├── platform_session.py
│       │   └── platform_views.py
│       │
│       └── data/
│           ├── synthetic_security_logs.json
│           └── synthetic_threat_indicators.json
│
└── tests/
    └── Supporting automated test modules
```

The repository structure above represents the main project modules. Additional configuration, test, and supporting files may also be present.

## Local Setup & Quick Start

### 1. Clone the repository

```powershell
git clone https://github.com/Madhukiran098/agentic-soc-engine.git
cd Agentic-SOC-Engine
```

### 2. Create a virtual environment

```powershell
python -m venv .venv
```

### 3. Activate the virtual environment

```powershell
.\.venv\Scripts\Activate.ps1
```

### 4. Install dependencies

```powershell
python -m pip install -r requirements.txt
```

### 5. Configure environment variables

Create a `.env` file using `.env.example` as a reference and provide the required Groq API configuration.

Keep API keys and other secrets private. Never commit your `.env` file to GitHub.

### 6. Start the Streamlit application

```powershell
python -m streamlit run src/agentic_soc_engine/ui/app.py
```

Open the application in your browser:

`http://localhost:8501`

### 7. Access the FastAPI backend

When the API server is configured and running, its interactive documentation is available at:

`http://127.0.0.1:8000/docs`

Use the actual API startup configuration provided by the project.

## Testing and Verification

Run the available automated tests from the project root:

```powershell
python -m pytest -v
```

Verify the following before final submission:

- Streamlit application startup.
- AI assistant interaction.
- Security alert analysis.
- Suspicious email analysis.
- Login activity analysis.
- File security analysis.
- Threat intelligence checking.
- Security risk assessment.
- Multi-agent investigation workflow.
- Investigation state and memory management.
- Human approval and rejection handling.
- Incident storage and retrieval.
- Notification request functionality.
- Incident report generation.
- Supported FastAPI endpoints.

Report the actual test results obtained during verification.

## Security and Data Safety

- Keep Groq API keys and environment secrets private.
- Use `.env` for local configuration and exclude it from version control.
- The current project uses synthetic security events and threat indicators.
- Do not represent synthetic data as real organisational security telemetry.
- Human approval is required before supported response actions.
- Rejecting an investigation response should not trigger the approved response workflow.
- Preserve investigation records and existing SQLite data.
- Do not claim production real-time monitoring, live threat intelligence integrations, or automatic enterprise remediation unless those capabilities are independently implemented and verified.

## Project Documentation

- `README.md` — project overview, architecture, milestones, and setup.
- `pyproject.toml` — project configuration and development dependencies.
- `requirements.txt` — Python dependencies.
- `.env.example` — example environment configuration.
- `src/agentic_soc_engine/agents/` — specialized AI agent modules.
- `src/agentic_soc_engine/tools/` — security tools and tool registry.
- `src/agentic_soc_engine/workflows/` — chat and security investigation workflows.
- `src/agentic_soc_engine/memory/` — investigation state and SQLite memory.
- `src/agentic_soc_engine/api/` — FastAPI application and API routes.
- `src/agentic_soc_engine/ui/` — Streamlit application and dashboard components.
- `src/agentic_soc_engine/data/` — synthetic security logs and threat indicators.

## Project Objective

To develop an AI-powered Security Operations Center platform that combines multiple specialized AI agents, intelligent security tools, investigation workflows, risk assessment, human approval, and incident reporting into one integrated application. The system aims to assist security teams in understanding suspicious activities, evaluating potential threats, and making informed security decisions through coordinated AI-assisted investigation and human oversight.
