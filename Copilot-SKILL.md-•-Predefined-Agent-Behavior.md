# Copilot SKILL.md • Predefined Agent Behavior <!-- omit from toc -->

To create an agent skill for GitHub Copilot, you primarily work with a specialized file called `SKILL.md`. Based on the latest 2026 specifications, agent skills allow you to define project-specific standards, automate procedures, or integrate custom tools without writing a full extension.

**Contents**
- [Directory Structure](#directory-structure)
- [The `SKILL.md` Template](#the-skillmd-template)
- [Example: "API-Standardizer" Skill](#example-api-standardizer-skill)
- [Advanced Capabilities: Adding Resources](#advanced-capabilities-adding-resources)
- [How to Activate](#how-to-activate)
- [Cross-IDE Directory Structure](#cross-ide-directory-structure)
  - [Skills Root Folder](#skills-root-folder)
  - [Specific IDE Implementation Notes](#specific-ide-implementation-notes)
  - [Multi-Tool Redundancy](#multi-tool-redundancy)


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

You can include more than just text. If your skill directory contains other files, the agent can use them to extend functionality and provide richer automation:

- **Scripts:** Reference shell or Python scripts (e.g., `./scripts/test-runner.sh`, `validate.py`). Scripts can automate checks, formatting, or other tasks. Document how and when to use each script in your skill instructions.

- **Assets:** Include templates, images, configuration files, or other resources needed by your skill. For example, you might provide a `template.md` for documentation generation, or a set of icons for UI-related skills. Reference these assets in your instructions so users know how to use them.

- **References:** Link to additional documents, guides, or specifications that are external to the skill. This keeps the core skill file clean and focused, while still providing access to deeper resources. Use clear descriptions and URLs or file paths.

**Best Practices:**

- Place all supporting files in the same directory as your `SKILL.md` or in clearly named subdirectories (e.g., `scripts/`, `assets/`).
- Clearly document the purpose and usage of each resource in the `Resources` section of your skill file.
- Ensure scripts are executable and assets are in accessible formats.
- Keep external references up to date and verify links regularly.

## How to Activate
1.  **Discovery:** Copilot automatically reads these files. If you ask a question related to the `description`, it will load the skill.
2.  **Manual Command:** In Copilot Chat, you can type `/skills` to see available skills or `/create-skill` to have Copilot help you draft a new one based on your current conversation.

## Cross-IDE Directory Structure

### Skills Root Folder

The most reliable way to achieve cross-IDE compatibility is to use the `.github/` root folder. Most modern AI-enabled editors (including *JetBrains* products and *Zed*) have adopted the *VS Code/GitHub* standard for repository-level instructions.

| Component | Shared Path | Description |
|---|---|---|
| Global Instructions | .github/copilot-instructions.md | General "mindset" rules applied to every chat/completion across all IDEs. |
| Agent Skills | .github/skills/ | Folders containing SKILL.md and related tools/scripts. |
| Scoped Instructions | .github/instructions/ | Files like python.md that trigger only for specific file types. |

### Specific IDE Implementation Notes

* **JetBrains (IntelliJ / PyCharm):** Ensure you are on the latest GitHub Copilot plugin version. It recently added support for reading `.github/copilot-instructions.md` directly from the project root.
* **VS Code:** This is the native environment for these paths. It supports the full three-level loading system (Global → Scoped → Skills).
* **Zed:** While Zed has its own context system (using the @ symbol), it respects the standard `.github/` instructions when connected to Copilot or similar agents to ensure consistency with the broader GitHub ecosystem.
* **Shared Global Path:** If you want a skill bundle to work across all your projects on one machine regardless of the IDE, place them in:
   * **Mac/Linux:** `~/.copilot/skills/`
   * **Windows:** `%AppData%\Local\github-copilot\skills\`

### Multi-Tool Redundancy
Because some editors like Zed or specialized CLIs (like Claude Code) might look elsewhere, it is common practice to symlink or mirror your skills into a .claude/skills/ folder to ensure they are picked up by non-Copilot agents you might use within those same IDEs.
