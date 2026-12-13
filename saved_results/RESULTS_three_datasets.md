# From Pixels to Rules: results across three datasets (BRISC, BDNeuro-MRI v7, PMRAM v1)

All numbers come from the three Colab runs (same EfficientNet-B0 teacher `efficientnet_b0_C1_seed0`, U-Net, student tree and formula; nothing trained or tuned on the external data).
External metrics are on images that remain after removing exact or near duplicates of BRISC (pHash ≤ 6 bits, threshold fixed in advance).

## 1. Leakage audit of the "independent" datasets
| | BDNeuro-MRI v7 | PMRAM v1 (raw) |
|---|---|---|
| Images used | 5,941 | 1,410 (1,505 files; 95 exact internal duplicates removed) |
| Byte-identical to a BRISC file | 2,813 | 0 |
| Near-identical (pHash ≤ 6) to a BRISC image | 3,701 (62.3%) | 609 (43.2%) |
| …of which pHash distance 0 | 3,237 | 528 |
| Duplicated share per class (glioma / meningioma / no tumor / pituitary) | 55% / 83% / 10% / 81% | 51% / 9% / 6% / **100%** |
| Teacher accuracy on the duplicated images only | 98.9% | 99.8% |
| Teacher accuracy, all images (naive "external") | 93.7% | 93.2% |
| Teacher accuracy, duplicates removed | **85.0%** [83.6–86.5] (n = 2,240) | **88.1%** [85.9–90.4] (n = 801) |

## 2. Zero-shot external performance (duplicates removed)
| Model | BRISC test (n = 1,000) | BDNeuro (n = 2,240, 4 classes) | PMRAM (n = 801, 3 classes: no pituitary left) |
|---|---|---|---|
| Teacher accuracy | 0.993 | 0.850 | 0.881 |
| Teacher macro F1 (classes present) | 0.994 | 0.826 | 0.905 |
| Teacher AUC (one-vs-rest, classes present) | 0.999 | 0.965 | 0.981 |
| Teacher ECE | 0.076 | 0.030 | 0.058 |
| Student tree accuracy / agreement / fidelity R² | 0.842 / 0.842 / 0.704 | 0.779 / 0.720 / 0.178 | 0.783 / 0.722 / 0.302 |
| Sparse formula accuracy / agreement | 0.887 / 0.886 | 0.766 / 0.719 | 0.853 / 0.789 |
| U-Net false tumor detection on no-tumor images | 0.0% | 8.9% | 4.4% |
| U-Net tumor detection (tumor classes) | 99.7% | 94–99% | 98–99% |

Correction to the PMRAM notebook output: Table 17 shows macro F1 0.679 and AUC "nan" because they were averaged over 4 classes while the clean PMRAM set has no pituitary images. The values over the classes present are 0.905 and 0.981 (this file). The row "PMRAM, trained on PMRAM (Nayerdin…)" should read "trained on BDNeuro-MRI, tested on PMRAM" (a label error in the notebook text; the number 0.9596 is correct).

## 3. Saliency faithfulness (correctly classified tumor images)
| | BRISC (expert masks) | BDNeuro (U-Net masks) | PMRAM (U-Net masks) |
|---|---|---|---|
| Grad-CAM energy in mask (chance) | 0.111 (0.019) | 0.096 (0.019) | 0.194 (0.030) |
| Probability drop, tumor deleted vs random region | 0.149 vs 0.000 | 0.084 vs 0.003 | 0.241 vs −0.003 |
| Wilcoxon p | 1.3e-21 | 2.7e-17 | 2e-32 |

## 4. Published reference numbers (not like-for-like; different training data and protocols)
* BRISC test, best published EfficientNet-B0: 0.992 (Fateh et al., arXiv:2506.14318). Ours: 0.993 [0.987–0.998] → on par.
* PMRAM → BDNeuro (EfficientNet-B0, GitHub shirinnayerdin, not peer reviewed): 66.29%. BDNeuro → PMRAM: 95.96% (n = 1,410).
* ResNet50 cross-dataset (Zenodo 18374756 preprint, datasets not named): 72.49%.
* In-domain: BDNeuro DenseNet121 0.9831 (dataset page); PMRAM SE-EfficientNetB3 0.9870 (Polash et al. 2026).
