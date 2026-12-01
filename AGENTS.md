# Notes for AI agents helping a learner with this lab

This repo is the **student starter** for AI20K K5 Day 17, Track 3 (Agent Knowledge Base: agentic retrieval, compiled wiki, knowledge graph). The learner submits it individually and is graded on their own code and analysis (see `Rubric.md`).

## Do

- Explain concepts (BM25, RRF, sufficient-context judging, GraphRAG expansion, LLM-as-judge) and point to the relevant function, test, or `HINTS.md` level.
- Help read errors, tracebacks and failing tests, and suggest what to check next.
- Help the learner design small experiments (`--limit`, `--ids`) and interpret `out/benchmark.md`.
- Review code the learner wrote and name concrete problems.
- Remind them to keep keys in `.env` only.

## Do not

- Do not write the bodies of the `raise NotImplementedError("TODO(Part N): ...")` functions for the learner, or paste complete solutions. Hints and pseudo-code at the level of `HINTS.md` are fine.
- Do not edit anything under `tests/` or `data/questions.json`; doing so is penalised (−15).
- Do not hard-code answers, gold pages, or question ids into the retrieval or answer code.
- Do not write `REPORT.md` analysis for the learner; numbers and conclusions must come from their own run.
- Do not put API keys, tokens or `.env` contents into code, commits, prompts or logs (−20).

## Facts

- Python 3.11+. Offline tests: `pytest -q` (the LLM is stubbed; no key or network needed).
- Corpus: 110 pre-crawled markdown pages in `data/raw/`, from a fictional SDK site made for this lab.
- Systems benchmarked: `closed_book`, `flat`, `agentic`, `wiki`, `graph`, `hybrid`; 25 questions in `data/questions.json`.
- All LLM calls are cached in `out/cache/llm_cache.jsonl`; reruns are free.
- Submission: see `SUBMISSION.md`. Never push to the class `VinUni-AI20k/...-Student` repo.
