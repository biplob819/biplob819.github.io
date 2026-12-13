---
title: Train to Serve
tagline: LoRA and QLoRA tuning of a small open model on one or two free Kaggle T4 GPUs, a pre-registered promotion gate, and multi-LoRA serving on vLLM, on a synthetic text-to-SQL dataset.
kind: case-study
status: shipped
role: Self-built
year: 2026
featured: false
order: 30
tags:
  - lora
  - qlora
  - distributed-training
  - vllm
  - multi-lora
  - evaluation
headline:
  value: +8.02 points
  label: held-out execution accuracy gain of a LoRA adapter trained on one T4 over the base Qwen2.5-1.5B-Instruct (62.75 to 70.77), against at least 5 pre-registered (pass)
  note: 95% paired bootstrap interval 6.71 to 9.36, on 3,579 held-out text-to-SQL rows scored in SQLite. Multi-LoRA serving failed its latency threshold at every level (below).
metrics:
  - value: +138.4% to +331.3%
    label: multi-LoRA median end-to-end latency overhead, three adapters against the base model alone at concurrency 1, 4 and 16, against at most 20% pre-registered (fail)
  - value: "0.849"
    label: two-GPU DDP scaling efficiency in the steady state, against at least 0.70 pre-registered (pass)
  - value: -0.70 points
    label: QLoRA minus LoRA execution accuracy (interval -1.40 to 0.00), at most 2 points below LoRA pre-registered (pass)
  - value: +0.67 points
    label: gain of a deliberately noise-corrupted adapter, blocked by the promotion gate (pass)
  - value: $0
    label: GPU spend across five free Kaggle GPU runs (one stopped on a library version before training)
links:
  repo: https://github.com/biplob819/train-to-serve
  site: https://biplob819.github.io/train-to-serve/
  prd: https://github.com/biplob819/train-to-serve/blob/main/Train%20to%20Serve%20PRD.md
  techspec: https://github.com/biplob819/train-to-serve/blob/main/Train%20to%20Serve%20Tech%20Spec.md
  architecture: https://github.com/biplob819/train-to-serve/blob/main/docs/assets/system-design.svg
  dataflow: https://github.com/biplob819/train-to-serve/blob/main/docs/assets/dataflow.svg
  methodology: https://github.com/biplob819/train-to-serve/blob/main/docs/prereg.md
  howBuilt: https://github.com/biplob819/train-to-serve/blob/main/docs/how-i-built-it.md
stack:
  - Python
  - PyTorch
  - Hugging Face Transformers
  - PEFT
  - bitsandbytes
  - PyTorch DDP
  - vLLM
  - SQLite
  - Kaggle
methodology:
  - Thresholds committed in the pre-registration before any measured run
  - Every adapter and the base scored in one vLLM engine on the same held-out rows
  - A promotion rule tested with a deliberately corrupted adapter
  - Every Kaggle result checked against its pinned code before it is committed
images:
  - src: https://raw.githubusercontent.com/biplob819/train-to-serve/HEAD/docs/assets/system-design.svg
    alt: "System design, the decision view: the job to be done, then how to train, how to know an adapter is better and how to serve it, each with its trade-off and measured outcome, and what a larger deployment would add"
    kind: system
    caption: "The decision view, for a PM or AI architect: each decision from training to serving, the options weighed and what the runs showed. Solid boxes are built and tested here on Kaggle T4 GPUs or a laptop; dashed boxes are not built here (multi-node training, a model registry with sign-off, a canary on live traffic, tuned kernels, autoscaling)."
  - src: https://raw.githubusercontent.com/biplob819/train-to-serve/HEAD/docs/assets/architecture.svg
    alt: "How it is built: the Kaggle notebook on two T4 GPUs, GitHub and the laptop, the interfaces between them, and the data"
    kind: architecture
    caption: "The build view, for engineers: the components on each side (the Kaggle notebook, GitHub, the laptop), the interfaces between them (a clone at a pinned git tag, adapter files outside git, an OpenAI-compatible HTTP API, the results zip), the data and the pinned versions."
  - src: https://raw.githubusercontent.com/biplob819/train-to-serve/HEAD/docs/assets/dataflow.svg
    alt: "Data flow: one held-out row from prompt to execution in SQLite, scoring, the promotion rule and the serving verdict"
    kind: dataflow
  - src: https://raw.githubusercontent.com/biplob819/train-to-serve/HEAD/docs/assets/dashboard.png
    alt: "The dashboard's pre-registered thresholds: multi-LoRA serving fails first, five thresholds pass"
    kind: screenshot
  - src: https://raw.githubusercontent.com/biplob819/train-to-serve/HEAD/docs/assets/result-serving.png
    alt: Median end-to-end latency per serving setup and concurrency level
    kind: result
    caption: "Three adapters on one vLLM server against the base model alone, one T4: far over the 20% allowed at every level."
  - src: https://raw.githubusercontent.com/biplob819/train-to-serve/HEAD/docs/assets/result-quality.png
    alt: Held-out execution accuracy of the base, three promoted adapters and the blocked corrupted adapter
    kind: result
    caption: The gate promoted the three trained adapters and blocked the corrupted one.
  - src: https://raw.githubusercontent.com/biplob819/train-to-serve/HEAD/docs/assets/result-scaling.png
    alt: Training throughput on one GPU and on two with DDP, against the ideal line at twice the one-GPU rate
    kind: result
    caption: Two T4s with DDP reached 0.849 of ideal scaling.
  - src: https://raw.githubusercontent.com/biplob819/train-to-serve/HEAD/docs/assets/walkthrough.gif
    alt: "Walkthrough: the CPU smoke pipeline, the dashboard check and the dashboard"
    kind: walkthrough
proof:
  - label: Serving benchmark and verdict (JSON)
    url: https://github.com/biplob819/train-to-serve/blob/main/results/n51/serving.json
  - label: Promotion gate decisions (JSON)
    url: https://github.com/biplob819/train-to-serve/blob/main/results/n51/gate.json
  - label: Two-GPU scaling report (JSON)
    url: https://github.com/biplob819/train-to-serve/blob/main/results/n31/scaling.json
  - label: LoRA against QLoRA (JSON)
    url: https://github.com/biplob819/train-to-serve/blob/main/results/n41/methods.json
  - label: Compute log
    url: https://github.com/biplob819/train-to-serve/blob/main/docs/compute-log.md
cost: "$0: every GPU run on Kaggle's free tier"
license: Apache-2.0
harness: true
datasets:
  - name: gretelai/synthetic_text_to_sql
    url: https://huggingface.co/datasets/gretelai/synthetic_text_to_sql
    note: Apache-2.0. The test split, filtered to rows whose gold SQL runs in SQLite, is the held-out set.
story:
  overview: "A small open model, Qwen2.5-1.5B-Instruct, is tuned for text-to-SQL with LoRA on one Kaggle T4, then on two T4s with PyTorch DDP, and with QLoRA on a four-bit base. Every adapter is scored on 3,579 held-out rows of a synthetic dataset by running its SQL in SQLite. A promotion rule written before any run decides which adapter becomes the default and must block a deliberately corrupted one. Finally one vLLM server serves the base model with three adapters at once, and a load generator measures what that costs in latency. Small-scale by design: a single machine, one or two free GPUs, a fixed benchmark load. Thresholds were committed before the runs and every result is published, pass or fail."
  impact:
    - "Multi-LoRA serving failed its pre-registered threshold at every level: three adapters on one vLLM server added +138.4% to +331.3% to median end-to-end latency against the base model alone, where at most 20% was allowed. It is published as a failure."
    - "What the results show someone deciding how to train and serve adapters, on this text-to-SQL task with a 1.5B model on free T4 GPUs: a LoRA adapter trained on one GPU gained +8.02 points of execution accuracy over the base, and a seeded rerun landed 0.08 points away; a second GPU with DDP ran at 0.849 of ideal scaling and reached the target loss in 1,324 s instead of 2,261 s; QLoRA scored 0.70 points below LoRA, saved only 618 MiB of peak allocated memory and trained at 0.814 of its speed; the gate blocked a noise-corrupted adapter at +0.67 points; and serving three adapters from one vLLM server added 138.4% to 331.3% to median latency, far over the pre-registered 20%: one adapter alone added 119.6% to 137.6%, and mixing three adapters in a batch roughly doubled the decode step again at concurrency 4 and 16."
    - "Five of six pre-registered thresholds passed: the adapter's gain, the seeded rerun, two-GPU scaling, QLoRA's quality against LoRA, and the gate's block of a corrupted adapter."
    - A static dashboard built only from committed results, with a test that traces every number on it to its file.
  pain:
    who: An ML engineer or platform team that wants a domain-tuned small model in service on a few GPUs
    problem: Tutorials stop at "training finished". The team still has to choose LoRA or QLoRA, decide whether a second GPU is worth it, serve several tuned versions without a GPU each, and stop a regressed adapter from reaching users, and it needs numbers for each of those steps.
    evidence:
      - text: The base Qwen2.5-1.5B-Instruct got 62.75% execution accuracy on the 3,579 held-out rows, with 94.58% of its outputs valid SQL.
        source: Held-out evaluation of the base model
        url: https://github.com/biplob819/train-to-serve/blob/main/results/n21/summary.json
      - text: "A deliberately corrupted adapter still beat the base by +0.67 points with an interval of 0.17 to 1.17, above zero: a rule that only asked for a significant gain would have promoted it."
        source: Promotion gate run
        url: https://github.com/biplob819/train-to-serve/blob/main/results/n51/gate.json
  bet: If every step from data to a served adapter is measured against thresholds fixed before the runs, a team can choose a training method, a GPU count and a serving setup from numbers rather than from tutorials, and a regressed adapter cannot become the default.
  priorities:
    - item: LoRA on one T4 with a run registry, a seeded rerun and a pre-registered promotion rule
      call: built
      why: One baseline everything else is compared with, and a check that a rerun lands within a point.
      source: D-2; D-9; D-11
    - item: Two-GPU training with PyTorch DDP, the same global batch and steps as one GPU
      call: built
      why: The model with LoRA fits on one T4, so plain data parallel measures the best two T4s can do.
      source: D-14; D-15
    - item: LoRA against QLoRA on memory, speed and quality, and a full fine-tune memory probe
      call: built
      why: QLoRA's case is memory; the probe shows whether a full fine-tune of the 0.5B model fits a T4 at all.
      source: D-17; D-18; D-19; D-20
    - item: A promotion gate tested with a deliberately corrupted adapter, and multi-LoRA serving measured under load
      call: built
      why: A gate is only trusted once it has blocked something; serving cost is measured, not assumed.
      source: D-22; D-23
    - item: FSDP or DeepSpeed ZeRO for the two-GPU run
      call: cut
      why: Sharding a model that fits on one GPU would mostly measure its own overhead.
      source: D-15
    - item: Multi-node training, models above about 2B parameters, and RLHF
      call: cut
      why: Out of reach of free GPUs and outside the question of training and serving adapters.
      source: Train to Serve PRD.md
    - item: Tuned LoRA kernels or another vLLM version for the serving overhead
      call: later
      why: The run used the default kernels for this GPU; trying others needs its own pre-registration.
      source: specs/N5.1-promotion-multilora/RUN-STATE.md
    - item: A live-traffic canary and a NeMo version of the same run
      call: later
      why: The gate runs on held-out data only; a canary needs real traffic.
      source: Train to Serve PRD.md
  evals:
    - name: Multi-LoRA serving latency threshold
      data: One T4, vLLM, held-out prompts as load, 64 output tokens, 64 measured requests per level, 3 repeats
      method: Median end-to-end latency of three adapters on one server against the base model alone, at concurrency 1, 4 and 16
      result: +138.4%, +331.3% and +259.5%; at most 20% allowed at every level. One adapter alone added +137.6%, +135.2% and +119.6%.
      status: fail
      url: https://github.com/biplob819/train-to-serve/blob/main/results/n51/serving.json
    - name: Tuned adapter against the base model
      data: 3,579 held-out rows, one vLLM engine for both passes
      method: Execution accuracy in SQLite; gain of at least 5 points with a 95% paired bootstrap interval above zero, valid SQL no more than 2 points lower
      result: +8.02 points (62.75 to 70.77), interval 6.71 to 9.36; valid SQL up 0.78 points in this evaluation (0.84 in the promotion-gate evaluation)
      status: pass
      url: https://github.com/biplob819/train-to-serve/blob/main/results/n21/promotion.json
    - name: Seeded rerun
      data: A second LoRA run with the same seed and data
      method: Absolute difference in held-out execution accuracy, at most 1 point
      result: 0.08 points apart (70.77 and 70.69)
      status: pass
      url: https://github.com/biplob819/train-to-serve/blob/main/results/n21/repeatability.json
    - name: Two-GPU scaling
      data: LoRA on one T4 and on two with DDP, the same global batch and 1,000 steps each
      method: Steady-state tokens per second on two GPUs over twice the one-GPU rate, at least 0.70
      result: 0.849 (1,129.9 against 665.2 tokens/s); target loss reached in 1,324 s against 2,261 s
      status: pass
      url: https://github.com/biplob819/train-to-serve/blob/main/results/n31/scaling.json
    - name: QLoRA against LoRA
      data: One run of each, same rank, targets, batch and steps, evaluated on the same base
      method: QLoRA minus LoRA execution accuracy; the lower bound of the 95% paired interval no more than 2 points below LoRA, and QLoRA must also pass the promotion rule
      result: -0.70 points, interval -1.40 to 0.00; QLoRA +7.26 points over base. Peak memory 0.942 of LoRA's, speed 0.814 (reported, not judged).
      status: pass
      url: https://github.com/biplob819/train-to-serve/blob/main/results/n41/methods.json
    - name: Promotion gate with a corrupted adapter
      data: Three trained adapters and one with every LoRA B matrix replaced by seeded noise of the same norm
      method: The pre-registered rule against the base; the corrupted adapter must be blocked and at least one real adapter promoted
      result: Corrupted adapter +0.67 points, blocked; +8.02, +7.85 and +7.24 promoted; the highest became the default
      status: pass
      url: https://github.com/biplob819/train-to-serve/blob/main/results/n51/gate.json
    - name: Full fine-tune memory probe
      data: Qwen2.5-0.5B-Instruct, every weight trainable, one forward, backward and AdamW step on one T4
      method: Fits or does not fit, with the peak memory; not judged
      result: "Fits: peak 9,648 MiB through the step, of 14,912 MiB on the GPU"
      status: final
      url: https://github.com/biplob819/train-to-serve/blob/main/results/n41/full_fit.json
  improvements:
    - metric: Held-out execution accuracy
      before: 62.75 (base model)
      after: 70.77 (LoRA adapter, one T4)
      change: A LoRA adapter on all seven projections, trained on the training split.
      url: https://github.com/biplob819/train-to-serve/blob/main/results/n21/summary.json
    - metric: Time to the target training loss
      before: 2,261 s on one T4
      after: 1,324 s on two T4s with DDP
      change: The same global batch and steps split across two GPUs, at 0.849 of ideal scaling.
      url: https://github.com/biplob819/train-to-serve/blob/main/results/n31/scaling.json
    - metric: Peak allocated training memory
      before: 10,730 MiB (LoRA)
      after: 10,111 MiB (QLoRA)
      change: A four-bit base saved 618 MiB, at 0.814 of LoRA's speed and 0.70 points lower accuracy.
      url: https://github.com/biplob819/train-to-serve/blob/main/results/n41/methods.json
  monitoring:
    - metric: Held-out execution accuracy of the default adapter against the base
      kind: north-star
      target: at least +5 points
      current: +8.02 points
      how: Every adapter is scored in SQLite against a base pass from the same engine, and the gate decides from those scores.
    - metric: Valid SQL share against the base
      kind: guardrail
      target: no more than 2 points lower
      current: 0.84 points higher (default adapter, promotion-gate evaluation; 0.78 in its first evaluation)
      how: Each prediction is prepared against its row's schema; the gate refuses a drop over the bar.
    - metric: Multi-LoRA median latency overhead
      kind: guardrail
      target: at most 20% at every level
      current: +138.4% to +331.3% (fail)
      how: The serving benchmark at concurrency 1, 4 and 16, three repeats, against the base model alone.
    - metric: Seeded rerun gap
      kind: quality
      target: within 1 point
      current: 0.08 points
      how: A second run with the same seed and data, scored on the same held-out set.
    - metric: GPU spend
      kind: cost
      target: $0 (free tier)
      current: $0
      how: One row per GPU run in the compute log, with its hours and cost.
  learnings:
    - lesson: "The first Kaggle run stopped at training: the image's preinstalled torchao was too old for the pinned peft, while the CPU tests ran a newer peft that only warned."
      now: Setup runs the training path's own library calls on a tiny model in the target environment, so a broken dependency fails in the first minutes, and unused optional packages are removed.
      url: https://github.com/biplob819/train-to-serve/blob/main/docs/lessons.md
    - lesson: "Stopping an overrunning two-GPU step did not stop its workers: torchrun starts them in their own process groups, so a hung step could have held the notebook until Kaggle's time limit."
      now: The step runner tracks every process it starts and stops each one, with a bounded wait on the output pipe; a test kills a real torchrun launch.
      url: https://github.com/biplob819/train-to-serve/blob/main/docs/lessons.md
    - lesson: "The serving results were refused when first checked in: the fetch tool wrote the adapter names sorted, and the check compared them in config order. Its test data had been written by hand."
      now: Test data is written with the tool's own serialisation, and names are compared as sets.
      url: https://github.com/biplob819/train-to-serve/blob/main/docs/lessons.md
    - lesson: A memory figure called the step peak was a running peak, so both answers of the full fine-tune probe carried the same number.
      now: A per-stage memory figure resets its counter at the start of the stage, or says it is the peak through that stage.
      url: https://github.com/biplob819/train-to-serve/blob/main/docs/lessons.md
    - lesson: A check of the first GPU run before it started found that vLLM turns prefix caching on by default, so repeated prompts would have hit the cache while the results said it was off.
      now: Every engine setting the results record is set explicitly both ways, and every GPU run is checked end to end by someone other than its author before any GPU time is spent.
      url: https://github.com/biplob819/train-to-serve/blob/main/docs/lessons.md
  next:
    - Try tuned LoRA kernels or a newer vLLM against the serving overhead, under a new pre-registration.
    - Train the full fine-tune of the 0.5B model that the memory probe showed fits on one T4.
    - Feed the training runs to the GPU cluster scheduler project as gang-scheduled two-GPU jobs.
source:
  repo: biplob819/train-to-serve
  synced: 2026-12-11
---

# Case study: Train to Serve

Every number here comes from a committed results file or from the
[compute log](https://github.com/biplob819/train-to-serve/blob/main/docs/compute-log.md). The model is
Qwen2.5-1.5B-Instruct, the data is a synthetic text-to-SQL dataset (gretelai/synthetic_text_to_sql), and every GPU
step ran on Kaggle's free T4 GPUs. The summary at the top of the project page (and in the
[README](https://github.com/biplob819/train-to-serve/blob/main/README.md)) says what the results show and what the
setup's scale is; this is how they were reached.

## What I built

A pipeline that goes from an open dataset to a served, gated adapter, with a measurement at each step. The data
step filters the test split to the 3,579 rows whose gold SQL runs in SQLite and hashes the result. A LoRA run trains
an adapter on one T4 for 1,000 steps and writes every step's loss, throughput and memory to a run registry. The same
training runs on two T4s with PyTorch DDP, with the same global batch of 16 and the same steps, and again with
QLoRA on a four-bit base. Every adapter and the base model are scored in one vLLM engine by running their SQL in
SQLite. A promotion rule, committed before any run, decides which adapters may become the default; it was tested
with a deliberately corrupted adapter. Last, one vLLM server serves the base model with three adapters at once, and
the inference-bench load generator measures the latency against the base model alone at concurrency 1, 4 and 16.

Each GPU step ran from a Kaggle notebook pinned to a tagged commit and to the pre-registration's hash, and its
results were checked against that commit before they were committed. A static
[dashboard](https://biplob819.github.io/train-to-serve/) shows all of it, built only from committed results, with a
test that traces each number to its file.

## Decisions and trade-offs

- **A synthetic dataset with a clean held-out split** rather than a well-known benchmark that may be in the model's
  training data. The cost: the gain may be larger than on a standard benchmark, and the page says the data is
  synthetic.
- **Execution accuracy, not string match.** A query is right when its result, or the database's end state for a
  change, matches the gold query's. Rows whose gold query returns nothing, or changes nothing, were dropped before
  any run, so a model cannot score by returning nothing.
- **Plain DDP for two GPUs, not FSDP or ZeRO.** The 1.5B model with LoRA fits on one T4, so sharding would mostly
  measure its own overhead; DDP measures the best two T4s can do.
- **A promotion rule with a bar, an interval and a guard**: at least 5 points of gain, a 95% paired bootstrap
  interval above zero, and valid SQL no more than 2 points lower. The corrupted adapter showed why the bar matters:
  its interval (0.17 to 1.17) was above zero, and only the 5-point bar blocked it.
- **The serving threshold applies at every level**, judged on median end-to-end latency pooled over three repeats.
  A level with a failed request would have been invalid, not a pass; none failed.
- **Nothing measured on a GPU is trusted until it is checked.** Every results zip is treated as untrusted input:
  paths, sizes and hashes are checked, numbers are recomputed from the raw files, and no model weights are kept.

## What failed

- **Multi-LoRA serving failed its threshold at every level.** Three adapters on one vLLM server added +138.4% to the
  median end-to-end latency at concurrency 1, +331.3% at 4 and +259.5% at 16, against at most 20%. One adapter alone
  added +137.6%, +135.2% and +119.6%. At concurrency 1, where requests go one at a time, that is about the whole
  three-adapter overhead; at 4 and 16, where a batch holds requests for different adapters, it is less than half,
  and mixing three adapters in a batch roughly doubled the decode step again at concurrency 4 and 16. The servers
  used vLLM's Punica LoRA kernels with their default settings for this GPU. Whether tuned kernels or another vLLM
  version would change the result is untested.
- **QLoRA saved little memory on this model.** Its peak allocated memory was 0.942 of LoRA's, 618 MiB less, and its
  peak reserved memory was higher (1.048 of LoRA's), while it trained at 0.814 of LoRA's speed. Its quality passed:
  0.70 points below LoRA, within the 2-point bound.
- **Two GPUs did not reach 2x.** Scaling efficiency was 0.849: it passed the 0.70 threshold, but a timed estimate of
  the gradient synchronisation put the upper bound at 0.990, and the rest of the gap is not broken down.
- **The first GPU run stopped before training.** Kaggle's preinstalled torchao was too old for the pinned peft, which
  the CPU tests could not show because they ran a newer peft that only warned. The run cost 0.17 hours and was
  logged, not used; setup now exercises the training path's own library calls on a tiny model before anything else.
- **The serving results were refused when first checked in**: the tool that fetched the adapters wrote their names
  sorted, and the check compared them in config order. Its test data had been written by hand rather than by the
  tool; it is now written by the tool, and names are compared as sets.

## Cost and how to reproduce

$0. Five runs on Kaggle's free tier: the one that stopped early (0.17 hours) and four measured ones of 2.46, 1.685,
2.844 and 1.228 hours. No paid GPU time was used.

Everything except the GPU steps runs on a laptop CPU with no network after installing the dependencies: the CPU
pipeline repeats every GPU step on a tiny model, the full test suite checks it, and the dashboard and diagrams are
rebuilt from the committed results. The
[README](https://github.com/biplob819/train-to-serve/blob/main/README.md) lists the commands, and the
[Kaggle guide](https://github.com/biplob819/train-to-serve/blob/main/docs/kaggle.md) has the GPU steps, each a
notebook pinned to a tagged commit.
