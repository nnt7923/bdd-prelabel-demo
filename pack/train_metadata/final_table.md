| Run | Threshold | Images kept | Boxes kept | Epochs | Optimizer steps (counted) | Train time | Peak VRAM | last.pt sha256 |
|---|---|---|---|---|---|---|---|---|
| F0 | none | 20,000 | 6,000,000 | 10 | 3,582 | 1:42 | 5,222.0 MB | 1c4ccd73c975… |
| F1 | 0.3 | 19,993 | 547,493 | 10 | 3,582 | 0:56 | 2,322.0 MB | a7e1bef83e5d… |
| F2 | 0.5 | 19,955 | 281,010 | 10 | 3,575 | 0:53 | 1,642.0 MB | af20f77226be… |
| F3 | 0.7 | 19,681 | 144,241 | 10 | 3,526 | 0:52 | 1,468.0 MB | 16548a0c5e89… |

## Settings diff

```json
{
  "F1": {
    "data": [
      "/tmp/f-series/t1_rtdetrl_trial/datasets/F0/data.yaml",
      "/tmp/f-series/t1_rtdetrl_trial/datasets/F1/data.yaml"
    ],
    "project": [
      "/tmp/f-series/t1_rtdetrl_trial/runs/F0_s0",
      "/tmp/f-series/t1_rtdetrl_trial/runs/F1_s0"
    ]
  },
  "F2": {
    "data": [
      "/tmp/f-series/t1_rtdetrl_trial/datasets/F0/data.yaml",
      "/tmp/f-series/t1_rtdetrl_trial/datasets/F2/data.yaml"
    ],
    "project": [
      "/tmp/f-series/t1_rtdetrl_trial/runs/F0_s0",
      "/tmp/f-series/t1_rtdetrl_trial/runs/F2_s0"
    ]
  },
  "F3": {
    "data": [
      "/tmp/f-series/t1_rtdetrl_trial/datasets/F0/data.yaml",
      "/tmp/f-series/t1_rtdetrl_trial/datasets/F3/data.yaml"
    ],
    "project": [
      "/tmp/f-series/t1_rtdetrl_trial/runs/F0_s0",
      "/tmp/f-series/t1_rtdetrl_trial/runs/F3_s0"
    ]
  }
}
```
