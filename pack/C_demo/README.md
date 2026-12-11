# Demo images (12 images, shared by every checkpoint)

- Source: **A500** (BDD100K train images, split A; human GT available). Never V. Not used for any tuning.
- Original files: BDD100K `images/100k/train` (`trainA`/`trainB`), 1280×720. ids sha256 `a2c5277be445d268bcd0d172433f22d344c1e11de49498e030f5a3fa40c8953d`.
- Selection (deterministic): A500 sorted by mean grey level of a 64×36 thumbnail; darkest third = `night_proxy`,
  brightest third = `day_proxy` (A has no time-of-day attribute in our files, so this is a **brightness proxy**, not
  the BDD `timeofday` label). In each group, the 6 images with the most small GT boxes
  (area < 32×32 px) — the hard cases (traffic lights/signs, far objects).
- `gt_labels_yolo/`: human GT, YOLO format `class xc yc w h` (normalised, class order in `../G_mapping`). For
  showing right/wrong detections only; **never mix GT into predictions**.
- `sample_predictions/<model>.json`: output of `D_inference/infer_common.py` on these images (see `../H_launch/RUN.md`).
