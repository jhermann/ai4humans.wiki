<!-- AGENTS.md Behaviour Markdown File -->
[AGENTS.md](https://github.com/agentsmd/agents.md) is a simple markdown file in a repo that tells AI coding agents how to behave and work with that specific codebase, similar to a README but written for tools instead of humans. It is part of [agentic AI](https://github.blog/tag/agentic-ai/).

![Overview Info Graphics](overview-agents-md.png)

## Purpose

- Acts as a **single** predictable place where agents look for project-specific instructions, instead of guessing from scattered docs.
- Helps tools understand project context, conventions, and constraints so they generate changes that better match the existing codebase.

## Typical contents

Common sections you’ll see in an `AGENTS.md` spec:  
- Project overview and goals (what the software does, high‑level architecture).
- Build, test, and dev commands (e.g. `npm test`, `make lint`, how to run the app).
- Code style and conventions (formatters, linters, naming, patterns to prefer/avoid).
- Architecture and design notes (layers, boundaries, important modules, invariants).
- Testing guidelines (which frameworks, what to test, coverage expectations).
- Security / safety constraints (secrets handling, auth, data protection rules).
- Tooling hooks or commands that agents are allowed or encouraged to run.

## How agents use it

- Many modern coding agents automatically scan for `AGENT(S).md` in the repo root and load it before doing any work.
- The file effectively becomes part of the system prompt, guiding refactoring, file edits, tests to run, and what not to touch.

## Minimal example shape

A small but useful `AGENTS.md` usually:
- Starts with a role definition for the agent (e.g. “You are an expert TypeScript and React engineer working on X”).
- Lists key commands to run (build, test, lint) and any project‑wide rules (“never modify migrations”, “prefer functional components”, etc.).

## Further reading

- [How to write a great agents.md: Lessons from over 2,500 repositories](https://github.blog/ai-and-ml/github-copilot/how-to-write-a-great-agents-md-lessons-from-over-2500-repositories/) (The GitHub Blog)
