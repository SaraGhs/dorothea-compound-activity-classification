# DOROTHEA Compound-Activity Classification

A reproducible educational comparison of a prior/majority baseline, balanced logistic regression and a PyTorch multilayer perceptron on the UCI DOROTHEA benchmark. This is an AI-assisted portfolio refresh of earlier MLP coursework, not a claim of reproducing the original assignment results or conducting experimental drug discovery.

## Question and data

How do simple and neural classifiers compare on a sparse, imbalanced compound-activity benchmark when preprocessing and model selection are isolated from final evaluation?

Source: [UCI DOROTHEA](https://archive.ics.uci.edu/dataset/169/dorothea). Compounds are represented by 100,000 binary features; original +1 means active (thrombin binding), mapped to 1; -1 means inactive, mapped to 0. Archive and member hashes are recorded in `results/provenance.json` and `results/dataset_audit.json`.

| Official partition | Rows | Active | Role in this workflow |
| --- | ---: | ---: | --- |
| Training | 800 | 78 | 640 fit rows + 160 internal selection rows |
| Validation | 350 | 34 | Reserved final evaluation; not used for model selection |
| Test | 800 | Unknown | Score export only; no test-label metrics |

The audit found no empty rows, repeated feature indices, within-partition duplicate feature rows or exact cross-partition feature matches. This does not establish compound or scaffold independence: usable scaffold IDs are not available in this workflow. The 350-row evaluation partition must not be described as the official test set.

## Methods and selection

Seed 42 fixes a stratified 640/160 development split. The fit set contains 62 active and 578 inactive compounds; the selection set contains 16 active and 144 inactive compounds. Constant-feature filtering fits on the 640 rows only, retaining 85,585 features. Training-only TruncatedSVD reduces these to 50 components, followed by training-only component scaling. The SVD explained-variance ratio sum is approximately 0.1801. Sparse SVD is a documented change from the old notebook's dense PCA; no full 100,000-column dense expansion is used.

- Prior baseline: training-class priors; at threshold 0.5 it predicts inactive for every row.
- Logistic regression: C=1, balanced class weights, fixed 0.5 threshold.
- MLP: 50 inputs, hidden layers 12 and 72, ReLU, dropout 0.2, one logit; Adam 0.001, batch size 64, 100 epochs on CPU. Logits and binary targets share shape `(batch,)`, explicitly checked before BCE calculations. Training uses positive weight 578/62; checkpoint selection uses unweighted internal BCE.

The MLP checkpoint is epoch 66, with minimum internal BCE 0.141484. Its saved-state reload matched selection logits in the user's run. Logistic regression was selected before final evaluation by internal average precision (AP): logistic 0.800791 versus MLP 0.725168 and baseline 0.100000. Internal checkpoint/model selection reuse the same small selection partition, so these are development scores rather than unbiased final estimates. No model was refitted on selection rows or switched after final evaluation.

## Final evaluation: 350 official validation rows

| Model | AP | ROC-AUC | Balanced accuracy | Active precision | Active recall | Active F1 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Prior baseline | 0.0971 | 0.5000 | 0.5000 | 0.0000 | 0.0000 | 0.0000 |
| Logistic regression (selected) | 0.7329 | 0.9083 | 0.7815 | 0.7143 | 0.5882 | 0.6452 |
| MLP | 0.7223 | 0.9332 | 0.8419 | 0.7742 | 0.7059 | 0.7385 |

Logistic regression remains the selected model under the predefined rule. It has slightly higher final AP, while the MLP has higher ROC-AUC and active recall/F1 at the fixed threshold in this partition. This is a metric-dependent comparison, not evidence of a universally superior model.

The selected logistic model correctly identifies 20 of 34 active compounds, misses 14 and produces 8 false positives. The MLP identifies 24 of 34, misses 10 and produces 7 false positives. The baseline's 90.29% ordinary accuracy conceals zero active recall; accuracy alone is therefore insufficient. Full metrics and confusion counts are saved in `results/final_evaluation_metrics.csv`.

![Final evaluation confusion matrices](results/confusion_matrices.png)
![MLP checkpoint selection](results/MLP_selection_loss.png)
![Precision-recall comparison](results/precision_recall.png)

AP is average precision, not trapezoidal PR-AUC. The reviewed PR plot uses a horizontal prevalence/AP reference for the constant-score baseline; the original straight-line rendering between its two PR endpoints can visually suggest ranking ability it does not have. This presentation correction changes no prediction or metric. The original figure remains in `review/precision_recall_original.png`, and the archived executed notebook preserves its original output. The cleared rerun copy includes the display correction.

## Reproducibility

- [Executed notebook](notebooks/DOROTHEA_Executed.ipynb): six executed code cells, matching the supplied starter, with no stored errors.
- [Reviewed rerun notebook](notebooks/DOROTHEA_Rerun.ipynb): same analysis with cleared outputs and the PR display correction.
- `results/`: provenance, sparse-data audit, environment, split membership, settings, training history, selection/final predictions, metrics and unlabelled-test scores.
- `review/VERIFICATION.json`: independent prediction-based metric recalculation, selection/split checks and artifact verification.

Open the rerun notebook in a standard Colab CPU runtime and run sections in order. The source archive is approximately 5 MB and is hash-checked. Exact package versions used are in `results/environment.json`; fixed seeds do not guarantee bitwise identity across versions/platforms. Use a new output folder when comparing reruns and keep the reviewed repository documents.

Three model/preprocessing artifacts are kept separately with sizes/hashes in `results/artifact_manifest.json`. They are not included in normal Git uploads; rerunning regenerates them. Keep the local artifact archive. Only load trusted model/joblib files.

The reviewer independently recomputed all reported final metrics and internal AP from saved predictions and checked all three artifact hashes. Model objects were not deserialized, and the complete training/preprocessing pipeline was not independently rerun during this review. The notebook's reload result is distinguished from independent reviewer inference.

## Limits and contribution

One development split, one MLP seed and only 34 positives in final evaluation limit precision and generalization. No confidence intervals, chemical scaffold split, probability calibration, experimental validation or comprehensive hyperparameter search is provided. Dimensionality reduction may discard informative signals. Class weighting affects scores and the fixed-threshold operating point. The 800 official test rows are unlabelled; no test accuracy, AP or AUC is claimed.

This is educational benchmark classification, not clinical deployment or validated drug discovery. See [Personal contribution](PERSONAL_CONTRIBUTION.md). Source data and reuse terms are documented on the UCI page and in the bundled dataset documentation; no unrelated software licence is inferred from dataset terms.
