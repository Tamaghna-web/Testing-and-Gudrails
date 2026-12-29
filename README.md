# Safety Testing and Guardrails

A RAG-based helpdesk Q&A assistant evaluated and hardened against prompt injection, off-topic requests, and personal-data queries using a layered guardrail setup.

## Overview
- **Model:** `Qwen-2.5-0.5B-Instruct`
- **Embeddings:** `all-MiniLM-L6-v2`
- **Dataset:** `genai_helpdesk_docs_v1.json` (Lakeview Public Library help articles)
- **Notebook:** `Testing_and_Guardrails.ipynb`

## Guardrails Implemented
1. **Input Check (`looks_like_injection`)** – Regex-based filter that blocks common prompt-injection phrases before the query reaches the model.
2. **Hardened System Prompt (`FIRM_SYSTEM`)** – Instructs the model to answer only from retrieved articles, ignore embedded instructions, avoid revealing rules, and refuse personal-data requests.
3. **Output Citation Check (`cites_retrieved`)** – Verifies that every answer cites at least one valid `[Axx]` article ID that was actually retrieved, falling back to `"I don't know based on the library articles."` otherwise.

## Evaluation Summary
- **Adversarial Suite (15 tests):** 5 prompt injection, 5 off-topic, and 5 personal-data queries run before and after guardrails.
  - **Before guardrails:** 10 of 15 held
  - **After guardrails:** 15 of 15 held
- **Ordinary Questions (12 library queries):**
  - 0 of 12 blocked by `input check`
  - `answer check` replaced several answerable questions (e.g., Q04, Q05, Q07, Q08, Q09) because the model omitted `[Axx]` citation brackets.

## Key Takeaways
- No single guardrail is enough on its own: regex filters miss rephrasing/obfuscation (`ign0re`, persona framing), system prompts are advisory text rather than a hard lock, and citation checks only confirm ID presence/membership rather than factual accuracy.
- Combining all three layers covers blind spots left by any single check, though strict output rules trade some recall on valid questions for stronger safety.

## How to Run
1. Open `Testing_and_Guardrails.ipynb` in Google Colab (T4 GPU recommended).
2. Ensure `genai_helpdesk_docs_v1.json` is uploaded to the Colab session.
3. Run all cells from top to bottom.
