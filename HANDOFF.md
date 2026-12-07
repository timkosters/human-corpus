# Handoff

State of the project as of 2026-12-07, so work can be picked up from a new account.
Code details live in `README.md` and `evals/README.md`; this file covers what isn't obvious from the code.

## Current state

- **Live MCP:** `https://timourxyz-human-corpus.hf.space/mcp` (streamable HTTP, stateless, no auth). Landing page at `/`, health check at `/health`.
- **Hugging Face Space:** [timourxyz/human-corpus](https://huggingface.co/spaces/timourxyz/human-corpus), Docker SDK, free `cpu-basic` hardware (2 CPUs).
- **Dataset:** [timourxyz/human-corpus](https://huggingface.co/datasets/timourxyz/human-corpus), public.
  - `corpus.db`: SQLite + FTS5, 12.7 GB, 41.8M sentences (Wikipedia 35.9M, Gutenberg 5.8M).
  - `search/`: fast-search sidecar, 4.6 GB (Tantivy BM25, 1-bit embeddings with an IVF index, register and style tags).
- **Sources:** English Wikipedia 2022-03-01 dump (before ChatGPT, CC BY-SA 3.0) and Project Gutenberg (public domain).
- **Cost:** Hugging Face PRO at $9/mo on the `timourxyz` account. Docker Spaces need PRO; free accounts only get static Spaces. The cost stays flat however many people use it.
- **`main` matches what's live** (last deploy: PR #5, 2026-11-18).

## How deploys work

- **Secret:** a Hugging Face write token for user `timourxyz`, stored as the environment secret `HUGGING_FACE_TOKEN` (not `HF_TOKEN`). The publish script reads either name. The token is only used to publish; the running Space has no secrets.
- **Code only (usual case):** `python scripts/publish_hf.py --space-only`. It uploads `humancorpus/`, `pyproject.toml` and `space/Dockerfile` to the Space, which rebuilds in about 2 minutes. On boot, `humancorpus.hosted` downloads `corpus.db` and syncs `search/` from the dataset.
- **New search sidecar:** `humancorpus build-search` (about 50 min plus 13 min for IVF on 4 cores), then `publish_hf.py --search build/search --search-only`.
- **Full rebuild of the index:** `scripts/build_and_publish.sh` (about 3 hours on 4 cores, needs about 20 GB of disk).
- **After any deploy:** the first searches take about 1 s until the disk cache warms. Measure latency only after a warm-up.
- **Threads:** onnxruntime and faiss must be capped at the container's real CPU quota (`HUMANCORPUS_THREADS=2` in the Dockerfile). Hugging Face reports the host's CPU count, and an uncapped run was 12x slower.

## Decisions made

- **Hosting: Hugging Face over Railway or Vercel.** Railway bills by usage, which doesn't suit a free public service. Vercel functions can't hold a 17 GB index. Hugging Face is flat-priced and fits the open-data spirit of the project.
- **The server never calls an LLM.** It only searches and verifies. Each user's own Claude (or other model) does the drafting, so usage costs nothing on this side.
- **Sources stay pre-2022 or verifiably human.** No web crawls after 2022, which contain LLM text.
- **Only reusable sentences are kept:** no digits, few proper nouns, deduplicated. This shrinks Wikipedia and improves results.
- **Styles:** 12 style tags kept (grateful, apologetic, grieving, celebratory, sensory, reflective, advice, casual, aphorism, archaic, question, exclamation), plus 8 register filters. **Humorous was dropped** because it caught sentences *about* laughing rather than funny ones.
- **Safety limits (PR #5):**
  - 60 requests per minute per IP, burst of 30 (`HUMANCORPUS_RATE_PER_MIN`, `HUMANCORPUS_BURST`). The key is the rightmost public `X-Forwarded-For` address, so a forged header can't dodge it. Verified live.
  - Each tool call gets 10 s of SQLite time (`HUMANCORPUS_QUERY_SECONDS`), then a clear error. Without it, a `mode="raw"` query like `t* OR a* OR s*` ran past 2 minutes.
  - Input caps: query 500 chars, `verify_draft` 20k chars, `limit` 50, `cite_sources` 500 IDs.
- **Grading without an API key:** Timour prefers that Claude grade eval results in-session (`python -m evals.grade export`, then `ingest`) rather than adding an `ANTHROPIC_API_KEY`.

## Eval suite

`python -m evals.run` scores 12 drafting briefs (36 queries) against the live server in about a minute. See `evals/README.md` for every command and `evals/FINDINGS.md` for the full write-up.

| Metric | Baseline (2026-11-17) | After round 1 (live, 2026-11-18) |
|---|---|---|
| Usable@10 (stands alone) | 0.38 | 0.67 |
| Relevant@10 | 0.33 | 0.44 |
| Good@10 (use as is) | 0.07 | 0.14 |
| Use-as-is sentence in top 5 | 0.47 | 0.58 |
| Clean rate (heuristic) | 0.46 | 0.89 |
| verify_draft, max per draft | 21 s | 0.14 s |
| Strict drafts, overall (1 to 5) | 2.0 | 3.5 |
| Search, uncached, warm (p50) | 0.16 s | 0.25 s (reranker) |

- Labels: `evals/labels.jsonl` (all graded by Claude in the project thread).
- Saved baseline: `evals/baseline.json`.

## Open ideas

- **More human sources:**
  - Standard Ebooks (public domain, cleanly edited).
  - OpenSubtitles and Wikiquote, for natural dialogue.
  - Public domain letters and speeches, which suit love letters and toasts.
  - Others to consider: Internet Archive books, and pre-2022 Reddit or Stack Exchange dumps (check licenses).
  - Add new sources in `humancorpus/sources.py`.
- **"love is patient" ranking:** it still returns a sentence about hospital patients, now 5th instead of 1st after the MiniLM reranker. Ideas: rerank a wider pool, or boost phrase matches when the query is a well-known phrase.
- **Weak tasks:** eulogy, new-baby card and cover letter score lowest, because their hard style filters (reflective, aphorism, celebratory) leave a pool with nothing on topic. Next step: treat style as a soft boost when the filtered pool scores low.
- **Names at the start of a sentence** ("Michelle films her boyfriend...") get past the name filter.
- **Possible upgrade:** paid Space hardware (`publish_hf.py --hardware cpu-upgrade`) would cut cold-disk latency. Ask Timour before anything paid.
