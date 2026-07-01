# Future Work

Post-submission research extending the conference paper. Everything here is ongoing
or exploratory — it lives outside `paper/` so the frozen submission is never touched.

## Experiment index

| Experiment | Branch | Status | Headline finding |
|---|---|---|---|
| V3 architecture (FASE-ACT) | `v3-overnight` | done | TDomainUNet + FiLM_TV baseline |
| Phase 1: piezo content probe | `thesis-expA-staged` | done | BAC=22.6%; STOP/FRIC decodable |
| LocalCrossAttn fusion (Exp 2a) | `thesis-localxattn` | done | Attention peaked; shuffle gap=0 |
| 3-channel sensor sweep | `thesis-3chan` | done | Adding channels doesn't lift ceiling |
| Oracle conditioning probe | `thesis-oracle` | done | **TASK LIMIT**: enhancement inherently content-blind |
| Recognition probe | `thesis-recog` | done | **CONTENT STRENGTH LIMIT**: gap~0 even in content-rewarding task |

## Key verdicts (diagnostic arc)

1. **Content is decodable** — the chin piezo encodes articulatory information
   (BAC=22.6%) especially for STOP and FRIC classes.
2. **Enhancement can't use it** — even with oracle per-frame phoneme labels
   (perfect content), the enhancement shuffle gap is zero. The task is content-blind
   by construction: the clean target is acoustically determined by the noisy input.
3. **Recognition can't use it either** — even in a task that rewards content,
   the piezo adds nothing above noisy audio. The content signal is too weak/sparse
   at n=2 speakers. The binding limit is content *strength*, not task type or
   fusion architecture.
4. **Scaling path**: more speakers, longer utterances, or a richer sensor
   (sub-glottal throat mic, palate sensor, in-ear IMU).

## Directory layout

```
experiments/    Per-experiment code (train_*.py, eval_*.py, model files, configs)
briefs/         Claude Code experiment briefs that specified each experiment
results/        Output CSVs, summary tables, key result logs
```

## Adding a new experiment

1. Create a new branch off `main` (`git checkout -b thesis-<name>`).
2. Add a brief to `briefs/` and a folder to `experiments/`.
3. Log the result and verdict in this README after the experiment completes.
