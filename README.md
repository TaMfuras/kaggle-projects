# Kaggle Projects

Notebooks from my Kaggle work, with results and lessons learned. Kaggle profile: [mfundosisulu](https://www.kaggle.com/mfundosisulu)

| Project | Type | Result |
|---|---|---|
| [Credit card fraud (Playground S6E11)](credit-card-fraud-s6e11/) | Competition, binary classification (AUC) | 2,466 of about 3,690 teams; private AUC 0.94359 |
| [Airline passenger satisfaction](airline-satisfaction/) | Notebook, binary classification | Test AUC 0.99564 (blend); extends Daniel Appel's notebook with a Part 2 of my own |

## Credit card fraud (Playground S6E11)

| Submission | CV AUC | Public LB | Private LB |
|---|---|---|---|
| Baseline | 0.94523 | 0.94595 | 0.94191 |
| Tuned LightGBM blend | 0.94614 | 0.94691 | 0.94310 |
| LightGBM + CatBoost | 0.94624 | 0.94707 | 0.94347 |
| LightGBM + CatBoost + NN | 0.94627 | 0.94707 | 0.94342 |
| **3-seed LightGBM blend (final)** | **0.94679** | 0.94675 | **0.94359** |

Notebooks, in order: `01-lightgbm-baseline`, `02-lightgbm-catboost-blend`, `03-lightgbm-catboost-nn`, `04-multi-seed-lightgbm-blend`.

**Lessons**

1. **Trust CV over the public leaderboard.** The public leaderboard ranked the 3-seed blend below the 3-way blend (0.94675 vs 0.94707). CV ranked it first, and so did the private data (0.94359). Submitting both moved the final rank up 64 places.
2. **CV tracked the private data closely.** Each step beat the one before on both, apart from a near-tie between LightGBM + CatBoost and the 3-way blend.
3. **Know when modelling stops paying off.** Baseline to final added under 0.002 AUC, and the neural net added nothing on unseen data (0.94342 vs 0.94347 without it).

## Airline passenger satisfaction

Part 1 is [Daniel Appel's original notebook](https://www.kaggle.com/code/danielappel/airline-satisfaction-classification-analysis), kept unchanged. Part 2 is mine: proper validation on the official test file, gradient boosting, blending and an explanation of what drives satisfaction. Dataset: [Airline Passenger Satisfaction](https://www.kaggle.com/teejmahal20/airline-passenger-satisfaction) by teejmahal20.

| | Accuracy | AUC |
|---|---|---|
| Part 1's XGBoost, re-checked on the test file | 96.47% | 0.99553 |
| Part 2 best (blend) | 96.47% | 0.99564 |

Key finding: travel type, customer type and class drive satisfaction most, followed by inflight wifi and online boarding.

## Running the notebooks

Each notebook runs on Kaggle with the competition or dataset attached. Data is not stored in this repo; download it from the Kaggle pages linked in each notebook.
