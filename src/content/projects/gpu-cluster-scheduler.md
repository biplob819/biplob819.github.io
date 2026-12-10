---
title: GPU Cluster Scheduler
tagline: Five GPU scheduling policies and SLURM compared on a laptop cluster with simulated GPUs, plus one real GPU VM built by hand.
kind: open-source
status: shipped
role: Product and build
year: 2026
featured: false
order: 40
tags:
  - kubernetes
  - gpu-scheduling
  - slurm
  - observability
headline:
  value: +4.54 points
  label: best utilisation gain over the default kube-scheduler, against +10 pre-registered (fail)
  note: Quota-preempt (Kueue) on SIMULATED GPUs and a SYNTHETIC trace, 3 repeats; results/comparisons/policies-synthetic-v1-seed42.json.
metrics:
  - value: 0.59%
    label: fall in training p95 wait with gang scheduling
    against 30% pre-registered (fail): null
  - value: 548.1 ms
    label: inference p95 under quota-preempt in each of 3 repeats
    under 1000 ms (pass): null
  - value: 1344 of 1344
    label: DCGM scrapes captured on the real L4
  - value: $3.91
    label: paid GPU spend in total
    of a $10 cap: null
links:
  repo: https://github.com/biplob819/gpu-cluster-scheduler
  site: https://biplob819.github.io/gpu-cluster-scheduler/
  prd: https://github.com/biplob819/gpu-cluster-scheduler/blob/main/GPU%20Cluster%20Scheduler%20PRD.md
  techspec: https://github.com/biplob819/gpu-cluster-scheduler/blob/main/GPU%20Cluster%20Scheduler%20Tech%20Spec.md
  architecture: https://github.com/biplob819/gpu-cluster-scheduler/blob/main/docs/assets/architecture.svg
  dataflow: https://github.com/biplob819/gpu-cluster-scheduler/blob/main/docs/assets/dataflow.svg
  methodology: https://github.com/biplob819/gpu-cluster-scheduler/blob/main/docs/prereg.md
  howBuilt: https://github.com/biplob819/gpu-cluster-scheduler/blob/main/changelog.md
stack:
  - Kubernetes
  - kind
  - Volcano
  - Kueue
  - SLURM
  - Prometheus
  - Grafana
  - DCGM exporter
  - Python
  - Google Cloud
methodology:
  - Thresholds committed in docs/prereg.md before any measured run
  - Same SYNTHETIC trace, fresh cluster and 3 repeats per policy
  - Every number re-derived from raw pod events by make report
  - Descriptive comparisons where the prereg sets no threshold
images:
  - src: https://raw.githubusercontent.com/biplob819/gpu-cluster-scheduler/HEAD/docs/assets/architecture.svg
    alt: "Architecture: the SIMULATED laptop cluster, policies, SLURM in containers, the collector and the real-VM path"
    kind: architecture
  - src: https://raw.githubusercontent.com/biplob819/gpu-cluster-scheduler/HEAD/docs/assets/dataflow.svg
    alt: "Scheduling flow: a trace job through admission, placement, pending and eviction to the prereg verdicts"
    kind: dataflow
  - src: https://raw.githubusercontent.com/biplob819/gpu-cluster-scheduler/HEAD/docs/assets/dashboard.png
    alt: "The static dashboard: the three prereg thresholds as published, two fail and one pass"
    kind: screenshot
  - src: https://raw.githubusercontent.com/biplob819/gpu-cluster-scheduler/HEAD/docs/assets/result-policies.png
    alt: Policy comparison table and median allocated share per policy
    kind: result
    caption: Medians of 3 repeats per policy on SIMULATED GPUs and a SYNTHETIC trace; no policy reached the +10 point utilisation bar.
  - src: https://raw.githubusercontent.com/biplob819/gpu-cluster-scheduler/HEAD/docs/assets/result-real-vm.png
    alt: Real DCGM metrics from one L4 beside the simulated exporter, with time series per phase
    kind: result
    caption: Utilisation was close to the simulated 90%; framebuffer use was far from the simulated half of capacity.
  - src: https://raw.githubusercontent.com/biplob819/gpu-cluster-scheduler/HEAD/docs/assets/walkthrough.gif
    alt: "Walkthrough: make cluster, the SIMULATED GPU nodes, a SMOKE replay, make report and the dashboard"
    kind: walkthrough
proof:
  - label: Policy comparison and prereg verdicts (JSON)
    url: https://github.com/biplob819/gpu-cluster-scheduler/blob/main/results/comparisons/policies-synthetic-v1-seed42.json
  - label: Real-VM run and DCGM comparison
    url: https://github.com/biplob819/gpu-cluster-scheduler/tree/main/results/real-vm/realvm-gcp-g2-standard-4-20261210T084152Z
  - label: Compute log
    url: https://github.com/biplob819/gpu-cluster-scheduler/blob/main/docs/compute-log.md
cost: $3.91 paid GPU time in total (three sessions); every laptop run $0.00
license: Apache-2.0
harness: true
story:
  overview: "A laptop Kubernetes cluster whose nodes advertise 16 SIMULATED GPUs replays a SYNTHETIC trace of 40 jobs (training gangs, inference services, short experiments) under the default scheduler and five policies: gang (Volcano), pack, spread, time-slicing and team quotas with preemption (Kueue). SLURM in containers runs the training and experiment jobs of the same trace. A runbook builds one real Google Cloud L4 VM by hand (driver, CUDA, container toolkit, DCGM exporter) and compares its real GPU metrics with the simulated ones. Thresholds were committed before any run, and every result is published pass or fail."
  impact:
    - Two of three pre-registered thresholds failed and are published as failures; one passed.
    - A static dashboard built only from committed results, with a test that traces each number to its file.
    - A real-VM run showed the simulator's GPU memory model is wrong (2158 MiB real in training, 20162 MiB in inference, against a simulated 11517 MiB for both).
  pain:
    who: The owner of a small shared GPU pool used by training, inference and experiment teams
    problem: Without good scheduling, GPUs sit idle while jobs wait, multi-GPU training jobs start partly and hold GPUs while they wait for the rest, and inference latency spikes. The platform owner has to pick policies and show their effect on utilisation, wait time and fairness, with evidence.
    evidence:
      - text: Under the default kube-scheduler, partly started training gangs held 4.719345 GPU-hours in the median repeat of the SYNTHETIC trace.
        source: Baseline run set, SIMULATED GPUs (results/comparisons/policies-synthetic-v1-seed42.json)
        url: https://github.com/biplob819/gpu-cluster-scheduler/blob/main/results/comparisons/policies-synthetic-v1-seed42.json
      - text: The baseline's median training p95 queue wait was 5542.604 trace seconds, and its GPU allocation share 0.653774.
        source: Baseline run set, SIMULATED GPUs
        url: https://github.com/biplob819/gpu-cluster-scheduler/blob/main/results/comparisons/policies-synthetic-v1-seed42.json
  bet: If the same trace is replayed under each policy on identical simulated clusters, with thresholds fixed in advance, the platform owner can choose a policy from measured differences in utilisation, training wait and inference latency instead of from vendor claims.
  priorities:
    - item: A laptop cluster whose nodes advertise simulated GPUs, labelled simulated in every metric
      call: built
      why: Every policy experiment runs with no GPU and no cloud spend, and nothing simulated can be mistaken for a measurement.
      source: D-2; D-5
    - item: A trace replayer and an event collector that re-derives every number
      call: built
      why: Each policy sees the same jobs at the same times, and any published number can be rebuilt from the raw events.
      source: D-6; D-7; D-8
    - item: Five policies on fresh clusters, 3 repeats each, read against pre-registered thresholds
      call: built
      why: Thresholds written before the runs keep a weak result from being reframed as a win.
      source: D-20; D-22; docs/prereg.md
    - item: SLURM in containers on the same training and experiment jobs, two sets published side by side
      call: built
      why: The first set ran under heavy host load, so a second set was run and neither was pooled or hidden.
      source: D-12; D-13; D-15
    - item: One real GPU VM set up by hand, with a runbook and a checked landing of its results
      call: built
      why: Driver, CUDA, container toolkit and DCGM exporter on real hardware are the part a simulation cannot show.
      source: D-25; D-26; D-28
    - item: MIG-style partitions
      call: cut
      why: They cannot mean anything on simulated GPUs, and time-slicing already covers GPU sharing.
      source: D-23
    - item: Real multi-node GPU hardware and network fabric
      call: cut
      why: One real VM only; the cluster is simulated, and the fabric is out of scope for a laptop project.
      source: GPU Cluster Scheduler PRD.md
    - item: Inference latency from measured service times
      call: later
      why: The latency model runs on SYNTHETIC service times until the inference benchmark publishes measured ones.
      source: D-18; D-19
    - item: Topology-aware placement and cost per team
      call: later
      why: Both need the simulator to model racks and links, or a chargeback view over the utilisation data.
      source: GPU Cluster Scheduler PRD.md
  evals:
    - name: Utilisation threshold
      data: SYNTHETIC trace of 40 jobs, SIMULATED GPUs, 6 policies x 3 repeats
      method: Best policy's median GPU allocation share against the default scheduler's, read as in D-22
      result: +4.54 points (0.699209 against 0.653774); +10 needed
      status: fail
      url: https://github.com/biplob819/gpu-cluster-scheduler/blob/main/results/comparisons/policies-synthetic-v1-seed42.json
    - name: Gang scheduling threshold
      data: SYNTHETIC trace, SIMULATED GPUs, gang and default sets, 3 repeats each
      method: Median training p95 queue wait, gang against default
      result: 0.59% fall (5509.7 s against 5542.604 s); 30% needed
      status: fail
      url: https://github.com/biplob819/gpu-cluster-scheduler/blob/main/results/comparisons/policies-synthetic-v1-seed42.json
    - name: Inference latency threshold
      data: SYNTHETIC trace and SYNTHETIC service times, quota-preempt set, 3 repeats
      method: Inference p95 per repeat under the D-19 latency model
      result: 548.1 ms in each repeat; under 1000 ms. Gang, without preemption, got the same.
      status: pass
      url: https://github.com/biplob819/gpu-cluster-scheduler/blob/main/results/comparisons/policies-synthetic-v1-seed42.json
    - name: SLURM against Kubernetes
      data: The 29 training and experiment jobs of the trace, two sets of 3 repeats per scheduler
      method: Descriptive; the prereg sets no SLURM threshold
      result: SLURM had the lower training p95 wait in both sets (2689.309 s against 4129.105 s; 2660.87 s against 3134.03 s)
      status: final
      url: https://github.com/biplob819/gpu-cluster-scheduler/blob/main/results/comparisons/slurm-vs-kube-trainexp-synthetic-v1-seed42-set2.json
    - name: Simulated exporter against real DCGM metrics
      data: One NVIDIA L4, SYNTHETIC training and inference load, 1344 scrapes
      method: Descriptive comparison per phase against the simulated exporter's prediction
      result: Utilisation close to the simulated 90%; framebuffer use 2158 MiB and 20162 MiB against a simulated 11517 MiB
      status: final
      url: https://github.com/biplob819/gpu-cluster-scheduler/blob/main/results/real-vm/realvm-gcp-g2-standard-4-20261210T084152Z/comparison.json
  improvements:
    - metric: GPU-hours held by partly started training gangs (median)
      before: 4.719345 (default kube-scheduler)
      after: 0.000225 (Volcano gang)
      change: Gang scheduling binds all of a job's pods in one schedule period or none.
      url: https://github.com/biplob819/gpu-cluster-scheduler/blob/main/results/comparisons/policies-synthetic-v1-seed42.json
    - metric: Inference p95 latency (median, SYNTHETIC service times)
      before: 29738.175 ms (default kube-scheduler)
      after: 548.1 ms (quota-preempt)
      change: Kueue team quotas with priorities and preemption kept the inference services placed; no inference job was evicted.
      url: https://github.com/biplob819/gpu-cluster-scheduler/blob/main/results/comparisons/policies-synthetic-v1-seed42.json
    - metric: Cost of a paid session lost unused
      before: $2.90 (VM left to the 4 h cloud cap)
      after: $0.26 (idle guard deleted the VM)
      change: An idle guard deletes a created VM when the runbook's first step has not started on it within 20 min.
      url: https://github.com/biplob819/gpu-cluster-scheduler/blob/main/docs/compute-log.md
  monitoring:
    - metric: GPU allocation share against the default scheduler
      kind: north-star
      target: +10 points
      current: +4.54 points (quota-preempt)
      how: Re-derived from pod events by make report into results/comparisons/policies-synthetic-v1-seed42.json; the prereg verdict is computed there.
    - metric: Inference p95 latency under quota-preempt
      kind: guardrail
      target: < 1000 ms
      current: 548.1 ms
      how: The approved latency model over the replay's events, per repeat (D-19).
    - metric: Spread between repeats
      kind: quality
      target: within 5%
      current: pass for gang and timeslice; fail for default, pack, spread and quota-preempt
      how: The prereg 5% rule in each set summary under results/summaries/.
    - metric: Paid GPU spend
      kind: cost
      target: <= $10
      current: $3.91
      how: One row per session in docs/compute-log.md, summed by the landing tool and a test.
  learnings:
    - lesson: A per-job metric stopped counting at a gang's first full placement, so re-admitted gangs under quota-preempt were undercounted (median 0.34669 GPU-hours, corrected to 0.81453).
      now: Every per-job metric states what it does for retried, preempted and re-admitted jobs, and a test re-admits a gang.
      url: https://github.com/biplob819/gpu-cluster-scheduler/blob/main/changelog.md
    - lesson: Expected vendor output came from memory; the pinned CUDA sample prints a different success line, which would have failed a working install on the paid VM.
      now: Every expected vendor string is read from the vendor's source at the pinned version and cited with file and line.
      url: https://github.com/biplob819/gpu-cluster-scheduler/blob/main/docs/lessons.md
    - lesson: Two paid sessions were lost because the session that started the VM was blocked on an open question when the VM came up.
      now: An idle guard deletes an unused VM, and no question is opened while a paid retry or guard runs.
      url: https://github.com/biplob819/gpu-cluster-scheduler/blob/main/docs/lessons.md
    - lesson: Every NVIDIA package was pinned but the kernel was not, and the image's newer kernel broke the pinned driver's build mid-session.
      now: The kernel is a pin too, installed by its own step and checked before the driver step.
      url: https://github.com/biplob819/gpu-cluster-scheduler/blob/main/docs/lessons.md
  next:
    - Replay the measured inference and training traces from the sibling benchmark projects in place of the SYNTHETIC trace.
    - Fix the simulated exporter's memory model from the real L4 numbers and re-run the comparison.
    - A fresh review of the runbook's kernel step before any further paid session.
source:
  repo: biplob819/gpu-cluster-scheduler
  synced: 2026-12-10
---

# Case study: GPU Cluster Scheduler

Every number here comes from a committed file under `results/` or from `docs/compute-log.md`; the run ids are in
the README. The GPUs of the laptop cluster are SIMULATED and its trace is SYNTHETIC. One real GPU checked the
monitoring path.

## What I built

A laptop Kubernetes cluster (kind, three workers) whose nodes advertise 16 SIMULATED GPUs, with a simulated
DCGM-style exporter, Prometheus and Grafana. A replayer submits a SYNTHETIC trace of 40 jobs (multi-GPU training
gangs, inference services, short experiments) at its own arrival times, 30x faster, and a collector records every
pod's events and re-derives every metric from them (`make report`). Five policies ran the same trace on a fresh
cluster with 3 repeats each against the default kube-scheduler: gang (Volcano), pack and spread (a second
kube-scheduler scoring GPUs only), timeslice (time-slicing on one node) and quota-preempt (Kueue team quotas with
preemption). SLURM 24.11.5 ran in containers on the same 29 training and experiment jobs. A runbook took one rented
Google Cloud VM with 1x NVIDIA L4 from a bare Ubuntu image to a pinned driver, CUDA, the container toolkit and the
DCGM exporter, ran a SYNTHETIC training and inference load, and compared the real DCGM metrics with what the
simulated exporter predicts. A static dashboard (`site/index.html`) shows all of it, built only from committed
results, with a test that traces each number to its file.

## Decisions and trade-offs

- **Simulated GPUs by a node-status patch** (`D-2`): no device plugin and no fake hardware, so the cluster runs on a
  laptop; the cost is that nothing about real GPU behaviour is measured there, and every metric says
  `simulated="true"`.
- **Thresholds before runs** (`docs/prereg.md`): +10 utilisation points, a 30% cut in training p95 wait with gang
  scheduling, inference p95 under 1000 ms with preemption, 5% between repeats. Results are published pass or fail.
- **Latency model for inference** (`D-19`): requests arrive from submit, one per trace second, and wait while their
  service is down. It is SYNTHETIC service times until measured ones exist (`D-18`).
- **Two SLURM sets, never pooled** (`D-15`): the first set ran under heavy host load, so a second set was run and
  both are published with a replay-validity label on every run.
- **MIG-style partitions cut** (`D-23`): they cannot mean anything on simulated GPUs, and time-slicing covers sharing.
- **The real-VM session moved to Google Cloud** (`D-25`), with a cloud-side 4 h delete cap, a landing check that
  needs the cloud's own launch record (`D-26`), and fallback regions (`D-27`).
- **The kernel became a pin** (`D-28`) after the image's kernel broke the pinned driver's build.

## What failed

- **Two of three prereg thresholds failed.** The best policy, quota-preempt, gained +4.54 utilisation points where
  +10 was needed, and its useful utilisation fell 1.85 points because preemption threw away work that ran again.
  Gang scheduling cut the training p95 wait by 0.59% where 30% was needed, although it removed the GPU time held by
  partly started gangs (0.000225 GPU-hours against 4.719345). The inference threshold passed at 548.1 ms, but gang,
  without preemption, got the same, so it shows only that the services stayed up.
- **Repeats differ.** The 5% repeat rule failed for the default scheduler, pack, spread and quota-preempt.
  kube-scheduler breaks ties between equal nodes at random, and Kueue evicted work 10, 8 and 6 times in the three
  quota-preempt repeats.
- **The simulator's memory model is wrong.** On the real L4, GPU utilisation was close to the simulated 90%, but
  framebuffer use was 2158 MiB in training and 20162 MiB in inference against a simulated 11517 MiB for both.
- **Published numbers were corrected.** A baseline verdict changed from pass to fail once the latency model was
  approved, and partial-gang GPU time for quota-preempt was undercounted (median 0.34669 to 0.81453 GPU-hours) because
  re-admitted gangs were not counted again (`L-16`). Both corrections are dated in the README and changelog.
- **Two paid sessions were lost unused.** A VM created by an unattended retry sat idle until the 4 h cap deleted it
  ($2.90, `L-19`), and a second was deleted by the new idle guard after the orchestrating session blocked on a
  question ($0.26, `L-24`). The third session landed, but step 1 failed on the image's kernel `7.0.0-1021-gcp` and was
  fixed mid-session without a review (`L-25`).

## Cost and how to reproduce

Paid GPU time: $3.91 in three Google Cloud sessions ($2.90, $0.26 and $0.75), of a $10 cap. Every laptop run cost
$0.00. To reproduce the simulated results on a laptop with Docker, kind, kubectl and uv:

```bash
make cluster && make replay && make report   # the baseline; see the README for each policy and SLURM
make site                                    # the dashboard, from committed results only
make test                                    # the unit suite
```

The real-VM run follows `runbook/README.md` step by step. Its newest parts (step 1a, step 1's kernel check and the
last minors) have not run on a VM and need a fresh review before another paid session.
