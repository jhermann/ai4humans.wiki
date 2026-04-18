# Periodic Table of AI Elements <!-- omit from toc -->

The "Periodic Table of AI Elements" is a framework designed for entrepreneurs to diagnose AI problems and build scalable systems by understanding the eight distinct layers of the AI ecosystem. It organizes key elements, models, and concepts in artificial intelligence.

> *Source:* 🎦 [You're Learning AI Wrong. Here's The Cheat Sheet](https://www.youtube.com/watch?v=Zd8dA7bijzo) by [AI Founders](https://www.youtube.com/@AIFoundersHQ)

**Contents**

- [Overview](#overview)
- [1. Fundamentals](#1-fundamentals)
- [2. Data and Knowledge](#2-data-and-knowledge)
- [3. Intelligence Layer](#3-intelligence-layer)
- [4. Models and Providers](#4-models-and-providers)
- [5. Infrastructure and Connectivity](#5-infrastructure-and-connectivity)
- [6. Agents and Automation](#6-agents-and-automation)
- [7. No Code Builder Tools](#7-no-code-builder-tools)
- [8. Business Layer](#8-business-layer)

## Overview

This framework helps entrepreneurs master artificial intelligence by viewing it as an **eight-layer ecosystem** instead of a single tool. Using the analogy of a **periodic table**, it identifies forty-eight core concepts, from **fundamental tokens** to **complex autonomous agents**.

**Key ideas**

- Most failures in AI adoption come from focusing on surface-level **prompting** rather than deeper issues like **data context** or **infrastructure**.
- The framework helps users diagnose system failures accurately.
- It encourages building **automated workflows** and **multi-agent systems** to create scalable business value, not just consuming scattered AI news.
- This map acts as a **compass** for non-technical builders, guiding them from passive information gathering to active, systematic implementation.

----
![Periodic AI Table 8x6](periodic-table.png)

## 1. Fundamentals

These are the basic "atoms" found in every AI tool:

- **Token:** The basic unit AI uses to process text, representing roughly 0.75 words. It directly impacts the cost, speed, and amount of information the system can handle.
- **Model:** The core AI engine or "brain" that everything else runs on.
- **Prompt:** Your specific instructions to the model. Mastering prompts is considered the most underrated skill for non-technical builders, as it determines 80% of output quality.
- **Context Window:** The model's short-term memory with a hard limit. When this limit is reached, the model begins to forget earlier parts of the conversation.
- **Temperature:** A setting that controls the balance between creativity and predictability. Lower temperatures produce consistent outputs, while higher temperatures allow for more creative, unpredictable responses.
- **Parameters:** Internal settings that shape how a model thinks. Generally, more parameters lead to higher capabilities but also higher costs.

## 2. Data and Knowledge

This layer focuses on how you feed specific information into an AI system to make it smarter:

- **Training Data:** The information the model learned from during its initial creation. Understanding this helps identify a model's strengths and blind spots.
- **Embedding:** The process of converting text into numbers that capture its underlying meaning. This allows the AI to understand that different phrases can mean the same thing.
- **Vector Databases:** Specialized storage where embeddings are saved and searched. These are essential for building AI that can search through product catalogs or custom documents.
- **Knowledge Bases:** A curated, searchable filing cabinet of information for the AI.
- **RAG (Retrieval-Augmented Generation):** A system that combines a knowledge base with a model so the AI can answer questions using your specific data. This is the backbone of most modern custom AI assistants.
- **Fine-tuning:** Training an existing model on your specific data to change its behavior. It is more expensive than RAG but powerful for creating specialized, consistent outputs.

## 3. Intelligence Layer

This layer makes AI safer, more contextual, and better suited for business deployment:

- **System Prompt:** Hidden instructions that set the AI's persona, rules, and tone of voice. Essential for giving any AI product a distinct personality.
- **Memory:** The ability for an AI to remember information across separate conversations. Without it, every interaction starts from zero; with it, the AI feels like a real assistant that knows your history.
- **Multimodal:** AI capabilities that extend beyond text to include images, audio, and video. Examples include GPT-4 Vision and Claude’s document analysis.
- **RLHF (Reinforcement Learning from Human Feedback):** A technique that uses human feedback to make AI outputs sound natural and helpful. It ensures the AI aligns with what humans actually want rather than sounding like a search engine.
- **Guardrails:** Safety boundaries and rules built into the system to control what the AI will and will not do. These are non-negotiable for any AI that interacts directly with customers.

## 4. Models and Providers

This represents the "engine room" where you choose the specific engine for the task:

- **GPT (OpenAI):** A versatile and widely used model family.
- **Claude (Anthropic):** A model known for being exceptional at long documents and nuanced reasoning.
- **Gemini (Google):** A model that offers deep integration with the existing Google ecosystem.
- **Llama (Meta):** An open-source model that gives developers and entrepreneurs full control over their infrastructure.
- **Mistral:** A lean, efficient European alternative to the larger models.
- **Grok (xAI):** Another major model provider mentioned in the ecosystem.

## 5. Infrastructure and Connectivity

This layer allows AI to stop being just a chatbot and become an integrated business tool:

- **API (Application Programming Interface):** The bridge that allows AI models to communicate with other systems and apps.
- **Webhooks:** Automatic notifications that trigger an AI workflow when a specific event occurs, such as a new customer signing up.
- **Endpoints:** The specific URL addresses where an API "lives" and receives requests.
- **MCP (Model Context Protocol):** A new standard that allows AI models to connect to external tools and data in a consistent, structured way.
- **Function Calling:** The mechanism that allows an AI to actually *do* things, like searching the web or sending an email, during a conversation.
- **SDK (Software Development Kit):** Pre-built libraries that make it easier for developers to interact with AI APIs.

## 6. Agents and Automation

This is where "real leverage lives" by creating systems that can replace entire job functions:

- **Agent:** An AI system that perceives its environment, makes decisions, and takes action autonomously without waiting for a prompt.
- **Orchestration:** The "conductor" system that coordinates multiple agents or steps in a complex workflow.
- **Workflows:** Sequences of automated steps designed to produce a specific business outcome.
- **Multi-agent System:** A group of specialized agents working together—for example, one researches while another writes and a third edits.
- **Human in the Loop:** A design choice where a human reviews or approves an action before the automated system continues.
- **Tool Use:** The ability for an agent to use external tools like calculators, databases, or search engines to complete a task.

## 7. No Code Builder Tools

These tools allow non-developers to build complex AI systems quickly:

- **Zapier:** An easy-to-use platform that connects to over 6,000 apps for simple automations.
- **Make:** A visual and flexible tool designed for logic-heavy, multi-step automations.
- **n8n:** An open-source automation platform that offers full control and no per-task pricing.
- **Voiceflow:** A drag-and-drop platform specifically for building AI agents and conversational interfaces.
- **Flowwise:** An open-source tool for building RAG pipelines and AI agents through a visual interface.
- **Cursor:** An AI-powered code editor that can write code based on your descriptions, lowering the barrier to custom builds.

## 8. Business Layer

The final layer ties all technical elements back to business value and strategy:

- **Use Case:** The specific business problem you are trying to solve; this should always be identified before picking tools.
- **ROI (Return on Investment):** The measurement of time saved, revenue added, or costs reduced by the AI implementation.
- **Prompt Engineering:** The craft of designing reliable prompts, which is considered a high-leverage entrepreneur skill.
- **AI Stack:** The total combination of models, tools, and systems used together to create a business's "intelligence".
- **AI Avatars:** Digital personas used for content creation or customer service that are rapidly changing business economics.
- **AI Strategy:** A deliberate, sequenced plan for how AI provides a genuine competitive advantage over time.
