# Evaluation materials and figures

**English** | [简体中文](README.zh-CN.md)

[top-linan](https://github.com/top-linan) prepared the evaluation materials and finalized the figures using initial plots by [xing-pangdingyu](https://github.com/xing-pangdingyu).

- [Full evaluation chapter: five tables and all captions](report/evaluation_metrics_and_results.md)
- [Annotation scope, provenance, denominators and exclusions](../DATA_AND_ANNOTATIONS.md)
- [Label coding rules](supplementary/annotation_coding.md)
- [Verification log](supplementary/verification_log.md)
- [Source workbook and derived statistical tables](supplementary/)
- [Six main and two supplementary figures](report/figures/)

Figure labels are English; the report and captions are available in both languages. Each figure has 300 dpi PNG, vector PDF and SVG exports. Rebuild in a separate plotting environment and output directory:

```sh
python -m pip install -r scripts/figures/requirements.txt
python scripts/plot_evaluation.py --output-dir /tmp/tofu-unlearning-figures
```

Run from the repository root. FQ summaries are descriptive KS p-value summaries, and error bars show sample standard deviations. Annotation rates pool yes/(yes+no), reporting unclear separately. Repeated questions are not treated as independent samples for confidence intervals. Supplementary Figure S2 shows text-overlap proxies, not factual recovery. Figure 3 shows absolute baseline scores above signed changes for the four methods; S1 and S2 show absolute 0–1 scores.
