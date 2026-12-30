\# Bioprinted line quality classification



Classifies printed lines as good or defective using OpenCV width

features and a random forest.



\*\*Data:\*\* synthetic images generated in the notebook, not real bioprints.



\*\*Results\*\* (5-fold cross-validation recall for defective lines):



| Width change | Noise 15 | Noise 50 |

|---|---|---|

| 30% | 1.00 | 1.00 |

| 20% | 1.00 | 1.00 |

| 10% | 0.97 | 0.95 |

| 5% | 0.58 | 0.64 |



\*\*Limitations:\*\* straight lines, even contrast, defects 30 px long,

only recall reported for the stress test, not tested on real images.

