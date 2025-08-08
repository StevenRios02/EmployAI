# Life-Scheduler Project

An AI-driven scheduling application that uses sophisticated n8n workflows to parse work schedules from images (OCR) and intelligently plan users' weekly schedules.

## Architecture Overview

### Core Philosophy
- **n8n is the Brain**: All complex automation and scheduling logic lives within n8n workflows
- **Backend is the Bridge**: Node.js server provides secure endpoints to trigger n8n workflows
- **Multi-Agent Development**: Claude agents collaborate to build and orchestrate the system

### Technology Stack
- **Automation Engine**: n8n workflows for OCR, AI scheduling, and integrations
- **Frontend**: React (Vite) for user interface
- **Backend**: Node.js (Express) API bridge to n8n
- **Deployment**: Docker Compose with NGINX
- **Version Control**: Git with Conventional Commits

## Project Structure

```
/life-scheduler
├── /backend          # Node.js Express API (bridge to n8n)
├── /frontend         # React (Vite) user interface
├── /n8n-workflows    # n8n workflow definitions and exports
├── /infra            # Docker Compose, NGINX configs
├── /docs             # Project documentation and agent specs
│   ├── CLAUDE.md     # Main project context
│   └── /agents       # Agent specifications
├── /scripts          # Build and deployment scripts
└── README.md         # This file
```

## Multi-Agent Architecture

The project uses specialized Claude agents that collaborate to build different components:

### Agent Roles
- **Project Architect**: Strategic planner and team coordinator
- **n8n Workflow Builder**: Specialist for building automation workflows
- **Backend API Bridge**: Node.js server and API specialist
- **Frontend UI Builder**: React interface specialist
- **DevOps Infrastructure**: Docker, NGINX, and deployment specialist
- **Git Version Controller**: Version control and repository management

### Agent Collaboration Flow
1. **Architect Agent** analyzes requirements and creates execution plans
2. **n8n Workflow Agent** builds core automation workflows
3. **Backend Agent** creates API endpoints to trigger workflows
4. **Frontend Agent** builds React components for user interaction
5. **DevOps Agent** handles containerization and deployment
6. **Git Agent** manages version control and releases

## Core Features

### Primary Capabilities
- **Schedule Parsing**: OCR extraction from work schedule images
- **AI Planning**: Intelligent weekly schedule optimization
- **Calendar Integration**: Google Calendar synchronization (Work & Personal)
- **Multi-Agent Development**: Coordinated agent-based development workflow

### n8n Workflows
- **schedule-parser**: OCR processing of schedule images
- **life-planner**: AI-driven weekly schedule optimization
- **calendar-sync**: Google Calendar integration workflows

## Getting Started

### Development Setup
1. Clone the repository
2. Navigate to `/life-scheduler`
3. Set up individual components (backend, frontend, n8n)
4. Use Docker Compose for full deployment

### Agent Development
1. Review agent specifications in `/docs/agents/`
2. Follow the multi-agent workflow for feature development
3. Ensure all complex logic remains in n8n workflows
4. Use backend only as a bridge to trigger workflows

## Documentation

- **Project Context**: See `/docs/CLAUDE.md` for detailed project instructions
- **Agent Specs**: Individual agent capabilities in `/docs/agents/`
- **Workflow Docs**: n8n workflow documentation in `/n8n-workflows/`

## Contributing

This project follows a multi-agent development approach:
1. Use the **Project Architect** agent for planning new features
2. Assign specialized agents based on component requirements
3. Maintain the principle that n8n workflows contain core logic
4. Follow Conventional Commits for version control

---

Built with Claude agents orchestrating n8n workflows for intelligent scheduling automation.