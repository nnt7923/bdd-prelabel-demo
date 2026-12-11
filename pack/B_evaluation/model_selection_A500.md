# Model selection on A500 (not on V)

Criterion: highest pycocotools AP50-95 on A500 among the four fine-tuned students F0-F3 (B0 is a reference, not a candidate). Checkpoint = `last.pt` (protocol `checkpoint_selection: last`; `best.pt` is never used).

Caveat: this criterion was written down on 09/12/2026, after the V numbers were computed in the same session. It is the plan's standing rule (choose on A/dev, report on V), but it was not pre-registered. With 1 seed, F2 vs F1 (0.65 AP points on V) is not yet a confirmed difference.

| Rank | Model | A500 AP50-95 | A500 AP50 | V AP50-95 (report only) |
|---|---|---|---|---|
| 1 | F2 | 0.1997 | 0.3834 | 0.1856 |
| 2 | F1 | 0.1900 | 0.3658 | 0.1791 |
| 3 | F3 | 0.1838 | 0.3236 | 0.1672 |
| 4 | F0 | 0.1143 | 0.2231 | 0.1055 |

**Selected on A500: F2.** Its V result is reported, not used for the choice.
