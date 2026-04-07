*Agentic AI* refers to artificial intelligence systems that act as autonomous “agents” capable of understanding goals, planning steps, and taking actions with little or no ongoing human supervision.  These systems blend LLM reasoning with tools, APIs, and workflows so they can perceive context, choose actions, and adapt over time.

![Overview Info Graphics](overview-agentic-ai.png)

## Core idea
Agentic AI goes beyond simple “answer‑to‑prompt” behavior: an agent receives a goal (for example, “close a sales opportunity” or “fix a server outage”), then breaks it into sub‑tasks, calls tools, and executes actions across apps or systems to achieve that goal.  In practice this looks like an AI that can schedule meetings, process documents, or manage customer‑support tickets end‑to‑end, adjusting as conditions change.

## Key characteristics
- **Autonomy and goal‑orientation**: The system pursues predefined objectives rather than just reacting to each query.
- **Reasoning and planning**: It uses LLMs and other models to decompose goals into steps, compare options, and plan actions.
- **Action‑taking and tool use**: Agents can invoke external tools (APIs, databases, automation bots) to change real‑world systems, not just generate text.
- **Learning and adaptation**: By observing outcomes and feedback, agentic AI can refine strategies and improve performance over time.

## How it differs from “normal” AI
Traditional AI (including most GenAI assistants) mainly analyzes or generates content when explicitly prompted.  Agentic AI adds a persistent “agent loop” (perceive → reason → act → learn) so the system can operate continuously in complex, multi‑step workflows without needing a human to guide each step.

## [Nate B Jones](https://www.youtube.com/@NateBJones) on Agentic AI

### Agent Classifications
Nate groups agents into four practical models. Each model makes a different trade-off between control, convenience, scale, and trust.

| Model | What it means | Best for | Main trade-off | Example |
| --- | --- | --- | --- | --- |
| **Sovereignty**<br /> (self-hosted/local) | Runs on your own machine with your own keys and infrastructure. | Maximum control and data ownership. | Highest setup, maintenance, and security responsibility. | Local/self-hosted stacks |
| **Delegation**<br /> (cloud outcomes) | You provide the goal; the cloud agent plans and executes tasks. | Fast results with minimal setup. | Less direct control over execution and data handling. | **Perplexity Computer** |
| **Distribution**<br /> (consumer scale) | Built into large ecosystems and delivered to huge user bases. | Broad reach and easy adoption. | Users must trust platform-level data practices. | **Meta** |
| **Safety**<br /> (single-threaded/trusted) | Prioritizes predictable behavior and reliability over flexibility. | Regulated or trust-sensitive workflows. | Fewer advanced customizations and orchestration options. | **Anthropic Dispatch** |
