# Alexander Shaikhanov

**AI-Native Software Engineer · Senior Backend Engineer**

16+ years in software engineering, with a strong foundation in backend systems, architecture, and distributed systems. I build production software and engineering workflows where AI agents can contribute safely, predictably, and with verifiable results.

My focus is not just using coding agents to generate code. It is designing the architecture, context, tools, and quality gates that make agentic software development an engineering discipline.

## What I work on

- **Agentic engineering:** agent-enabled development workflows, task orchestration, triage, and defect-resolution pipelines.
- **Agent harnesses & context engineering:** project-specific skills, domain knowledge, constraints, and feedback loops for coding agents.
- **MCP & developer tooling:** tools and integrations that expose project data and engineering capabilities to AI assistants.
- **Architecture & verification:** executable architectural rules, AST-based checks, integration testing, and quality gates.
- **Backend engineering:** Python services, APIs, data-intensive systems, search, queues, caching, and production reliability.
- **Observability & operations:** metrics, logs, traces, incident diagnosis, and infrastructure automation.

## Selected engineering work

- Improved candidate indexing throughput from **100 to 3,500–6,500 candidates per five minutes**, without adding compute capacity.
- Reduced database queries for a candidate profile from **17 to 2**, while preserving API response behavior.
- Reworked an LLM-backed processing queue where requests could wait for hours, introducing batched cache lookup and separating cache hits from requests that required generation.
- Built an agent-assisted defect workflow spanning evidence collection, reproduction, tests, review, pull requests, and post-deployment checks. Release decisions remained with engineers.
- Implemented MCP integrations, dashboard-generation tooling, and OAuth authorization for MCP clients.
- Designed executable architecture constraints and automated checks to keep agent-generated changes within explicit system boundaries.

## AI development environment

**Coding environments:** OpenAI Codex, Claude Code, OpenCode  
**Models and providers:** DeepSeek, GLM, OpenAI, Anthropic  
**Agent tooling:** MCP, skills, context engineering, agent workflows, automated verification

I work across multiple tools and model providers, choosing them according to the task rather than relying on a single agent or model.

## Technical background

| Area | Technologies |
|---|---|
| Languages | Python, TypeScript, JavaScript; Go (basic) |
| Backend | FastAPI, Node.js, SQLAlchemy, Pydantic |
| Data | PostgreSQL, Elasticsearch, OpenSearch, Redis |
| Messaging | RabbitMQ |
| Testing & quality | pytest, Testcontainers, architectural tests, AST-based checks |
| Infrastructure | Linux, Docker, Kubernetes, Proxmox VE |
| IaC & GitOps | OpenTofu, GitLab, Argo CD |
| Observability | Grafana, Prometheus, Loki, Tempo |
| Automation | Activepieces, n8n |

## Engineering principles

- Make architecture explicit and enforceable.
- Give agents bounded capabilities and project-specific context.
- Treat verification as part of implementation, not a final ceremony.
- Preserve production behavior when migrating or refactoring systems.
- Use evidence to evaluate engineering decisions.
- Optimize for maintainability and operational reliability, not code generation speed alone.

## Self-hosted lab

I maintain a personal infrastructure environment based on Proxmox VE and Kubernetes, with GitLab, Argo CD, OpenTofu, and an observability stack. It is a practical lab for infrastructure automation, distributed systems, and AI-native engineering workflows.

## Current interests

Agent harness engineering, reliable multi-agent workflows, MCP-based developer tools, executable architecture, and the evolution of software engineering in the age of coding agents.
