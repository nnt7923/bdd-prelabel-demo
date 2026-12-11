# Run the shared inference (MVP, command line)

Run every command from the pack root (the folder holding `weights/`, `D_inference/`, `H_launch/`).

```bash
pip install -r H_launch/requirements.txt            # or reuse an env with ultralytics 8.4.x
python D_inference/infer_common.py --registry H_launch/model_registry.json --list
python D_inference/infer_common.py --registry H_launch/model_registry.json \
    --model F2 --images C_demo/images --out out/F2.json            # GPU 0 if available
python D_inference/infer_common.py --registry H_launch/model_registry.json \
    --model F2 --images C_demo/images --out out/F2_cpu.json --device cpu
```

- `--conf` overrides the model's `suggested_prelabel_conf` (inference threshold only; see G_mapping).
- The script refuses a checkpoint whose sha256 differs from the registry.
- Output: per image `width`, `height` (original), `detections[]` with `class_id`, `class_name`,
  `coco_category_id`, `confidence`, `bbox_xyxy` (original pixels), `timing_ms`; per run `timing.load_s`,
  `timing.warmup_s`, `inference_ms_median` (load and warm-up excluded), environment and settings.
- Check: `C_demo/sample_predictions/<model>.json` were produced by exactly these commands on GPU (RTX 3060);
  a fresh run on the same machine should give the same boxes (tiny float differences are normal across GPUs/CPU).

Not in this pack (items E, F, I of the checklist): comparison UI, CVAT adapter, latency study and video.
No ONNX/TensorRT export was made; only the `.pt` checkpoints are verified.
