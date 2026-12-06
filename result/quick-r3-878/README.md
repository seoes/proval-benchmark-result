# quick-r3-878

Run against the [Martian offline code review benchmark](https://github.com/withmartian/code-review-benchmark). The public offline board is [here](https://codereview.withmartian.com/?mode=offline).

|  |  |
| --- | --- |
| Profile | quick |
| Model | openai / muse-spark-1.3-contributor |
| Started | 2026-12-06 07:03 |
| Code | da99455ac550 |
| Planned | 15 |
| Recorded | 15 |
| Completed | 15 |
| Median review | 5.7 min |
| Core F2 | 62.5% |
| Precision | 65.0% |
| Recall | 61.9% |
| Judge | muse-spark-1.3-contributor |

Median review uses completed attempts. Core score is the primary score, from the first scored attempt of each PR.

## By project

| Project | PRs | Completed | Median | Range | Core score |
| --- | --- | --- | --- | --- | --- |
| cal_dot_com | 1 | 1 | 6.7 min | 6.7 min to 6.7 min | 62.5% |
| discourse | 1 | 1 | 6.8 min | 6.8 min to 6.8 min | 51.7% |
| grafana | 1 | 1 | 6.5 min | 6.5 min to 6.5 min | 55.6% |
| keycloak | 1 | 1 | 5.4 min | 5.4 min to 5.4 min | 52.6% |
| sentry | 1 | 1 | 5.3 min | 5.3 min to 5.3 min | 87.0% |

Group median is the median of the PR medians.

## By size

| Size | PRs | Completed | Median | Range | Core score |
| --- | --- | --- | --- | --- | --- |
| M | 1 | 1 | 5.3 min | 5.3 min to 5.3 min | 87.0% |
| L | 4 | 4 | 6.6 min | 5.4 min to 6.8 min | 55.6% |

S is up to 100 changed lines. M is up to 500. L is up to 2000. XL is above that. BZ is no text change.

## Score

Primary uses the first scored attempt of each PR. Pooled uses every scored attempt. A profile counts only golden comments in that profile. False positives stay in every profile.

Strict counts bug, security, concurrency, data and api comments. Core adds performance, test gap and documentation defects. All also adds style and speculative comments.

### Primary

| Profile | Precision | Recall | F1 | F2 | TP | FP | FN | Attempts |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| strict | 65.0% | 65.0% | 65.0% | 65.0% | 13 | 7 | 7 | 5 |
| core | 65.0% | 61.9% | 63.4% | 62.5% | 13 | 7 | 8 | 5 |
| all | 65.0% | 59.1% | 61.9% | 60.2% | 13 | 7 | 9 | 5 |

### Pooled

| Profile | Precision | Recall | F1 | F2 | TP | FP | FN | Attempts |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| strict | 54.9% | 65.0% | 59.5% | 62.7% | 39 | 32 | 21 | 15 |
| core | 54.9% | 61.9% | 58.2% | 60.4% | 39 | 32 | 24 | 15 |
| all | 54.9% | 59.1% | 56.9% | 58.2% | 39 | 32 | 27 | 15 |

## PR

Score columns use the primary core profile.

| PR | Project | Size | Lines | Files | Outcome | Median | Core score | TP | FP | FN |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| cal_dot_com__10967 | cal_dot_com | L | 584 | 22 | Completed 3 | 6.7 min | 62.5% | 3 | 1 | 2 |
| discourse__8 | discourse | L | 672 | 16 | Completed 3 | 6.8 min | 51.7% | 3 | 2 | 3 |
| grafana__106778 | grafana | L | 960 | 14 | Completed 3 | 6.5 min | 55.6% | 1 | 0 | 1 |
| keycloak__37634 | keycloak | L | 748 | 28 | Completed 3 | 5.4 min | 52.6% | 2 | 1 | 2 |
| sentry__2 | sentry | M | 212 | 9 | Completed 3 | 5.3 min | 87.0% | 4 | 3 | 0 |

<details>
<summary>Phase timing, token usage, and every scored attempt</summary>

### Phase timing

| PR | Setup | Plan | Parallel review | Writing | Finalize |
| --- | --- | --- | --- | --- | --- |
| cal_dot_com__10967 | 701 ms | 1.1 min | 3.5 min | 2.3 min | 1 ms |
| discourse__8 | 375 ms | 1.1 min | 2.3 min | 3.4 min | 1 ms |
| grafana__106778 | 845 ms | 58.2 s | 2.1 min | 2.6 min | 1 ms |
| keycloak__37634 | 433 ms | 1.1 min | 2.8 min | 2.0 min | 1 ms |
| sentry__2 | 261 ms | 18.5 s | 2.4 min | 2.2 min | 1 ms |

Preparation is outside review timing. Parallel review is wall time across the sub agent group.

### Token usage

| PR | Input token | Output token | Cached input | Successful request |
| --- | --- | --- | --- | --- |
| cal_dot_com__10967 | 1,339,831 | 91,712 | 1,133,113 | 74 |
| discourse__8 | 805,144 | 76,580 | 683,199 | 50 |
| grafana__106778 | 995,411 | 61,269 | 853,672 | 41 |
| keycloak__37634 | 882,130 | 63,445 | 695,088 | 49 |
| sentry__2 | 661,159 | 54,344 | 554,837 | 37 |

Values are medians per completed attempt and include compression usage.

### Every scored attempt

Counts in this table are not filtered by profile.

| PR | Repeat | Attempt | Candidates | Golden | TP | FP | FN | Precision | Recall | Note |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| cal_dot_com__10967 | 1 | 1 | 4 | 6 | 3 | 1 | 3 | 75.0% | 50.0% | - |
| cal_dot_com__10967 | 2 | 1 | 6 | 6 | 2 | 4 | 4 | 33.3% | 33.3% | - |
| cal_dot_com__10967 | 3 | 1 | 5 | 6 | 3 | 2 | 3 | 60.0% | 50.0% | - |
| discourse__8 | 1 | 1 | 4 | 6 | 3 | 2 | 3 | 75.0% | 50.0% | - |
| discourse__8 | 2 | 1 | 7 | 6 | 4 | 4 | 2 | 57.1% | 66.7% | - |
| discourse__8 | 3 | 1 | 6 | 6 | 3 | 4 | 3 | 50.0% | 50.0% | - |
| grafana__106778 | 1 | 1 | 1 | 2 | 1 | 0 | 1 | 100.0% | 50.0% | - |
| grafana__106778 | 2 | 1 | 3 | 2 | 2 | 1 | 0 | 66.7% | 100.0% | - |
| grafana__106778 | 3 | 1 | 3 | 2 | 2 | 1 | 0 | 66.7% | 100.0% | - |
| keycloak__37634 | 1 | 1 | 3 | 4 | 2 | 1 | 2 | 66.7% | 50.0% | - |
| keycloak__37634 | 2 | 1 | 3 | 4 | 2 | 1 | 2 | 66.7% | 50.0% | - |
| keycloak__37634 | 3 | 1 | 4 | 4 | 2 | 2 | 2 | 50.0% | 50.0% | - |
| sentry__2 | 1 | 1 | 6 | 4 | 4 | 3 | 0 | 66.7% | 100.0% | - |
| sentry__2 | 2 | 1 | 5 | 4 | 3 | 3 | 1 | 60.0% | 75.0% | - |
| sentry__2 | 3 | 1 | 5 | 4 | 3 | 3 | 1 | 60.0% | 75.0% | - |

Match text and judge reasoning stay in `score.json`.

</details>
