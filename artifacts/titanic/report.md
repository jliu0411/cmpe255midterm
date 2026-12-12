# titanic results

Selected by training CV F1: random_forest.

Hold-out results:
```
        model  accuracy  balanced_accuracy  precision   recall       f1  roc_auc  average_precision
random_forest  0.809524           0.797028   0.797468 0.724138 0.759036 0.866274           0.822834
        dummy  0.585714           0.500000   0.000000 0.000000 0.000000 0.500000           0.414286
```

Agent interpretation (verify against metrics):
The evaluation results are fully computed and available, showing random_forest as the winner with solid cross-validation and holdout metrics compared to the dummy baseline, while noting observational data and demographic limitations without claiming causality.