# adult_income results

Selected by training CV F1: random_forest.

Hold-out results:
```
        model  accuracy  balanced_accuracy  precision   recall       f1  roc_auc  average_precision
random_forest  0.865826           0.781191   0.775215 0.618844 0.688259 0.916334           0.799056
        dummy  0.760660           0.500000   0.000000 0.000000 0.000000 0.500000           0.239340
```

Agent interpretation (verify against metrics):
The evaluation results identify random_forest as the winning model with an accuracy of 0.8658 and ROC AUC of 0.9163 on the holdout set, outperforming the dummy baseline. Limitations such as observational data, duplicate removal, and potential demographic bias are noted without claiming causality.