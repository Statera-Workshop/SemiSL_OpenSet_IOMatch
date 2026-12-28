# SemiSL_OpenSet_IOMatch

<!-- registry:begin (Physical AI Model Taxonomy & Registry v1.3, 13.5) -->
| Registry field | Value |
| --- | --- |
| Primary function | `perception.observed_attribute` |
| Learning paradigm (method) | semi_supervised |
| weights_origin | workshop (trained here) |
| evidence_level | smoke |
| S verdict | **pass**, seed repeats 4/4 pass (see table below) |
| Training / inference / checkpoint / functional validation | S check only / not_tested / not published / not_tested |
<!-- registry:end -->

Part of the *Physical AI* model library of **Statera-Workshop** (PAI-SG Phase 3).

| | |
| --- | --- |
| Check level | **S - first-pass check**: the model runs and converges on a small benchmark under a short fixed budget. Not a performance claim; the detailed verification follows later. |
| What was run | trained here (short fixed budget) |
| Data | Crop36 open-set (30 seen / 6 unseen classes), 10 % of seen labelled |
| Verdict | **pass** - converged, above the reference |
| Metric | closed-set test top-1 (30 seen classes) = **0.9227** (reference: chance / trivial baseline = 0.893) |
| Training loss, first 10 % → last 10 % | 2.10894 → 0.29234 |
| Compute | 0.04 GPU-h on one RTX 4090, seed 777 |
| Seed repeats (778-781) | 4/4 pass |

![training loss](results/curve.png)

## Notes

IOMatch (Li et al. 2023): ClsNet with one-vs-all heads; closed-set FixMatch (0.95); the open-set target of every unlabelled crop = [p_k * q_k (inlier), 1 - sum] from the weak view (no threshold, K+1 classes), a (K+1)-way projection head trained on the strong view (weight 1); OVA heads on the labelled (OpenMatch loss); 30 seen classes, 2232 labelled, 24484 unlabelled (0.179 unseen), 4000 steps; seed 777

## Method and Workshop deviations

See the docstring at the top of `code/b8.py`: it names the paper, what is implemented, and every simplification.

## Run

```bash
# 1. data (see code/prep_*.py where present), 2. the check:
python code/b8.py --model iomatch
python - <<'EOF'
import json; print(json.load(open("runs/semib_iomatch/result.json")))
EOF
```

`code/common.py` holds the shared logger, the S pass rule and the reference metrics.

## Licence

Code of this repository: MIT (see LICENSE). Pretrained weights, datasets and third-party code that the scripts
download keep their own licences; check them before redistribution or commercial use.
