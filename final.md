# Final summary: Question-Smith

This file explains the whole project in plain English: what it does, how it works, what I tried, and what the results are. The facts come from the notebook in this repo.

## 1. Summary

- **What it does:** A coding tutor. Give it a code question. It explains what the code does and why, in beginner-friendly Markdown.
- **Models:** `gpt-4o-mini` (paid, through the OpenAI API) and `llama3.2` (free, runs on my computer with Ollama).
- **Context:** The notebook says it is the end-of-week-1 exercise of an LLM course.

## 2. Final algorithm and model

- A system prompt makes the model a patient programming tutor: simple words, step by step, what and why, short examples, Markdown.
- The same question goes to `gpt-4o-mini` (streamed) and to `llama3.2` through Ollama's OpenAI-compatible endpoint.

## 3. Inputs and outputs

| | What it is |
|---|---|
| **Input** | A code question, for example a Python `yield from` line. |
| **Output** | A beginner-friendly explanation in Markdown from each model. |

## 4. Libraries and frameworks

- Python, OpenAI SDK, requests, python-dotenv, IPython display
- Ollama (local model server)

## 5. Pipeline

1. Check that the API key is present and has the right form.
2. Build the messages (tutor prompt + question).
3. Stream the `gpt-4o-mini` answer into the notebook.
4. Send the same question to `llama3.2` on `localhost:11434` and show the answer.

## 6. What I tried

| What I tried | What it taught me |
|---|---|
| Ollama REST API with `requests` | Works, but needs manual JSON. |
| Ollama through the OpenAI client (`base_url`) | The same code can call a paid model or a local model. |

## 7. Problems and fixes

| Problem | Fix |
|---|---|
| Wrong or badly copied API keys. | Check that the key exists, has no spaces, and starts with `sk-proj-`. |
| The system message comes after the user message in the list. | Not fixed. Put the system message first. |
| The Llama call does not send the tutor system prompt. | Not fixed. Send the same system prompt to both models. |

## 8. My own contribution

All commits in this repo are mine. The task comes from a course exercise.

## 9. Impact and results

No measured results. This is a learning exercise.

## 10. Lessons learned

- Local models with an OpenAI-compatible endpoint are easy to swap in.
- Message order matters: the system message goes first.
