# full-842

Run against the [Martian offline code review benchmark](https://github.com/withmartian/code-review-benchmark). The public offline board is [here](https://codereview.withmartian.com/?mode=offline).

|  |  |
| --- | --- |
| Profile | full |
| Model | openai / deepseek-v4.1-flash |
| Started | 2026-11-22 12:27 |
| Code | 9686b1cb1914 |
| Planned | 50 |
| Recorded | 50 |
| Completed | 49 |
| Median review | 63.4 min |
| Core F2 | 48.7% |
| Precision | 38.9% |
| Recall | 52.0% |
| Judge | muse-spark-1.3-contributor |

Median review uses completed attempts. Core score is the primary score, from the first scored attempt of each PR.

## By project

| Project | PRs | Completed | Median | Range | Core score |
| --- | --- | --- | --- | --- | --- |
| cal_dot_com | 10 | 10 | 67.7 min | 11.8 min to 86.1 min | 52.5% |
| discourse | 10 | 10 | 78.8 min | 21.3 min to 107.8 min | 46.7% |
| grafana | 10 | 10 | 50.0 min | 3.7 min to 107.7 min | 51.2% |
| keycloak | 10 | 10 | 69.5 min | 22.5 min to 88.2 min | 40.7% |
| sentry | 10 | 9 | 50.7 min | 32.8 min to 138.9 min | 51.9% |

Group median is the median of the PR medians.

## By size

| Size | PRs | Completed | Median | Range | Core score |
| --- | --- | --- | --- | --- | --- |
| S | 11 | 11 | 46.5 min | 3.7 min to 107.7 min | 45.8% |
| M | 25 | 25 | 60.7 min | 35.4 min to 91.6 min | 51.1% |
| L | 13 | 13 | 72.4 min | 32.8 min to 138.9 min | 46.6% |
| XL | 1 | 0 | - | - | - |

S is up to 100 changed lines. M is up to 500. L is up to 2000. XL is above that. BZ is no text change.

## Where to look

### Slowest

| PR | Project | Size | Median |
| --- | --- | --- | --- |
| sentry__95633 | sentry | L | 138.9 min |
| discourse__8 | discourse | L | 107.8 min |
| grafana__107534 | grafana | S | 107.7 min |
| discourse__9 | discourse | S | 105.1 min |
| discourse__10 | discourse | L | 94.5 min |

### Lowest core score

| PR | Project | Size | Core score | TP | FP | FN |
| --- | --- | --- | --- | --- | --- | --- |
| cal_dot_com__10600 | cal_dot_com | M | 0.0% | 0 | 6 | 4 |
| cal_dot_com__22345 | cal_dot_com | M | 0.0% | 0 | 1 | 1 |
| discourse__5 | discourse | S | 0.0% | 0 | 1 | 3 |
| discourse__9 | discourse | S | 0.0% | 0 | 2 | 2 |
| grafana__107534 | grafana | S | 0.0% | 0 | 2 | 1 |

## Score

Primary uses the first scored attempt of each PR. Pooled uses every scored attempt. A profile counts only golden comments in that profile. False positives stay in every profile.

Strict counts bug, security, concurrency, data and api comments. Core adds performance, test gap and documentation defects. All also adds style and speculative comments.

### Primary

| Profile | Precision | Recall | F1 | F2 | TP | FP | FN | Attempts |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| strict | 37.1% | 54.9% | 44.2% | 50.1% | 73 | 124 | 60 | 49 |
| core | 38.9% | 52.0% | 44.5% | 48.7% | 79 | 124 | 73 | 49 |
| all | 40.1% | 49.7% | 44.4% | 47.4% | 83 | 124 | 84 | 49 |

Pooled matches primary.

## PR

Score columns use the primary core profile.

| PR | Project | Size | Lines | Files | Outcome | Median | Core score | TP | FP | FN |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| cal_dot_com__10600 | cal_dot_com | M | 316 | 16 | Completed 1 | 58.5 min | 0.0% | 0 | 6 | 4 |
| cal_dot_com__10967 | cal_dot_com | L | 584 | 22 | Completed 1 | 69.0 min | 71.4% | 4 | 4 | 1 |
| cal_dot_com__11059 | cal_dot_com | M | 494 | 40 | Completed 1 | 70.9 min | 76.1% | 7 | 3 | 2 |
| cal_dot_com__14740 | cal_dot_com | L | 555 | 15 | Completed 1 | 40.4 min | 51.7% | 3 | 2 | 3 |
| cal_dot_com__14943 | cal_dot_com | S | 44 | 3 | Completed 1 | 11.8 min | 50.0% | 1 | 1 | 1 |
| cal_dot_com__22345 | cal_dot_com | M | 345 | 2 | Completed 1 | 51.4 min | 0.0% | 0 | 1 | 1 |
| cal_dot_com__22532 | cal_dot_com | M | 410 | 17 | Completed 1 | 83.5 min | 45.5% | 2 | 4 | 2 |
| cal_dot_com__7232 | cal_dot_com | M | 444 | 10 | Completed 1 | 66.3 min | 27.8% | 1 | 5 | 2 |
| cal_dot_com__8087 | cal_dot_com | M | 189 | 12 | Completed 1 | 86.1 min | 62.5% | 1 | 3 | 0 |
| cal_dot_com__8330 | cal_dot_com | M | 121 | 4 | Completed 1 | 77.8 min | 83.3% | 2 | 2 | 0 |
| discourse__1 | discourse | S | 32 | 3 | Completed 1 | 54.1 min | 65.2% | 3 | 4 | 1 |
| discourse__10 | discourse | L | 576 | 36 | Completed 1 | 94.5 min | 76.9% | 6 | 5 | 1 |
| discourse__2 | discourse | M | 225 | 18 | Completed 1 | 91.6 min | 50.0% | 1 | 5 | 0 |
| discourse__3 | discourse | M | 178 | 10 | Completed 1 | 39.0 min | 55.6% | 2 | 4 | 1 |
| discourse__4 | discourse | L | 666 | 28 | Completed 1 | 88.8 min | 34.9% | 3 | 8 | 5 |
| discourse__5 | discourse | S | 67 | 5 | Completed 1 | 21.3 min | 0.0% | 0 | 1 | 3 |
| discourse__6 | discourse | S | 56 | 5 | Completed 1 | 63.4 min | 71.4% | 1 | 2 | 0 |
| discourse__7 | discourse | M | 230 | 32 | Completed 1 | 68.9 min | 58.8% | 2 | 3 | 1 |
| discourse__8 | discourse | L | 672 | 16 | Completed 1 | 107.8 min | 29.4% | 2 | 8 | 4 |
| discourse__9 | discourse | S | 46 | 7 | Completed 1 | 105.1 min | 0.0% | 0 | 2 | 2 |
| grafana__103633 | grafana | M | 273 | 4 | Completed 1 | 52.6 min | 35.7% | 1 | 1 | 2 |
| grafana__106778 | grafana | L | 960 | 14 | Completed 1 | 84.8 min | 76.9% | 2 | 3 | 0 |
| grafana__107534 | grafana | S | 63 | 4 | Completed 1 | 107.7 min | 0.0% | 0 | 2 | 1 |
| grafana__76186 | grafana | M | 215 | 8 | Completed 1 | 47.5 min | 38.5% | 1 | 0 | 2 |
| grafana__79265 | grafana | M | 142 | 11 | Completed 1 | 57.9 min | 22.7% | 1 | 1 | 4 |
| grafana__80329 | grafana | M | 261 | 3 | Completed 1 | 36.5 min | 90.9% | 2 | 1 | 0 |
| grafana__90045 | grafana | L | 655 | 5 | Completed 1 | 34.7 min | 55.6% | 2 | 4 | 1 |
| grafana__90939 | grafana | S | 16 | 1 | Completed 1 | 3.7 min | 0.0% | 0 | 0 | 2 |
| grafana__94942 | grafana | S | 81 | 7 | Completed 1 | 33.6 min | 83.3% | 2 | 2 | 0 |
| grafana__97529 | grafana | S | 82 | 5 | Completed 1 | 54.1 min | 100.0% | 2 | 0 | 0 |
| keycloak__1 | keycloak | M | 431 | 9 | Completed 1 | 85.8 min | 83.3% | 1 | 1 | 0 |
| keycloak__32918 | keycloak | M | 271 | 4 | Completed 1 | 60.7 min | 41.7% | 1 | 3 | 1 |
| keycloak__33832 | keycloak | L | 682 | 12 | Completed 1 | 72.4 min | 33.3% | 1 | 2 | 2 |
| keycloak__36880 | keycloak | L | 1004 | 10 | Completed 1 | 66.5 min | 26.3% | 1 | 2 | 3 |
| keycloak__36882 | keycloak | S | 88 | 11 | Completed 1 | 46.5 min | 0.0% | 0 | 1 | 2 |
| keycloak__37038 | keycloak | L | 957 | 19 | Completed 1 | 67.3 min | 76.9% | 2 | 3 | 0 |
| keycloak__37429 | keycloak | M | 448 | 48 | Completed 1 | 71.7 min | 31.3% | 1 | 3 | 2 |
| keycloak__37634 | keycloak | L | 748 | 28 | Completed 1 | 88.2 min | 21.7% | 1 | 6 | 3 |
| keycloak__38446 | keycloak | M | 287 | 8 | Completed 1 | 83.8 min | 50.0% | 1 | 1 | 1 |
| keycloak__40940 | keycloak | S | 62 | 4 | Completed 1 | 22.5 min | 83.3% | 2 | 2 | 0 |
| sentry__1 | sentry | M | 138 | 3 | Completed 1 | 38.9 min | 75.0% | 3 | 1 | 1 |
| sentry__2 | sentry | M | 212 | 9 | Completed 1 | 42.8 min | 90.9% | 4 | 2 | 0 |
| sentry__3 | sentry | M | 486 | 8 | Completed 1 | 83.8 min | 33.3% | 1 | 2 | 2 |
| sentry__5 | sentry | XL | 3293 | 106 | Incomplete 1 | - | - | - | - | - |
| sentry__67876 | sentry | M | 297 | 3 | Completed 1 | 86.0 min | 62.5% | 2 | 2 | 1 |
| sentry__77754 | sentry | M | 227 | 7 | Completed 1 | 50.7 min | 55.6% | 1 | 0 | 1 |
| sentry__80168 | sentry | M | 400 | 4 | Completed 1 | 52.6 min | 35.7% | 1 | 1 | 2 |
| sentry__80528 | sentry | L | 553 | 4 | Completed 1 | 32.8 min | 0.0% | 0 | 0 | 2 |
| sentry__93824 | sentry | M | 249 | 6 | Completed 1 | 35.4 min | 43.5% | 2 | 1 | 3 |
| sentry__95633 | sentry | L | 1282 | 7 | Completed 1 | 138.9 min | 0.0% | 0 | 4 | 1 |

## Problem

| PR | Repeat | Attempt | Status | Elapsed | Reason |
| --- | --- | --- | --- | --- | --- |
| sentry__5 | 1 | 1 | Incomplete | 130.4 min | Changed file not covered |

<details>
<summary>Phase timing, token usage, and every scored attempt</summary>

### Phase timing

| PR | Setup | Plan | Parallel review | Writing | Finalize |
| --- | --- | --- | --- | --- | --- |
| cal_dot_com__10600 | 543 ms | 2.7 min | 42.8 min | 13.0 min | 1 ms |
| cal_dot_com__10967 | 506 ms | 6.8 min | 56.4 min | 5.7 min | 2 ms |
| cal_dot_com__11059 | 167 ms | 3.0 min | 57.0 min | 10.8 min | 1 ms |
| cal_dot_com__14740 | 375 ms | 3.5 min | 30.1 min | 6.9 min | 1 ms |
| cal_dot_com__14943 | 243 ms | 58.0 s | 8.9 min | 2.0 min | 1 ms |
| cal_dot_com__22345 | 100 ms | 1.8 min | 46.7 min | 2.9 min | 1 ms |
| cal_dot_com__22532 | 728 ms | 4.4 min | 60.7 min | 18.3 min | 1 ms |
| cal_dot_com__7232 | 473 ms | 2.4 min | 49.6 min | 14.4 min | 1 ms |
| cal_dot_com__8087 | 525 ms | 8.2 min | 69.2 min | 8.7 min | 1 ms |
| cal_dot_com__8330 | 105 ms | 1.9 min | 61.8 min | 14.0 min | 1 ms |
| discourse__1 | 345 ms | 56.7 s | 48.0 min | 5.1 min | 2 ms |
| discourse__10 | 502 ms | 4.6 min | 82.7 min | 7.2 min | 1 ms |
| discourse__2 | 275 ms | 3.9 min | 64.2 min | 23.5 min | 1 ms |
| discourse__3 | 317 ms | 1.6 min | 34.6 min | 2.8 min | 1 ms |
| discourse__4 | 187 ms | 2.6 min | 65.6 min | 20.6 min | 2 ms |
| discourse__5 | 293 ms | 1.3 min | 17.0 min | 3.1 min | 1 ms |
| discourse__6 | 497 ms | 40.9 s | 49.7 min | 13.0 min | 1 ms |
| discourse__7 | 433 ms | 7.3 min | 58.8 min | 2.8 min | 1 ms |
| discourse__8 | 507 ms | 3.0 min | 83.6 min | 21.3 min | 1 ms |
| discourse__9 | 256 ms | 2.7 min | 94.8 min | 7.6 min | 1 ms |
| grafana__103633 | 662 ms | 1.5 min | 38.3 min | 12.8 min | 1 ms |
| grafana__106778 | 318 ms | 6.3 min | 63.1 min | 15.4 min | 1 ms |
| grafana__107534 | 908 ms | 2.1 min | 93.6 min | 12.0 min | 1 ms |
| grafana__76186 | 1.1 s | 2.1 min | 39.5 min | 5.9 min | 1 ms |
| grafana__79265 | 640 ms | 2.8 min | 48.4 min | 6.6 min | 1 ms |
| grafana__80329 | 321 ms | 1.0 min | 33.0 min | 2.5 min | 1 ms |
| grafana__90045 | 453 ms | 1.4 min | 25.9 min | 7.4 min | 2 ms |
| grafana__90939 | 421 ms | 35.5 s | 2.5 min | 36.6 s | 0 ms |
| grafana__94942 | 316 ms | 1.5 min | 29.7 min | 2.5 min | 1 ms |
| grafana__97529 | 1.0 s | 2.0 min | 49.7 min | 2.5 min | 1 ms |
| keycloak__1 | 345 ms | 2.0 min | 63.5 min | 20.3 min | 1 ms |
| keycloak__32918 | 282 ms | 1.3 min | 53.0 min | 6.5 min | 1 ms |
| keycloak__33832 | 570 ms | 2.8 min | 63.2 min | 6.5 min | 1 ms |
| keycloak__36880 | 695 ms | 3.1 min | 49.6 min | 13.8 min | 1 ms |
| keycloak__36882 | 662 ms | 2.9 min | 39.3 min | 4.3 min | 1 ms |
| keycloak__37038 | 173 ms | 4.8 min | 52.7 min | 9.8 min | 1 ms |
| keycloak__37429 | 166 ms | 4.5 min | 59.5 min | 7.7 min | 1 ms |
| keycloak__37634 | 583 ms | 5.0 min | 75.3 min | 7.9 min | 1 ms |
| keycloak__38446 | 270 ms | 1.5 min | 68.8 min | 13.4 min | 1 ms |
| keycloak__40940 | 347 ms | 2.2 min | 18.0 min | 2.3 min | 1 ms |
| sentry__1 | 243 ms | 1.9 min | 30.1 min | 6.9 min | 1 ms |
| sentry__2 | 435 ms | 2.0 min | 33.6 min | 7.2 min | 2 ms |
| sentry__3 | 176 ms | 2.6 min | 62.0 min | 19.2 min | 1 ms |
| sentry__5 | - | - | - | - | - |
| sentry__67876 | 682 ms | 3.9 min | 66.2 min | 16.0 min | 1 ms |
| sentry__77754 | 384 ms | 2.6 min | 39.2 min | 9.0 min | 1 ms |
| sentry__80168 | 389 ms | 3.2 min | 45.0 min | 4.5 min | 1 ms |
| sentry__80528 | 449 ms | 1.5 min | 28.9 min | 2.4 min | 1 ms |
| sentry__93824 | 569 ms | 1.8 min | 27.7 min | 5.9 min | 1 ms |
| sentry__95633 | 520 ms | 1.3 min | 126.2 min | 11.4 min | 1 ms |

Preparation is outside review timing. Parallel review is wall time across the sub agent group.

### Token usage

| PR | Input token | Output token | Cached input | Successful request |
| --- | --- | --- | --- | --- |
| cal_dot_com__10600 | 6,280,837 | 887,576 | 5,949,056 | 212 |
| cal_dot_com__10967 | 15,909,512 | 1,410,642 | 15,403,520 | 426 |
| cal_dot_com__11059 | 9,705,566 | 1,094,429 | 9,316,480 | 320 |
| cal_dot_com__14740 | 6,771,077 | 569,877 | 6,438,400 | 211 |
| cal_dot_com__14943 | 1,191,094 | 115,721 | 1,090,176 | 67 |
| cal_dot_com__22345 | 3,206,487 | 536,873 | 3,049,216 | 113 |
| cal_dot_com__22532 | 15,329,033 | 1,179,603 | 14,363,008 | 390 |
| cal_dot_com__7232 | 5,328,217 | 958,585 | 5,052,160 | 200 |
| cal_dot_com__8087 | 12,739,112 | 1,353,664 | 12,351,232 | 408 |
| cal_dot_com__8330 | 3,087,291 | 720,678 | 2,931,968 | 118 |
| discourse__1 | 2,529,765 | 356,700 | 2,392,960 | 103 |
| discourse__10 | 9,660,469 | 1,374,109 | 9,224,192 | 321 |
| discourse__2 | 8,812,263 | 1,003,836 | 8,476,032 | 241 |
| discourse__3 | 4,859,186 | 614,120 | 4,644,224 | 174 |
| discourse__4 | 8,076,637 | 1,544,413 | 7,683,328 | 271 |
| discourse__5 | 2,386,204 | 440,864 | 2,226,688 | 129 |
| discourse__6 | 3,900,463 | 464,635 | 3,702,016 | 130 |
| discourse__7 | 9,112,674 | 1,764,449 | 8,611,584 | 467 |
| discourse__8 | 7,901,920 | 1,300,594 | 7,612,160 | 207 |
| discourse__9 | 4,013,407 | 1,063,976 | 3,829,504 | 139 |
| grafana__103633 | 2,562,280 | 379,308 | 2,407,936 | 99 |
| grafana__106778 | 14,799,968 | 1,065,433 | 14,350,976 | 259 |
| grafana__107534 | 8,766,343 | 1,045,883 | 8,502,272 | 210 |
| grafana__76186 | 6,527,021 | 630,042 | 6,262,784 | 191 |
| grafana__79265 | 8,124,081 | 707,160 | 7,827,840 | 225 |
| grafana__80329 | 2,213,149 | 308,065 | 2,092,928 | 92 |
| grafana__90045 | 6,303,422 | 370,297 | 6,033,536 | 141 |
| grafana__90939 | 270,183 | 17,905 | 219,520 | 24 |
| grafana__94942 | 3,279,297 | 222,729 | 3,103,744 | 111 |
| grafana__97529 | 6,187,256 | 584,702 | 5,934,720 | 165 |
| keycloak__1 | 9,080,371 | 891,834 | 8,748,032 | 213 |
| keycloak__32918 | 6,057,205 | 658,825 | 5,819,392 | 142 |
| keycloak__33832 | 7,028,523 | 801,018 | 6,755,712 | 204 |
| keycloak__36880 | 23,331,714 | 1,476,400 | 22,697,344 | 418 |
| keycloak__36882 | 11,765,426 | 626,719 | 11,394,688 | 247 |
| keycloak__37038 | 23,941,832 | 1,783,912 | 23,289,600 | 420 |
| keycloak__37429 | 8,014,276 | 950,400 | 7,619,840 | 243 |
| keycloak__37634 | 12,187,207 | 1,050,716 | 11,765,376 | 243 |
| keycloak__38446 | 9,935,720 | 780,593 | 9,632,768 | 204 |
| keycloak__40940 | 3,896,920 | 293,803 | 3,703,168 | 159 |
| sentry__1 | 3,857,342 | 339,085 | 3,675,392 | 133 |
| sentry__2 | 5,560,746 | 733,929 | 5,272,960 | 190 |
| sentry__3 | 13,255,780 | 813,095 | 12,850,816 | 269 |
| sentry__5 | - | - | - | - |
| sentry__67876 | 11,835,922 | 862,466 | 11,477,504 | 255 |
| sentry__77754 | 6,031,335 | 576,731 | 5,782,912 | 188 |
| sentry__80168 | 6,564,604 | 575,147 | 6,306,688 | 191 |
| sentry__80528 | 3,090,191 | 277,046 | 2,938,624 | 114 |
| sentry__93824 | 1,765,731 | 269,913 | 1,632,256 | 76 |
| sentry__95633 | 10,977,641 | 1,821,594 | 10,652,672 | 224 |

Values are medians per completed attempt and include compression usage.

### Every scored attempt

Counts in this table are not filtered by profile.

| PR | Repeat | Attempt | Candidates | Golden | TP | FP | FN | Precision | Recall | Note |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| cal_dot_com__10600 | 1 | 1 | 6 | 5 | 0 | 6 | 5 | 0.0% | 0.0% | - |
| cal_dot_com__10967 | 1 | 2 | 8 | 6 | 4 | 4 | 2 | 50.0% | 66.7% | - |
| cal_dot_com__11059 | 1 | 2 | 9 | 9 | 7 | 3 | 2 | 77.8% | 77.8% | - |
| cal_dot_com__14740 | 1 | 1 | 5 | 6 | 3 | 2 | 3 | 60.0% | 50.0% | - |
| cal_dot_com__14943 | 1 | 2 | 2 | 2 | 1 | 1 | 1 | 50.0% | 50.0% | - |
| cal_dot_com__22345 | 1 | 1 | 1 | 2 | 0 | 1 | 2 | 0.0% | 0.0% | - |
| cal_dot_com__22532 | 1 | 2 | 6 | 4 | 2 | 4 | 2 | 33.3% | 50.0% | - |
| cal_dot_com__7232 | 1 | 1 | 6 | 3 | 1 | 5 | 2 | 16.7% | 33.3% | - |
| cal_dot_com__8087 | 1 | 2 | 4 | 2 | 1 | 3 | 1 | 25.0% | 50.0% | - |
| cal_dot_com__8330 | 1 | 1 | 4 | 2 | 2 | 2 | 0 | 50.0% | 100.0% | - |
| discourse__1 | 1 | 2 | 8 | 4 | 3 | 4 | 1 | 37.5% | 75.0% | - |
| discourse__10 | 1 | 2 | 11 | 7 | 6 | 5 | 1 | 54.5% | 85.7% | - |
| discourse__2 | 1 | 2 | 7 | 2 | 1 | 5 | 1 | 14.3% | 50.0% | - |
| discourse__3 | 1 | 1 | 6 | 3 | 2 | 4 | 1 | 33.3% | 66.7% | - |
| discourse__4 | 1 | 2 | 11 | 8 | 3 | 8 | 5 | 27.3% | 37.5% | - |
| discourse__5 | 1 | 1 | 1 | 3 | 0 | 1 | 3 | 0.0% | 0.0% | - |
| discourse__6 | 1 | 2 | 4 | 1 | 1 | 2 | 0 | 25.0% | 100.0% | - |
| discourse__7 | 1 | 1 | 7 | 5 | 4 | 3 | 1 | 57.1% | 80.0% | - |
| discourse__8 | 1 | 1 | 10 | 6 | 2 | 8 | 4 | 20.0% | 33.3% | - |
| discourse__9 | 1 | 2 | 2 | 2 | 0 | 2 | 2 | 0.0% | 0.0% | - |
| grafana__103633 | 1 | 2 | 2 | 3 | 1 | 1 | 2 | 50.0% | 33.3% | - |
| grafana__106778 | 1 | 2 | 5 | 2 | 2 | 3 | 0 | 40.0% | 100.0% | - |
| grafana__107534 | 1 | 2 | 2 | 1 | 0 | 2 | 1 | 0.0% | 0.0% | - |
| grafana__76186 | 1 | 2 | 1 | 3 | 1 | 0 | 2 | 100.0% | 33.3% | - |
| grafana__79265 | 1 | 1 | 2 | 5 | 1 | 1 | 4 | 50.0% | 20.0% | - |
| grafana__80329 | 1 | 1 | 3 | 2 | 2 | 1 | 0 | 66.7% | 100.0% | - |
| grafana__90045 | 1 | 2 | 6 | 3 | 2 | 4 | 1 | 33.3% | 66.7% | - |
| grafana__90939 | 1 | 2 | 0 | 2 | 0 | 0 | 2 | 0.0% | 0.0% | - |
| grafana__94942 | 1 | 1 | 4 | 2 | 2 | 2 | 0 | 50.0% | 100.0% | - |
| grafana__97529 | 1 | 1 | 2 | 2 | 2 | 0 | 0 | 100.0% | 100.0% | - |
| keycloak__1 | 1 | 2 | 3 | 2 | 2 | 1 | 0 | 66.7% | 100.0% | - |
| keycloak__32918 | 1 | 1 | 4 | 2 | 1 | 3 | 1 | 25.0% | 50.0% | - |
| keycloak__33832 | 1 | 1 | 4 | 4 | 2 | 2 | 2 | 50.0% | 50.0% | - |
| keycloak__36880 | 1 | 1 | 3 | 5 | 1 | 2 | 4 | 33.3% | 20.0% | - |
| keycloak__36882 | 1 | 2 | 1 | 2 | 0 | 1 | 2 | 0.0% | 0.0% | - |
| keycloak__37038 | 1 | 1 | 5 | 2 | 2 | 3 | 0 | 40.0% | 100.0% | - |
| keycloak__37429 | 1 | 1 | 4 | 5 | 1 | 3 | 4 | 25.0% | 20.0% | - |
| keycloak__37634 | 1 | 2 | 8 | 4 | 1 | 6 | 3 | 12.5% | 25.0% | - |
| keycloak__38446 | 1 | 1 | 2 | 2 | 1 | 1 | 1 | 50.0% | 50.0% | - |
| keycloak__40940 | 1 | 1 | 4 | 2 | 2 | 2 | 0 | 50.0% | 100.0% | - |
| sentry__1 | 1 | 1 | 5 | 4 | 3 | 1 | 1 | 60.0% | 75.0% | - |
| sentry__2 | 1 | 1 | 5 | 4 | 4 | 2 | 0 | 80.0% | 100.0% | - |
| sentry__3 | 1 | 2 | 3 | 3 | 1 | 2 | 2 | 33.3% | 33.3% | - |
| sentry__67876 | 1 | 2 | 4 | 3 | 2 | 2 | 1 | 50.0% | 66.7% | - |
| sentry__77754 | 1 | 1 | 1 | 4 | 1 | 0 | 3 | 100.0% | 25.0% | - |
| sentry__80168 | 1 | 2 | 2 | 3 | 1 | 1 | 2 | 50.0% | 33.3% | - |
| sentry__80528 | 1 | 2 | 0 | 2 | 0 | 0 | 2 | 0.0% | 0.0% | - |
| sentry__93824 | 1 | 1 | 2 | 5 | 2 | 1 | 3 | 100.0% | 40.0% | - |
| sentry__95633 | 1 | 2 | 4 | 2 | 0 | 4 | 2 | 0.0% | 0.0% | - |

Match text and judge reasoning stay in `score.json`.

</details>
