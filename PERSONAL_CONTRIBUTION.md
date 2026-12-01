# Personal Contribution

I executed a guided, AI-assisted DOROTHEA data audit and classifier comparison in Google Colab, then supplied the executed notebook, predictions, training history and saved artifacts for review. This refresh relates to earlier MLP coursework but uses a newly documented evaluation protocol rather than inheriting old assignment scores.

The supplied workflow defines the sparse parser, training-only feature filtering/SVD/scaling, internal split, class weighting, shape checks, checkpoint selection, baseline comparison and final evaluation. I do not claim independent design of those methods or independent authorship of all analysis code. The reviewed notebook records the actual execution and outputs.

The observed result is a metric-dependent comparison: logistic regression was selected by internal AP and remains the selected model; the MLP has higher final recall/F1 at threshold 0.5. The official validation partition is reserved for final evaluation in this workflow, while official test labels are unavailable. This project does not establish experimental drug discovery, chemical scaffold generalization or clinical validity.

Publication documentation and the constant-baseline precision-recall display correction were prepared with AI assistance after review. Predictions, model settings and reported metrics were unchanged by the plot correction.
