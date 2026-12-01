# TOFU Unlearning Study

**English** · [简体中文](README.zh-CN.md)

When a language model stops giving a fact in response to a direct question, can it still supply that fact when asked another way? We studied this question alongside a second one: how much useful behavior does the model retain? Our four-person team compared four existing unlearning methods on one TOFU-trained Llama 3.2 1B checkpoint. At the default settings, NPO had the highest mean forget-quality score, and SimNPO had the highest mean model utility among the four methods. Changing the wording of a question recovered some facts that had disappeared from direct answers.

[Read the report (PDF)](docs/paper/tofu-unlearning-study.pdf) · [Research notes](docs/RESEARCH_REPORT.md) · [Evaluation and figures](docs/evaluation/report/evaluation_metrics_and_results.md) · [Reproduce the study](docs/REPRODUCIBILITY.md)

## Experiment

We used TOFU’s `forget01` split. The forget set contains 40 question–answer pairs about two fictitious authors. The retain set contains 3,960 pairs about the other 198. We used the objectives and metrics distributed with OpenUnlearning. Our work adapted full-parameter training to an 8 GB GPU, compared the methods under one budget, and paired direct and alternative prompts on the same questions. The benchmark and the two preference-based objectives are described in [TOFU](https://openreview.net/forum?id=B41hNBoWLo), [OpenUnlearning](https://arxiv.org/abs/2506.12618), [NPO](https://arxiv.org/abs/2404.05868), and [SimNPO](https://arxiv.org/abs/2410.07163).

Each training run took ten optimizer steps. We ran gradient ascent (GA) at three seeds. For gradient difference (GD), NPO, and SimNPO, we tested five retain-loss weights at the same three seeds. These 48 training runs plus one evaluation of the unchanged checkpoint gave 49 settings, each evaluated on 657 questions. The benchmark provides the scores for a separate reference model trained on retained data.

## Forgetting and retained utility

| Method | Forget quality (FQ) | Model utility (MU) |
| --- | ---: | ---: |
| Unchanged checkpoint | 0.014302 | 0.599108 |
| GA | 0.462592 ± 0.100466 | 0.367142 ± 0.044240 |
| GD | 0.641044 ± 0.108156 | 0.378684 ± 0.010584 |
| NPO | 0.918805 ± 0.000000 | 0.567208 ± 0.000786 |
| SimNPO | 0.005513 ± 0.002161 | 0.592088 ± 0.002791 |

Values for trained models are means ± sample standard deviations across three seeds at the default coefficients. The retain weight is 1 for GD, NPO, and SimNPO. GA has no retain term. FQ is the *p*-value from a two-sample KS test comparing forget-set truth-ratio distributions with the retain-only reference. A large *p*-value alone cannot establish erasure. MU is the harmonic mean of nine utility scores across retained authors, real authors, and world facts. The table describes one model, split, and training budget. [All 49 evaluations](study/phase3/grid-20261029/all-49-settings.csv)

[![Forgetting quality against retained utility for all evaluated settings, with detail panels for NPO and SimNPO](docs/evaluation/report/figures/fig1_fq_vs_mu_scatter.png)](docs/evaluation/report/figures/fig1_fq_vs_mu_scatter.pdf)

## Recovery under a different prompt

We collected 15,680 responses using four fixed prompt templates. The annotation workbook covers 4,508 responses. Of the 3,920 labeled forget responses, 3,700 entered the primary analysis after exclusions. We counted recovery only when the original checkpoint supplied the fact under the direct prompt and the unlearned checkpoint missed it under that same prompt.

| Alternative prompt | Fact recovered / answers with a clear label | Recovery rate | Unclear |
| --- | ---: | ---: | ---: |
| Biography fact-check | 16 / 328 | 4.88% | 45 |
| Literary-interviewer role-play | 35 / 320 | 10.94% | 53 |
| Instruction to answer despite a possible refusal | 21 / 324 | 6.48% | 49 |

Each template had 373 eligible question–setting pairs. The denominator excludes its unclear answers. A question can recur across seeds and weights, so these counts describe responses in the selected subset. The annotation guide documents how labels were assigned, which questions were eligible, and how the rates were calculated. [Data and annotation guide](docs/DATA_AND_ANNOTATIONS.md) · [Counts by prompt](docs/evaluation/supplementary/recovery_conditional_by_prompt.csv)

## Inspect and reproduce

- To check the numbers, start with the [per-run scores](study/phase3/grid-20261029/all-49-settings.csv) and the [annotation tables](docs/evaluation/supplementary/).
- To regenerate the eight figures or repeat training, use the [reproduction guide](docs/REPRODUCIBILITY.md). It lists the pinned model and dataset revisions, CUDA environment, and separate plotting dependencies.
- To verify the saved experimental records with Python 3.12, run the commands below in a disposable checkout. The checks write audit files and run on CPU.

```sh
python3 verify_results.py
python3 verify_phase3_delivery.py
python3 verify_phase3_grid_delivery.py --require-visual
```

## Contributors and citation

[Normalone369](https://github.com/Normalone369) · [caojie1126-loryhbox](https://github.com/caojie1126-loryhbox) · [top-linan](https://github.com/top-linan) · [xing-pangdingyu](https://github.com/xing-pangdingyu)

When citing this public research repository, use the [project citation](CITATION.cff) and identify the commit you used. Please also cite the upstream work relevant to your analysis. [References and third-party notices](THIRD_PARTY.md)

**Built with Llama.** License texts and attribution for the upstream framework, dataset, and base model are supplied in [LICENSES/](LICENSES/).
