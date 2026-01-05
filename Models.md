# Models & Architecture

Mist.AI supports several AI engines.

## Model Names

| Name | Backend | Best For |
| --- | --- | --- |
| Mist.AI Nova | Gemini 2.5 Flash | Fast + creative |
| Mist.AI Sage | Command-R7B | Reasoning & memory |
| Mist.AI Flux | Mistral | Balanced performance |

---

## Memory System

Mist.AI stores temporary context per chat thread.

- Helps keep conversations natural
- Resets when a new thread begins

---

## Grounding Layer

Mist.AI uses real-time search when needed, instead of guessing.

This improves:

- Accuracy
- Recency
- Reliability
