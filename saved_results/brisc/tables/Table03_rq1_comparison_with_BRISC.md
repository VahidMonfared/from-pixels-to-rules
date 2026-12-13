| Model                                             | Accuracy              | Macro F1              | AUC                   | MCC                   | Source        |
|:--------------------------------------------------|:----------------------|:----------------------|:----------------------|:----------------------|:--------------|
| EfficientNet-B0 (BRISC paper [1])                 | 0.9920 ± 0.0000       | 0.9926 ± 0.0000       | not reported          | not reported          | published     |
| EfficientNet-B1 (BRISC paper [1])                 | 0.9903 ± 0.0042       | 0.9917 ± 0.0036       | not reported          | not reported          | published     |
| EfficientNet-B2 (BRISC paper [1])                 | 0.9837 ± 0.0049       | 0.9852 ± 0.0051       | not reported          | not reported          | published     |
| ResNet-50 (BRISC paper [1])                       | 0.9820 ± 0.0080       | 0.9834 ± 0.0072       | not reported          | not reported          | published     |
| ResNet-101 (BRISC paper [1])                      | 0.9809 ± 0.0092       | 0.9821 ± 0.0086       | not reported          | not reported          | published     |
| VGG16 (BRISC paper [1])                           | 0.9692 ± 0.0178       | 0.9714 ± 0.0162       | not reported          | not reported          | published     |
| VGG19 (BRISC paper [1])                           | 0.9629 ± 0.0044       | 0.9654 ± 0.0047       | not reported          | not reported          | published     |
| MobileNetV3 (BRISC paper [1])                     | 0.9442 ± 0.0142       | 0.9475 ± 0.0140       | not reported          | not reported          | published     |
| EfficientNet-B0 (ours, 3 seeds)                   | 0.9920 ± 0.0017       | 0.9930 ± 0.0015       | 0.9992 ± 0.0002       | 0.9891 ± 0.0024       | this notebook |
| ResNet-50 (ours, 3 seeds)                         | 0.9913 ± 0.0038       | 0.9924 ± 0.0034       | 0.9995 ± 0.0004       | 0.9882 ± 0.0052       | this notebook |
| Selected teacher: EfficientNet-B0 seed 0 (95% CI) | 0.9930 [0.987, 0.998] | 0.9938 [0.989, 0.998] | 0.9991 [0.998, 1.000] | 0.9904 [0.982, 0.997] | this notebook |