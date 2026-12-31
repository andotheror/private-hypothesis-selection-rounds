# The Round Complexity of Locally Private Hypothesis Selection

[Paper](main.pdf) | [Paper page](https://mltheory.dev/p/private-hypothesis-selection-rounds.html) | [DOI](https://doi.org/10.5281/zenodo.25826935)

Given k candidate distributions, how much interaction is necessary to privately select one nearly as close to the population as the best candidate? We prove that log* k+O(1) rounds suffice and log* k-O(1) are necessary for linear sample complexity at fixed accuracy, privacy and confidence. More generally, a lower bound with the r-fold iterated logarithm of k in r rounds is attained with one additional round. The approximation factor is 13+γ, or 9+γ with at most r+2 rounds, for any fixed γ>0. The constants are uniform in r. The algorithm uses a common set of events to make the surviving candidates concentrate on every test, with a small exceptional set that can depend on the test. One further event per candidate, chosen before observing any answers in the round, then suffices for a large reduction. The lower bound allows arbitrary local randomizers. With more interaction we attain factor three using the optimal number of users up to constants. We vary the confidence of each comparison according to the two candidates' previous wins and charge its cost to the loser.

Keywords: hypothesis selection, local differential privacy, batch complexity, statistical queries
