# Onyx RAG Regression Guard

**Theme:** Trending Repo Modification
**One-liner:** A CLI companion for [onyx](https://github.com/onyx-dot-app/onyx) that replays your real query history after any config change and surfaces answer regressions before users notice them.

## Problem

Onyx lets you swap LLMs, retune chunking, add connectors, and adjust reranking — any of which can silently degrade answer quality. There is no built-in way to know if upgrading from GPT-4o to a new model, or adding a new document corpus, broke the answers your users relied on yesterday. The only signal today is user complaints.

## The sketch

A Python CLI that talks to Onyx's REST API. First run: `onyx-regress snapshot` — it pulls the last N real Q&A pairs from your Onyx instance and stores them locally as a golden dataset (question + accepted answer text). After a config change: `onyx-regress diff` — it replays each saved question against the live Onyx API, then runs each (old answer, new answer) pair through a lightweight LLM judge (Claude Haiku) that scores semantic similarity and flags whether the answer regressed, improved, or held stable. Output is a Rich terminal table sorted by regression severity, with a final pass/warn/fail verdict. No instrumentation of Onyx required — just the public chat API.

## Why now

Onyx is gaining ground as the open-source enterprise Copilot alternative, and its config surface (hybrid search, rerankers, multi-LLM routing) has grown fast enough that production teams now swap settings weekly. LLM-as-judge evaluation is cheap and reliable enough at the Haiku tier to make this practical without a GPU.

## Demo surface

A terminal diff table: each row shows the query, old answer snippet, new answer snippet, judge score delta, and a colored verdict badge (green STABLE / yellow SHIFTED / red REGRESSED). Screenshottable in 80 columns.

## Risks / honest take

The Onyx chat API shape is not contractually stable — a minor version bump could break the snapshot exporter. More fundamentally, the LLM judge measures semantic overlap, not factual correctness or user preference, so a confidently wrong new answer can score as STABLE. Useful for catching obvious regressions; not a substitute for human eval on critical queries.

## Stack guess

Python, `httpx` (Onyx API), `anthropic` SDK (Haiku judge), `rich` (terminal table), `typer` (CLI), local JSON for golden snapshots

---

_Spawned from [auto-brainstorm](https://github.com/zizhao-hu/auto-brainstorm) on 2026-05-04. Theme: `trending-fix`. This repo is auto-generated — if no one stars, forks, or files an issue within 7 days, it gets garbage-collected._
