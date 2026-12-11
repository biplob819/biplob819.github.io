---
title: GPU Cluster Scheduler
tagline: Five GPU scheduling policies and SLURM compared on a laptop Kubernetes cluster with simulated GPUs and a synthetic trace, plus one real GPU VM set up by hand.
kind: case-study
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
  value: 548.1 ms
  label: inference p95 under quota-preempt (Kueue team quotas with preemption), down from 29,738.175 ms under the default kube-scheduler; pre-registered bar under 1000 ms (pass)
  note: Median of 3 repeats (548.1 ms in each) on simulated GPUs, a synthetic trace and synthetic service times. Gang scheduling, with no preemption, got the same 548.1 ms. The other two pre-registered thresholds failed (below).
metrics:
  - value: +4.54 points
    label: best utilisation gain over the default kube-scheduler, against +10 pre-registered (fail)
  - value: 0.59%
    label: fall in training p95 wait with gang scheduling, against 30% pre-registered (fail)
  - value: 1344 of 1344
    label: DCGM scrapes captured on the real L4
  - value: $3.91
    label: paid GPU spend in total, of a $10 cap
links:
  repo: https://github.com/biplob819/gpu-cluster-scheduler
  site: https://biplob819.github.io/gpu-cluster-scheduler/
  prd: https://github.com/biplob819/gpu-cluster-scheduler/blob/main/GPU%20Cluster%20Scheduler%20PRD.md
  techspec: https://github.com/biplob819/gpu-cluster-scheduler/blob/main/GPU%20Cluster%20Scheduler%20Tech%20Spec.md
  architecture: https://github.com/biplob819/gpu-cluster-scheduler/blob/main/docs/assets/system-design.svg
  dataflow: https://github.com/biplob819/gpu-cluster-scheduler/blob/main/docs/assets/dataflow.svg
  methodology: https://github.com/biplob819/gpu-cluster-scheduler/blob/main/docs/prereg.md
  howBuilt: https://github.com/biplob819/gpu-cluster-scheduler/blob/main/docs/how-i-built-it.md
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
  - Thresholds committed in the pre-registration before any measured run
  - Same synthetic trace, fresh cluster and 3 repeats per policy
  - Every number re-derived from the raw pod events
  - Descriptive comparisons where the prereg sets no threshold
images:
  - src: https://raw.githubusercontent.com/biplob819/gpu-cluster-scheduler/HEAD/docs/assets/system-design.svg
    alt: "System design, the decision view: who uses the shared GPU pool and what each team needs, what goes wrong with no policy, four levers grouped by the question each answers, and each lever's trade-off and measured outcome"
    kind: system
    caption: "The decision view, for a PM or AI architect choosing how to run a shared GPU pool: each column follows a need from the problem to the lever that answers it and what that lever did, on simulated GPUs and a synthetic trace. Grey boxes are the teams and their problems, blue is built and tested here, orange is the one real GPU VM, and dashed boxes are not built here. Each policy ran alone on a fresh cluster."
  - src: https://raw.githubusercontent.com/biplob819/gpu-cluster-scheduler/HEAD/docs/assets/architecture.svg
    alt: "How it is built, the build view: the laptop's kind cluster with simulated GPUs, the schedulers under test, SLURM in containers, the one Google Cloud L4 VM, the interfaces between them and the data stores"
    kind: architecture
    caption: "The build view, for engineers: each component by where it runs, the interfaces between them, the data stores and the pinned versions."
  - src: https://raw.githubusercontent.com/biplob819/gpu-cluster-scheduler/HEAD/docs/assets/dataflow.svg
    alt: "Scheduling flow: a trace job through admission, placement, pending and eviction to the prereg verdicts"
    kind: dataflow
  - src: https://raw.githubusercontent.com/biplob819/gpu-cluster-scheduler/HEAD/docs/assets/dashboard.png
    alt: "The static dashboard: the three prereg thresholds as published, two fail and one pass"
    kind: screenshot
  - src: https://raw.githubusercontent.com/biplob819/gpu-cluster-scheduler/HEAD/docs/assets/result-policies.png
    alt: Policy comparison table and median allocated share per policy
    kind: result
    caption: Medians of 3 repeats per policy on simulated GPUs and a synthetic trace; no policy reached the +10 point utilisation bar.
  - src: https://raw.githubusercontent.com/biplob819/gpu-cluster-scheduler/HEAD/docs/assets/result-real-vm.png
    alt: Real DCGM metrics from one L4 beside the simulated exporter, with time series per phase
    kind: result
    caption: Utilisation was close to the simulated 90%; framebuffer use was far from the simulated half of capacity.
  - src: https://raw.githubusercontent.com/biplob819/gpu-cluster-scheduler/HEAD/docs/assets/walkthrough.gif
    alt: "Walkthrough: building the cluster, its simulated GPU nodes, a smoke replay, the report step and the dashboard"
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
  overview: "A laptop Kubernetes cluster whose nodes advertise 16 simulated GPUs (they do not exist) replays a synthetic trace of 40 generated jobs (training gangs, inference services, short experiments) under the default scheduler and five policies: gang (Volcano), pack, spread, time-slicing and team quotas with preemption (Kueue). SLURM in containers runs the training and experiment jobs of the same trace. A runbook builds one real Google Cloud L4 VM by hand (driver, CUDA, container toolkit, DCGM exporter) and compares its real GPU metrics with the simulated ones. Thresholds were committed before any run, and every result is published pass or fail."
  impact:
    - Two of three pre-registered thresholds failed (utilisation and gang training wait) and are published as failures; one passed (inference p95).
    - "What the results show a platform owner, on this synthetic trace: quotas with preemption kept the inference services placed (p95 548.1 ms, against 29,738.175 ms under the default scheduler; gang scheduling without preemption also got 548.1 ms); gang scheduling removed the GPU time held by half-started training jobs (4.719345 to 0.000225 GPU-hours) but barely moved training waits (0.59% shorter); and neither moved utilisation the pre-registered 10 points (best +4.54)."
    - A static dashboard built only from committed results, with a test that traces each number to its file.
    - A real-VM run showed the simulator's GPU memory model is wrong (2158 MiB real in training, 20162 MiB in inference, against a simulated 11517 MiB for both).
  pain:
    who: The owner of a small shared GPU pool used by training, inference and experiment teams
    problem: Without good scheduling, GPUs sit idle while jobs wait, multi-GPU training jobs start partly and hold GPUs while they wait for the rest, and inference latency spikes. The platform owner has to pick policies and show their effect on utilisation, wait time and fairness, with evidence.
    evidence:
      - text: Under the default kube-scheduler, partly started training gangs held 4.719345 GPU-hours in the median repeat.
        source: Baseline run set, simulated GPUs and synthetic trace (policy comparison)
        url: https://github.com/biplob819/gpu-cluster-scheduler/blob/main/results/comparisons/policies-synthetic-v1-seed42.json
      - text: The baseline's median training p95 queue wait was 5542.604 trace seconds, and its GPU allocation share 0.653774.
        source: Baseline run set, simulated GPUs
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
      why: The latency model runs on synthetic service times until the inference benchmark publishes measured ones.
      source: D-18; D-19
    - item: Topology-aware placement and cost per team
      call: later
      why: Both need the simulator to model racks and links, or a chargeback view over the utilisation data.
      source: GPU Cluster Scheduler PRD.md
  evals:
    - name: Utilisation threshold
      data: Synthetic trace of 40 jobs, simulated GPUs, 6 policies x 3 repeats
      method: Best policy's median GPU allocation share against the default scheduler's median
      result: +4.54 points (0.699209 against 0.653774); +10 needed
      status: fail
      url: https://github.com/biplob819/gpu-cluster-scheduler/blob/main/results/comparisons/policies-synthetic-v1-seed42.json
    - name: Gang scheduling threshold
      data: The same trace on simulated GPUs, gang and default sets, 3 repeats each
      method: Median training p95 queue wait, gang against default
      result: 0.59% fall (5509.7 s against 5542.604 s); 30% needed
      status: fail
      url: https://github.com/biplob819/gpu-cluster-scheduler/blob/main/results/comparisons/policies-synthetic-v1-seed42.json
    - name: Inference latency threshold
      data: The same trace on simulated GPUs with synthetic service times, quota-preempt set, 3 repeats
      method: Inference p95 per repeat under the approved latency model (one request per trace second, waiting while its service is down)
      result: 548.1 ms in each repeat; under 1000 ms. Gang, without preemption, got the same.
      status: pass
      url: https://github.com/biplob819/gpu-cluster-scheduler/blob/main/results/comparisons/policies-synthetic-v1-seed42.json
    - name: SLURM against Kubernetes
      data: The 29 training and experiment jobs of the trace, simulated GPUs on both sides, two sets of 3 repeats per scheduler
      method: Descriptive; the prereg sets no SLURM threshold
      result: SLURM had the lower training p95 wait in both sets (2689.309 s against 4129.105 s; 2660.87 s against 3134.03 s)
      status: final
      url: https://github.com/biplob819/gpu-cluster-scheduler/blob/main/results/comparisons/slurm-vs-kube-trainexp-synthetic-v1-seed42-set2.json
    - name: Simulated exporter against real DCGM metrics
      data: One real NVIDIA L4 under a synthetic training and inference load, 1344 scrapes
      method: Descriptive comparison per phase against the simulated exporter's prediction
      result: Utilisation close to the simulated 90%; framebuffer use 2158 MiB and 20162 MiB against a simulated 11517 MiB
      status: final
      url: https://github.com/biplob819/gpu-cluster-scheduler/blob/main/results/real-vm/realvm-gcp-g2-standard-4-20261210T084152Z/comparison.json
  improvements:
    - metric: GPU-hours held by partly started training gangs (median, simulated GPUs)
      before: 4.719345 (default kube-scheduler)
      after: 0.000225 (Volcano gang)
      change: Gang scheduling binds all of a job's pods in one schedule period or none.
      url: https://github.com/biplob819/gpu-cluster-scheduler/blob/main/results/comparisons/policies-synthetic-v1-seed42.json
    - metric: Inference p95 latency (median, simulated GPUs, synthetic service times)
      before: 29738.175 ms (default kube-scheduler)
      after: 548.1 ms (quota-preempt)
      change: Kueue team quotas with priorities and preemption kept the inference services placed; no inference job was evicted. Gang, without preemption, got the same p95.
      url: https://github.com/biplob819/gpu-cluster-scheduler/blob/main/results/comparisons/policies-synthetic-v1-seed42.json
    - metric: Cost of a paid session lost unused
      before: $2.90 (VM left to the 4 h cloud cap)
      after: $0.26 (idle guard deleted the VM)
      change: An idle guard deletes a created VM when the runbook's first step has not started on it within 20 min.
      url: https://github.com/biplob819/gpu-cluster-scheduler/blob/main/docs/compute-log.md
  monitoring:
    - metric: GPU allocation share against the default scheduler (simulated cluster)
      kind: north-star
      target: +10 points
      current: +4.54 points (quota-preempt)
      how: Re-derived from the raw pod events by the report step, which also computes the pre-registered verdict.
    - metric: Inference p95 latency under quota-preempt
      kind: guardrail
      target: < 1000 ms
      current: 548.1 ms
      how: The approved latency model over the replay's events, per repeat.
    - metric: Spread between repeats
      kind: quality
      target: within 5%
      current: pass for gang and timeslice; fail for default, pack, spread and quota-preempt
      how: The pre-registered 5% rule, in each set's summary.
    - metric: Paid GPU spend
      kind: cost
      target: <= $10
      current: $3.91
      how: One row per session in the compute log, summed by the landing tool and checked by a test.
  learnings:
    - lesson: A per-job metric stopped counting at a gang's first full placement, so re-admitted gangs under quota-preempt were undercounted (median 0.34669 GPU-hours, corrected to 0.81453).
      now: Every per-job metric states what it does for retried, preempted and re-admitted jobs, and a test re-admits a gang.
      url: https://github.com/biplob819/gpu-cluster-scheduler/blob/main/changelog.md
    - lesson: Expected vendor output came from memory; the pinned CUDA sample prints a different success line, which would have failed a working install on the paid VM.
      now: Every expected vendor string is read from the vendor's source at the pinned version and cited with file and line.
      url: https://github.com/biplob819/gpu-cluster-scheduler/blob/main/docs/lessons.md
    - lesson: "Two paid sessions were lost unused: each time the VM came up while no one was attending it, so nothing ran on it. The cloud's 4 h cap deleted the first ($2.90); an idle guard deleted the second ($0.26)."
      now: An idle guard deletes a VM that has not started the runbook's first step within 20 minutes, and nothing that would leave the VM unattended is started while a paid retry runs; first, a read-only check looks at whether a paid retry or the idle guard is running.
      url: https://github.com/biplob819/gpu-cluster-scheduler/blob/main/docs/lessons.md
    - lesson: Every NVIDIA package was pinned but the kernel was not, and the image's newer kernel broke the pinned driver's build mid-session.
      now: The kernel is a pin too, installed by its own step and checked before the driver step.
      url: https://github.com/biplob819/gpu-cluster-scheduler/blob/main/docs/lessons.md
  next:
    - Replay the measured inference and training traces from the sibling benchmark projects in place of the synthetic trace.
    - Fix the simulated exporter's memory model from the real L4 numbers and re-run the comparison.
    - A fresh review of the runbook's kernel step before any further paid session.
source:
  repo: biplob819/gpu-cluster-scheduler
  synced: 2026-12-11
---

# Case study: GPU Cluster Scheduler

Every number here comes from a committed results file or from the
[compute log](https://github.com/biplob819/gpu-cluster-scheduler/blob/main/docs/compute-log.md); the run ids are in
the [README](https://github.com/biplob819/gpu-cluster-scheduler/blob/main/README.md). The GPUs of the laptop cluster
are simulated (they do not exist) and its trace is synthetic (40 generated jobs). One real GPU checked the monitoring
path.

What the results show a platform owner, on this synthetic trace: quotas with preemption kept the inference services
placed (p95 548.1 ms, against 29,738.175 ms under the default scheduler; gang scheduling without preemption also got
548.1 ms); gang scheduling removed the GPU time held by half-started training jobs (4.719345 to 0.000225 GPU-hours)
but barely moved training waits (0.59% shorter); and neither moved utilisation the pre-registered 10 points (best
+4.54).

## What I built

A laptop Kubernetes cluster (kind, three workers) whose nodes advertise 16 simulated GPUs, with a simulated
DCGM-style exporter, Prometheus and Grafana. A replayer submits a synthetic trace of 40 jobs (multi-GPU training
gangs, inference services, short experiments) at its own arrival times, 30x faster, and a collector records every
pod's events and re-derives every metric from them. Five policies ran the same trace on a fresh
cluster with 3 repeats each against the default kube-scheduler: gang (Volcano), pack and spread (a second
kube-scheduler scoring GPUs only), timeslice (time-slicing on one node) and quota-preempt (Kueue team quotas with
preemption). SLURM 24.11.5 ran in containers on the same 29 training and experiment jobs. A runbook took one rented
Google Cloud VM with 1x NVIDIA L4 from a bare Ubuntu image to a pinned driver, CUDA, the container toolkit and the
DCGM exporter, ran a synthetic training and inference load, and compared the real DCGM metrics with what the
simulated exporter predicts. A static [dashboard](https://biplob819.github.io/gpu-cluster-scheduler/) shows all of it, built only from committed
results, with a test that traces each number to its file.

## Decisions and trade-offs

- **Simulated GPUs by a node-status patch**: no device plugin and no fake hardware, so the cluster runs on a
  laptop; the cost is that nothing about real GPU behaviour is measured there, and every metric says
  `simulated="true"`.
- **Thresholds before runs** (the [pre-registration](https://github.com/biplob819/gpu-cluster-scheduler/blob/main/docs/prereg.md)): +10 utilisation points, a 30% cut in training p95 wait with gang
  scheduling, inference p95 under 1000 ms with preemption, 5% between repeats. Results are published pass or fail.
- **Latency model for inference**: requests arrive from submit, one per trace second, and wait while their
  service is down. It runs on synthetic service times until measured ones exist.
- **Two SLURM sets, never pooled**: the first set ran under heavy host load, so a second set was run and
  both are published with a replay-validity label on every run.
- **MIG-style partitions cut**: they cannot mean anything on simulated GPUs, and time-slicing covers sharing.
- **The real-VM session moved to Google Cloud**, with a cloud-side 4 h delete cap, a landing check that needs the
  cloud's own launch record, and fallback regions.
- **The kernel became a pin** after the image's kernel broke the pinned driver's build.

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
  re-admitted gangs were not counted again. Both corrections are dated in the README and changelog.
- **Two paid sessions were lost unused.** Each time the VM came up while no one was attending it, so nothing ran on
  it. The first sat idle until the cloud's 4 h cap deleted it ($2.90); the second was deleted by the new idle guard
  ($0.26). Now the idle guard deletes a VM that has not started the runbook's first step within 20 minutes, and
  nothing that would leave the VM unattended is started while a paid retry runs. The third session landed, but step 1 failed on the image's kernel `7.0.0-1021-gcp` and was
  fixed mid-session without a review.

## Cost and how to reproduce

Paid GPU time: $3.91 in three Google Cloud sessions ($2.90, $0.26 and $0.75), of a $10 cap. Every laptop run cost
$0.00. To reproduce the simulated results on a laptop with Docker, kind, kubectl and uv:

```bash
make cluster && make replay && make report   # the baseline; see the README for each policy and SLURM
make site                                    # the dashboard, from committed results only
make test                                    # the unit suite
```

The real-VM run follows the [runbook](https://github.com/biplob819/gpu-cluster-scheduler/blob/main/runbook/README.md) step by step. Its newest parts (step 1a, step 1's kernel check and the
latest fixes) have not run on a VM and need a fresh review before another paid session.
