<div align="center">

# 🧠 From Pixels to Rules

### Overlap-aware external evaluation of a brain-tumor MRI classifier and its rule-based and saliency explanations across three public datasets

**Vahid Monfared** · Department of Computer Science, Boston University

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
![Python](https://img.shields.io/badge/Python-3.13-3776AB?logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-2.14-EE4C2C?logo=pytorch&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-1.6.1-F7931E?logo=scikitlearn&logoColor=white)
[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VahidMonfared/from-pixels-to-rules/blob/main/notebooks/1_From_Pixels_to_Rules_BRISC_main.ipynb)
![Research use only](https://img.shields.io/badge/use-research%20only-red)

</div>

> [!WARNING]
> **Research use only.** The models were trained on public 2D MRI slices, no radiologist reviewed the images or predictions, and no prospective or clinical evaluation was performed. They must not be used for diagnosis or any clinical decision.

---

## 📌 At a glance

| | BRISC 2025 (development) | BDNeuro-MRI v7 (external 1) | PMRAM v1 (external 2) |
|---|:---:|:---:|:---:|
| Images analysed | 6,000 (test 1,000) | 5,941 | 1,410 |
| 🔁 Images matching a BRISC image (pHash ≤ 6 bits) | — | **62.3%** (3,701) | **43.2%** (609) |
| 🎯 Teacher accuracy, all images | **99.3%** (test) | 93.7% | 93.2% |
| 🎯 Teacher accuracy, non-matching images | — | **85.0%** | **88.1%** |
| 📈 AUC (one-vs-rest) | 0.999 | 0.965 | 0.981 |
| 🌳 Six-rule tree agrees with teacher | 84.2% | 72.0% | 72.2% |
| 🌳 Tree fidelity R² | 0.704 | 0.178 | 0.302 |
| 🧮 Sparse formula agrees with teacher | 88.6% | 71.9% | 78.9% |
| ✂️ Confidence drop: delete tumor vs. random region | 0.149 vs ≈0 | 0.084 vs ≈0 | 0.241 vs ≈0 |

External columns after screening use only the images that do **not** match BRISC. No model was retrained or tuned on external data. Every number above can be recomputed from the files in [`saved_models/`](saved_models).

```mermaid
xychart-beta
    title "Teacher accuracy (%): including vs. excluding BRISC-matched images"
    x-axis ["BRISC test", "BDNeuro all", "BDNeuro non-matching", "PMRAM all", "PMRAM non-matching"]
    y-axis "Accuracy (%)" 80 --> 100
    bar [99.3, 93.7, 85.0, 93.2, 88.1]
```

```mermaid
xychart-beta
    title "Agreement of rule R3 (central, enhancing -> pituitary) with the teacher (%)"
    x-axis ["BRISC test", "BDNeuro-MRI", "PMRAM"]
    y-axis "Agreement (%)" 0 --> 100
    bar [79.4, 46.4, 7.8]
```

---

## 🗺️ Study overview

<p align="center"><img src="docs/figures/fig1_overview.png" width="85%" alt="Study overview flowchart"></p>

1. **Teacher.** ImageNet-pretrained EfficientNet-B0 and ResNet-50 were fine-tuned on BRISC (3 seeds each); validation selected EfficientNet-B0. The 1,000-image test set was scored once.
2. **U-Net.** A U-Net with a ResNet-34 encoder segments the tumor; 12 readable features (size, position, contrast, shape, imaging plane) are measured from each mask.
3. **Students.** A depth-4 regression tree (six if-then rules) and an L1-penalized logistic formula (22 non-zero weights) are distilled from the teacher.
4. **Saliency tests.** Grad-CAM energy inside the mask, and a region-deletion test (tumor region vs. a random region of the same shape and size).
5. **Overlap screening.** Every external image is compared with all 6,000 BRISC images using a 64-bit DCT perceptual hash.
6. **Zero-shot test.** All frozen models are applied to the non-matching external images.

---

## 🔍 Results

### Many "external" images are already in BRISC

<p align="center"><img src="docs/figures/fig2_overlap.png" width="80%" alt="Overlap between external datasets and BRISC"></p>

At the six-bit cut-off, 62.3% of BDNeuro-MRI and 43.2% of PMRAM images matched a BRISC image, including **all 372 PMRAM pituitary images**. Keeping them raised apparent external accuracy by 8.7 and 5.1 percentage points.

### Performance and fidelity across datasets

<p align="center"><img src="docs/figures/fig3_crossdataset.png" width="80%" alt="Performance and fidelity across three datasets"></p>

### The six rules, and how each one transfers

<p align="center"><img src="docs/figures/fig4_rules.png" width="80%" alt="Distilled decision tree and per-rule agreement"></p>

Rule **R3** ("central, enhancing → pituitary") was the largest single source of disagreement: 236 of 628 disagreements (37.6%) on BDNeuro-MRI and 83 of 223 (37.2%) on PMRAM. On PMRAM it fired on 90 non-matching images, none labelled pituitary (61 meningioma, 26 glioma, 3 no tumor); the teacher classified 56 of the 61 meningiomas correctly.

### Saliency and region deletion

<p align="center"><img src="docs/figures/fig5_saliency.png" width="85%" alt="Grad-CAM energy and region-deletion test"></p>

Removing the tumor region lowered the teacher's confidence far more than removing a random region of the same size in all three datasets (one-sided paired Wilcoxon test).

<details>
<summary><b>📎 Appendix figures (click to open)</b></summary>

**Sensitivity to the pHash cut-off**
<p align="center"><img src="docs/figures/figA1_cutoff.png" width="85%"></p>

**Teacher confusion matrices**
<p align="center"><img src="docs/figures/figA2_confusion.png" width="85%"></p>

**Tree depth vs. fidelity, and linear probes**
<p align="center"><img src="docs/figures/figA3_depth_probes.png" width="85%"></p>

**Weights of the sparse formula**
<p align="center"><img src="docs/figures/figA4_formula.png" width="85%"></p>

</details>

---

## 📂 Repository layout

```text
from-pixels-to-rules/
├── From_Pixels_to_Rules_FINAL_Code_Submission.ipynb   # entry point: recompute results (CPU) + live demo
├── notebooks/
│   ├── 1_From_Pixels_to_Rules_BRISC_main.ipynb        # full BRISC pipeline (NVIDIA L4), outputs kept
│   ├── 2_External_Validation_BDNeuro.ipynb            # overlap screening + zero-shot test (T4), outputs kept
│   ├── 3_External_Validation_PMRAM.ipynb              # revised PMRAM pipeline for re-runs
│   └── original_run/PMRAM_as_executed.ipynb           # original PMRAM run with outputs
├── saved_models/      # teacher + U-Net weights (.pt), tree/formula (.joblib), per-image predictions (.npz)
├── saved_results/     # tables (CSV/Markdown), figures, rules and run logs per dataset
├── outputs/           # recomputed headline numbers and overlap audit
├── docs/figures/      # figures shown in this README
```

The `.npz` files hold, for every image: file name, label, teacher logits, student logits, formula probabilities, 14 concept features, predicted mask (bit-packed), predicted imaging plane, and the pHash distance to the nearest BRISC image.

> [!NOTE]
> In `notebooks/original_run/PMRAM_as_executed.ipynb`, Table 17 averages macro F1 and AUC over four classes although no pituitary image remains after screening. The values over the classes present (macro F1 0.905, AUC 0.981) are in `saved_results/pmram/tables/Table17_external_validation_CORRECTED.md`.

---

## 💾 Model weights

The trained models are included in [`saved_models/`](saved_models), with SHA-256 checksums in `SHA256SUMS.txt`:

| File | Size | Contents |
|---|---:|---|
| `efficientnet_b0_C1_seed0.pt` | 16 MB | EfficientNet-B0 teacher (configuration C1, seed 0) |
| `unet_v2.pt` | 98 MB | U-Net tumor segmenter (ResNet-34 encoder) |
| `sklearn_models.joblib` | 68 KB | six-rule tree, sparse formula and imaging-plane classifier |

The entry-point notebook loads them from `saved_models/` directly. The pipeline notebooks were written to read a ZIP named `brisc_models_features_predictions.zip`; to re-run them from the saved models, zip the contents of `saved_models/` under that name.

---

## 🗃️ Data

No MRI images are redistributed in this repository. Download them from the original providers:

| Dataset | Source | Reference |
|---|---|---|
| BRISC 2025 | [Zenodo record 17524350](https://zenodo.org/records/17524350) | doi:10.1038/s41597-026-06753-y |
| BDNeuro-MRI v7 | [Mendeley Data](https://data.mendeley.com/datasets/zwr4ntf94j/7) | doi:10.17632/zwr4ntf94j.7 |
| PMRAM v1 | [Mendeley Data](https://data.mendeley.com/datasets/m7w55sw88b/1) | doi:10.17632/m7w55sw88b.1 |

The pipeline notebooks download the data automatically. Use of each dataset is subject to the terms stated by its provider.

---

## 🚀 How to run

**1. Recompute the reported numbers (CPU, about 1 minute, no data download)**

```bash
git clone https://github.com/VahidMonfared/from-pixels-to-rules.git
cd from-pixels-to-rules
pip install -r requirements.txt
jupyter notebook From_Pixels_to_Rules_FINAL_Code_Submission.ipynb   # Run All
```

In Google Colab, run this in the first cell, then open the notebook from `/content/2_Code`:

```python
!git clone https://github.com/VahidMonfared/from-pixels-to-rules.git /content/2_Code
```

**2. Re-run the full pipeline (GPU)**

Open the notebooks in `notebooks/` in Colab with a GPU runtime and choose *Run all*. Install `requirements-demo.txt` for the image-level parts. The external-validation notebooks reuse the saved BRISC models (see Model weights).

| Logged environment | |
|---|---|
| Python | 3.13 |
| torch / torchvision | 2.14.1 / 0.29.1 |
| scikit-learn | 1.6.1 |
| scikit-image | 0.25.2 |
| segmentation-models-pytorch | 0.6.0 |
| GPUs | NVIDIA L4 (BRISC), NVIDIA T4 (external) |

Retraining on other hardware can change results slightly; the saved predictions reproduce the reported values exactly.

---

## ⚠️ Limitations

Image-level analysis without patient identifiers; dataset labels not verified by a radiologist; perceptual hashing can flag similar anatomy and miss transformed copies; no PMRAM pituitary images remained after screening; one teacher, one seed and one tree depth; external data from one country. See the paper for details.

## 📜 License

Code is released under the [MIT License](LICENSE). The license does not cover the datasets, which remain under their providers' terms.

## 🙏 Acknowledgements

This work began as a project for CS790 Computer Vision in AI at Boston University. The author thanks Professor Ming Zhang and Dr. Juan Shan, and the creators of BRISC 2025, BDNeuro-MRI and PMRAM for making their data public.

## ✉️ Contact

Please open a [GitHub issue](https://github.com/VahidMonfared/from-pixels-to-rules/issues) for questions about the code.
