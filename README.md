# Agents for the games of ARC-AGI-3

Experiments for ARC Prize 2026, ARC-AGI-3, where an agent has to learn an unfamiliar interactive game by playing it. The repository has diagnostic tools for agent runs and the record of what each one showed.

## Result

Best recorded official score: **30.65** (notebook version 17). It is a rebuild of a public recipe, not a method of ours. The leaderboard top on 25 October 2026 was 71.48. A later version, V23, won 1 of 10 public demo games. That is a local check and not a competition score. [V23 report](campaign-progress-2026-10-25-v23-verified.md).

## What is here

| Folder | Contents |
|---|---|
| [arc3-complete-panel-2026-10-11/](arc3-complete-panel-2026-10-11/README.md) | Analyzer for a complete panel of game runs |
| [paired-evidence-checker-2026-10-10/](paired-evidence-checker-2026-10-10/README.md) | Checker for paired comparisons |
| [examples/](examples) | Small runnable examples and plots |
| [experiments/](experiments) | Experiment reports |
| [datasets/](datasets) | Dataset cards |
| [journal/](journal) | Strategy notes and lessons |

Working log: the other dated folders, and [docs/LOG.md](docs/LOG.md).

## How to run

Each tool folder has its own README with its commands. For example:

```bash
cd arc3-complete-panel-2026-10-11
python3 -B test_analyze_panel.py
```

## Credits and licence

The scored line builds on the public ARC-AGI-3 Milestone 2 recipes: a harness by Tufa Labs with a patch by [dfranzen](https://www.kaggle.com/code/dfranzen/arc-agi-3-milestone-2-solution) (Apache-2.0). Public notebook: [ARC-AGI-3 Stock TAAF Action7 Shadow](https://www.kaggle.com/code/prvsiyan/arc-agi-3-stock-taaf-action7-shadow).

[Apache-2.0](LICENSE). Some folders carry their own licence or notice file.
