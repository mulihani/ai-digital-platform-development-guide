# AI Guide for Digital Platform Analysis & Development

**دليل الذكاء الاصطناعي لتحليل وبناء المنصات الرقمية**

**English** | [العربية](README.ar.md)

**Version:** 1.1.0  
**Author:** Majed Mulihani  
**License:** CC BY 4.0

## Overview

An open-source, practical guide that helps developers, entrepreneurs, and idea owners use AI to analyze, design, and build digital platforms and applications through a structured process.

The guide is an **operational instruction document for AI assistants**. It directs an assistant through the development lifecycle, from understanding the idea and gathering requirements through design and planning to programming, testing, and optional deployment.

It is not tied to any programming framework or AI provider. It supports both conversational assistants and coding agents, according to the capabilities actually available to them.

**No additional software or libraries are required to use the guide as an instruction document.** Simply provide the guide to an AI assistant capable of reading it.

## What does the guide offer?

The guide organizes the development process by covering:

- **Idea discovery:** Discuss the idea, the problem being solved, and the intended users.
- **Requirements analysis:** Define core functionality, first-release scope, and acceptance criteria.
- **Platform design:** Discuss UX, interfaces, permissions, databases, and relationships.
- **Technology selection:** Compare alternatives based on project requirements and constraints.
- **Documentation:** Prepare appropriate documents automatically, scaled to the project's size and complexity.
- **Planning:** Break work into major stages and small, verifiable tasks.
- **Implementation:** Guide a coding agent through approved tasks or prepare separate implementation prompts for another agent.
- **Testing and review:** Examine results and verify requirements, quality, and security within available capabilities.
- **Work continuity:** Record decisions and progress and prepare a handoff package for resuming with another tool or model.

### Core principles

1. **The user makes the decisions:** AI proposals do not become approved decisions without user agreement.
2. **Analysis before coding:** No implementation or project initialization before requirements, design, and planning are approved and explicit coding permission is granted.
3. **Staged implementation:** Split work into stages and small tasks instead of using one prompt to build the entire platform.
4. **Evidence-based verification:** Do not call tasks tested or completed without appropriate actual evidence.
5. **Proportionality:** Match documentation and analysis depth to project size and risk.
6. **Tool independence:** The guide does not require Laravel or any other specific stack and does not assume tools or permissions that are unavailable.

## Getting started

There are two main ways to use the guide, depending on the assistant's capabilities and environment.

### Method 1: Conversational AI assistants

Suitable for ChatGPT, Claude, and other assistants that can read attached files.

**Steps:**

1. Download [AI_Digital_Platform_Development_Guide_EN.md](AI_Digital_Platform_Development_Guide_EN.md).
2. Start a new conversation with an AI assistant that supports file attachments.
3. Attach the guide.
4. Describe your project idea, or paste the following example:

**Copyable example:**

> I want to build a new digital platform.
>
> Read the attached guide and follow its instructions throughout the project.
>
> Start by discussing my idea, gathering requirements, and preparing the required documentation step by step.
>
> Do not begin programming until I explicitly approve it.

**What happens next?**

The assistant discusses the idea and asks relevant questions, structures requirements, proposes suitable designs and technologies, and prepares documentation and an implementation plan.

After plan approval and coding authorization, it can prepare separate task prompts for a coding agent and review implementation and test reports provided to it.

If additional tools are available, the assistant may also be able to create downloadable files or perform other authorized actions.

### Method 2: Coding agents

Suitable for OpenAI Codex and other agents with access to project files, code editing, command execution, and tests.

**Steps:**

1. Download the guide.
2. Place it at the project's root or otherwise make it accessible using a method supported by your tool.
3. Open the project in the coding agent.
4. Instruct the agent to read and follow the guide.

**Copyable Codex example:**

```text
Read AI_Digital_Platform_Development_Guide_EN.md
and follow its instructions throughout this project.

Start by discussing the project idea, gathering
requirements, and preparing the necessary documentation.

Do not initialize the project or write implementation
code until I explicitly approve the development phase.
```

**What happens next?**

The agent starts with discovery, analysis, and documentation, then awaits approvals for requirements, design, planning, and permission to begin programming.

Once authorized, it can implement small tasks within the approved major stage, execute available tests, report results, and stop for approval before moving to the next major stage.

**Note:** Placing the file in a project folder does not guarantee that the agent will read it automatically. Make the file available or explicitly instruct the agent to read it using a supported method.

## Development workflow

The guide defines seven development stages:

| Stage | Objective |
|---|---|
| 0 — Discovery | Understand the idea, problem, users, and goals |
| 1 — Product analysis | Define requirements, first-release scope, and acceptance criteria |
| 2 — Design and technology selection | Design UX, data, architecture, and select technology |
| 3 — Planning and preparation | Prepare the implementation plan, stages, tasks, and reference documents |
| 4 — Staged implementation | Build incrementally or prepare task prompts, depending on available capabilities |
| 5 — Testing and review | Verify functionality, quality, security, and launch readiness |
| 6 — Deployment and handoff | Prepare production deployment and handoff if needed, with separate approval |

Small projects do not require the same depth of analysis or documentation as large projects. The guide permits simplification while preserving the essential approval gates.

## Documentation and deliverables

The guide identifies the documents appropriate to each project's needs and stage, including:

| File | Purpose |
|---|---|
| `PRD.md` | Product requirements, scope, and acceptance criteria |
| `DESIGN.md` | Interfaces, user experience, and user flows |
| `ARCHITECTURE.md` | Technical architecture, components, and permissions |
| `DATABASE.md` | Tables, relationships, and constraints when needed |
| `PLAN.md` | Implementation stages and tasks |
| `PROGRESS.md` | Actual progress and verification results |
| `DECISIONS.md` | Approved decisions and rationale |
| `AGENTS.md` | Coding-agent instructions when the tool supports them |
| `HANDOFF.md` | Resume or transfer project context between tools and sessions |

Not every project needs all these files. Physical file creation depends on the assistant's available tools and permissions.

## Languages and supported models

The guide is available in two versions:

- [English guide](AI_Digital_Platform_Development_Guide_EN.md): defaults to English for discussions, documentation, and reports.
- [Arabic guide](AI_Digital_Platform_Development_Guide_AR.md): defaults to Arabic for discussions, documentation, and reports.

Users can request a different working language regardless of the version they choose.

Implementation task prompts addressed to coding agents are written in English, according to the guide's policy.

The guide is provider-independent. However, the ability to create files, run commands, or test projects varies with the model, tool, environment, and permissions.

## Important notes

- This is an instruction document, not a software application or framework.
- The guide alone does not guarantee code quality, security, or production readiness.
- It does not grant access to files, command execution, or deployment capabilities.
- Important technical decisions and deliverables require review before approval.
- Programming, deployment, and sensitive operations are subject to the approvals specified in the guide.
- The guide can be used for new or existing projects and across different technologies and frameworks.

For full instructions, read the [English guide](AI_Digital_Platform_Development_Guide_EN.md).

## Author

**Majed Mulihani**

- Website: [www.mulihani.com](https://www.mulihani.com)
- Email: majed@mulihani.com

## License

This work is licensed under the **Creative Commons Attribution 4.0 International (CC BY 4.0)** license.

The license permits copying, sharing, adapting, and reusing the guide, including commercial use, subject to appropriate attribution, indication of modifications, and all other license conditions.

See [LICENSE](LICENSE) for the full terms.

---

**Version:** 1.1.0  
**Author:** Majed Mulihani  
**License:** CC BY 4.0
