# Contributing

**English** · [简体中文](CONTRIBUTING.zh-CN.md)

Use the [research notes](docs/RESEARCH_REPORT.md) for definitions and the [reproduction guide](docs/REPRODUCIBILITY.md) for the training, evaluation, and figure-generation commands.

1. Give each new experiment a fresh run ID and record the model and data revisions, seed, coefficients, and training budget.
2. Keep original outputs, annotations, and source snapshots intact. For revised labels, record the case ID, reason, reviewer provenance, and any exclusions in a separate revision.
3. Check saved results in a disposable checkout with `python3 verify_results.py`, `python3 verify_phase3_delivery.py`, and `python3 verify_phase3_grid_delivery.py --require-visual`. These scripts write audit files.
4. In pull requests, describe what changed, the checks you ran, and which comparisons the change affects. Keep the English and Chinese descriptions, figure captions, and denominators consistent.

See [sources and notices](THIRD_PARTY.md) for attribution and the terms governing the framework, data, and model. Keep model weights, environments, caches, and credentials out of Git.
