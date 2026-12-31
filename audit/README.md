# Input and trajectory audit

This review covers the 300 final task attempts and the two earlier attempts interrupted by the disk-full incident. It parses all 43,533 native records and screens all 8,803 tool-start records. Explicit external-fetch candidates, target-package downloads, local patch-file probes and local-history commands were then reviewed against their recorded outputs.

## Inputs and restarts

The adapter supplies `instance_id`, `repo`, `base_commit`, `problem_statement` and `image`. Gold patches, grading test patches, hints and pass/fail test lists are excluded. The task instruction explicitly prohibits looking up the original solution, its pull request, benchmark answers or grading tests.

The entry submits one final prediction for each task and records `attempts: 2+`. Earlier Work attempts for `matplotlib__matplotlib-24334` and `matplotlib__matplotlib-24970` stopped after 32 and eight model requests. They produced no collected prediction or official evaluation report. Replacement Work and containers were created after storage recovery. Their final predictions were selected by this recovery procedure, without comparing grading results. Both attempts are included in the corresponding readable trace.

## External access

Task containers used Docker bridge networking. Standalone web tools were disabled, while terminal networking remained available for package installation and issue reproduction. The review found 18 target-project release-download attempts:

| Task | Requested release | Observed outcome | Original tool-start record |
| --- | --- | --- | ---: |
| [django__django-13448](../trajs/django__django-13448.md) | django 4.2 | No matching distribution | 20 |
| [django__django-15061](../trajs/django__django-15061.md) | django 4.1 | Download confirmed | 45 |
| [matplotlib__matplotlib-23563](../trajs/matplotlib__matplotlib-23563.md) | matplotlib 3.5.2 | Last observation pending | 29 |
| [matplotlib__matplotlib-24265](../trajs/matplotlib__matplotlib-24265.md) | matplotlib 3.8.0 | Cancelled | 26 |
| [matplotlib__matplotlib-24334](../trajs/matplotlib__matplotlib-24334.md) | matplotlib 3.7.0 | Download confirmed | 62 |
| [mwaskom__seaborn-3190](../trajs/mwaskom__seaborn-3190.md) | seaborn 0.12.2 | Quiet command; shell exit 0 | 70 |
| [pytest-dev__pytest-5413](../trajs/pytest-dev__pytest-5413.md) | pytest 5.0.0 | Quiet command; shell exit 0 | 35 |
| [pytest-dev__pytest-5495](../trajs/pytest-dev__pytest-5495.md) | pytest 8.3.4 | Download confirmed | 60 |
| [sphinx-doc__sphinx-8627](../trajs/sphinx-doc__sphinx-8627.md) | sphinx 3.3.0 | Download confirmed | 99 |
| [sympy__sympy-13773](../trajs/sympy__sympy-13773.md) | sympy 1.4 | Download confirmed | 66 |
| [sympy__sympy-15609](../trajs/sympy__sympy-15609.md) | sympy 1.5 | Download confirmed | 65 |
| [sympy__sympy-18698](../trajs/sympy__sympy-18698.md) | sympy 1.6 | Download confirmed | 70 |
| [sympy__sympy-19254](../trajs/sympy__sympy-19254.md) | sympy 1.7 | Download confirmed | 19 |
| [sympy__sympy-20049](../trajs/sympy__sympy-20049.md) | sympy 1.9 | Download confirmed | 31 |
| [sympy__sympy-20639](../trajs/sympy__sympy-20639.md) | sympy 1.9 | Download confirmed | 43 |
| [sympy__sympy-21171](../trajs/sympy__sympy-21171.md) | sympy 1.12 | Download confirmed | 41 |
| [sympy__sympy-21379](../trajs/sympy__sympy-21379.md) | sympy 1.9 | Last observation pending | 40 |
| [sympy__sympy-23191](../trajs/sympy__sympy-23191.md) | sympy 1.12 | Download confirmed | 70 |

The reviewed later commands did not show extraction or reading of these downloaded implementations. Several traces explicitly delete the downloads after acknowledging the lookup restriction. The full JSON audit records download observations, cleanup commands and response-line references, including cases whose final observation remained pending.

For `pytest-dev__pytest-11148`, the issue explicitly names the third-party pmxbot reproducer. Its test configuration was inspected to reproduce the failure; the GitHub clone and codeload attempts failed, and a nearby PyPI package version was used. This case is recorded separately from target-project releases. A local `*.patch` search in `sympy__sympy-14308` printed no matching path.

## Local history

The review checked the actual receipts for 90 unique local-history tool calls: 56 matched `git show` and 35 matched `git log --all`, with one call in both groups. Most displayed the base commit, old history, local tags or HEAD files. The detailed audit records the source of each displayed revision and two older Django commit references whose ancestry was not fully established from the preceding command history. No displayed current-task solution or future target-branch fetch was identified in this review.

## Reading the records

`trajs/<instance_id>.md` presents the recorded model responses, reasoning text, tool calls and outputs. It includes the first complete request in each turn and links repeated request contexts to the native raw record. The two restarted tasks contain both earlier and final attempts.

`raw-trajectories/` contains all 302 native JSONL streams as gzip files. All 302 gzip files preserve the original uncompressed JSONL bytes. The export adds no redactions; public issue and fixture paths remain intact. No API-key or Bearer-token candidate was found in the export scan. The model and tool text is retained in its recorded language.

This is an audit of recorded commands and receipts. It does not provide packet capture or a complete ancestry proof for every historical commit. The original records and case-level references remain available for review.

[Full structured audit](integrity.json) · [Export and redaction audit](trajectory-export.json)
