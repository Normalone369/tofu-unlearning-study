# 参与项目

[English](CONTRIBUTING.md) · **简体中文**

指标定义见[研究笔记](docs/RESEARCH_REPORT.zh-CN.md)。训练、评估与作图命令见[复现指南](docs/REPRODUCIBILITY.zh-CN.md)。

1. 新实验使用新的运行编号，并记录模型和数据版本、随机种子、系数与训练预算。
2. 保留原始输出、标注和源码快照。修订标注时另存一个版本，注明案例编号、理由、判断来源以及排除项。
3. 在独立工作副本中运行 `python3 verify_results.py`、`python3 verify_phase3_delivery.py` 和 `python3 verify_phase3_grid_delivery.py --require-visual` 核查已保存的实验记录。这些脚本会写入核查文件。
4. 提交合并请求时说明改动、已做的检查以及受影响的实验比较。中英文说明、图注和分母应保持一致。

框架、数据与模型的署名和许可见[来源说明](THIRD_PARTY.md)。模型权重、运行环境、缓存和凭证不纳入 Git。
