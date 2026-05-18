# LLM Model Comparator

A single-file web tool that runs any prompt through three open-source models simultaneously and scores them side-by-side on **latency**, **cost**, and **quality**.

No build step. No frameworks. Open the HTML file in a browser and go.

---

## Models

| Model | Provider | OpenRouter ID |
|-------|----------|---------------|
| Mistral 7B | Mistral AI | `mistralai/mistral-7b-instruct:free` |
| Llama 3.1 8B | Meta | `meta-llama/llama-3.1-8b-instruct:free` |
| Phi-3 Mini | Microsoft | `microsoft/phi-3-mini-128k-instruct:free` |

All three use OpenRouter's **free tier** — no per-token charges.

---

## Getting started

1. Get a free API key at [openrouter.ai/keys](https://openrouter.ai/keys).
2. Open `llm-comparator.html` in any modern browser (no server needed).
3. Paste your API key into the **OpenRouter API Key** field.
4. Type a prompt (or click **Load example**).
5. Click **Run Comparison** or press `Cmd/Ctrl + Enter`.

Your API key is stored in `sessionStorage` so it persists for the browser session but is never written to disk or sent anywhere other than OpenRouter.

---

## Scoring

All three requests fire in parallel. As responses arrive, each model card is populated with three metrics.

### Latency
Measured client-side using `performance.now()` — the wall-clock time from when the request was sent to when the full response was received. Reported in seconds.

### Cost
Read directly from OpenRouter's `usage.cost` field in the API response. If that field is absent (e.g. on the free tier) it falls back to `(prompt_tokens × input_price + completion_tokens × output_price) / 1,000,000`. Free-tier models report `$0.00`.

### Quality (0–100)
A heuristic score composed of four equally-weighted sub-dimensions:

| Dimension | What it measures |
|-----------|-----------------|
| **Relevance** (25 pts) | Jaccard-style keyword overlap between the prompt and the response. Higher overlap = more on-topic. |
| **Completeness** (25 pts) | Response word count relative to the target length (half of the configured max-tokens cap, minimum 40 words). A response that fills the budget scores higher. |
| **Structure** (25 pts) | Presence of formatting elements — code fences, bullet lists, numbered lists, and headings each add points. Rewards organised, scannable output. |
| **Fluency** (25 pts) | Average sentence length. Sentences averaging 10–25 words score 100; very short or very long averages are penalised. |

The final score is the arithmetic mean of the four dimensions. Each model's score on every metric is coloured **green** (best), **yellow** (middle), or **red** (worst) relative to the other two models. The overall winner — lowest combined rank across all three metrics — gets a highlighted card border.

---

## Controls

| Control | Effect |
|---------|--------|
| **Max tokens** | Upper bound on response length (256 / 512 / 1024 / 2048) |
| **Temperature** | Sampling temperature — 0 is deterministic, 1.0 is most creative |
| **Load example** | Fills the prompt with a random pre-written question |
| **Clear** | Empties the prompt field |
| `Cmd/Ctrl + Enter` | Keyboard shortcut to run the comparison |

---

## Files

```
llm-comparator.html   — the entire app (HTML + CSS + JS, no dependencies)
README.md             — this file
```

---

## Technical notes

- All API calls go directly from the browser to `https://openrouter.ai/api/v1/chat/completions` using the standard OpenAI-compatible chat completions endpoint.
- Requests are fired with `Promise.allSettled` so a failure in one model does not block the others.
- Response text is lightly rendered: triple-backtick code fences become `<pre>` blocks and single-backtick spans become `<code>` elements. All output is HTML-escaped before rendering to prevent injection.
- No analytics, no telemetry, no external assets. The page works fully offline once loaded (except for the API calls themselves).
