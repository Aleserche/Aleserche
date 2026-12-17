<div align="center">

# Alexander Shaikhanov

### AI-Native Software Engineer · Senior Backend Engineer

**I build backend systems and engineering workflows where AI agents can work safely, predictably, and with verifiable results.**

[![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![AI Engineering](https://img.shields.io/badge/AI--Native_Engineering-6A5ACD?style=flat-square)](#ai-native-engineering)
[![MCP](https://img.shields.io/badge/MCP-222222?style=flat-square)](#ai-native-engineering)
[![Backend](https://img.shields.io/badge/Backend_Architecture-28649A?style=flat-square)](#backend-engineering)

</div>

---

## At a glance

16+ years in software engineering. I combine backend architecture, distributed systems, and hands-on AI-native development.

| **AI-native engineering** | **Backend & architecture** | **Production engineering** |
|:---:|:---:|:---:|
| Agent workflows, harnesses, context engineering, MCP | Python services, APIs, data-intensive systems, search | Reliability, observability, performance, infrastructure |

## Selected impact

<table>
<tr>
<td width="33%" align="center">

### 100 → 3,500–6,500

Candidates indexed per 5 minutes

</td>
<td width="33%" align="center">

### 17 → 2

Database queries for a candidate profile

</td>
<td width="33%" align="center">

### Hours → near-instant

LLM queue wait eliminated for cache hits

</td>
</tr>
</table>

- Reworked an LLM-backed processing queue: batched cache lookup separated requests that needed generation from cache hits, removing long waits for the common path.
- Built an agent-assisted defect workflow from evidence collection and reproduction through tests, review, pull requests, and post-deployment checks. Release decisions remained with engineers.
- Implemented MCP integrations, dashboard-generation tooling, and OAuth authorization for MCP clients.
- Designed executable architecture constraints and automated checks to keep changes—including agent-generated code—inside explicit system boundaries.

## AI-native engineering

I treat coding agents as engineering systems, not autocomplete tools. The work includes the context they receive, the capabilities they can use, the constraints they must follow, and the evidence required before changes are accepted.

| Area | Focus |
|---|---|
| Agentic workflows | Task orchestration, triage, defect resolution, multi-step delivery |
| Agent harnesses | Project-specific skills, domain knowledge, instructions, feedback loops |
| MCP & tools | Safe access to project data and engineering capabilities |
| Verification | Architecture gates, automated checks, tests, review, operational evidence |

**Tools:** OpenAI Codex · Claude Code · OpenCode  
**Models & providers:** OpenAI · Anthropic · DeepSeek · GLM

## Backend engineering

| Area | Technologies |
|---|---|
| Languages | Python · TypeScript · JavaScript · Go (基础 level) |
| Backend | FastAPI · Node.js · SQLAlchemy · Pydantic |
| Data & search | PostgreSQL · Elasticsearch · OpenSearch · Redis |
| Messaging | RabbitMQ |
| Quality | pytest · Testcontainers · architectural tests · AST-based checks |
| Observability | Grafana · Prometheus · Loki · Tempo |
| Infrastructure | Linux · Docker · Kubernetes · Proxmox VE · OpenTofu · GitLab · Argo CD |

## Self-hosted lab

I maintain a hands-on environment based on Proxmox VE and Kubernetes, with GitLab, Argo CD, OpenTofu, and an observability stack. It is used to explore infrastructure automation, distributed systems, and AI-native engineering workflows.

## Engineering principles

- Make architecture explicit and enforceable.
- Give agents bounded capabilities and project-specific context.
- Treat verification as part of implementation.
- Preserve production behavior during migrations and refactoring.
- Use evidence to evaluate engineering decisions.
- Optimize for maintainability and operational reliability—not code generation speed alone.

---

<div align="center">

**Current focus:** Agent harness engineering · Reliable multi-agent workflows · MCP developer tools · Executable architecture

</div>
