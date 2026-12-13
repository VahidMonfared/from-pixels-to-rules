# From Pixels to Rules — results summary (generated automatically)

All numbers below were computed by the notebook on the official BRISC 2025 test set (n = 1,000) unless stated otherwise.
Published baselines: Fateh et al., BRISC, arXiv:2506.14318 (Tables 3 and 4).

## RQ1 — performance (H1: SUPPORTED)
* Selected teacher (EfficientNet-B0, chosen by validation): accuracy 0.9930 (95% CI 0.9870–0.9980), macro F1 0.9938, AUC 0.9991, MCC 0.9904.
* Best published BRISC baseline: EfficientNet-B0, accuracy 0.9920, macro F1 0.9926. Inside our 95% CI: True. Our point estimate higher: True.
* Ensemble of all final runs + flip TTA: accuracy 0.9900 (95% CI 0.9830–0.9960), macro F1 0.9912, MCC 0.9864.
* Teacher without the 7 test images duplicated in training: accuracy 0.9930.
* EfficientNet-B0: mean test accuracy 0.9920 ± 0.0017
* ResNet-50: mean test accuracy 0.9913 ± 0.0038

## U-Net segmentation
* Weighted tumor IoU 77.5%, Dice 84.9%, tumor+background mIoU 88.5% (BRISC U-Net 75.7%, SaberNet 80.6%; metric definition in the paper is ambiguous, see Table).
* Tumor detection on the test set: sensitivity 0.997, specificity 1.000 (no-tumor images with a false detection: 0.0%).

## RQ2 — fidelity (H2: NOT SUPPORTED)
* Feature set chosen on validation: B (area_pct, dist_midline, dist_center, vert_pos, edge_dist, eccentricity, solidity, rel_intensity, rim_contrast, heterogeneity, plane_axial, plane_coronal).
* Depth-4 student: agreement with teacher 84.2% (95% CI 81.8–86.4%; threshold 90%), fidelity R² 0.704 (threshold 0.70), accuracy vs. truth 84.2%.
* Sparse formula: 22 non-zero terms, agreement 88.6%.

```
Student decision tree (depth 4, min_samples_leaf=1) distilled from EfficientNet-B0
6 rules after merging leaves that predict the same class

Rule  1: IF edge_dist ≤ 0.00391 THEN No tumor   [training rows 4840, test images 143, agreement with teacher 97.9%]
Rule  2: IF edge_dist > 0.00391 AND dist_center ≤ 0.205 AND rim_contrast ≤ 0.269 THEN Glioma   [training rows 791, test images 40, agreement with teacher 77.5%]
Rule  3: IF edge_dist > 0.00391 AND dist_center ≤ 0.205 AND rim_contrast > 0.269 THEN Pituitary   [training rows 7743, test images 349, agreement with teacher 79.4%]
Rule  4: IF edge_dist > 0.00391 AND dist_center > 0.205 AND rim_contrast ≤ 0.296 THEN Glioma   [training rows 3084, test images 138, agreement with teacher 94.9%]
Rule  5: IF edge_dist > 0.00391 AND dist_center > 0.205 AND rim_contrast > 0.296 AND heterogeneity ≤ 0.204 THEN Meningioma   [training rows 4489, test images 250, agreement with teacher 87.6%]
Rule  6: IF edge_dist > 0.00391 AND dist_center > 0.205 AND rim_contrast > 0.296 AND heterogeneity > 0.204 THEN Glioma   [training rows 1553, test images 80, agreement with teacher 55.0%]
```

```
Sparse linear surrogate (C=0.01, 22 non-zero terms; terms with |standardised weight| < 0.005 not printed)
Predicted class = the class with the largest score

score_glioma = +1.18 -6.66·rim_contrast +1.7·rel_intensity +4.02·heterogeneity -1.41·vert_pos +0.644·dist_midline +0.425·edge_dist
score_meningioma = -0.273 -15.5·heterogeneity +4.38·dist_center +0.262·area_pct +1.05·rel_intensity +0.984·rim_contrast
score_no_tumor = +5.92 -6.74·solidity -2·rel_intensity
score_pituitary = +1.88 -7.12·dist_midline -5.4·dist_center -0.327·area_pct +4.31·vert_pos -0.722·rel_intensity +0.826·solidity -0.599·plane_coronal +0.441·eccentricity +0.949·heterogeneity

Test agreement with teacher: 88.6%  |  test accuracy vs. truth: 88.7%
```

## RQ3 — faithfulness (H3: NOT SUPPORTED)
* Median Grad-CAM energy inside the expert mask: 0.056 (needs > 0.5 for "most").
* Mean probability drop: tumor deleted 0.149 vs. random region 0.000; one-sided Wilcoxon p = 1.36e-21.

## RQ4 — mechanism
* Tumor area (% brain): best stage stage8 (R² 0.704; random-network control 0.304)
* Distance to midline: best stage stage8 (R² 0.696; random-network control 0.313)
* Rim contrast: best stage stage8 (R² 0.605; random-network control 0.144)
* Vertical position: best stage stage8 (R² 0.867; random-network control 0.249)

## Figures
* Figure 1 (Fig01_pipeline_flowchart.png): Pipeline. The black-box teacher (orange) is tuned only on the validation hold-out through a fixed list of pre-declared configurations (yellow diamond). The U-Net provides tumor masks for readable concept features; the glass-box student copies the teacher; Grad-CAM is checked against expert masks; linear probes and channel ablation open the network. Everything is scored once on the official BRISC test set.
* Figure 2 (Fig02_dataset_examples.png): Random training examples from each class (seeded). Yellow lines are the expert tumor masks; no-tumor images have no mask. The imaging plane is shown in brackets.
* Figure 3 (Fig03_class_distribution.png): Images per class in the official BRISC training (solid) and test (hatched) sets. The no-tumor class is the smallest test class (140 of 1,000), so macro F1 and MCC are reported in addition to accuracy.
* Figure 4 (Fig04_rq1_accuracy_vs_BRISC.png): Test accuracy of our teachers (blue, mean ± SD over seeds) and the published BRISC baselines (grey, mean ± SD over three runs, Fateh et al. Table 4). Same official test set; the BRISC training protocol is not published, so differences can also reflect training choices.
* Figure 5 (Fig05_teacher_training_curves.png): Training and validation curves of all final teacher runs (one line per seed).
* Figure 6 (Fig06_teacher_confusion_roc.png): Selected teacher (EfficientNet-B0) on the official test set: confusion matrix (counts and row-normalised recall) and one-vs-rest ROC curves.
* Figure 7 (Fig07_teacher_errors.png): Misclassified test images of the selected teacher (7 errors in total; first 7 shown). Yellow: expert tumor mask.
* Figure 8 (Fig08_unet_examples.png): U-Net predictions (cyan, dashed) versus expert masks (yellow) on the official segmentation test set, at the 10th, 50th and 90th percentile of per-image IoU for each tumor class (chosen by rule, not by hand).
* Figure 9 (Fig09_concept_features_by_class.png): Distribution of the 11 image-derived concept features per class (Gli = glioma, Men = meningioma, None = no tumor, Pit = pituitary). Boxes: interquartile range; line: median.
* Figure 10 (Fig10_rq2_depth_tradeoff.png): Student trees of increasing depth, fitted to the teacher on the same data. The pre-registered depth (4, dashed line) was fixed before seeing these numbers; deeper trees are shown only as a sensitivity analysis.
* Figure 11 (Fig11_student_tree.png): The distilled glass-box student (depth 4). Yellow: a yes/no question on one readable feature ('yes' = left). Colored leaves: the class the teacher is predicted to output, with the number of training rows. Test agreement with the teacher: 84.2%; fidelity R² 0.704.
* Figure 12 (Fig12_sparse_formula_weights.png): Weights of the sparse linear formula (per standard deviation of each feature). Empty cells are exactly zero. Positive weights push the score of that class up. The formula in original units is in rules/sparse_formula.txt.
* Figure 13 (Fig13_rq3_saliency_audit.png): RQ3 saliency audit on correctly classified tumor test images. Left: share of Grad-CAM (left violin) and Grad-CAM++ (right violin) energy inside the expert mask, versus chance (diamond). Middle: deletion curves. Right: probability drop after deleting the tumor versus a random region of equal size (one point per image).
* Figure 14 (Fig14_gradcam_panels.png): Grad-CAM and Grad-CAM++ on test images. Rows 1–3: for each tumor class, the correctly classified image whose Grad-CAM energy-in-mask is closest to the class median (a representative case, selected by rule). Last row: the image with the lowest energy (worst case). Yellow/white contour: expert mask; cyan: U-Net mask.
* Figure 15 (Fig15_rq4_layer_probes.png): Layer-wise linear probes (ridge regression on 2×2-pooled activations). Blue: trained teacher; grey dashed: the same architecture with random weights (control). R² below −0.2 is clipped for display.
* Figure 16 (Fig16_rq4_channel_ablation.png): Test accuracy after zeroing the channels of stage 'stage8' that the tumor-size probe relies on most, versus the same number of random channels. A larger drop for probe-selected channels means the size code is used by the classifier.

## Tables
* Table 1 (Table01_dataset_counts): BRISC 2025 images found by this notebook versus the counts published in the BRISC paper (Table 1), and expert masks linked to tumor images.
* Table 2 (Table02_validation_search_log): Every teacher configuration tried (seed 0), scored on the validation hold-out only. 'selected' marks the configuration used for the final 3-seed runs. The test set was not used.
* Table 3 (Table03_rq1_comparison_with_BRISC): Official BRISC test set (n = 1,000). Published baselines (mean ± SD of 3 runs) versus our teachers (mean ± sample SD over seeds) and the selected teacher with 95% bootstrap confidence intervals.
* Table 4 (Table04_rq1_ensemble_tta_duplicates): Pre-declared additional results on the official test set: flip test-time augmentation, the ensemble of all final runs (no weights fitted), and a sensitivity analysis without the test images that have an exact duplicate in the training set.
* Table 5 (Table05_teacher_per_class): Per-class test performance of the selected teacher (EfficientNet-B0).
* Table 6 (Table06_unet_vs_BRISC): U-Net (smp, resnet34 encoder) on the official BRISC segmentation test set, with the published BRISC values (Table 3, weighted by samples per class). The BRISC paper does not say whether its mIoU averages tumor only or tumor and background, so both are shown.
* Table 7 (Table07_unet_detection): Tumor detection by the U-Net on the official test set (a tumor is 'detected' when the largest predicted region has at least the validation-chosen number of pixels).
* Table 8 (Table08_feature_predicted_vs_expert): Agreement between concept features computed from U-Net-predicted masks and from expert masks (tumor images). High ρ means U-Net errors do not distort the readable features.
* Table 9 (Table09_student_selection_on_validation): Choice of the student's feature set and minimum leaf size on the validation set only (depth fixed at 4 before any result was seen).
* Table 10 (Table10_rq2_teacher_student): Proposal Table 4 completed: teacher, distilled student and controls on the official test set (n = 1,000). Student agreement 95% CI [0.818, 0.864]; student accuracy 95% CI [0.817, 0.863].
* Table 11 (Table11_student_rules): The student written as if-then rules, with the number of test images that reach each rule and how often the rule matches the teacher.
* Table 12 (Table12_rq3_saliency_audit): Saliency audit on correctly classified tumor test images against expert masks (mean [95% bootstrap CI]). Lower deletion AUC = probability falls faster when the most salient pixels are removed.
* Table 13 (Table13_rq3_region_deletion): Region-deletion test on correctly classified tumor test images: the region is replaced by the mean brain intensity.
* Table 14 (Table14_rq4_probes): Best probe per tumor property for the trained teacher versus the best stage of a random network.
* Table 15 (Table15_rq4_channel_ablation): Channel ablation in stage 'stage8' (test set, baseline accuracy 99.3%). Per-class recall after zeroing the top-probe channels.

## Run information
* Stage times (minutes since start): {'flowchart': 0.38, 'download': 3.0, 'index': 3.67, 'teachers trained': 57.77, 'teachers evaluated': 58.47, 'RQ1 done': 59.35, 'U-Net done': 73.55, 'features done': 80.82, 'RQ2 done': 117.56, 'RQ3 done': 120.21, 'RQ4 done': 121.21}
* Environment: {'python': '3.13.16', 'torch': '2.14.1+cu130', 'torchvision': '0.29.1+cu130', 'numpy': '2.4.6', 'pandas': '2.2.3', 'scikit-learn': '1.6.1', 'scikit-image': '0.25.2', 'matplotlib': '3.10.0', 'segmentation_models_pytorch': '0.6.0', 'gpu': 'NVIDIA L4'}
