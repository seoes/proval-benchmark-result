# quick-r3-879

Run against the [Martian offline code review benchmark](https://github.com/withmartian/code-review-benchmark). The public offline board is [here](https://codereview.withmartian.com/?mode=offline).

|  |  |
| --- | --- |
| Profile | quick |
| Model | openai / muse-spark-1.3-contributor |
| Started | 2026-12-06 07:40 |
| Code | 45bd15ee5a56 |
| Planned | 15 |
| Recorded | 15 |
| Completed | 15 |
| Median review | 5.0 min |
| Core F2 | 68.2% |
| Precision | 57.7% |
| Recall | 71.4% |
| Judge | muse-spark-1.3-contributor |

Median review uses completed attempts. Core score is the primary score, from the first scored attempt of each PR.

## By project

| Project | PRs | Completed | Median | Range | Core score |
| --- | --- | --- | --- | --- | --- |
| cal_dot_com | 1 | 1 | 4.9 min | 4.9 min to 4.9 min | 40.0% |
| discourse | 1 | 1 | 8.9 min | 8.9 min to 8.9 min | 64.5% |
| grafana | 1 | 1 | 4.9 min | 4.9 min to 4.9 min | 100.0% |
| keycloak | 1 | 1 | 5.1 min | 5.1 min to 5.1 min | 68.2% |
| sentry | 1 | 1 | 4.7 min | 4.7 min to 4.7 min | 90.9% |

Group median is the median of the PR medians.

## By size

| Size | PRs | Completed | Median | Range | Core score |
| --- | --- | --- | --- | --- | --- |
| M | 1 | 1 | 4.7 min | 4.7 min to 4.7 min | 90.9% |
| L | 4 | 4 | 5.0 min | 4.9 min to 8.9 min | 62.5% |

S is up to 100 changed lines. M is up to 500. L is up to 2000. XL is above that. BZ is no text change.

## Score

Primary uses the first scored attempt of each PR. Pooled uses every scored attempt. A profile counts only golden comments in that profile. False positives stay in every profile.

Strict counts bug, security, concurrency, data and api comments. Core adds performance, test gap and documentation defects. All also adds style and speculative comments.

### Primary

| Profile | Precision | Recall | F1 | F2 | TP | FP | FN | Attempts |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| strict | 56.0% | 70.0% | 62.2% | 66.7% | 14 | 11 | 6 | 5 |
| core | 57.7% | 71.4% | 63.8% | 68.2% | 15 | 11 | 6 | 5 |
| all | 57.7% | 68.2% | 62.5% | 65.8% | 15 | 11 | 7 | 5 |

### Pooled

| Profile | Precision | Recall | F1 | F2 | TP | FP | FN | Attempts |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| strict | 54.9% | 65.0% | 59.5% | 62.7% | 39 | 32 | 21 | 15 |
| core | 56.2% | 65.1% | 60.3% | 63.1% | 41 | 32 | 22 | 15 |
| all | 56.2% | 62.1% | 59.0% | 60.8% | 41 | 32 | 25 | 15 |

## PR

Score columns use the primary core profile.

| PR | Project | Size | Lines | Files | Outcome | Median | Core score | TP | FP | FN |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| cal_dot_com__10967 | cal_dot_com | L | 584 | 22 | Completed 3 | 4.9 min | 40.0% | 2 | 3 | 3 |
| discourse__8 | discourse | L | 672 | 16 | Completed 3 | 8.9 min | 64.5% | 4 | 3 | 2 |
| grafana__106778 | grafana | L | 960 | 14 | Completed 3 | 4.9 min | 100.0% | 2 | 0 | 0 |
| keycloak__37634 | keycloak | L | 748 | 28 | Completed 3 | 5.1 min | 68.2% | 3 | 3 | 1 |
| sentry__2 | sentry | M | 212 | 9 | Completed 3 | 4.7 min | 90.9% | 4 | 2 | 0 |

<details>
<summary>Phase timing, token usage, and every scored attempt</summary>

### Phase timing

| PR | Setup | Plan | Parallel review | Writing | Finalize |
| --- | --- | --- | --- | --- | --- |
| cal_dot_com__10967 | 494 ms | 57.8 s | 3.0 min | 1.0 min | 1 ms |
| discourse__8 | 290 ms | 1.2 min | 6.6 min | 51.9 s | 1 ms |
| grafana__106778 | 559 ms | 47.5 s | 2.9 min | 29.4 s | 1 ms |
| keycloak__37634 | 696 ms | 1.3 min | 3.1 min | 49.8 s | 1 ms |
| sentry__2 | 260 ms | 28.3 s | 3.1 min | 48.0 s | 1 ms |

Preparation is outside review timing. Parallel review is wall time across the sub agent group.

### Token usage

| PR | Input token | Output token | Cached input | Successful request |
| --- | --- | --- | --- | --- |
| cal_dot_com__10967 | 1,294,548 | 88,185 | 1,106,730 | 71 |
| discourse__8 | 887,019 | 100,716 | 743,412 | 52 |
| grafana__106778 | 1,306,022 | 61,842 | 1,123,730 | 50 |
| keycloak__37634 | 1,296,885 | 78,718 | 1,051,087 | 60 |
| sentry__2 | 548,547 | 48,675 | 445,713 | 33 |

Values are medians per completed attempt and include compression usage.

### Every scored attempt

Counts in this table are not filtered by profile.

| PR | Repeat | Attempt | Candidates | Golden | TP | FP | FN | Precision | Recall | Note |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| cal_dot_com__10967 | 1 | 1 | 5 | 6 | 2 | 3 | 4 | 40.0% | 33.3% | - |
| cal_dot_com__10967 | 2 | 1 | 6 | 6 | 4 | 2 | 2 | 66.7% | 66.7% | - |
| cal_dot_com__10967 | 3 | 1 | 6 | 6 | 2 | 4 | 4 | 33.3% | 33.3% | - |
| discourse__8 | 1 | 1 | 5 | 6 | 4 | 3 | 2 | 80.0% | 66.7% | - |
| discourse__8 | 2 | 1 | 4 | 6 | 2 | 3 | 4 | 50.0% | 33.3% | - |
| discourse__8 | 3 | 1 | 5 | 6 | 3 | 3 | 3 | 60.0% | 50.0% | - |
| grafana__106778 | 1 | 1 | 2 | 2 | 2 | 0 | 0 | 100.0% | 100.0% | - |
| grafana__106778 | 2 | 1 | 2 | 2 | 2 | 0 | 0 | 100.0% | 100.0% | - |
| grafana__106778 | 3 | 1 | 3 | 2 | 2 | 1 | 0 | 66.7% | 100.0% | - |
| keycloak__37634 | 1 | 1 | 6 | 4 | 3 | 3 | 1 | 50.0% | 75.0% | - |
| keycloak__37634 | 2 | 1 | 4 | 4 | 2 | 2 | 2 | 50.0% | 50.0% | - |
| keycloak__37634 | 3 | 1 | 5 | 4 | 3 | 2 | 1 | 60.0% | 75.0% | - |
| sentry__2 | 1 | 1 | 5 | 4 | 4 | 2 | 0 | 80.0% | 100.0% | - |
| sentry__2 | 2 | 1 | 4 | 4 | 3 | 2 | 1 | 75.0% | 75.0% | - |
| sentry__2 | 3 | 1 | 4 | 4 | 3 | 2 | 1 | 75.0% | 75.0% | - |

Match text and judge reasoning stay in `score.json`.

</details>
