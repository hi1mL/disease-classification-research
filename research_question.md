# **Research Question:**
*To what extent does a chest X-ray classifier's predictive performance depend on institution-specific image characteristics and treatment-related shortcuts, rather than disease-relevant features, as measured by cross-institutional generalization and performance stratified by treatment status?*

## Hypotheses

1. Models trained on one institution will exhibit worse performance on external institutions compared with their own internal test performance
2. Images contain institution-unique characteristics that can be learned by a separate classifier
3. Pneumothorax classification performance will differ between images with and without chest tubes, possibly indicating a reliance on treatment-associated visual features
