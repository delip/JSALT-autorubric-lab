# JSALT Lab — Rubric-based evaluation with LLM-as-judge

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/delip/JSALT-autorubric-lab/blob/main/lab.ipynb)

A 90-minute hands-on lab for the JSALT tutorial on **rubric-based evaluation with LLM-as-judge**,
built on [autorubric](https://github.com/delip/autorubric) and running entirely on
[Groq](https://console.groq.com)'s free tier. Click the badge above to open the notebook in Colab.

## What you'll do
- **Part 1 (essays):** define a rubric, grade a submission, and — the core skill — **validate the
  judge** against human labels (accuracy, Cohen's κ, bootstrap CI). Then make a judge more reliable with
  an **ensemble** and **few-shot calibration**, and measure the lift.
- **Part 2 (choose one):**
  - **Track A — HealthBench:** *per-item* physician rubrics + **abstention** (`CANNOT_ASSESS`).
  - **Track B — CHARM-100:** multi-choice **ordinal/nominal** scales + **position-bias** shuffling.

## Setup (Colab)
1. Open `lab.ipynb` via the badge.
2. Get a free Groq API key: <https://console.groq.com/keys> (no credit card).
3. Run the setup cells; paste your key when prompted (or add it as a Colab secret named `GROQ_API_KEY`).

You only need a key for **live** cells. By default the notebook runs in **cached** mode and serves all
aggregate results from pre-computed checkpoints — no API calls, nothing can rate-limit you.

## Default judge & free-tier budget
The default judge is **`groq/openai/gpt-oss-20b`** (small and fast). The ensemble demo adds a
**different-family** juror, **`groq/llama-3.3-70b-versatile`** (Meta vs OpenAI), to decorrelate bias.
Both require **autorubric ≥ 1.5.2** (1.5.1 fixes structured-output grading for non-OpenAI models on
Groq's strict-schema backend; 1.5.2 adds pooled rubric-point metrics for per-item rubrics, used by the
HealthBench track). Groq's free tier for gpt-oss-20b is roughly
**30 req/min · 8K tokens/min · 1K req/day · 200K tokens/day** per account
([current limits](https://console.groq.com/docs/rate-limits)); the 70B juror has a tighter daily cap
and is only used for the (cached) ensemble demo. autorubric makes **one call per criterion**, so the
notebook keeps live grading to a few items and serves everything else from cache.

## Repo layout
```
lab.ipynb                  # the lab (open this in Colab)
data/                      # small datasets bundled for the lab
  essay_grading_dataset.json   # 11 essays, 5 binary criteria (Part 1)
  charm100_subset.json         # 15 chatbot responses, multi-choice (Track B)
  healthbench_subset.json      # 10 medical Q&A, per-item rubrics (Track A)
checkpoints/               # pre-computed eval results -> cached mode (no API calls)
scripts/build_checkpoints.py   # regenerate checkpoints once (needs a Groq key)
requirements.txt
```

## Regenerating the checkpoints
The cached results are real autorubric output from `openai/gpt-oss-20b`. To regenerate them (e.g. after
changing a rubric or the subsamples):
```bash
pip install -r requirements.txt
export GROQ_API_KEY=...        # your key
python scripts/build_checkpoints.py
```
This is rate-limited by the free tier and takes a while; `resume=True` lets you re-run to finish a
partial build. Commit the refreshed `checkpoints/` directory.

## Data provenance
All three datasets are subsampled from the [autorubric](https://github.com/delip/autorubric) example
data (essays, CHARM-100) and HealthBench-derived per-item rubrics. They are small teaching subsets, not
benchmark splits.

## Learn more
- Cookbook (20+ recipes): <https://autorubric.org/docs/cookbook/>
- API reference: <https://autorubric.org/docs/api/>
