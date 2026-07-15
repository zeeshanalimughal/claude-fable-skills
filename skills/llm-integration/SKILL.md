---
name: llm-integration
description: Building LLM features into applications — API patterns, structured output, tool use/agents, RAG, cost control, and evals. Use when integrating Claude/GPT or any LLM API into a product, building agents or chatbots, or designing AI features.
---

# LLM Integration

An LLM is a probabilistic dependency: enormously capable, nondeterministic, occasionally wrong with confidence. Engineering around it is standard distributed-systems discipline plus a few new rules.

## Architecture defaults

- **Isolate the LLM behind your own interface** (`generateSummary(doc): Summary`) — the rest of the app doesn't know which provider/model/prompt is behind it. Models improve monthly; you'll swap and A/B them; your call sites shouldn't care.
- **Calls go server-side, always.** API keys in browser/mobile bundles are public property within hours.
- Prompts live in version control as templates with typed variables — not string-concatenated inline (that's SQL-injection-era engineering; also see prompt injection below).
- Every call: timeout (generation is slow — 30–120s budgets), retry with backoff on 429/5xx/timeouts (see `error-handling`), and a fallback behavior when the LLM is down (feature degrades gracefully, app does not).
- **Stream** any user-facing generation >2s (that's most of them) — perceived latency is the UX; time-to-first-token beats total time.
- Log every call: prompt version, model, input hash, output, latency, token counts, cost. This corpus is your debugging trail *and* your future eval set. Redact PII per your data policy.

## Structured output (the workhorse pattern)

Most product LLM features are: unstructured in → structured out (classify, extract, tag, score, route).

- Use the provider's native structured-output / tool-schema mode — schema-guaranteed beats "please output JSON".
- **Validate anyway** with your schema library (zod/pydantic) at the boundary — treat the LLM like an external API you don't control (because it is).
- On validation failure: one retry that *includes the validation error* ("your output failed: `amount` must be a number — regenerate") fixes most cases; then fall back (default value, human queue, error state). Never let unvalidated model output deeper into the system.
- Enums with an escape hatch: every classification schema includes `"unknown"` — force-fitting breeds confident garbage.
- Keep output schemas flat-ish and commented (field descriptions in the schema are prompt material the model actually reads).

## Tool use / agents

- An agent = model + tools + loop. Reliability engineering:
  - Tools are **narrow, typed, and idempotent-where-possible**, with descriptions written like docs for a smart intern (when to use, when NOT to, example args).
  - **Least privilege**: read tools by default; write/destructive tools gated by confirmation or allowlists. The model *will* eventually call the scary tool creatively.
  - Cap the loop: max steps, max cost per run, wall-clock budget. Agents without budgets occasionally spend $40 pondering.
  - Return tool errors *to the model* ("file not found — here are similar paths: ...") — it self-corrects well when told what went wrong; a bare exception kills runs a hint would have saved.
- Prefer **workflows over agents** when the path is known: a fixed pipeline (extract → validate → transform) is cheaper, faster, and more reliable than an open loop. Agents earn their cost when the path genuinely varies per input.
- Multi-step state: persist progress externally (DB/queue) — a 20-step agent that dies at step 19 and restarts from zero is a cost bug and a duplicate-side-effects bug (idempotency, see `concurrency`).

## RAG (when the model needs your data)

- Escalation ladder — stop at the first rung that works: **just put it in the prompt** (contexts are huge now; a few hundred pages fit) → prompt caching for the static corpus → *then* real retrieval when the corpus exceeds context or freshness demands it.
- Retrieval quality determines RAG quality (the model faithfully summarizes whatever junk you retrieve):
  - Chunk by **semantic units** (sections/headings), not fixed character counts; keep titles/breadcrumbs attached to each chunk.
  - **Hybrid search** (BM25 keyword + embeddings) beats either alone; rerank top-k when quality matters.
  - Retrieve generously, then filter/rerank to the 3–10 chunks that actually go in the prompt.
- Ground the answer: "Answer ONLY from the provided context; if it's not there, say you don't know. Cite the source of each claim." Then show sources in the UI — verifiability converts LLM answers from liability to feature.
- Evaluate retrieval separately from generation ("did the right chunk get fetched?" vs "was the answer faithful?") — they fail independently and get fixed differently.

## Security (see also `security`)

- **Prompt injection is unsolved.** Any content the model reads (user input, retrieved docs, web pages, tool results) may contain adversarial instructions. Mitigate structurally, not with pleading: least-privilege tools, human confirmation on consequential actions, output validation, and never secrets in prompts.
- Model output is untrusted input: escape before rendering (XSS via generated markdown/HTML is real), never eval/execute unsandboxed, authz-check any ID/action it proposes (the model can be sweet-talked into requesting other users' data — your authz layer must not care).
- Don't send data to third-party APIs that your data policy wouldn't allow; redact/minimize by default.

## Cost & latency

- Order of magnitude: input tokens are cheap, output tokens are ~3–5× input, and long context per-call adds up. Measure cost per *feature-use*, not per token.
- The big levers: **use the smallest model that passes your evals** (route easy/hard cases to cheap/strong models), **prompt caching** for repeated prefixes (system prompt + corpus — often 10× savings), cap `max_tokens`, trim conversation history (summarize or window it), batch API for offline work (typically ~50% off).
- Latency levers: streaming (perceived), smaller models, shorter outputs, parallelizing independent calls, caching identical requests.

## Evals (the discipline that separates toys from products)

- Before shipping: 20–50 real cases with expected outcomes. Every prompt/model change runs against them. This is the unit test suite of AI features — without it, every change is a gamble you don't even know you're taking. Start embarrassingly small; grow it from production failures (every user-reported miss becomes a case).
- Grading: exact-match/schema checks for structured tasks; rubric-based LLM-as-judge for open-ended ones (spot-check the judge against human ratings before trusting it).
- In production: log + sample outputs for review, capture user signals (thumbs, edits, retries, abandonment), monitor for drift (provider model updates change behavior under you — pin model versions and upgrade deliberately, running evals on the new version first).
- Set the product's tolerance explicitly: what error rate is acceptable, and what's the failure UX (human fallback, "not sure", silent skip)? Design for the miss, because there will be misses.
