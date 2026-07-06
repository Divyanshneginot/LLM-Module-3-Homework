# LLM Zoomcamp — Module 3: AI Orchestration with Kestra

## Setup

1. Clone this repository
2. Copy `.env.example` to `.env` and add your Gemini API key
3. Start Kestra:
   ```bash
   docker compose up -d
   ```
4. Open Kestra UI at http://localhost:8080 (login: `admin@kestra.io` / `KestraZoomcamp2026!`)
5. Import all flows from the `flows/` directory

## Homework Answers

### Question 1: Context Engineering
**Answer: AI Copilot has access to current Kestra plugin documentation**

Kestra's AI Copilot uses context engineering — it injects current plugin documentation, schemas, and examples into the prompt. ChatGPT only has its (potentially outdated) training data.

### Question 2: RAG vs No RAG
**Answer: Vague, generic, or fabricated — the model guesses from training data**

The no-RAG response (`1_chat_without_rag.yaml`) listed fabricated features like "AWS Lambda Tasks" and "Advanced Retry Strategies" — none of which are actual Kestra 1.1 features.

### Question 3: Token usage — short summary
**Answer: 60-100 tokens**

Ran `4_simple_agent.yaml` with `summary_length = short`. Token usage from logs:
```
Multilingual Agent:
- Input tokens: 282
- Output tokens: 75
- Total tokens: 357
```

### Question 4: Token usage — long summary
**Answer: 2-5x more**

Ran `4_simple_agent.yaml` with `summary_length = long`. Token usage from logs:
```
Multilingual Agent:
- Input tokens: 282
- Output tokens: 180
- Total tokens: 462
```
Ratio: 180 / 75 = **2.4x more** output tokens.

### Question 5: Modifying a flow
**Answer: 2-4x more**

Changed `english_brevity` prompt from "exactly 1 sentence" to "exactly 3 sentences", ran with `summary_length = long`:

| Version | `english_brevity` output tokens |
|---------|-------------------------------|
| 1 sentence | 42 |
| 3 sentences | 98 |

Ratio: 98 / 42 = **2.33x more** output tokens.

### Question 6: Best Practices
**Answer: Use traditional task-based workflows for predictability and auditability**

For production workflows in highly regulated industries requiring deterministic, repeatable results, traditional task-based workflows provide the predictability and audit trail needed. AI agents are non-deterministic by nature.

## Answer Key

| Question | Answer |
|----------|--------|
| Q1 | AI Copilot has access to current Kestra plugin documentation |
| Q2 | Vague, generic, or fabricated — the model guesses from training data |
| Q3 | 60-100 tokens |
| Q4 | 2-5x more |
| Q5 | 2-4x more |
| Q6 | Use traditional task-based workflows for predictability and auditability |
