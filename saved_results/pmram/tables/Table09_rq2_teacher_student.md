| Model                                          |   Accuracy |   Macro F1 | AUC          | MCC          | Agreement w/ teacher   | Fidelity R²   |
|:-----------------------------------------------|-----------:|-----------:|:-------------|:-------------|:-----------------------|:--------------|
| Teacher EfficientNet-B0 (black box)            |      0.993 |     0.9938 | 0.9991       | 0.9904       | 1.0000                 | 1.0000        |
| Student tree, depth 4 (distilled, ours)        |      0.842 |     0.8589 | 0.9482       | 0.7875       | 0.8420                 | 0.7041        |
| control: same tree, no augmented queries       |      0.846 |     0.8635 | 0.9445       | 0.7913       | 0.8460                 | 0.7028        |
| control: same tree on true labels (no teacher) |      0.855 |     0.8716 | 0.9439       | 0.8022       | 0.8550                 | —             |
| upper bound: student with expert-mask features |      0.796 |     0.8202 | 0.9333       | 0.7277       | 0.7940                 | 0.6431        |
| Best BRISC baseline, EfficientNet-B0 [1]       |      0.992 |     0.9926 | not reported | not reported | —                      | —             |