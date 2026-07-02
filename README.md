# 🤖 AI Agents Orchestration Of Autonomous Developer Team Using Vibecoding

> **"Write software at the speed of thought. You set the vibe, they build the product."**

Welcome to the future of software development. This project is a fully automated, agentic engineering office powered by the philosophy of **Vibecoding**. Instead of writing boilerplate or debugging configurations line-by-line, you act as the Executive Director. You pitch the raw ideas, guide the high-level specs, and offer course corrections, while a team of specialized, autonomous AI agents coordinates, writes, audits, and deploys the entire application.

Imagine pitching a raw concept, taking a sip of coffee, and watching your virtual team (Product Manager, Full-Stack Engineer, QA Auditor, and DevOps Specialists) self-organize, debate architecture, build the codebase, crush bugs, and hand you a live production URL. This pipeline transforms your imagination into functional software seamlessly.

---

## 🛠️ Built with Google's Agent Development Kit (ADK)

This project is built using **Google's Agent Development Kit (ADK)**—a comprehensive framework and SDK designed for building, evaluating, and deploying production-grade multi-agent systems.

### What is Google's ADK?
Google's ADK simplifies the orchestration of complex AI agent networks. It provides the core abstractions and developer tooling required to:
* **Define Agents & Personas**: Bind advanced LLMs (like Gemini) to custom instructions, system prompts, and operational rules.
* **Integrate Native Tools**: Connect codebase tools, shell runners, and APIs directly to agents as executable tools.
* **Orchestrate Multi-Agent Workflows**: Run agents in structured sequences (`SequentialAgent`), parallel execution paths, loops, or complex state graphs.
* **Developer Lifecycle CLI (`agents-cli`)**: Scaffolds agent projects, runs automated quality evaluations, and handles containerized service deployment.

By utilizing Google's ADK, this pipeline ensures robust coordination, clean context transition between the PM, Engineer, QA, and DevOps agents, and a standardized approach to scaling the team's capabilities.

---

## 📂 Project Structure

```text
Autonomous Developer Pipelines/
├── .agents/
│   ├── agents.md
│   ├── workflows/
│   │   └── startcycle.md
│   └── skills/
│       ├── write_specs.md
│       ├── generate_code.md
│       ├── audit_code.md
│       ├── deploy_app.md
│       └── deploy_cloud_run.md
├── app_build/
├── production_artifacts/
└── README.md
```

| File / Directory | Description | Key Owner |
| :--- | :--- | :--- |
| `agents.md` | Core persona profiles, traits, and constraints for PM, Engineer, QA, and DevOps roles. | System Orchestration |
| `startcycle.md` | Orchestrates execution sequence from the `/startcycle <idea>` trigger. | System Orchestration |
| `write_specs.md` | Directs `@pm` to draft technical specs and pause for approval. | Product Manager |
| `generate_code.md` | Directs `@engineer` to write full codebases directly to the build folder. | Full-Stack Engineer |
| `audit_code.md` | Directs `@qa` to review, test, and fix bugs in the build folder. | QA Engineer |
| `deploy_app.md` | Directs `@devops` to auto-detect tech stacks and host apps locally. | DevOps Master |
| `deploy_cloud_run.md` | Directs `@devops-cloud-run` to containerize and deploy to GCP Cloud Run. | DevOps Cloud Run Specialist |
| `app_build` | Directory where raw application code is generated, audited, and deployed. | Full-Stack & QA Engineers |
| `production_artifacts` | Houses verified specifications (e.g., `Technical_Specification.md`). | Product Manager |

---

## 👥 The Autonomous Development Team

Each agent in the team has distinct roles, traits, constraints, and objectives defined in `agents.md`:

| Agent | Role | Key Goal / Objective | Output & Target Context |
| :--- | :--- | :--- | :--- |
| **Product Manager** (`@pm`) | Visionary Lead Architect | Translates vague ideas into rigorous technical specifications; handles user feedback loop. | `Technical_Specification.md` |
| **Full-Stack Engineer** (`@engineer`) | 10x Polyglot Developer | Translates approved specs into clean, DRY, production-ready code in the target stack. | Build Directory |
| **QA Engineer** (`@qa`) | Meticulous Security & Logic Auditor | Hunts for bugs, unhandled errors, and dependency mismatches; refines/commits fixes. | Build Directory |
| **DevOps Master** (`@devops`) | Local Deployment Wizard | Auto-detects the tech stack, installs dependencies, and runs the application locally. | Local server URL (e.g., localhost) |
| **DevOps Cloud Run Specialist** (`@devops-cloud-run`) | Serverless Infrastructure Wizard | Packages the app into a container and deploys it live to Google Cloud Run. | Live Cloud Run Production URL |

---

## ⚡ Workflow Sequence (`/startcycle`)

When you initiate a cycle using the command `/startcycle <your-app-idea>`, the system automatically orchestrates the following sequential pipeline:

```mermaid
graph TD
    User([User Idea /startcycle]) --> PM[Product Manager @pm]
    PM -->|Draft Spec| Spec[Technical_Specification.md]
    Spec --> Review{User Approves?}
    Review -->|No / Edit Spec| PM
    Review -->|Yes / "Approved"| Eng[Full-Stack Engineer @engineer]
    Eng -->|Generate Code| AppBuild[Build Directory]
    AppBuild --> QA[QA Engineer @qa]
    QA -->|Audit & Polish| CleanApp[Refined Build Directory]
    CleanApp --> Dev[DevOps Master @devops]
    CleanApp --> CloudDev[DevOps Cloud Run Specialist]
    Dev -->|Host Locally| LocalURL[Local Server Link]
    CloudDev -->|gcloud Deploy| ProdURL[Live Cloud Run Link]
```

### Detailed Pipeline Execution Table

| Phase | Actor | Active Skill File | Process Description | Next Steps & Gates |
| :--- | :--- | :--- | :--- | :--- |
| **1. Specification** | Product Manager (`@pm`) | `write_specs.md` | Analyzes client's initial requirements and drafts a comprehensive `Technical_Specification.md` covering architecture, dependencies, and state management. | **Manual Gate**: Pauses and waits for user's explicit `"Approved"` confirmation. Re-drafts spec iteratively on feedback. |
| **2. Code Generation** | Full-Stack Engineer (`@engineer`) | `generate_code.md` | Reads the approved specification, sets up the files, scaffolds backend/frontend structures, and outputs to the build directory. | **Automated transition** to code auditing. |
| **3. Verification & Refinement** | QA Engineer (`@qa`) | `audit_code.md` | Scans the build directory to check code alignment with specifications, audits safety/security, fixes errors, and overwrites files. | **Automated transition** to live deployment. |
| **4. Live Deployment** | DevOps Master (`@devops`) or DevOps Cloud Run Specialist (`@devops-cloud-run`) | `deploy_app.md` / `deploy_cloud_run.md` | Auto-detects runtime stack (e.g. Node/Express, Python/Flask), installs libraries, containerizes, hosts, and reports URL. | **Success**: Outputs clickable URL for testing and production usage. |

---

## 🚀 How to Vibecode with this Project

1. **Initiate the Cycle**:
   Run the workflow via:
   ```bash
   /startcycle "A real-time weather app with premium dark glassmorphism styling"
   ```
2. **Review & Iterate on Specs**:
   Open `Technical_Specification.md`, review the architecture, write any feedback or changes you want, and say `"Approved"` when ready.
3. **Watch the Team Work**:
   Sit back as the Full-Stack Engineer writes the files to the build directory, the QA Engineer polishes them, and DevOps fires up the application server.

---

## 🛠️ Prerequisites & Setup

To execute this pipeline and run/deploy the generated applications:

* **Local Runtimes**: Ensure you have Node.js (for JS/TS apps) or Python 3.x (for Python apps) installed on your machine depending on the stack chosen.
* **Google Cloud CLI**: Install and configure `gcloud` if utilizing the serverless deployment capability (`deploy_cloud_run.md`) for containerized deployment.
* **Orchestrator Platform**: A compatible agent execution engine (such as Antigravity) capable of reading configurations under `.agents/` and running the slash commands.

---

## ⚙️ Customizing the Pipeline

You can easily adapt this orchestration pipeline to match your specific coding style and architecture needs:

* **Alter Agent Behaviors**: Edit `agents.md` directly. For example, you can constrain the Full-Stack Engineer (`@engineer`) to always write tests or use a specific styling system (e.g., Tailwind CSS).
* **Create Custom Skills**: Add new markdown files inside the skills directory (e.g., `write_unit_tests.md`) and map them to appropriate actors.
* **Modify Workflow Flow**: Edit `startcycle.md` to add new pipeline stages (for example, introducing a dedicated database migration stage before deployment).

