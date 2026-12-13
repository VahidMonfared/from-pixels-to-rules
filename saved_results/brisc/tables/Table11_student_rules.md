|   Rule | IF                                                                                             | THEN       |   Test images |   Agreement (%) |   Accuracy (%) |
|-------:|:-----------------------------------------------------------------------------------------------|:-----------|--------------:|----------------:|---------------:|
|      1 | edge_dist ≤ 0.00391                                                                            | No tumor   |           143 |            97.9 |           97.9 |
|      2 | edge_dist > 0.00391 AND dist_center ≤ 0.205 AND rim_contrast ≤ 0.269                           | Glioma     |            40 |            77.5 |           77.5 |
|      3 | edge_dist > 0.00391 AND dist_center ≤ 0.205 AND rim_contrast > 0.269                           | Pituitary  |           349 |            79.4 |           79.4 |
|      4 | edge_dist > 0.00391 AND dist_center > 0.205 AND rim_contrast ≤ 0.296                           | Glioma     |           138 |            94.9 |           95.7 |
|      5 | edge_dist > 0.00391 AND dist_center > 0.205 AND rim_contrast > 0.296 AND heterogeneity ≤ 0.204 | Meningioma |           250 |            87.6 |           87.2 |
|      6 | edge_dist > 0.00391 AND dist_center > 0.205 AND rim_contrast > 0.296 AND heterogeneity > 0.204 | Glioma     |            80 |            55   |           55   |