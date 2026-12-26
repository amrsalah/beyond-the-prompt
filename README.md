# Beyond the Prompt

### Build with AI, but think like an architect.

**An initiative by [ChiefEA](https://chiefea.io)**

AI coding tools are making software development more accessible than ever. But building a working application involves more than generating code.

Every feature introduces decisions about architecture, technology, security, data, integration, scalability and maintainability.

**Beyond the Prompt** is an open collection of reusable AI architecture skills designed to help developers and AI coding assistants think through those decisions before implementing them.

The goal is simple: help people move beyond the initial prompt and make more informed architectural decisions about the software they build.

## Available Skills

| # | Skill | What it helps you decide |
|---|---|---|
| 01 | [Database Architecture & Selection](skills/01-database-architecture/) | Where application data should live and which storage technologies are appropriate |
| 02 | [Identity & Access Architecture](skills/02-identity-and-access-architecture/) | How users are identified, authenticated, authorised and protected |
| 03 | [Knowledge Integration & RAG Architecture](skills/03-knowledge-integration-and-rag/) | How applications access, retrieve, govern and use organisational knowledge |
| 04 | [AI Agent Integration & Business Capabilities](skills/04-ai-agent-integration-and-business-capabilities/) | How AI agents access external APIs, interact with business systems and execute controlled actions |
| 05 | [Workflow & Business Process Architecture](skills/05-workflow-and-business-process-architecture/) | How applications coordinate business processes, people, responsibilities, decisions, approvals and different stages |

More skills will be added to explore the architectural decisions involved in building real-world applications.

## How It Works

Each skill focuses on a particular architectural capability or decision.

Rather than simply recommending a technology, the skills guide AI assistants to:

- Understand the business and technical requirements.
- Inspect the existing application architecture.
- Evaluate suitable technology and design options.
- Explain architectural trade-offs and assumptions.
- Recommend a proportionate solution.
- Identify risks and considerations.
- Produce practical implementation guidance.
- Define validation criteria before implementation.

The intention is to encourage better decisions, not introduce unnecessary complexity.

## Using the Skills

1. Browse the `skills/` directory and select the relevant skill.
2. Copy the required skill folder into the skills or instructions directory supported by your AI coding environment.
3. Open your application repository in your AI coding assistant.
4. Describe the feature or architectural problem you want to address.
5. Ask the assistant to use the relevant skill to assess the requirement and recommend an approach.
6. Review the recommendation before asking the assistant to implement it.

Each skill includes instructions, a decision framework, practical examples and an output template.

Installation paths and supported skill formats vary between AI coding tools and versions. Refer to the documentation for your chosen environment.

## Repository Structure

```text
beyond-the-prompt/
├── README.md
├── LICENSE
├── CONTRIBUTING.md
├── skills/
│   ├── 01-database-architecture/
│   │   ├── SKILL.md
│   │   ├── decision-framework.md
│   │   ├── examples.md
│   │   └── output-template.md
│   ├── 02-identity-and-access-architecture/
│   │   ├── SKILL.md
│   │   ├── decision-framework.md
│   │   ├── examples.md
│   │   └── output-template.md
│   ├── 03-knowledge-integration-and-rag/
│   │   ├── README.md
│   │   ├── SKILL.md
│   │   ├── decision-framework.md
│   │   ├── examples.md
│   │   └── output-template.md
│   ├── 04-ai-agent-integration-and-business-capabilities/
│   │   ├── README.md
│   │   ├── SKILL.md
│   │   ├── decision-framework.md
│   │   ├── examples.md
│   │   └── output-template.md
│   └── 05-workflow-and-business-process-architecture/
│       ├── README.md
│       ├── SKILL.md
│       ├── decision-framework.md
│       ├── examples.md
│       └── output-template.md
└── docs/
    └── getting-started.md
```

## Design Principles

The skills follow a common set of principles:

- **Problem first:** Understand the business requirement before selecting technology.
- **Context matters:** Inspect the existing application before recommending changes.
- **Reuse before adding:** Prefer existing capabilities where they meet the requirements.
- **Explain trade-offs:** Make assumptions, benefits, risks and limitations explicit.
- **Proportionate architecture:** Avoid unnecessary complexity and infrastructure.
- **Security by design:** Consider identity, access, data protection and operational controls.
- **Validate before implementing:** Define how architectural decisions and outcomes will be tested.
- **Human judgement matters:** AI recommendations should support, not replace, engineering decisions.

## Disclaimer

The skills in this repository provide architectural guidance and decision support. They are not guarantees of security, reliability, performance, compliance or production readiness.

Recommendations generated by AI may be incomplete, inaccurate or based on assumptions. Actual outcomes depend on the application, its implementation, operating environment, requirements and threat landscape.

Always apply appropriate engineering judgement, conduct relevant reviews and testing, and validate critical decisions before deploying to production.

These skills are intended to support informed decision-making, not replace professional expertise, security assessments or independent validation.

## Contributing

This is an evolving, open collection. Contributions, improvements, practical examples and new architectural skills are welcome.

See [CONTRIBUTING.md](CONTRIBUTING.md) to learn how to contribute.

---

**BEYOND THE PROMPT**

*Understand it. Architect it. Build it.*

**Build with AI, but think like an architect.**

Website: [chiefea.io](https://chiefea.io)