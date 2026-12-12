---
title: Inference Bench
tagline: vLLM and SGLang measured on free T4 GPUs with synthetic load, a quality score beside every speed number, and a cost model checked blind.
kind: case-study
status: shipped
role: Product and build
year: 2026
featured: false
order: 10
tags:
  - llm-serving
  - benchmarking
  - cost-model
  - vllm
  - sglang
headline:
  value: 6.97%
  label: error of the cost model's prediction for a configuration it had not seen, against a pre-registered bar of 15% (pass)
  note: The configuration, its neighbour and the ratio were published before it ran. Measured on Kaggle's free T4s, single node, synthetic load.
metrics:
  - value: 53 of 60
    label: cells where SGLang's throughput was below vLLM's on the same T4 cell
  - value: $0.380
    label: per million output tokens for the 7B model on one T4 at 60% utilisation (vLLM, AWQ 4-bit)
  - value: 17 of 84
    label: vLLM cells that missed the 5% repeatability bar (fail, published)
  - value: $0
    label: "GPU spend: every session on Kaggle's free tier"
links:
  repo: https://github.com/biplob819/inference-bench
  site: https://biplob819.github.io/inference-bench/
  prd: https://github.com/biplob819/inference-bench/blob/main/Inference%20Bench%20PRD.md
  techspec: https://github.com/biplob819/inference-bench/blob/main/Inference%20Bench%20Tech%20Spec.md
  architecture: https://github.com/biplob819/inference-bench/blob/main/docs/assets/system-design.svg
  dataflow: https://github.com/biplob819/inference-bench/blob/main/docs/assets/dataflow.svg
  methodology: https://github.com/biplob819/inference-bench/blob/main/docs/prereg.md
  howBuilt: https://github.com/biplob819/inference-bench/blob/main/docs/how-i-built-it.md
stack:
  - Python
  - vLLM
  - SGLang
  - EvalKit
  - pandas
  - Parquet
  - Kaggle notebooks
  - GitHub Actions
images:
  - src: https://raw.githubusercontent.com/biplob819/inference-bench/HEAD/docs/assets/system-design.svg
    alt: "System design, the decision view: a platform owner's needs, the levers measured here and the evidence behind each, with what was not built dashed"
    kind: system
    caption: "The decision view, for a PM or AI architect: each column follows a need to the lever that answers it and the evidence. Dashed boxes are not built."
  - src: https://raw.githubusercontent.com/biplob819/inference-bench/HEAD/docs/assets/architecture.svg
    alt: "How it is built: the Kaggle notebook session with the engine under test, and the CPU steps that turn committed results into the dashboard"
    kind: architecture
    caption: "The build view, for engineers: components, boundaries and pinned versions."
  - src: https://raw.githubusercontent.com/biplob819/inference-bench/HEAD/docs/assets/dataflow.svg
    alt: Data flow from a request to the rate card
    kind: dataflow
  - src: https://raw.githubusercontent.com/biplob819/inference-bench/HEAD/docs/assets/dashboard.png
    alt: "The top of the live dashboard: the headline, the engine result and the pre-registered verdicts"
    kind: screenshot
    caption: "The live dashboard: the blind cost check first, then every pre-registered verdict as published, failures included."
  - src: https://raw.githubusercontent.com/biplob819/inference-bench/HEAD/docs/assets/result-engines.png
    alt: Throughput against p95 time to first token per model, vLLM and SGLang, with each load level's table
    kind: result
    caption: Measured on Kaggle's free T4s, single node, synthetic load. SGLang (orange) was below vLLM (blue) in 53 of 60 cells; rows whose repeats missed the 5% spread are flagged FAIL.
  - src: https://raw.githubusercontent.com/biplob819/inference-bench/HEAD/docs/assets/result-market.png
    alt: Cost per million output tokens against p95 time to first token, each configuration a point and each dated market listing a dashed line
    kind: result
    caption: Cost at 60% utilisation. Ringed points missed their spread; hollow points failed the quality rule and are never offered. Even fully used, the T4 cannot match DeepInfra's 7-8B price.
  - src: https://raw.githubusercontent.com/biplob819/inference-bench/HEAD/docs/assets/walkthrough.gif
    alt: "Walkthrough: a simulated load test, the cost model and the dashboard rebuilt from committed results"
    kind: walkthrough
proof:
  - label: SGLang sweep report, with the engine comparison (JSON)
    url: https://github.com/biplob819/inference-bench/blob/main/results/n41-report/report.json
  - label: vLLM sweep report (JSON)
    url: https://github.com/biplob819/inference-bench/blob/main/results/n31-report/report.json
  - label: Cost model, held-out check and rate card (JSON)
    url: https://github.com/biplob819/inference-bench/blob/main/results/n52-cost/report.json
  - label: Quality report (JSON)
    url: https://github.com/biplob819/inference-bench/blob/main/results/n51-report/report.json
  - label: Compute log
    url: https://github.com/biplob819/inference-bench/blob/main/docs/compute-log.md
  - label: Pre-registered thresholds
    url: https://github.com/biplob819/inference-bench/blob/main/docs/prereg.md
  - label: Live dashboard
    url: https://biplob819.github.io/inference-bench/
cost: $0 GPU spend (Kaggle free tier); costs priced at Google Cloud's dated T4 list price
license: Apache-2.0
harness: true
datasets:
  - name: qiaojin/PubMedQA (pqa_labeled)
    url: https://huggingface.co/datasets/qiaojin/PubMedQA
    note: MIT licence. The 1000 expert-labelled yes/no/maybe questions (PQA-L), scored with EvalKit for the quality check; source https://github.com/pubmedqa/pubmedqa.
  - name: ibench workload grid v1
    url: https://github.com/biplob819/inference-bench/blob/main/src/ibench/workloads/v1.yaml
    note: "Apache-2.0 (this repo). The load generator's prompts: synthetic, generated from a fixed seed; no real user data."
story:
  overview: "Open-weights LLM serving measured on Kaggle's free T4 GPUs: single node, synthetic load from a fixed workload grid. vLLM ran three Qwen2.5 models (0.5B, 1.5B and 7B) in four precisions with prefix caching, speculative decoding and two GPUs as levers; SGLang ran the same grid where the T4 supports it. Every model and precision has a quality score beside its speed, and a cost model turns the measurements into cost per million tokens, a rate card and a blind check of its own prediction. Thresholds were committed before any run, and every result is published pass or fail."
  impact:
    - The cost model's blind prediction landed within 6.97% of the measured cost (bar 15%, pass).
    - "What the results show a platform owner, on a T4 with synthetic load: the cheapest configuration that passes the quality rule is a quantised model on vLLM for every size measured; 3 of the 4 4-bit versions of the 1.5B and 7B models failed the quality rule; and a T4 cannot match the cheapest listed 7-8B price even fully used."
    - The 0.5B model's FP16 reference scores 10.8 and answers "maybe" to 990 of 1000 questions, so its quantised versions are "acceptable" only against a model that mostly gives one answer; treat its quality as unmeasured.
    - SGLang's throughput was below vLLM's in 53 of 60 cells on the T4, from 0.17 to 1.19 times vLLM's.
    - A static dashboard, a one-page rate-card memo and a serving recipe, built only from committed results, with a test that traces each number.
  pain:
    who: A platform owner choosing how to serve open models on small GPUs, and at what price
    problem: Engine benchmarks rarely put quality next to speed, and rarely turn speed into a cost per token with a price that can be checked. The owner has to pick an engine, a precision and a load level per model and a price that covers the GPU, with evidence.
    evidence:
      - text: On one T4 at 60% utilisation the 7B model costs $0.116 per million input and $0.380 per million output tokens.
        source: Cost model and rate card
        url: https://github.com/biplob819/inference-bench/blob/main/results/n52-cost/report.json
      - text: 3 of the 4 4-bit versions of the 1.5B and 7B models scored more than 2 points below FP16.
        source: Quality report
        url: https://github.com/biplob819/inference-bench/blob/main/results/n51-report/report.json
  bet: If speed, quality and cost are measured on the same small GPU under thresholds fixed in advance, and the cost model is tested blind on a configuration it has not seen, a platform owner can choose a configuration and a price from evidence instead of vendor claims.
  priorities:
    - item: A load generator, a versioned workload grid and a per-request log, with warm-up passes and three repeats
      call: built
      why: Every published number can be rebuilt from the raw requests, and the repeats show how noisy each cell is.
      source: D-4; D-8
    - item: A vLLM sweep and an SGLang sweep on the same free T4s, landed session by session
      call: built
      why: Two engines on the same hardware and load make the engine comparison fair.
      source: D-10; D-16; D-19
    - item: A quality score per model and precision, with a points rule for quantised models
      call: built
      why: A fast configuration that answers worse is not a cheaper one.
      source: D-21
    - item: A cost model checked blind on a held-out configuration, and a rate card
      call: built
      why: A cost model is only useful if it predicts what it has not seen.
      source: D-22; D-23; D-24
    - item: A metered price where fewer than three providers list a model size
      call: cut
      why: A median of one or two listings is not a market price; the rate card shows our cost beside each listing.
      source: D-24
    - item: A third engine (TensorRT-LLM or NIM) on a rented GPU
      call: later
      why: It needs paid GPU time; every session so far ran free.
      source: Inference Bench PRD.md
    - item: Newer GPUs such as the L4
      call: later
      why: Only the T4 was measured; an extrapolated row could mislead.
      source: D-22
  evals:
    - name: Cost model, held-out configuration
      data: SGLang's 1.5B AWQ 4-bit block, measured after the prediction was published
      method: Predicted throughput from the same block on vLLM and the engines' ratio on two other pairs, against the measured throughput at the rate card's operating point
      result: 6.97% error; 15% allowed
      status: pass
      url: https://github.com/biplob819/inference-bench/blob/main/results/n52-cost/report.json
    - name: Repeatability, vLLM sweep
      data: 84 planned cells, three timed repeats each
      method: Spread of tokens per second and time to first token between repeats, within 5%
      result: 67 of 84 cells pass; 17 fail
      status: fail
      url: https://github.com/biplob819/inference-bench/blob/main/results/n31-report/report.json
    - name: Repeatability, SGLang sweep
      data: 60 planned cells, three timed repeats each
      method: The same spread rule
      result: 47 of 60 pass; 9 fail; 4 partial
      status: fail
      url: https://github.com/biplob819/inference-bench/blob/main/results/n41-report/report.json
    - name: Quality, quantised models
      data: Every model and precision measured, one labelled biomedical question set
      method: Score within 2 points of the model's FP16 score
      result: "Not acceptable: Qwen2.5 1.5B AWQ 4-bit (42.7 against 68.4), Qwen2.5 1.5B GPTQ 4-bit (36.5 against 68.4) and Qwen2.5 7B GPTQ 4-bit (35.9 against 45.3); the rest acceptable. The 0.5B model's FP16 reference scores 10.8 and answers \"maybe\" to 990 of 1000 questions, so its quantised versions are \"acceptable\" only against a model that mostly gives one answer; treat its quality as unmeasured."
      status: final
      url: https://github.com/biplob819/inference-bench/blob/main/results/n51-report/report.json
  improvements:
    - metric: Throughput with prefix caching, shared system prompt, 1.5B on vLLM
      before: baseline
      after: 2.17 times the baseline (one of the two cells missed its spread)
      change: prefix caching on
    - metric: Throughput with two GPUs, 7B AWQ 4-bit on vLLM
      before: one T4
      after: 1.64 times one T4, for 1.88 times the hourly price, so cost per token rises (one of the two cells missed its spread)
      change: tensor parallel over two T4s
  monitoring:
    - metric: Cost per million output tokens at the middle utilisation
      how: Rebuilt from the committed results and dated prices by the cost model
      kind: cost
    - metric: Share of cells within the repeatability bar
      how: The sweep reports, per engine
      kind: quality
    - metric: Quality score per model and precision
      how: The quality report, against the points rule
      kind: guardrail
  learnings:
    - lesson: Fix the held-out test before the data exists.
      now: The cost check's block, neighbour and ratio were published before that session ran.
    - lesson: A short start check on the real hardware saves a sweep.
      now: The first SGLang start check failed on a missing driver library; the second showed what would run on a T4.
    - lesson: Size a run from measured times, not a guess.
      now: The SGLang AWQ blocks took about five times vLLM's minutes; later sessions were re-planned from that.
  next:
    - A third engine on a rented GPU, within the paid cap and with the owner's go.
    - A metered price once three providers list a model of each size.
source:
  repo: biplob819/inference-bench
  synced: 2026-12-12
---

# Case study: Inference Bench

Open-weights LLM serving measured on Kaggle's free T4 GPUs: single node, one or two GPUs, synthetic load from a fixed
workload grid. Every number here comes from a committed results file in the
[repository](https://github.com/biplob819/inference-bench), and the [dashboard](https://biplob819.github.io/inference-bench/) traces each one to its file.

The headline: the cost model predicted a configuration it had not seen within 6.97%
(pre-registered bar: 15%), and the prediction was published before that configuration
ran. Right behind it: on the same T4 cells, SGLang's throughput was below vLLM's in 53 of
60 cells.

What the results show a platform owner, on this hardware and load: the cheapest configuration that passes the
quality rule is a quantised model on vLLM for every size measured; a 4-bit model is not always safe
(3 of the 4 4-bit versions of the 1.5B and 7B models failed the
quality rule); and a T4 cannot match the cheapest listed price for a 7-8B model even fully used. The 0.5B model's FP16 reference scores 10.8 and answers "maybe" to 990 of 1000 questions, so its quantised versions are "acceptable" only against a model that mostly gives one answer; treat its quality as unmeasured.

## What I built

An async load generator drives an OpenAI-compatible endpoint through a versioned workload grid at four load levels,
three timed repeats each, after an untimed warm-up pass, and logs every request. vLLM 0.34.0 ran three Qwen2.5 models
(0.5B, 1.5B, 7B) in FP16, AWQ 4-bit, GPTQ 4-bit and GPTQ 8-bit, with prefix caching, two kinds of speculative
decoding and two GPUs as levers; SGLang 1.0.0 ran the same grid where the T4 supports it. EvalKit scored every model
and precision on a labelled biomedical question set. A cost model priced the measured throughput at Google Cloud's
dated T4 list price, checked its own prediction blind, and produced a rate card with dated market listings beside it.
A static dashboard, a one-page rate-card memo and a serving recipe are built only from the committed results.

## Decisions and trade-offs

- **Thresholds before runs** (the [pre-registration](https://github.com/biplob819/inference-bench/blob/main/docs/prereg.md)): a 5% spread between
  repeats, a quantised model within 2 points of FP16, and the cost model within
  15% on a held-out configuration. Results are published pass or fail.
- **A blind check**: the held-out configuration, its neighbour and the ratio were named and pushed before the
  measurement was opened; the check passed at 6.97%.
- **Free GPUs only**: every session ran on Kaggle's free tier, so the GPU spend is $0; costs price
  those measurements at a dated cloud list price instead of measuring a paid machine.
- **No metered price without a market**: a metered price follows the median of three providers' lists.
  Fewer than three providers list a model of each size on their own price pages, so no metered price is set.
- **A dedicated price with a 30% gross margin**: $0.5679 per T4-hour.

## What failed

- The first GPU run failed its repeatability bar (2 levels failed: tokens/s spread
  6.07% at the lowest, time to first token 15.31% at the highest), and
  so did its rerun with a warm-up pass before each level (time to first token 16.31% at the
  highest). Both are published; every later run kept the warm-up pass.
- 17 of 84 vLLM cells and 9 of 60 SGLang cells
  missed the 5% spread; 4 SGLang cells are partial. All are published.
- The quality rule rejected Qwen2.5 1.5B AWQ 4-bit (42.7 against 68.4), Qwen2.5 1.5B GPTQ 4-bit (36.5 against 68.4) and Qwen2.5 7B GPTQ 4-bit (35.9 against 45.3).
- The first SGLang start check failed on a missing driver library in the notebook image; it measured nothing about the
  T4 and was re-run after a fix.

## Cost and how to reproduce

GPU spend: $0; every session ran on Kaggle's free tier and is in the
[compute log](https://github.com/biplob819/inference-bench/blob/main/docs/compute-log.md). Everything a reader sees rebuilds on a laptop from the committed results
with `make all-local`, and `make check` confirms each generated file is a fresh build.
