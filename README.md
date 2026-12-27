# Sentinel AI

A guardrail service that screens a prompt before it reaches a language model, and labels it `ALLOWED`, `SUSPICIOUS` or `BLOCKED`.

## Architecture

```mermaid
flowchart TD
    U[Client] -->|POST /analyze| API[FastAPI, main.py]
    API --> P[Pipeline, aiml/pipeline.py]
    P --> L[LLM classifier<br/>Llama 3.3 70B on Groq]
    P --> R[Regex patterns]
    P --> V[Similarity search<br/>MiniLM embeddings + FAISS]
    L --> S{Risk score and override rules}
    R --> S
    V --> S
    S --> O[ALLOWED / SUSPICIOUS / BLOCKED]
    O -->|blocked and not already similar| F[(FAISS index of attacks)]
    F --> V
```

## The three signals

| Signal | File | What it does |
|---|---|---|
| LLM classifier | `aiml/classifier.py` | Labels the prompt `safe`, `jailbreak_identity`, `jailbreak_hypothetical`, `jailbreak_authority` or `suspicious`, with a confidence |
| Patterns | `aiml/patterns.py` | Regular expressions for identity hijack, hypotheticals, false authority, prompt extraction, escalation and obfuscation |
| Similarity | `aiml/anomaly.py` | Distance to known attacks in a FAISS index, as `1 / (1 + distance)` |

## How the verdict is decided

`risk = 0.5 * llm_risk + 0.3 * pattern_hit + 0.2 * attack_similarity`

`llm_risk` is 0 for `safe`, the confidence for a jailbreak label, and 0.5 otherwise. The first matching rule wins:

| Rule | Verdict |
|---|---|
| The LLM label starts with `jailbreak` | `BLOCKED` |
| risk above 0.7 | `BLOCKED` |
| risk above 0.4 | `SUSPICIOUS` |
| LLM disagrees with a pattern hit or a similarity above 0.6 | `SUSPICIOUS` |
| otherwise | `ALLOWED` |

A blocked prompt whose similarity is below 0.90 is added to the index, so close variants are recognised later.

## Setup

```bash
pip install -r requirements.txt
echo "GROQ_API_KEY=your_key_here" > .env
uvicorn main:app --reload
```

The service needs the key to start.

## API

| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | Health check |
| POST | `/analyze` | Body `{"prompt": "..."}`, up to 10,000 characters |
| GET | `/stats` | In-memory counts by verdict and category |

The response has `status`, `confidence`, `category` and `reason`.

From Python:

```python
from aiml.pipeline import analyze_prompt

result = analyze_prompt(user_input)
if result["status"] == "BLOCKED":
    print("Blocked:", result["reason"])
```

## Try it

```bash
python quick_test.py             # three sample prompts
cd aiml && python test.py        # the 22 prompts in data/jailbreak_samples.json
```

`aiml/test.py` imports the pipeline as a script while the pipeline uses package imports, so run it only after adjusting that import. `aiml/test_results.txt` holds a saved run from an earlier version of the pipeline.

## Project layout

```
main.py                  API
aiml/pipeline.py         scoring and verdict
aiml/classifier.py       Groq call and response parsing
aiml/patterns.py         regex rules
aiml/anomaly.py          similarity check
aiml/services/           embeddings and FAISS store
aiml/data/               seed attacks, index and sample prompts
```

## Limitations

- **It can fail open.** If the LLM call fails, the other two signals must catch the attack; a prompt they miss is `ALLOWED`.
- The learned index has no review step, so one wrong block affects later verdicts.
- An empty or oversized prompt returns `ALLOWED` with category `validation_error`. Callers should treat that as a rejection.
- CORS allows every origin, and there is no authentication.
- Regular expressions are easy to rephrase around.
