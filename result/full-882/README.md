# full-882

Run against the [Martian offline code review benchmark](https://github.com/withmartian/code-review-benchmark). The public offline board is [here](https://codereview.withmartian.com/?mode=offline).

|  |  |
| --- | --- |
| Profile | full |
| Model | openai / muse-spark-1.3-contributor |
| Started | 2026-12-08 08:40 |
| Code | aa0b2b4f7582 |
| Planned | 50 |
| Recorded | 50 |
| Completed | 50 |
| Median review | 4.9 min |
| Core F2 | 53.0% |
| Precision | 50.0% |
| Recall | 53.8% |
| Judge | muse-spark-1.3-contributor |

Median review uses completed attempts. Core score is the primary score, from the first scored attempt of each PR.

## By project

| Project | PRs | Completed | Median | Range | Core score |
| --- | --- | --- | --- | --- | --- |
| cal_dot_com | 10 | 10 | 5.3 min | 1.0 min to 7.8 min | 61.9% |
| discourse | 10 | 10 | 5.0 min | 1.8 min to 8.3 min | 55.6% |
| grafana | 10 | 10 | 3.5 min | 2.1 min to 9.0 min | 46.6% |
| keycloak | 10 | 10 | 5.0 min | 3.2 min to 12.5 min | 48.0% |
| sentry | 10 | 10 | 5.6 min | 1.1 min to 25.1 min | 47.9% |

Group median is the median of the PR medians.

## By size

| Size | PRs | Completed | Median | Range | Core score |
| --- | --- | --- | --- | --- | --- |
| S | 11 | 11 | 3.7 min | 1.0 min to 7.4 min | 40.9% |
| M | 25 | 25 | 4.9 min | 1.8 min to 9.2 min | 57.0% |
| L | 13 | 13 | 6.5 min | 1.1 min to 12.5 min | 53.1% |
| XL | 1 | 1 | 25.1 min | 25.1 min to 25.1 min | 45.5% |

S is up to 100 changed lines. M is up to 500. L is up to 2000. XL is above that. BZ is no text change.

## Where to look

### Slowest

| PR | Project | Size | Median |
| --- | --- | --- | --- |
| sentry__5 | sentry | XL | 25.1 min |
| keycloak__36880 | keycloak | L | 12.5 min |
| keycloak__33832 | keycloak | L | 9.3 min |
| keycloak__32918 | keycloak | M | 9.2 min |
| grafana__106778 | grafana | L | 9.0 min |

### Lowest core score

| PR | Project | Size | Core score | TP | FP | FN |
| --- | --- | --- | --- | --- | --- | --- |
| cal_dot_com__22345 | cal_dot_com | M | 0.0% | 0 | 0 | 1 |
| discourse__5 | discourse | S | 0.0% | 0 | 0 | 3 |
| discourse__9 | discourse | S | 0.0% | 0 | 1 | 2 |
| grafana__103633 | grafana | M | 0.0% | 0 | 0 | 3 |
| grafana__107534 | grafana | S | 0.0% | 0 | 1 | 1 |

## Score

Primary uses the first scored attempt of each PR. Pooled uses every scored attempt. A profile counts only golden comments in that profile. False positives stay in every profile.

Strict counts bug, security, concurrency, data and api comments. Core adds performance, test gap and documentation defects. All also adds style and speculative comments.

### Primary

| Profile | Precision | Recall | F1 | F2 | TP | FP | FN | Attempts |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| strict | 48.5% | 57.6% | 52.6% | 55.5% | 80 | 85 | 59 | 50 |
| core | 50.0% | 53.8% | 51.8% | 53.0% | 85 | 85 | 73 | 50 |
| all | 51.1% | 51.4% | 51.3% | 51.4% | 89 | 85 | 84 | 50 |

Pooled matches primary.

## PR

Score columns use the primary core profile.

| PR | Project | Size | Lines | Files | Outcome | Median | Core score | TP | FP | FN |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| cal_dot_com__10600 | cal_dot_com | M | 316 | 16 | Completed 1 | 7.2 min | 23.8% | 1 | 4 | 3 |
| cal_dot_com__10967 | cal_dot_com | L | 584 | 22 | Completed 1 | 5.7 min | 53.6% | 3 | 5 | 2 |
| cal_dot_com__11059 | cal_dot_com | M | 494 | 40 | Completed 1 | 4.9 min | 76.1% | 7 | 3 | 2 |
| cal_dot_com__14740 | cal_dot_com | L | 555 | 15 | Completed 1 | 6.5 min | 53.6% | 3 | 1 | 3 |
| cal_dot_com__14943 | cal_dot_com | S | 44 | 3 | Completed 1 | 1.0 min | 100.0% | 2 | 0 | 0 |
| cal_dot_com__22345 | cal_dot_com | M | 345 | 2 | Completed 1 | 2.8 min | 0.0% | 0 | 0 | 1 |
| cal_dot_com__22532 | cal_dot_com | M | 410 | 17 | Completed 1 | 7.8 min | 71.4% | 3 | 2 | 1 |
| cal_dot_com__7232 | cal_dot_com | M | 444 | 10 | Completed 1 | 6.2 min | 62.5% | 2 | 2 | 1 |
| cal_dot_com__8087 | cal_dot_com | M | 189 | 12 | Completed 1 | 4.0 min | 83.3% | 1 | 1 | 0 |
| cal_dot_com__8330 | cal_dot_com | M | 121 | 4 | Completed 1 | 3.6 min | 71.4% | 2 | 4 | 0 |
| discourse__1 | discourse | S | 32 | 3 | Completed 1 | 2.9 min | 52.6% | 2 | 1 | 2 |
| discourse__10 | discourse | L | 576 | 36 | Completed 1 | 4.8 min | 64.1% | 5 | 6 | 2 |
| discourse__2 | discourse | M | 225 | 18 | Completed 1 | 8.3 min | 62.5% | 1 | 3 | 0 |
| discourse__3 | discourse | M | 178 | 10 | Completed 1 | 5.2 min | 55.6% | 2 | 4 | 1 |
| discourse__4 | discourse | L | 666 | 28 | Completed 1 | 6.5 min | 38.5% | 3 | 4 | 5 |
| discourse__5 | discourse | S | 67 | 5 | Completed 1 | 3.7 min | 0.0% | 0 | 0 | 3 |
| discourse__6 | discourse | S | 56 | 5 | Completed 1 | 2.3 min | 83.3% | 1 | 1 | 0 |
| discourse__7 | discourse | M | 230 | 32 | Completed 1 | 1.8 min | 93.8% | 3 | 1 | 0 |
| discourse__8 | discourse | L | 672 | 16 | Completed 1 | 8.0 min | 78.1% | 5 | 3 | 1 |
| discourse__9 | discourse | S | 46 | 7 | Completed 1 | 7.4 min | 0.0% | 0 | 1 | 2 |
| grafana__103633 | grafana | M | 273 | 4 | Completed 1 | 2.5 min | 0.0% | 0 | 0 | 3 |
| grafana__106778 | grafana | L | 960 | 14 | Completed 1 | 9.0 min | 90.9% | 2 | 1 | 0 |
| grafana__107534 | grafana | S | 63 | 4 | Completed 1 | 7.4 min | 0.0% | 0 | 1 | 1 |
| grafana__76186 | grafana | M | 215 | 8 | Completed 1 | 2.6 min | 0.0% | 0 | 0 | 3 |
| grafana__79265 | grafana | M | 142 | 11 | Completed 1 | 4.9 min | 43.5% | 2 | 1 | 3 |
| grafana__80329 | grafana | M | 261 | 3 | Completed 1 | 4.6 min | 100.0% | 2 | 0 | 0 |
| grafana__90045 | grafana | L | 655 | 5 | Completed 1 | 2.5 min | 93.8% | 3 | 1 | 0 |
| grafana__90939 | grafana | S | 16 | 1 | Completed 1 | 2.1 min | 50.0% | 1 | 1 | 1 |
| grafana__94942 | grafana | S | 81 | 7 | Completed 1 | 2.5 min | 55.6% | 1 | 0 | 1 |
| grafana__97529 | grafana | S | 82 | 5 | Completed 1 | 4.4 min | 0.0% | 0 | 2 | 2 |
| keycloak__1 | keycloak | M | 431 | 9 | Completed 1 | 3.2 min | 100.0% | 1 | 0 | 0 |
| keycloak__32918 | keycloak | M | 271 | 4 | Completed 1 | 9.2 min | 0.0% | 0 | 0 | 2 |
| keycloak__33832 | keycloak | L | 682 | 12 | Completed 1 | 9.3 min | 0.0% | 0 | 0 | 3 |
| keycloak__36880 | keycloak | L | 1004 | 10 | Completed 1 | 12.5 min | 26.3% | 1 | 2 | 3 |
| keycloak__36882 | keycloak | S | 88 | 11 | Completed 1 | 4.3 min | 0.0% | 0 | 1 | 2 |
| keycloak__37038 | keycloak | L | 957 | 19 | Completed 1 | 5.0 min | 100.0% | 2 | 0 | 0 |
| keycloak__37429 | keycloak | M | 448 | 48 | Completed 1 | 8.3 min | 52.6% | 2 | 5 | 1 |
| keycloak__37634 | keycloak | L | 748 | 28 | Completed 1 | 5.1 min | 47.6% | 2 | 3 | 2 |
| keycloak__38446 | keycloak | M | 287 | 8 | Completed 1 | 4.1 min | 90.9% | 2 | 1 | 0 |
| keycloak__40940 | keycloak | S | 62 | 4 | Completed 1 | 4.1 min | 90.9% | 2 | 1 | 0 |
| sentry__1 | sentry | M | 138 | 3 | Completed 1 | 2.6 min | 55.6% | 2 | 0 | 2 |
| sentry__2 | sentry | M | 212 | 9 | Completed 1 | 6.0 min | 90.9% | 4 | 2 | 0 |
| sentry__3 | sentry | M | 486 | 8 | Completed 1 | 6.0 min | 58.8% | 2 | 3 | 1 |
| sentry__5 | sentry | XL | 3293 | 106 | Completed 1 | 25.1 min | 45.5% | 3 | 6 | 3 |
| sentry__67876 | sentry | M | 297 | 3 | Completed 1 | 3.2 min | 35.7% | 1 | 1 | 2 |
| sentry__77754 | sentry | M | 227 | 7 | Completed 1 | 4.3 min | 55.6% | 1 | 0 | 1 |
| sentry__80168 | sentry | M | 400 | 4 | Completed 1 | 5.3 min | 35.7% | 1 | 1 | 2 |
| sentry__80528 | sentry | L | 553 | 4 | Completed 1 | 1.1 min | 0.0% | 0 | 0 | 2 |
| sentry__93824 | sentry | M | 249 | 6 | Completed 1 | 7.5 min | 45.5% | 2 | 0 | 3 |
| sentry__95633 | sentry | L | 1282 | 7 | Completed 1 | 7.4 min | 0.0% | 0 | 6 | 1 |

<details>
<summary>Phase timing, token usage, and every scored attempt</summary>

### Phase timing

| PR | Setup | Plan | Parallel review | Writing | Finalize |
| --- | --- | --- | --- | --- | --- |
| cal_dot_com__10600 | 2.2 s | 56.4 s | 5.6 min | 42.3 s | 1 ms |
| cal_dot_com__10967 | 3.5 s | 1.6 min | 3.1 min | 54.4 s | 1 ms |
| cal_dot_com__11059 | 1.7 s | 1.8 min | 2.3 min | 45.9 s | 1 ms |
| cal_dot_com__14740 | 3.0 s | 48.6 s | 5.1 min | 34.7 s | 1 ms |
| cal_dot_com__14943 | 822 ms | 10.8 s | 32.1 s | 16.3 s | 0 ms |
| cal_dot_com__22345 | 1.3 s | 31.1 s | 2.1 min | 7.3 s | 1 ms |
| cal_dot_com__22532 | 2.5 s | 1.5 min | 5.5 min | 46.8 s | 1 ms |
| cal_dot_com__7232 | 1.5 s | 1.2 min | 4.5 min | 35.0 s | 1 ms |
| cal_dot_com__8087 | 2.3 s | 28.6 s | 2.8 min | 39.9 s | 1 ms |
| cal_dot_com__8330 | 1.1 s | 37.5 s | 2.6 min | 25.1 s | 0 ms |
| discourse__1 | 3.5 s | 38.6 s | 1.9 min | 18.1 s | 1 ms |
| discourse__10 | 2.4 s | 1.1 min | 3.3 min | 20.3 s | 1 ms |
| discourse__2 | 1.6 s | 2.2 min | 5.6 min | 29.5 s | 1 ms |
| discourse__3 | 1.9 s | 22.2 s | 4.3 min | 30.9 s | 1 ms |
| discourse__4 | 5.9 s | 1.5 min | 3.9 min | 1.0 min | 1 ms |
| discourse__5 | 558 ms | 9.2 s | 3.4 min | 7.4 s | 1 ms |
| discourse__6 | 864 ms | 15.9 s | 1.8 min | 14.7 s | 1 ms |
| discourse__7 | 188 ms | 38.4 s | 44.5 s | 27.4 s | 0 ms |
| discourse__8 | 2.2 s | 51.5 s | 6.2 min | 56.8 s | 1 ms |
| discourse__9 | 1.4 s | 21.2 s | 6.7 min | 17.9 s | 1 ms |
| grafana__103633 | 3.0 s | 22.9 s | 1.9 min | 10.7 s | 1 ms |
| grafana__106778 | 5.6 s | 53.9 s | 7.3 min | 38.2 s | 1 ms |
| grafana__107534 | 1.8 s | 27.4 s | 6.6 min | 17.4 s | 1 ms |
| grafana__76186 | 5.6 s | 35.4 s | 1.8 min | 8.0 s | 1 ms |
| grafana__79265 | 3.3 s | 38.1 s | 3.7 min | 31.8 s | 1 ms |
| grafana__80329 | 2.0 s | 48.9 s | 3.2 min | 34.6 s | 1 ms |
| grafana__90045 | 3.9 s | 29.3 s | 1.7 min | 18.2 s | 1 ms |
| grafana__90939 | 687 ms | 13.7 s | 1.7 min | 12.7 s | 1 ms |
| grafana__94942 | 2.4 s | 40.6 s | 1.4 min | 22.9 s | 1 ms |
| grafana__97529 | 5.0 s | 47.9 s | 3.0 min | 32.4 s | 1 ms |
| keycloak__1 | 2.9 s | 18.9 s | 2.4 min | 22.2 s | 1 ms |
| keycloak__32918 | 1.4 s | 23.7 s | 8.6 min | 8.3 s | 1 ms |
| keycloak__33832 | 7.0 s | 27.9 s | 8.3 min | 24.8 s | 2 ms |
| keycloak__36880 | 7.3 s | 42.5 s | 11.4 min | 19.0 s | 0 ms |
| keycloak__36882 | 899 ms | 39.8 s | 3.3 min | 22.2 s | 1 ms |
| keycloak__37038 | 8.6 s | 28.2 s | 4.0 min | 20.4 s | 1 ms |
| keycloak__37429 | 2.1 s | 1.2 min | 5.9 min | 1.2 min | 1 ms |
| keycloak__37634 | 7.7 s | 52.3 s | 3.6 min | 25.6 s | 1 ms |
| keycloak__38446 | 8.2 s | 16.1 s | 3.3 min | 22.9 s | 1 ms |
| keycloak__40940 | 1.9 s | 28.6 s | 3.2 min | 21.1 s | 1 ms |
| sentry__1 | 2.0 s | 30.2 s | 1.7 min | 19.1 s | 2 ms |
| sentry__2 | 3.1 s | 22.4 s | 5.0 min | 36.2 s | 1 ms |
| sentry__3 | 2.9 s | 56.3 s | 4.3 min | 44.1 s | 1 ms |
| sentry__5 | 7.7 s | 11.5 min | 11.4 min | 2.2 min | 1 ms |
| sentry__67876 | 2.7 s | 23.8 s | 2.3 min | 28.4 s | 1 ms |
| sentry__77754 | 5.4 s | 41.9 s | 3.2 min | 20.7 s | 1 ms |
| sentry__80168 | 6.9 s | 51.1 s | 3.9 min | 27.5 s | 1 ms |
| sentry__80528 | 2.2 s | 17.3 s | 41.1 s | 4.4 s | 0 ms |
| sentry__93824 | 3.1 s | 29.8 s | 6.6 min | 16.9 s | 1 ms |
| sentry__95633 | 6.9 s | 37.1 s | 5.8 min | 49.1 s | 1 ms |

Preparation is outside review timing. Parallel review is wall time across the sub agent group.

### Token usage

| PR | Input token | Output token | Cached input | Successful request |
| --- | --- | --- | --- | --- |
| cal_dot_com__10600 | 3,320,507 | 79,577 | 2,761,226 | 44 |
| cal_dot_com__10967 | 1,959,272 | 92,768 | 1,686,367 | 80 |
| cal_dot_com__11059 | 802,865 | 70,864 | 619,982 | 46 |
| cal_dot_com__14740 | 936,618 | 82,187 | 787,391 | 48 |
| cal_dot_com__14943 | 95,945 | 8,696 | 68,797 | 13 |
| cal_dot_com__22345 | 225,536 | 14,482 | 140,334 | 15 |
| cal_dot_com__22532 | 1,816,059 | 91,604 | 1,417,604 | 68 |
| cal_dot_com__7232 | 742,178 | 61,380 | 567,788 | 44 |
| cal_dot_com__8087 | 582,243 | 49,324 | 469,461 | 39 |
| cal_dot_com__8330 | 292,154 | 23,658 | 172,786 | 19 |
| discourse__1 | 207,649 | 18,631 | 152,065 | 17 |
| discourse__10 | 759,812 | 68,890 | 627,737 | 41 |
| discourse__2 | 1,599,397 | 66,005 | 1,311,559 | 56 |
| discourse__3 | 3,334,583 | 42,612 | 2,826,867 | 36 |
| discourse__4 | 1,643,439 | 92,978 | 1,105,254 | 73 |
| discourse__5 | 543,516 | 23,499 | 476,628 | 20 |
| discourse__6 | 151,595 | 15,896 | 110,623 | 15 |
| discourse__7 | 424,121 | 30,734 | 322,577 | 33 |
| discourse__8 | 2,248,061 | 86,466 | 1,862,012 | 61 |
| discourse__9 | 311,361 | 47,953 | 266,505 | 25 |
| grafana__103633 | 194,437 | 15,463 | 129,469 | 13 |
| grafana__106778 | 1,799,785 | 99,962 | 1,428,197 | 53 |
| grafana__107534 | 845,826 | 44,586 | 770,336 | 33 |
| grafana__76186 | 645,160 | 22,788 | 557,321 | 25 |
| grafana__79265 | 405,812 | 38,205 | 308,459 | 28 |
| grafana__80329 | 412,793 | 36,610 | 284,079 | 31 |
| grafana__90045 | 449,739 | 26,618 | 302,202 | 26 |
| grafana__90939 | 134,134 | 11,766 | 87,839 | 16 |
| grafana__94942 | 394,404 | 22,337 | 311,900 | 28 |
| grafana__97529 | 453,449 | 31,384 | 327,772 | 28 |
| keycloak__1 | 390,678 | 30,402 | 293,671 | 23 |
| keycloak__32918 | 888,374 | 80,675 | 753,741 | 29 |
| keycloak__33832 | 818,118 | 64,208 | 657,952 | 34 |
| keycloak__36880 | 2,417,169 | 104,352 | 2,140,615 | 57 |
| keycloak__36882 | 1,066,962 | 51,145 | 839,751 | 55 |
| keycloak__37038 | 845,735 | 60,813 | 693,687 | 39 |
| keycloak__37429 | 1,916,784 | 118,128 | 1,712,027 | 76 |
| keycloak__37634 | 1,156,078 | 69,129 | 978,081 | 50 |
| keycloak__38446 | 699,583 | 45,159 | 573,088 | 32 |
| keycloak__40940 | 393,396 | 25,774 | 307,962 | 26 |
| sentry__1 | 223,299 | 16,996 | 154,738 | 18 |
| sentry__2 | 523,972 | 53,244 | 404,030 | 31 |
| sentry__3 | 1,099,264 | 81,340 | 891,004 | 60 |
| sentry__5 | 12,066,608 | 473,227 | 9,588,261 | 377 |
| sentry__67876 | 322,094 | 17,255 | 242,260 | 20 |
| sentry__77754 | 516,997 | 39,255 | 391,757 | 29 |
| sentry__80168 | 619,633 | 43,233 | 540,900 | 36 |
| sentry__80528 | 152,722 | 9,530 | 107,468 | 12 |
| sentry__93824 | 375,979 | 41,747 | 299,333 | 21 |
| sentry__95633 | 631,703 | 55,917 | 518,018 | 34 |

Values are medians per completed attempt and include compression usage.

### Every scored attempt

Counts in this table are not filtered by profile.

| PR | Repeat | Attempt | Candidates | Golden | TP | FP | FN | Precision | Recall | Note |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| cal_dot_com__10600 | 1 | 1 | 5 | 5 | 1 | 4 | 4 | 20.0% | 20.0% | - |
| cal_dot_com__10967 | 1 | 1 | 8 | 6 | 3 | 5 | 3 | 37.5% | 50.0% | - |
| cal_dot_com__11059 | 1 | 1 | 9 | 9 | 7 | 3 | 2 | 77.8% | 77.8% | - |
| cal_dot_com__14740 | 1 | 1 | 4 | 6 | 3 | 1 | 3 | 75.0% | 50.0% | - |
| cal_dot_com__14943 | 1 | 1 | 2 | 2 | 2 | 0 | 0 | 100.0% | 100.0% | - |
| cal_dot_com__22345 | 1 | 1 | 0 | 2 | 0 | 0 | 2 | 0.0% | 0.0% | - |
| cal_dot_com__22532 | 1 | 1 | 5 | 4 | 3 | 2 | 1 | 60.0% | 75.0% | - |
| cal_dot_com__7232 | 1 | 1 | 5 | 3 | 2 | 2 | 1 | 40.0% | 66.7% | - |
| cal_dot_com__8087 | 1 | 1 | 2 | 2 | 1 | 1 | 1 | 50.0% | 50.0% | - |
| cal_dot_com__8330 | 1 | 1 | 6 | 2 | 2 | 4 | 0 | 33.3% | 100.0% | - |
| discourse__1 | 1 | 1 | 3 | 4 | 2 | 1 | 2 | 66.7% | 50.0% | - |
| discourse__10 | 1 | 1 | 11 | 7 | 5 | 6 | 2 | 45.5% | 71.4% | - |
| discourse__2 | 1 | 1 | 4 | 2 | 1 | 3 | 1 | 25.0% | 50.0% | - |
| discourse__3 | 1 | 1 | 7 | 3 | 2 | 4 | 1 | 28.6% | 66.7% | - |
| discourse__4 | 1 | 1 | 6 | 8 | 3 | 4 | 5 | 50.0% | 37.5% | - |
| discourse__5 | 1 | 1 | 0 | 3 | 0 | 0 | 3 | 0.0% | 0.0% | - |
| discourse__6 | 1 | 1 | 2 | 1 | 1 | 1 | 0 | 50.0% | 100.0% | - |
| discourse__7 | 1 | 1 | 4 | 5 | 5 | 1 | 0 | 125.0% | 100.0% | - |
| discourse__8 | 1 | 1 | 7 | 6 | 5 | 3 | 1 | 71.4% | 83.3% | - |
| discourse__9 | 1 | 1 | 1 | 2 | 0 | 1 | 2 | 0.0% | 0.0% | - |
| grafana__103633 | 1 | 1 | 0 | 3 | 0 | 0 | 3 | 0.0% | 0.0% | - |
| grafana__106778 | 1 | 1 | 3 | 2 | 2 | 1 | 0 | 66.7% | 100.0% | - |
| grafana__107534 | 1 | 1 | 1 | 1 | 0 | 1 | 1 | 0.0% | 0.0% | - |
| grafana__76186 | 1 | 1 | 0 | 3 | 0 | 0 | 3 | 0.0% | 0.0% | - |
| grafana__79265 | 1 | 1 | 3 | 5 | 2 | 1 | 3 | 66.7% | 40.0% | - |
| grafana__80329 | 1 | 1 | 2 | 2 | 2 | 0 | 0 | 100.0% | 100.0% | - |
| grafana__90045 | 1 | 1 | 4 | 3 | 3 | 1 | 0 | 75.0% | 100.0% | - |
| grafana__90939 | 1 | 1 | 2 | 2 | 1 | 1 | 1 | 50.0% | 50.0% | - |
| grafana__94942 | 1 | 1 | 1 | 2 | 1 | 0 | 1 | 100.0% | 50.0% | - |
| grafana__97529 | 1 | 1 | 2 | 2 | 0 | 2 | 2 | 0.0% | 0.0% | - |
| keycloak__1 | 1 | 1 | 2 | 2 | 2 | 0 | 0 | 100.0% | 100.0% | - |
| keycloak__32918 | 1 | 1 | 0 | 2 | 0 | 0 | 2 | 0.0% | 0.0% | - |
| keycloak__33832 | 1 | 1 | 1 | 4 | 1 | 0 | 3 | 100.0% | 25.0% | - |
| keycloak__36880 | 1 | 1 | 3 | 5 | 1 | 2 | 4 | 33.3% | 20.0% | - |
| keycloak__36882 | 1 | 1 | 1 | 2 | 0 | 1 | 2 | 0.0% | 0.0% | - |
| keycloak__37038 | 1 | 1 | 2 | 2 | 2 | 0 | 0 | 100.0% | 100.0% | - |
| keycloak__37429 | 1 | 1 | 8 | 5 | 2 | 5 | 3 | 25.0% | 40.0% | - |
| keycloak__37634 | 1 | 1 | 5 | 4 | 2 | 3 | 2 | 40.0% | 50.0% | - |
| keycloak__38446 | 1 | 1 | 3 | 2 | 2 | 1 | 0 | 66.7% | 100.0% | - |
| keycloak__40940 | 1 | 1 | 3 | 2 | 2 | 1 | 0 | 66.7% | 100.0% | - |
| sentry__1 | 1 | 1 | 2 | 4 | 2 | 0 | 2 | 100.0% | 50.0% | - |
| sentry__2 | 1 | 1 | 5 | 4 | 4 | 2 | 0 | 80.0% | 100.0% | - |
| sentry__3 | 1 | 1 | 5 | 3 | 2 | 3 | 1 | 40.0% | 66.7% | - |
| sentry__5 | 1 | 1 | 9 | 6 | 3 | 6 | 3 | 33.3% | 50.0% | - |
| sentry__67876 | 1 | 1 | 2 | 3 | 1 | 1 | 2 | 50.0% | 33.3% | - |
| sentry__77754 | 1 | 1 | 1 | 4 | 1 | 0 | 3 | 100.0% | 25.0% | - |
| sentry__80168 | 1 | 1 | 2 | 3 | 1 | 1 | 2 | 50.0% | 33.3% | - |
| sentry__80528 | 1 | 1 | 0 | 2 | 0 | 0 | 2 | 0.0% | 0.0% | - |
| sentry__93824 | 1 | 1 | 2 | 5 | 2 | 0 | 3 | 100.0% | 40.0% | - |
| sentry__95633 | 1 | 1 | 6 | 2 | 0 | 6 | 2 | 0.0% | 0.0% | - |

Match text and judge reasoning stay in `score.json`.

</details>
