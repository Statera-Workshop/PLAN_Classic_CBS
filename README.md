# PLAN_Classic_CBS

<!-- registry:begin (Physical AI Model Taxonomy & Registry v2.1, 13.5) -->
| Registry field | Value |
| --- | --- |
| Primary function | `interaction_coordination.multi_robot_coordination` |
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
| Data | random multi-agent grid problems |
| Verdict | **pass** - above uncoordinated shortest paths, all plans valid |
| Metric | conflict-free solution rate = **0.98** (reference: chance / trivial baseline = 0.06) |
| Compute | CPU, seed 777 |
| Seed repeats (778-781) | 4/4 pass |


## Notes

Conflict-Based Search (Sharon et al. 2015), vertex and edge conflicts, space-time A*, own Python implementation without the later improvements (no bypass, no conflict prioritisation); 100 problems, 8 agents, 0 plans rejected by the re-check, median 8 tree nodes, 2 node-limit stops, sum of costs / lower bound 1.018; 6 s CPU; seed 777

## Method and Workshop deviations

See the docstring at the top of `code/nb_plan.py`: it names the paper, what is implemented, and every simplification.

## Run

```bash
# 1. data (see code/prep_*.py where present), 2. the check:
python code/nb_plan.py --model cbs
python - <<'EOF'
import json; print(json.load(open("runs/nbp_cbs/result.json")))
EOF
```

`code/common.py` holds the shared logger, the S pass rule and the reference metrics.

## Licence

Code of this repository: MIT (see LICENSE). Pretrained weights, datasets and third-party code that the scripts
download keep their own licences; check them before redistribution or commercial use.
