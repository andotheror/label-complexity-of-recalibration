# How Many Labels Does Recalibration Need? The Price of Keeping the Brier Score

[Paper](main.pdf) | [Paper page](https://andotheror.github.io/p/how-many-labels-does-recalibration-need.html) | [DOI](https://doi.org/10.5281/zenodo.25737296)

How many labels are needed to recalibrate a classifier without losing accuracy?

A classifier outputs probabilities for K classes, and new labels are used to correct them. The result should have calibration error at most ε and a Brier score at most D worse than before, with no assumption on the classifier. For fixed K and ε² ≤ D the paper shows that D^(−(K−1)/2) ε^(−2) labels are necessary and sufficient up to constants, which is ε^(−(K+1)) for D = ε². Calibration alone needs only ε^(−2) labels.

Keywords: calibration, recalibration, uncertainty quantification, histogram binning, Brier score, proper scoring rules, CRPS, distributional regression, sample complexity, minimax lower bounds, temperature scaling
