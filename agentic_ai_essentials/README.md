# Agentic AI Essentials

This directory contains the foundational exercises and projects for the **Agentic AI Essentials** module. This module focuses on the building blocks required to create functional AI agents using Large Language Models (LLMs).

## Module Objectives

In this module, we explore the core mechanisms that allow LLMs to act as agents:

1.  **Prompt Engineering for Agents:** Crafting system prompts that define persona, constraints, and reasoning capabilities.
2.  **Structured Output:** Moving beyond text generation to producing machine-readable formats (JSON) for reliable downstream processing.
3.  **Function Calling (Tool Use):** Enabling the LLM to "act" by invoking defined Python functions or APIs.
4.  **Basic Reasoning Loops:** Implementing the "ReAct" (Reason + Act) pattern where the model observes, thinks, acts, and observes again.

## Key Concepts

### 1. The Agent Loop
The fundamental loop of an agent:
- **Input:** User query or trigger.
- **Thought:** The LLM analyzes the request and decides if it needs more information or can answer directly.
- **Action:** If tools are needed, the LLM selects a tool and generates arguments.
- **Observation:** The tool is executed, and the result is fed back to the LLM.
- **Response:** The LLM synthesizes the final answer based on observations.

### 2. Tools & Interfaces
Defining clear interfaces for tools is crucial. This involves:
- Describing the tool's purpose to the LLM.
- Defining input schemas (types, descriptions).
- Handling tool errors gracefully.

### 3. State & Memory
- **Short-term Memory:** Managing the context window to keep track of the current conversation and tool outputs.
- **System Messages:** Setting the "rules of engagement" for the agent.

## Prerequisites

- Python 3.10+
- Basic understanding of LLM APIs (OpenAI, Anthropic, or local models via Ollama/Llama.cpp).
- Familiarity with `pydantic` for data validation is recommended.

## Setup

Ensure you have your environment variables set up, particularly your API keys (e.g., `OPENAI_API_KEY`, `ANTHROPIC_API_KEY`).

```bash
# Example installation of common dependencies
pip install openai pydantic python-dotenv
```
