---
short: "Re-CDEP"
summary: "Keras reimplementation of an ICML 2020 paper. Won a cash award in the DagsHub ML Reproducibility Challenge."
title: "Re-CDEP: ML Reproducibility Challenge Winner"
excerpt: "Reimplemented an ICML 2020 paper in Keras, winning the Dagshub ML Reproducibility cash award for work on trustworthy machine learning with skin cancer images"
header:
  teaser: assets/images/projects/re-cdep-thumb.jpg  # Add if you have a thumbnail
---

## Re-CDEP: ML Reproducibility Challenge

### Overview

* Won a cash award for successfully reimplementing "Interpretations are Useful: Penalizing Explanations to Align Neural Networks with Prior Knowledge", an ICML 2020 paper, in Keras.

* Involved training models to align them with desired explanations, so that they do not learn spurious correlations

* Modalities included images (ISIC skin cancer dataset, DecoyMNIST) and tabular data (COMPAS dataset)

* Required writing PyTorch’s `unpool` function from scratch in Tensorflow. This later became a patch pushed to the Tensorflow Addons repository


### Links
- Dagshub Repository [Re-CDEP](https://dagshub.com/ShaileshSridhar2403/Re-CDEP) 
- Github Repository [Re-CDEP](https://github.com/ShaileshSridhar2403/Re-CDEP) 
- Announcement [Dagshub Reproducibility Challenge](https://dagshub.com/blog/announcing-the-dagshub-ml-reproducibility-challenge)