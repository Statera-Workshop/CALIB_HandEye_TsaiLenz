# CALIB_HandEye_TsaiLenz

<!-- registry:begin (Physical AI Model Taxonomy & Registry v2.1, 13.5) -->
| Registry field | Value |
| --- | --- |
| Primary function | `state_spatial.sensor_alignment_fusion` |
| Learning paradigm (method) | non_learning |
| Role | non-learning baseline (counted apart from the models, decision 41) |
| weights_origin | not_applicable (non-learning) |
| evidence_level | not_applicable |
| S verdict | **pass**, seed repeats 4/4 pass (see table below) |
| Training / inference / checkpoint / functional validation | S check only / not_tested / not published / not_tested |
<!-- registry:end -->

Part of the *Physical AI* model library of **Statera-Workshop** (PAI-SG Phase 5).

| | |
| --- | --- |
| Check level | **S - first-pass check**: the model runs and converges on a small benchmark under a short fixed budget. Not a performance claim; the detailed verification follows later. |
| What was run | non-learning algorithm |
| Data | rendered checkerboard images + simulated robot poses |
| Verdict | **pass** - below the nominal mounting guess in translation and rotation |
| Metric | hand-eye translation error mm (lower is better) = **0.3647** (reference: chance / trivial baseline = 20.0) |
| Compute | CPU, seed 777 |
| Seed repeats (778-781) | 4/4 pass |


## Notes

Tsai & Lenz 1989 hand-eye calibration, OpenCV calibrateHandEye(CALIB_HAND_EYE_TSAI); rendered images and simulated robot poses; opencv 4.14.0, 20 set-ups, rotation error 0.023 deg, worst 0.65 mm, 0 of 300 boards missed; same data with Park 0.37 mm, Daniilidis 0.34 mm; 97 s CPU; seed 777

## Method and Workshop deviations

See the docstring at the top of `code/cb_calib.py`: it names the paper, what is implemented, and every simplification.

## Run

```bash
# 1. data (see code/prep_*.py where present), 2. the check:
python code/cb_calib.py --model handeye
python - <<'EOF'
import json; print(json.load(open("runs/cbc_handeye/result.json")))
EOF
```

`code/common.py` holds the shared logger, the S pass rule and the reference metrics.

## Licence

Code of this repository: MIT (see LICENSE). Pretrained weights, datasets and third-party code that the scripts
download keep their own licences; check them before redistribution or commercial use.
