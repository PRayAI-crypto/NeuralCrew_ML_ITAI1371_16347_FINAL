# NeuralCrew | ITAI 1371 final project

Binary Telco churn classification. Run the combined notebook from the repository root with the CSV present. The data/ and reports/ folders preserve midterm outputs; final_reports/ contains final results.

The preserved midterm uses a 70/30 split (4,930/2,113). The final independently uses a stratified 70/15/15 split (4,930/1,056/1,057). Final pipelines fit imputation, one-hot encoding and scaling on training only; they do not reuse midterm engineered features, square-root transforms or oversampling. Earlier exploratory exposure to the full dataset limits claims of a completely unseen test set.

Top three by validation F1: Logistic Regression, K-Nearest Neighbors and Gradient Boosting. Equal-weight soft voting is compared with Bayesian averaging using equal priors and validation Bernoulli likelihoods. Posterior weights are 0.89704, approximately zero, and 0.10296 respectively. Reusing validation for selection and weighting can make validation scores optimistic.

Logistic Regression leads validation F1 (0.61825) and test F1 (0.59960); Bayesian averaging is close (0.61770 and 0.59592). SVC has the lowest F1 on both splits (0.57025 and 0.51868), with low recall (0.49286 and 0.41993). Its higher precision does not offset missed churners. A regularized linear model may suit encoded customer attributes; this is a plausible explanation, not a proven cause. Neither ensemble improves test F1 over Logistic Regression. Bayesian averaging has slightly higher test accuracy and ROC-AUC, so the ranking depends on the metric.

Dataset: https://www.kaggle.com/datasets/blastchar/telco-customer-churn

Individual journals are self-reported. Confirm contribution claims and the oversampling clarification with team members before submission.
