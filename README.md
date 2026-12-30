# Bioprinted line quality classification

Classifies printed lines as good or defective from images.

**Method:** Gaussian blur, Otsu threshold, line width features, random forest.

**Data:** synthetic images generated in the notebook, not real bioprints.

**Evaluation:** 5-fold cross-validation on 300 good and 300 defective images for each setting.

| Width change | Recall (noise 15) | Recall (noise 50) |
|---|---|---|
| 30% | 1.00 | 1.00 |
| 20% | 1.00 | 1.00 |
| 10% | 0.97 | 0.95 |
| 5% | 0.58 | 0.64 |

**Limitations:** straight lines; even contrast; fixed defect length; only recall reported; not tested on real images.

**Future work:** report precision, add curved lines and uneven lighting, and test on real printed lines.
