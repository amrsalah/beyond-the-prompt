# Beyond the Prompt
## Beyond the Prompt #01 — Database Architecture & Selection

A reusable AI coding skill that helps an AI assistant evaluate an application's data requirements, assess existing architecture, recommend an appropriate persistence approach, and produce an implementation plan.

### Package contents

- `database-architecture/SKILL.md` — the main reusable skill.
- `database-architecture/decision-framework.md` — decision criteria and technology trade-offs.
- `database-architecture/examples.md` — worked scenarios and anti-patterns.
- `database-architecture/output-template.md` — a consistent report format.

### How to use

1. Copy the `database-architecture` folder into the skills directory supported by your AI coding environment.
2. Open your application repository in that environment.
3. Ask the assistant to use the **Database Architecture & Selection** skill to evaluate a feature or the whole application.
4. Start with assessment and recommendation. Review the proposed changes before asking the assistant to implement them.

Skill installation paths vary by tool and version. Follow the current documentation for your coding assistant.

### Important

This skill is decision support, not an automatic database selector. It should inspect the project, explain assumptions and trade-offs, prefer reuse where sensible, and avoid introducing infrastructure without a demonstrated need.
