# UNSW-NB15 (sampled subset for a course project)

Stratified random samples of the official UNSW-NB15 training/testing sets,
used for the *Introduction to AI* term project (network intrusion detection, 10-class `attack_cat`).

| File | Rows | Source file |
|---|---|---|
| `unsw_nb15_training_sample.csv` | 24,000 | `UNSW_NB15_training-set.csv` (175,341 rows) |
| `unsw_nb15_testing_sample.csv` | 6,000 | `UNSW_NB15_testing-set.csv` (82,332 rows) |

- Sampling: stratified by `attack_cat`, original class proportions kept, `random_state=2026`.
- Columns are unchanged from the original files.

## Source and license
- Dataset page: https://research.unsw.edu.au/projects/unsw-nb15-dataset
- Created by Nour Moustafa and Jill Slay, Cyber Range Lab, UNSW Canberra.
- License (from the dataset page): "Free use of the UNSW-NB15 dataset for academic research purposes is hereby granted in perpetuity. Use for commercial purposes should be agreed by the authors."
- This subset is shared only for non-commercial, academic (course) use.

## Citations
1. Moustafa, N., & Slay, J. "UNSW-NB15: a comprehensive data set for network intrusion detection systems (UNSW-NB15 network data set)." MilCIS 2015, IEEE.
2. Moustafa, N., & Slay, J. "The evaluation of Network Anomaly Detection Systems: Statistical analysis of the UNSW-NB15 dataset and the comparison with the KDD99 dataset." Information Security Journal: A Global Perspective (2016): 1-14.
3. Moustafa, N., et al. "Novel geometric area analysis technique for anomaly detection using trapezoidal area estimation on large-scale networks." IEEE Transactions on Big Data (2017).
4. Moustafa, N., et al. "Big data analytics for intrusion detection system: statistical decision-making using finite dirichlet mixture models." Data Analytics and Decision Support for Cybersecurity, Springer, 2017, 127-156.
5. Sarhan, M., Layeghy, S., Moustafa, N., & Portmann, M. "NetFlow Datasets for Machine Learning-Based Network Intrusion Detection Systems." BDTA 2020 / WiCON 2020, Springer.
