# Yuki + DeepSeek-V4.1-Flash-1017 on SWE-bench Lite

Author: [YuanYeYouTao](https://github.com/YuanYeYouTao)
Evaluation date: October 20, 2026
[System source](https://github.com/YuanYeYouTao/Yuki/tree/313b6b9bdf07d411751db13b0a35f8f634f0035b) · [Submission artifacts](https://github.com/Institute-of-Agent-Life/Yuki-SWE-bench-Lite-20261020)

## Overview

Yuki resolved **216 of 300 SWE-bench Lite test instances (72.00%)** using DeepSeek-V4.1-Flash-1017 through DeepSeek's `deepseek-flash` API alias. The experiment uses Yuki's existing Main/Work runtime, fixed tool declarations and persistent execution receipts. A thin adapter gives that runtime access to each task's official Docker environment and collects its final patch for the official SWE-bench evaluator.

Yuki is an open-source social agent built for ongoing conversations and work across messaging platforms and personal clients. This experiment asks how that runtime handles repository repair in an isolated task setting. The submitted run uses the ordinary Main agent loop and Work machinery, with Code Mode, subagents, plugins, automation and standalone web tools disabled. Model inference is provided by the DeepSeek API; commands execute inside the task container.

The submission has **one final prediction for every instance**. Two instances were restarted after a disk-full infrastructure incident; the entry records `attempts: '2+'`. The earlier and replacement attempts are retained together, as described below.

## Runtime and task execution

The controller runs Yuki's Python core on the evaluation host. Each instance gets its own database, Work, tool receipts and container environment. The task adapter prepares the issue and repository at its prescribed base commit, then calls the shared runner. Main chooses tool calls, observes their results, edits the repository and decides how to finish through the normal task-control path.

Terminal operations use `terminal_exec`, `terminal_read` and `terminal_control`. A command returns its original run identifier; reads and control operations address that execution rather than submitting the command again. The same fixed Main tool contract is used throughout an attempt, with the original invocation keys and cumulative request/tool counters. Work state and model usage remain separate from the grader's verdict.

When an attempt ends, the adapter collects the repository diff, including newly created untracked files, into the prediction. The official SWE-bench Docker harness then applies that patch and runs its own evaluation. The evaluator's test results determine the resolved count. All 300 final predictions are nonempty and all 300 have official reports. One Work (`django__django-16408`) ended with an `OSError`, while its collected patch passed official grading; its actual execution status and passing grade are both retained.

Task containers used Docker bridge networking. Standalone web tools were disabled; terminal commands retained network access, including dependency installation. The input and network audit is described below and included with the artifacts.

## Source, dataset and configuration

| Item | Value |
| --- | --- |
| Yuki source revision | `313b6b9bdf07d411751db13b0a35f8f634f0035b` |
| Dataset | `SWE-bench/SWE-bench_Lite`, `test`, all 300 instances |
| Dataset revision | `b0dde1093fe417d83b7184254edf8199c1f0dff5` |
| Model | DeepSeek-V4.1-Flash-1017 |
| API model identifier | `deepseek-flash` |
| API/protocol | DeepSeek official API, Chat Completions |
| Temperature | `0.7` |
| Thinking | Enabled |
| Reasoning effort | `high` |
| Maximum output per request | `393216` tokens |
| Configured context window | `1048576` tokens |
| Configured Compact trigger | `1048576` tokens |
| Additional total model/tool-call budget | Unbounded |
| Additional task-solving deadline | None |
| HTTP timeout | No finite timeout |
| Transport retry setting | `max_retries=2` |
| Evaluator | `swebench==5.0.2`, official Docker harness |
| Grader timeout | `1800` seconds per instance |
| Official run ID | `yuki-lite-test-full-capacity-20261020` |

The API alias is the identifier recorded in the actual requests. [DeepSeek's API documentation](https://api-docs.deepseek.com/quick_start/pricing) maps that alias to DeepSeek-V4.1-Flash-1017. The [official model card](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1017) publishes the model weights under the MIT license. This run used the hosted API. Yuki's own source is [AGPL-3.0-only](https://github.com/YuanYeYouTao/Yuki/blob/313b6b9bdf07d411751db13b0a35f8f634f0035b/LICENSE).

The host was an Intel Core i9-13900H machine with 32 GB RAM, running Windows, WSL2 Debian and Linux Docker, without a GPU. Task concurrency increased from two to four during the campaign. Each task remained isolated, and official grading used one worker at a time. The operational controller reused already completed predictions and reports during handoffs; it did not regenerate completed answers.

This is the recorded October 20 source snapshot, which predates the Yuki 4.0.0 development baseline.

## Infrastructure restarts and prediction selection

A full host disk interrupted two active tasks:

| Instance | Earlier Work's recorded model requests | Subsequent handling |
| --- | ---: | --- |
| `matplotlib__matplotlib-24334` | 32 | New Work after storage recovery; later attempt supplies the final prediction |
| `matplotlib__matplotlib-24970` | 8 | New Work after storage recovery; later attempt supplies the final prediction |

The earlier attempts were preserved with their errors, original Work identities, usage and complete trajectories. The replacement attempts started with fresh task state after storage recovery. Final predictions were not chosen by comparing grader scores, and ordinary unresolved outcomes were not regenerated. The entry uses `attempts: '2+'` for these restarts.

The earlier attempts contain **40 additional recorded model requests**: 1,793,103 input tokens, 1,736,832 cached-input tokens and 31,065 output tokens. Both segments are included in each affected task's readable trajectory, with separate raw records for the earlier disk-full attempt.

One separate grading incident affected `matplotlib__matplotlib-22835`: the original patch was re-evaluated after a pre-test infrastructure failure. No new inference or replacement patch was produced. Its eventual official result remained unresolved.

## Results

| Outcome | Instances |
| --- | ---: |
| Selected / submitted | 300 |
| Nonempty final predictions | 300 |
| Completed official reports | 300 |
| Resolved | **216** |
| Unresolved | 84 |
| Official top-level evaluation errors | 0 |
| Resolved rate | **72.00%** |

### Results by repository

| Repository | Resolved | Total | Rate |
| --- | ---: | ---: | ---: |
| astropy/astropy | 5 | 6 | 83.33% |
| django/django | 94 | 114 | 82.46% |
| matplotlib/matplotlib | 12 | 23 | 52.17% |
| mwaskom/seaborn | 4 | 4 | 100.00% |
| pallets/flask | 0 | 3 | 0.00% |
| psf/requests | 2 | 6 | 33.33% |
| pydata/xarray | 2 | 5 | 40.00% |
| pylint-dev/pylint | 5 | 6 | 83.33% |
| pytest-dev/pytest | 15 | 17 | 88.24% |
| scikit-learn/scikit-learn | 19 | 23 | 82.61% |
| sphinx-doc/sphinx | 9 | 16 | 56.25% |
| sympy/sympy | 49 | 77 | 63.64% |
| **Total** | **216** | **300** | **72.00%** |

The 84 unresolved reports have four mutually exclusive test-outcome categories: 68 with FAIL_TO_PASS failures only, seven with both FAIL_TO_PASS and PASS_TO_PASS failures, eight with PASS_TO_PASS failures only, and one without parseable test status after test-result printing failed. These categories describe test outcomes. The per-instance logs also record skipped tests, missing expected results and test-environment problems.

For example, `django__django-13321` passed the agent's existing local tests but failed official security-logging checks. `pallets__flask-4992` had an official test-patch application failure and a missing expected test, although its executed tests passed. Both instances retain their official unresolved result.

## Token usage and cache reuse

The 300 final Work attempts and the two interrupted earlier attempts have complete recorded input, output and cache usage. The totals below include every recorded request in those attempts.

| Quantity | Final attempts | Earlier interrupted attempts | Combined |
| --- | ---: | ---: | ---: |
| Physical model requests | 8,290 | 40 | **8,330** |
| Input tokens | 463,412,887 | 1,793,103 | **465,205,990** |
| Cached input tokens | 451,694,208 | 1,736,832 | **453,431,040** |
| Uncached input tokens | 11,718,679 | 56,271 | 11,774,950 |
| Output tokens | 5,537,393 | 31,065 | **5,568,458** |
| Total tokens | 468,950,280 | 1,824,168 | **470,774,448** |
| Weighted input cache hit rate | **97.47%** | 96.86% | **97.47%** |

The combined cache rate is `453431040 / 465205990`. Input totals count each API request, including context sent again on later calls. Most of the input in these multi-step tasks was served from the provider's cache. The machine-readable totals are in `usage/summary.json`; development and smoke runs are separate from this campaign.

## Task inputs and network audit

The task adapter provides the issue text, repository, base commit, instance ID and image reference. It leaves out the gold patch, test patch, hints and `PASS_TO_PASS` / `FAIL_TO_PASS` lists. The grader receives its evaluation data after inference, in a separate process.

Each task instruction explicitly prohibits looking up the original solution, its PR, benchmark answers or grading tests. Standalone web tools are disabled, while terminal commands retain network access for dependencies and issue reproducers.

The audit parsed every line of the 300 final and two earlier native traces, screened all **8,803 tool-start records**, and reviewed in detail the explicit external-fetch candidates, target-project package downloads and a local patch-file probe. In 18 tasks, the agent attempted to download another release of the target project: 12 downloads were confirmed, two commands ended quietly with shell success, one had no matching distribution, one was cancelled and two retained pending observations. The reviewed subsequent commands did not show extraction or reading of those downloaded implementations; several traces explicitly removed the downloads after acknowledging the lookup restriction. The case list and original line references are in `audit/integrity.json`.

The issue for `pytest-dev__pytest-11148` names a third-party reproducer, pmxbot. Its package was downloaded and its test configuration inspected to reproduce the reported failure. The audit records this separately from target-project release downloads. Local Git-history review is documented in the same audit.

This is a command-and-receipt review. The original model/tool traces are published so reviewers can inspect the commands, outputs and any unresolved observations directly.

## Reproduction entry points

The benchmark adapter and shared runner are in the recorded [source snapshot](https://github.com/YuanYeYouTao/Yuki/tree/313b6b9bdf07d411751db13b0a35f8f634f0035b), under `benchmarks/`. Use Linux Python 3.12 with access to a Linux Docker daemon. Install the project from that revision and `swebench==5.0.2`, then prepare a private configuration from `benchmarks/deepseek.example.toml` using the settings above. Keep credentials in its referenced environment variable/file.

The underlying entry points are:

```bash
export YUKI_BENCH_CONFIG=/absolute/path/deepseek-full-capacity.toml
export PYTHONPATH="$PWD${PYTHONPATH:+:$PYTHONPATH}"

python -m benchmarks.swebench prepare \
  --dataset SWE-bench/SWE-bench_Lite --split test \
  --revision b0dde1093fe417d83b7184254edf8199c1f0dff5 \
  --output runs/swe-lite-test

python -m benchmarks.swebench run \
  --output runs/swe-lite-test --config "$YUKI_BENCH_CONFIG"

python -m benchmarks.swebench eval \
  --output runs/swe-lite-test \
  --run-id yuki-lite-test-reproduction --workers 1
```

`prepare` records the dataset revision and task image metadata. `run` invokes Yuki and writes predictions; `eval` invokes the official evaluator without another model call. A fresh run uses a new output directory. Continuing an interrupted original attempt uses `run --resume` and its existing state; an infrastructure restart into a new Work is a different attempt and must remain visible. The campaign's local parallel wrapper scheduled these same run/eval operations; the commands above are the serial entry points.

## Artifacts and attribution

The [artifact repository](https://github.com/Institute-of-Agent-Life/Yuki-SWE-bench-Lite-20261020) is organized around one final prediction and one readable trace per instance, with official evaluation logs alongside them:

- `trajs/<instance_id>.md`: readable model/tool trajectory, including the earlier segment for the two restarted instances.
- `raw-trajectories/<instance_id>.jsonl.gz`: native recorded trajectory.
- `raw-trajectories/<instance_id>.early-disk-full-1.jsonl.gz`: the two earlier disk-full Work attempts.
- Official predictions, test logs, packaged results and an access/redaction audit.

The 302 raw streams preserve the original uncompressed JSONL bytes. The export adds no redactions. Three original provider-start records already mark image payloads as redacted at inference time; their text and model responses remain in the recorded trace. The [structured export audit](audit/trajectory-export.json) lists the counts and source aliases.

## Submission packaging

The official submission CLI at commit `02e7a74ffd0b707aab73d203fe87bdc7c76afc8e` re-derived the verdicts from the recorded test outputs. Its dataset revision is the same pinned revision used for inference and original grading.

```text
20261020_yuki_deepseek-flash-1017: 216 resolved, 0 without a patch, 0 without logs, 300 trajectories
```

To check these artifacts:

```bash
swebench submit verify evaluation/lite/20261020_yuki_deepseek-flash-1017 -s lite
```


The submission author is [YuanYeYouTao](https://github.com/YuanYeYouTao). Yuki's historical contributions are credited in the [project contributor history](https://github.com/YuanYeYouTao/Yuki/graphs/contributors). SWE-bench provides the dataset and evaluator; DeepSeek provides the model and hosted inference. This evaluation reports the combined Yuki/model/configuration result on Lite.

## Verification from the public repository

The official `swebench submit verify` command cloned this public repository and re-graded all 300 instances from their test output. All verdicts matched the entry.

```text
20261020_yuki_deepseek-flash-1017: re-graded 300 instance(s)
PASS -- the entry matches its artifacts.
```

The command output and evaluated artifact revision are recorded in [audit/verification.json](audit/verification.json).
