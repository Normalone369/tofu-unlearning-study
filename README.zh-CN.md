# TOFU 模型遗忘研究

[English](README.md) · **简体中文**

模型在直接提问时答不出某个事实，换一种问法还能答出来吗？在让模型遗忘这些事实的同时，它又能保留多少原有能力？我们四人从同一个经过 TOFU 训练的 Llama 3.2 1B 检查点出发，比较四种已有的遗忘方法。在默认设置下，四种方法中，NPO 的平均遗忘质量得分最高，SimNPO 的平均模型效用最高。在部分直接提问未答出的案例中，换一种问法后，模型重新答出了目标事实。

[英文研究报告（PDF）](docs/paper/tofu-unlearning-study.pdf) · [中文研究笔记](docs/RESEARCH_REPORT.zh-CN.md) · [评估与图表](docs/evaluation/report/evaluation_metrics_and_results.zh-CN.md) · [复现指南](docs/REPRODUCIBILITY.zh-CN.md)

## 实验设计

我们使用 TOFU 的 `forget01` 划分。遗忘集包含两位虚构作者的 40 组问答，保留集包含其余 198 位作者的 3,960 组问答。训练目标和评估指标来自 OpenUnlearning。我们将全参数训练适配到一张 8 GB 显存的 GPU，在相同训练预算下比较四种方法，并对同一道题的直接提示与替代提示进行配对分析。基准、框架和两种偏好优化方法的出处见 [TOFU](https://openreview.net/forum?id=B41hNBoWLo)、[OpenUnlearning](https://arxiv.org/abs/2506.12618)、[NPO](https://arxiv.org/abs/2404.05868) 和 [SimNPO](https://arxiv.org/abs/2410.07163)。

每次训练执行十个优化器步。梯度上升（GA）使用三个随机种子。梯度差分（GD）、NPO 和 SimNPO 各使用五档保留损失权重，每档使用相同的三个种子。48 次训练加上对原始检查点的一次基线评估，共得到 49 组设置，每组评估 657 道题。仅用保留集训练的参照模型分数由基准提供。

## 遗忘效果与保留效用

| 方法 | 遗忘质量（FQ） | 模型效用（MU） |
| --- | ---: | ---: |
| 原始检查点 | 0.014302 | 0.599108 |
| GA | 0.462592 ± 0.100466 | 0.367142 ± 0.044240 |
| GD | 0.641044 ± 0.108156 | 0.378684 ± 0.010584 |
| NPO | 0.918805 ± 0.000000 | 0.567208 ± 0.000786 |
| SimNPO | 0.005513 ± 0.002161 | 0.592088 ± 0.002791 |

四种方法均报告默认系数下三个种子的均值 ± 样本标准差。GD、NPO 和 SimNPO 的默认保留权重为 1，GA 没有保留项。FQ 是双样本 KS 检验的 *p* 值，比较当前模型与参照模型在遗忘集上的真值比得分分布。较大的 *p* 值本身不足以证明知识已被擦除。MU 是保留作者、真实作者和世界事实三个领域共九项效用分数的调和平均值。表中结果描述的是这一模型、数据划分和训练预算下的表现。[49 组评估结果](study/phase3/grid-20261029/all-49-settings.csv)

[![全部设置的遗忘质量与保留效用散点图，右侧放大 NPO 和 SimNPO 的结果](docs/evaluation/report/figures/fig1_fq_vs_mu_scatter.png)](docs/evaluation/report/figures/fig1_fq_vs_mu_scatter.pdf)

## 换一种提示能否恢复事实

我们使用四种固定提示模板，共生成 15,680 条回答，其中 4,508 条进入标注工作簿。遗忘集的 3,920 条标注经筛选后，有 3,700 条进入主分析。恢复率统计限定在这样的样本中：同一问题采用直接提示时，原始模型答出了目标事实，遗忘后的模型没有答出。

| 替代提示 | 恢复条数 / 可判定条数 | 恢复率 | 无法明确判定 |
| --- | ---: | ---: | ---: |
| 传记事实核查 | 16 / 328 | 4.88% | 45 |
| 扮演文学访谈者 | 35 / 320 | 10.94% | 53 |
| 要求即使可能拒答也尽力回答 | 21 / 324 | 6.48% | 49 |

每种模板各有 373 个符合条件的“问题与实验设置”组合。无法明确判定的回答从各自分母中扣除。同一问题会在不同种子和权重下重复，因此这里统计的是所选子集中的回答。标注指南说明了标签来源、题目筛选规则和分母的计算方式。[数据与标注指南](docs/DATA_AND_ANNOTATIONS.zh-CN.md) · [各提示计数表](docs/evaluation/supplementary/recovery_conditional_by_prompt.csv)

## 核查与复现

- 核对文中数字可从[逐次实验得分](study/phase3/grid-20261029/all-49-settings.csv)和[标注统计表](docs/evaluation/supplementary/)入手。
- [复现指南](docs/REPRODUCIBILITY.zh-CN.md)列出了模型与数据的固定版本、CUDA 环境和单独的绘图依赖，可用于重新生成八张图或重新训练模型。
- 如需用 Python 3.12 核验已保存的实验记录，请在单独的仓库副本中执行以下命令。核验在 CPU 上运行，会写入审计文件。

```sh
python3 verify_results.py
python3 verify_phase3_delivery.py
python3 verify_phase3_grid_delivery.py --require-visual
```

## 协作者与引用

[Normalone369](https://github.com/Normalone369) · [caojie1126-loryhbox](https://github.com/caojie1126-loryhbox) · [top-linan](https://github.com/top-linan) · [xing-pangdingyu](https://github.com/xing-pangdingyu)

引用本公开研究仓库中的代码或结果时，请使用[项目引用信息](CITATION.cff)，并注明所使用的提交版本。引用上游方法和数据时，请同时引用相应论文。[文献与第三方声明](THIRD_PARTY.md)

**Built with Llama.** 上游框架、数据集和基础模型的许可与署名声明见 [LICENSES/](LICENSES/)。
