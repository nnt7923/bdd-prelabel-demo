# Class mapping and threshold protocol

## F-series classes (F0-F3 and every GT used here)

| class_id | name | COCO category_id (= class_id + 1) |
|---|---|---|
| 0 | pedestrian | 1 |
| 1 | rider | 2 |
| 2 | car | 3 |
| 3 | truck | 4 |
| 4 | bus | 5 |
| 5 | train | 6 |
| 6 | motorcycle | 7 |
| 7 | bicycle | 8 |
| 8 | traffic light | 9 |
| 9 | traffic sign | 10 |

CVAT `label_id`s are assigned by CVAT per project/task: map by **name**, never assume label_id = class_id.

## B0 (COCO ontology)

B0 outputs COCO-80 classes. Kept and renamed: person→pedestrian, bicycle, car, motorcycle, bus, train, truck,
traffic light, stop sign→traffic sign. Everything else is dropped. **Limits:** no rider (people on bikes become
pedestrian); "traffic sign" only from stop signs. Any B0 vs F comparison must state this. The mapping is fixed in
`class_mapping.json`; do not remap person to rider or stop sign to all signs ad hoc.

## Two different thresholds — do not mix them

| Threshold | Where | Values |
|---|---|---|
| **Label filter** (before training) | defines the run: which teacher boxes the student learned from | F0 none, F1 ≥ 0.30, F2 ≥ 0.50, F3 ≥ 0.70 |
| **Inference** (`--conf`, UI slider) | which predictions are shown as pre-labels | free; suggested per model in `model_registry.json` |

Changing the inference threshold of F0 does **not** make it F1/F2/F3. The suggested pre-label thresholds were chosen
on A500 by minimum estimated correction cost (`B_evaluation/cost.json`, profile "default"), not on V.

## Research notes

- F0-F3 keep different numbers of training images (20,000 / 19,993 / 19,955 / 19,681): not identical sets.
- Optimizer steps are close but not equal (3,582 / 3,582 / 3,575 / 3,526).
- All four students were trained on pseudo-labels of U only (teacher v1 = RT-DETR-L trial). **Not** L+U.
- "F1" is the 0.30 run, not an F1-score.
