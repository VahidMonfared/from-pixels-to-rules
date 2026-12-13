# Table 17 (corrected) — PMRAM rows recomputed over the 3 classes present

Recomputed from the saved per-image predictions (`saved_models/pmram_features_predictions.npz`) with the corrected `cls_metrics` in notebook 3 (macro F1 and one-vs-rest AUC over glioma, meningioma and no tumor; predictions of the absent pituitary class count as errors; pituitary recall N/A). Bootstrap: 1,000 resamples, seed 0. The first run averaged over 4 classes (macro F1 0.6789, AUC NaN). BRISC and BDNeuro rows are unchanged.

| Data | n | Model | Accuracy | Macro F1 (3 present classes) | AUC (OvR, present classes) | MCC | Agreement w/ teacher |
|---|---|---|---|---|---|---|---|
| PMRAM, all images, duplicates removed | 801 | Teacher EfficientNet-B0 | 0.8814 [0.858, 0.904] | 0.9052 | 0.9808 | 0.8275 | 1.000 |
| PMRAM, all images, duplicates removed | 801 | Student tree (depth 4) | 0.7828 | 0.8069 | 0.9245 | 0.6982 | 0.722 |
| PMRAM, all images, duplicates removed | 801 | Sparse formula | 0.8527 | 0.8684 | 0.9566 | 0.7869 | 0.789 |
| PMRAM, all images, duplicates removed | 801 | Teacher + flip TTA | 0.8901 | 0.9139 | 0.9837 | 0.8400 | — |

Reference row label corrected: EfficientNet-B0 0.9596 (Nayerdin, GitHub, not peer reviewed) is a cross-dataset result trained on BDNeuro-MRI and tested on PMRAM (n = 1,410, no BRISC-overlap check).
