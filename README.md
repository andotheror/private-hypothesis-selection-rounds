# The Round Complexity of Locally Private Hypothesis Selection

[Paper](main.pdf) | [Paper page](https://mltheory.dev/p/private-hypothesis-selection-rounds.html) | [DOI](https://doi.org/10.5281/zenodo.25770204)

How many rounds of interaction are needed for locally private hypothesis selection with a linear number of samples?

Given k candidate distributions, the goal is to select a candidate whose total variation distance from the population is close to the best available distance. For fixed privacy, accuracy and confidence parameters, the necessary and sufficient number of rounds for linear sample complexity is log* k up to an additive constant. This iterated logarithm counts how many times one takes logarithms to reach a constant. The selection algorithm concentrates candidates on a shared family of tests before applying one additional test per survivor. The lower bound allows arbitrary local randomizers.

Keywords: local differential privacy, hypothesis selection, total variation distance, round complexity, interactive protocols
