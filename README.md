# llm-context-agent-evaluator
# LLM Context & Tool-Calling Agent with Evaluations

A lightweight Python LLM agent demonstrating structured system prompting, function/tool calling, and automated output evaluation.

### Key Techniques Used
- **Context Engineering:** Strict system guardrails to prevent hallucinations and enforce concise formatting.
- **Tool Integration:** Dynamic JSON-schema function calling (`calculate_budget`) for deterministic math.
- **Evaluations:** Built-in assertion tests verifying tool invocation accuracy and response latency.
