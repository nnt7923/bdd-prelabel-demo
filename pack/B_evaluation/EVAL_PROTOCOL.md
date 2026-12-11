# Evaluation protocol (common evaluator)

| Item | Value |
|---|---|
| Final set | V = official BDD100K val, 10,000 images; id list `ids/V_ids.txt`, ids sha256 `18358f0cb40fbd10bff62675e9d7f321eb3ef76b58a95705030d0dbad079c9a1` |
| V ground truth | `bdd100k_labels_images_val.json` (BDD100K 2018 label file, public), sha256 `c835be652f0c002897be51e74deedd16a1dcee0b7230f19c0456fba772f694af`; not included (208 MB) |
| GT mapping | toolkit `name_mapping`: person→pedestrian, bike→bicycle, motor→motorcycle, van/caravan→car. `other person`/`other vehicle`/`trailer` and crowd/ignored boxes → ignore regions (iscrowd=1). GT box width = x2−x1+1 (BDD toolkit convention) |
| Selection set | A500 (500 human-labelled A images, sha256 of ids `a7d8ab39bb8ea73b28c795facb5efec30a1134b80be139f54f99bd83df010ad7`), GT = YOLO labels from LAUV `yolo_A` (no ignore regions) |
| Evaluator | pycocotools COCOeval bbox, category_id = class_id + 1, top-100 detections per image, area ranges COCO default (pixels of the 1280×720 original) |
| Inference | Ultralytics predict, imgsz 640, conf 0.001, max_det 300, end-to-end head (no NMS step), device local RTX 3060 |
| Checkpoints | `last.pt` of each run (hashes in `../H_launch/model_registry.json`); B0 = `yolo26n.pt` sha `9b09cc8bf347f0fc8a5f7657480587f25db09b34bf33b0652110fb03a8ad4fef` |
| B0 | inference only; COCO→BDD mapping in `../G_mapping/class_mapping.json`; no rider; `stop sign`→traffic sign only |
| Seeds | 1 (s0). Plan requires ≥3; see `plan/Ke_hoach_3_seed_F-series.md` in the hand-off |
| Not used as the main metric | Ultralytics `results.csv` (trainer, A500, epoch 10) — sanity only; teacher RT-DETR-L scores are not student scores |
| `final_checks.json` PASS | proves train/config consistency only, not quality |
| Metric definitions | every metric in the report (AP50-95, AP50/75, AP_S/M/L, AR100, per-class AP, deltas, slices, multi-seed stats): `METRICS_GUIDE.md` |
| Correction cost | estimated editing seconds of the pre-labels vs drawing from scratch; formula, matching rules, time profiles and a worked example in `METRICS_correction_cost.md`; tau chosen on A500, reported on V |

Re-run: `python evaluate_fseries.py --stage all --runs-dir <runs> --out <dir>` (see `code/`).
