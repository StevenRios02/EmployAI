# CLAUDE.md - Life-Scheduler Project

## <system_context>

### Overview and Purpose
This project is a "Scheduler" web application. Its core logic is powered by a sophisticated n8n workflow: It is used for parsing a work schedule from an image (OCR), and its main purpose is an "AI Scheduler Agent" to intelligently plan the user's week. The system is built on a multi-agent architecture where Claude agents build and orchestrate these n8n workflows.

### Core Technologies
- **n8n:** Powers ALL automation, including OCR and AI-driven scheduling.
- **Frontend:** React (Vite) for the UI.
- **Backend:** Node.js (Express) API to act as a bridge to the n8n workflows.
- **Deployment:** Docker Compose with NGINX.
- **Version Control:** Git, GitHub, Conventional Commits.

### Core Principles
- **n8n is the Brain:** All complex automation and scheduling logic lives within n8n workflows.
- **Backend is the Bridge:** The Node.js server's primary role is to provide secure endpoints for the frontend to trigger the n8n workflows.

---

## The Agent Stack

### <file_map>
- **.claude/agents/architect_agent.md**: The team lead and planner.
- **.claude/agents/n8n_workflow_agent.md**: The specialist for building BOTH n8n workflows.
- **.claude/agents/backend_agent.md**: The API and server specialist.
- **.claude/agents/frontend_agent.md**: The UI specialist.
- **.claude/agents/devops_agent.md**: The infrastructure specialist.
- **.claude/agents/git_agent.md**: The version control specialist.