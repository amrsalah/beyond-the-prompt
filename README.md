# Beyond the Prompt
## Beyond the Prompt #01 — Database Architecture & Selection

A reusable AI coding skill that helps an AI assistant evaluate an application's data requirements, assess existing architecture, recommend an appropriate persistence approach, and produce an implementation plan.

## Available Skills

| # | Skill | What it helps you decide |
|---|---|---|
| 01 | [Database Architecture & Selection](skills/01-database-architecture/) | Where application data should live and which storage technologies are appropriate |
| 02 | [Identity & Access Architecture](skills/02-identity-and-access-architecture/) | How users are identified, authenticated, authorised and protected |

More skills are being developed to cover the architectural decisions that arise when building real-world applications with AI.

**Understand it. Architect it. Build it.**

### Package contents

- `{skill}/SKILL.md` — the main reusable skill.
- `{skill}/decision-framework.md` — decision criteria and technology trade-offs.
- `{skill}/examples.md` — worked scenarios and anti-patterns.
- `{skill}/output-template.md` — a consistent report format.

### How to use

1. Copy the `{skill}` folder into the skills directory supported by your AI coding environment.
2. Open your application repository in that environment.
3. Ask the assistant to use the **Database Architecture & Selection** skill to evaluate a feature or the whole application.
4. Start with assessment and recommendation. Review the proposed changes before asking the assistant to implement them.

Skill installation paths vary by tool and version. Follow the current documentation for your coding assistant.

### Important

This skill is decision support, not an automatic database selector. It should inspect the project, explain assumptions and trade-offs, prefer reuse where sensible, and avoid introducing infrastructure without a demonstrated need.

