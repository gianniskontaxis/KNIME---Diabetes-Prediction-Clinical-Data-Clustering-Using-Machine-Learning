# Diabetes Prediction and Patient Clustering with KNIME

**National Technical University of Athens (NTUA)**

This project uses the Pima Indians Diabetes dataset to explore two questions.

- How accurately can four machine learning models predict diabetes status from clinical measurements?
- When the diagnosis is hidden, do patients with similar measurements form groups that reflect diabetes status?

The dataset contains **768 patient records** with **eight predictors** and a binary diabetes label. The workflow uses KNIME Analytics Platform and its WEKA integration for both supervised classification and unsupervised clustering.

## Classification results

Naive Bayes achieved the highest accuracy on the held-out test set, correctly classifying **120 of 154 records (77.92%)**. It made one more correct prediction than k-nearest neighbors, so the two models performed similarly on this split.

| Model | Correct predictions | Test accuracy |
| --- | ---: | ---: |
| **Naive Bayes** | **120 / 154** | **77.92%** |
| k-Nearest Neighbors (k-NN) | 119 / 154 | 77.27% |
| Single-layer Perceptron | 116 / 154 | 75.32% |
| Decision Tree | 113 / 154 | 73.38% |

These results come from one held-out test set. They do not establish clinical effectiveness.

## Data preparation and validation

1. **Explore the data.** Use summary statistics, box plots and scatter plots to examine feature ranges, class balance and differences between groups.
2. **Identify missing values.** Treat zero values for glucose, blood pressure, skin thickness, insulin and BMI as missing.
3. **Reserve a test set.** Split the records into 614 for development and 154 for testing, preserving the proportion of each class.
4. **Compare models.** Use stratified 10-fold cross-validation on the development set. Calculate imputation medians and any scaling parameters on each training fold, then apply them to the validation fold to prevent data leakage.

## Model tuning and evaluation

| Model | Settings explored |
| --- | --- |
| k-NN | Number of neighbors, distance weighting and feature scaling. An automated search tested 26 odd values of k from 1 to 51. |
| Decision Tree | Minimum records per node, pruning and split criteria |
| Naive Bayes | Different subsets of clinical predictors |
| Single-layer Perceptron | Learning rate and number of training epochs |

The workflow compares training and cross-validation results to investigate overfitting and underfitting. Evaluation uses confusion matrices, accuracy, F1-score, sensitivity, specificity and the area under the ROC curve (AUC).

### How the decision threshold affects predictions

The workflow tests six Naive Bayes probability thresholds from 0.10 to 0.50. Lowering the threshold flags more records as positive. This can reduce missed cases while increasing false alarms. Comparing sensitivity and specificity makes that trade-off visible.

## Patient clustering

The clustering analysis uses five standardized clinical features. It excludes diabetes labels when forming clusters and uses them afterward to compare the proportion of positive cases in each group.

- **K-means** explores how the number of clusters and the choice of initial centroids affect patient groups.
- **Hierarchical clustering** compares single, average, complete and Ward linkage using dendrograms and silhouette scores.
- **DBSCAN** varies the neighborhood radius and minimum number of points to examine how dense groups form and which records are classified as noise.

## Run the workflow

1. Install KNIME Analytics Platform 5.x and the WEKA Data Mining Integration extension.
2. Import `ML_Assignment.knwf` into KNIME.
3. Open the **CSV Reader** node and update its local file path to point to `pima_indians_diabetes.txt`. Check that the preview shows eight predictors and the `Class` column.
4. Execute the workflow. In Part D, open the **Scorer** and **ROC Curve** nodes to inspect test results. Part E contains the clustering analysis and Part F contains the threshold comparison.
