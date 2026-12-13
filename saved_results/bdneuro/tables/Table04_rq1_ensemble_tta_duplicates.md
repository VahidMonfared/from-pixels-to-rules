| Model                                                            | Accuracy              | Macro F1              | AUC          | MCC          |
|:-----------------------------------------------------------------|:----------------------|:----------------------|:-------------|:-------------|
| Selected teacher (EfficientNet-B0) + flip TTA                    | 0.9920                | 0.9929                | 0.9994       | 0.9891       |
| Ensemble of all 1 final runs                                     | 0.9930                | 0.9938                | 0.9991       | 0.9904       |
| Ensemble of all 1 final runs + flip TTA (95% CI)                 | 0.9920 [0.986, 0.997] | 0.9929 [0.988, 0.997] | 0.9994       | 0.9891       |
| Selected teacher, excluding 7 test images duplicated in training | 0.9930                | 0.9938                | 0.9991       | 0.9904       |
| Best BRISC baseline, EfficientNet-B0 [1]                         | 0.9920                | 0.9926                | not reported | not reported |