# F-series (teacher v1) — hand-off + deploy/demo pack

Built 2026-12-09 by `source-tool/f-series/make_deploy_pack.py`.
Covers items **A, B, C, D, G, H** of `Danh-sach-can-bo-sung-results-zip-deploy-demo.txt`. Items E (UI),
F (CVAT adapter) and I (latency study, video) are **not** done.

| Item | Where |
|---|---|
| A. B0 checkpoint | `weights/B0_yolo26n.pt`, `A_B0/B0_info.json` (sha256, model, library versions) |
| B. Common-evaluator results | `B_evaluation/` — `METRICS_GUIDE.md` (what every metric means), `METRICS_correction_cost.md` (editing-cost formula), `eval_report.md`, `summary_V.csv` (AP + delta vs F0), `per_class_AP_V.csv`, `EVAL_PROTOCOL.md`, `model_selection_A500.md`, `ids/`, `metrics.json`, `cost.json` (correction cost), code |
| C. Demo images + GT | `C_demo/` — 12 A500 images (night/day brightness proxy, many small objects), GT, sample predictions |
| D. Shared inference code | `D_inference/infer_common.py` |
| G. Mapping + protocol | `G_mapping/class_mapping.json`, `G_mapping/MAPPING_AND_PROTOCOL.md` |
| H. Launch config + guide | `H_launch/model_registry.json`, `H_launch/requirements.txt`, `H_launch/RUN.md` |
| Weights | `weights/F0_last.pt` … `F3_last.pt` (`last.pt`, protocol), `weights/B0_yolo26n.pt` |
| Hand-off + next steps | `handoff/Ban_giao_F-series_teacher_v1.md`, `handoff/Ke_hoach_3_seed_F-series.md` |
| Train metadata | `train_metadata/` (final_checks, per-run configs, results.csv) |

Roles: B0 = YOLO26n pretrained on COCO, not fine-tuned on BDD (reference). F0 = baseline student (all teacher
boxes). F1/F2/F3 = students on teacher boxes with conf ≥ 0.30/0.50/0.70. **One seed only.**

Main result (V, 10,000 images, pycocotools AP50-95): F0 0.1055 · F1 0.1791 · **F2 0.1856** · F3 0.1672 ·
B0 0.1054. Selected on A500: F2 (see `B_evaluation/model_selection_A500.md`).
