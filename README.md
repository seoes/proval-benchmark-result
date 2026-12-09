# Proval benchmark results

These results are our own runs of the [Martian offline code review benchmark](https://github.com/withmartian/code-review-benchmark). The frozen set has 50 pull requests. The runner was rewritten for Proval, and every review was executed here. The public offline board is [here](https://codereview.withmartian.com/?mode=offline).

Each folder under `result/` is one published batch. Open a batch for the grouped view and the PR table. Core score is the primary score. Median review uses completed attempts.

## Latest full

|  |  |
| --- | --- |
| Batch | [full-882](result/full-882/) |
| Model | openai / muse-spark-1.3-contributor |
| Started | 2026-12-08 08:40 |
| Code | aa0b2b4f7582 |
| Completed | 50 / 50 |
| Median review | 4.9 min |
| Core F2 | 53.0% |
| Precision | 50.0% |
| Recall | 53.8% |

## Runs

| Batch | Started | Profile | Model | Code | Completed | Median | Core score |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [full-882](result/full-882/) | 2026-12-08 08:40 | full | openai / muse-spark-1.3-contributor | aa0b2b4f7582 | 50 / 50 | 4.9 min | 53.0% |
| [quick-r3-879](result/quick-r3-879/) | 2026-12-06 07:40 | quick | openai / muse-spark-1.3-contributor | 45bd15ee5a56 | 15 / 15 | 5.0 min | 68.2% |
| [quick-r3-878](result/quick-r3-878/) | 2026-12-06 07:03 | quick | openai / muse-spark-1.3-contributor | da99455ac550 | 15 / 15 | 5.7 min | 62.5% |
| [full-842](result/full-842/) | 2026-11-22 12:27 | full | openai / deepseek-v4.1-flash | 9686b1cb1914 | 49 / 50 | 63.4 min | 48.7% |
| [full-790](result/full-790/) | 2026-11-02 12:06 | full | openai / muse-spark-1.3-contributor | 05017bf5ce9e | 146 / 150 | 6.4 min | 48.4% |
