<!-- Copilot SKILL.md • Predefined Agent Behavior -->
To create an agent skill for GitHub Copilot, you primarily work with a specialized file called `SKILL.md`. Based on the latest 2026 specifications, agent skills allow you to define project-specific standards, automate procedures, or integrate custom tools without writing a full extension.

**Contents**
- [Directory Structure](#directory-structure)
- [The `SKILL.md` Template](#the-skillmd-template)
- [Example: "API-Standardizer" Skill](#example-api-standardizer-skill)
- [Advanced Capabilities: Adding Resources](#advanced-capabilities-adding-resources)
- [How to Activate](#how-to-activate)


## Directory Structure
Skills are discovered by Copilot based on where they are stored. You must follow this specific hierarchy:

* **For a specific project:** `.github/skills/<skill-name>/SKILL.md`
* **For personal use (across projects):** `~/.copilot/skills/<skill-name>/SKILL.md`

> [!IMPORTANT]
> The `name` field in the `SKILL.md` frontmatter **must** match the parent directory name (e.g., directory `webapp-testing` must have `name: webapp-testing`).

## The `SKILL.md` Template
The file uses YAML frontmatter for metadata and standard Markdown for instructions.

```markdown
---
name: my-custom-skill
description: Brief summary of what this skill does and when Copilot should trigger it.
license: MIT (Optional)
---

# Skill Instructions
Detailed guidelines for Copilot.

## When to use
- List specific scenarios (e.g., "When refactoring legacy Python code").

## Procedures
1. Step-by-step actions for the agent.
2. How to handle specific errors.

## Resources
- Reference any scripts or data files in the same directory.
- Example: "Use `validator.sh` to check formatting before committing."
```

## Example: "API-Standardizer" Skill
If you wanted a skill that ensures all new API endpoints follow your team's specific naming and security conventions, your `.github/skills/api-standardizer/SKILL.md` would look like this:

```markdown
---
name: api-standardizer
description: Ensures REST API endpoints follow internal security and naming conventions.
---

# API Standardization Guidelines
You are an expert API architect. When this skill is active, apply the following rules:

## Naming Conventions
- All endpoints must use **kebab-case** (e.g., `/user-profiles`, not `/userProfiles`).
- Always use plural nouns for collections.

## Security Requirements
- Every `GET` request must include a check for the `X-Request-ID` header.
- Responses must never include raw database IDs; use UUIDs.

## Automated Checks
If the user asks to "validate" an API file, run the local resource:
`./check_headers.py --file <target_file>`
```

## Advanced Capabilities: Adding Resources
You can include more than just text. If your skill directory contains other files, the agent can use them:
* **Scripts:** Reference shell or Python scripts (e.g., `./scripts/test-runner.sh`).
* **Knowledge Files:** Include `GUIDELINES.md` or `EXAMPLES.md` to keep your `SKILL.md` clean and modular.

## How to Activate
1.  **Discovery:** Copilot automatically reads these files. If you ask a question related to the `description`, it will load the skill.
2.  **Manual Command:** In Copilot Chat, you can type `/skills` to see available skills or `/create-skill` to have Copilot help you draft a new one based on your current conversation.
