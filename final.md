# Final summary: Question Smith

This file explains the whole project in plain English: what it does, how it works, what I tried, and what the results are. The facts come from the notebook in this repo.

## 1. Summary

- **What it does:** A coding tutor. Give it a code question. It explains what the code does and why, in beginner-friendly Markdown.
- **Models:** `gpt-4o-mini` (paid, through the OpenAI API) and `llama3.2` (free, runs on my computer with Ollama).
- **Context:** The end-of-week-1 exercise of an LLM course.

## Words used in this file

| Word | Meaning |
|---|---|
| **Ollama** | A free program that runs open language models on a personal computer. |
| **OpenAI-compatible endpoint** | A local address that accepts the same requests as the OpenAI API, so the same code can call a local model. |
| **System prompt** | Fixed instructions that tell the model how to behave. |
| **Streaming** | The answer appears word by word while the model writes it. |

## 2. Final algorithm and model

- A system prompt makes the model a patient programming tutor: simple words, step by step, what and why, short examples, Markdown.
- The same question goes to `gpt-4o-mini` (streamed) and to `llama3.2` through Ollama's OpenAI-compatible endpoint.

## 3. Inputs and outputs

| | What it is |
|---|---|
| **Input** | A code question. |
| **Output** | A beginner-friendly explanation in Markdown from each model. |

**1 example.** Input: a 1-line Python question that uses `yield from` with a set of book authors. Output: a step-by-step Markdown explanation of what `yield from` does, why the set removes repeats, and a short example. Both models get the same question, so a person can compare the 2 answers side by side.

## 4. Libraries and frameworks

- Python, OpenAI SDK, requests, python-dotenv, IPython display
- Ollama (local model server)

## 5. Pipeline

1. Check that the API key is present and has the right form.
2. Build the messages (tutor prompt + question).
3. Stream the `gpt-4o-mini` answer into the notebook.
4. Send the same question to `llama3.2` on `localhost:11434` and show the answer.

## 6. How I checked the output

- **Side-by-side reading:** The 2 answers appear in the notebook, one after the other.
- **Error found in the code:** The system message comes after the user message, and the Llama call does not get the tutor prompt. So the 2 models do not get the same instructions, and the comparison is not fair.
- **Not measured:** No quality score.

## 7. What I tried

| What I tried | What it is | What I learned |
|---|---|---|
| Ollama REST API | Send JSON to Ollama with `requests` | Works, but needs manual JSON. |
| Ollama through the OpenAI client | The OpenAI client with a local `base_url` | The same code can call a paid model or a local model. |

## 8. Problems and fixes

| Problem | Fix |
|---|---|
| Wrong or badly copied API keys. | Check that the key exists, has no spaces, and starts with `sk-proj-`. |
| The system message comes after the user message in the list. | Not fixed. Put the system message first. |
| The Llama call does not send the tutor system prompt. | Not fixed. Send the same system prompt to both models. |

## 9. How to repeat the result

| Item | What the repo has |
|---|---|
| Models | `gpt-4o-mini` and `llama3.2`, no temperature and no seed, so answers can change between runs. |
| Library versions | Not fixed. There is no `requirements.txt` file. |
| How to run | Install Ollama and run `ollama pull llama3.2`. Put `OPENAI_API_KEY` in a `.env` file. Run [Project 4 .ipynb](Project%204%20.ipynb). |

## 10. Impact and results

No measured results. This is a learning exercise.

## 11. Lessons learned

- Local models with an OpenAI-compatible endpoint are easy to swap in.
- Message order matters: the system message goes first.
- Give both models the same instructions before you compare them.
