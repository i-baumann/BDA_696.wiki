# Modeling

## Strategy

I use principal component analysis, some manual variable selection, and different train/test splits and a cross validation technique to select variables for the final models.

I run the same models in three different groups based on variable selection and data splitting:

1. A PCA group
2. A group with a simple train/test split with hand-picked variables
3. A group 3-fold time series train/test split with hand-picked variables.

For each group I use a [random forest](https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.RandomForestClassifier.html) model, a basic [logistic regression](https://scikit-learn.org/stable/modules/generated/sklearn.linear_model.LogisticRegression.html) model, [SVM](https://scikit-learn.org/stable/modules/svm.html), [k-nearest neighbors](https://scikit-learn.org/stable/modules/generated/sklearn.neighbors.KNeighborsClassifier.html) with 3 neighbors, [decision tree classification](https://scikit-learn.org/stable/modules/generated/sklearn.tree.DecisionTreeClassifier.html), [linear discriminant analysis](https://scikit-learn.org/stable/modules/generated/sklearn.discriminant_analysis.LinearDiscriminantAnalysis.html), and [XGBoost](https://xgboost.ai/).


## Concerns with test data leakage

During initial modeling I was an idiot and replaced missing values with variable medians from the entire dataset. I was also doing typical random train/test splits with [train_test_split](https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.train_test_split.html), which is probably not appropriate for these data.

All final modeling scripts split the data before filling missing values in the train/test subsets independently. In `pca_models.py` and `non-pca_models.py` I use a simple custom splitting strategy, where I simply split off the first 70% of the predictor and response dataframes as the training sets, leaving the remaining 30% for testing. `non-pca_models.py` uses [TimeSeriesSplit](https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.TimeSeriesSplit.html) with 3 folds. This essentially does the same thing as the simple custom method, but with random splits in a [K-fold](https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.KFold.html#sklearn.model_selection.KFold) variation. I use three folds, with results being qualitatively if not quantitatively similar to results from the simple custom method.

## Principal component analysis

During the feature engineering process, `brute_force.py` performs a [PCA](https://scikit-learn.org/stable/modules/generated/sklearn.decomposition.PCA.html) of continuous variables and outputs results of the top principal components that, cumulatively, explain < .99 of the variation in the training set produced by the 70% simple custom split detailed in the data leakage section as well as the variable composition of those components. The script produces `top_PCA.html`, which reports the top components and their explained variances, as well as `PCA_contributors.html`, which includes a color-coded table of the variable contributions to each component listed in the `top_PCA.html` report.

I arbitrarily use 90% variance explained as a cutoff for selecting principal components. The top four principal components explain around 92% of the variance in the data, so I use those components. There are very few variables that contribute to those components (see `PCA_contributors.html`) and most of them are 30- and 100-day versions of the same base variable. Because these pairs are highly correlated, I select only one for inclusion in the PCA models (e.g., both `diff_start_tot_pitches_30` and `diff_start_tot_pitches_100` contribute to the first component, so I select only one - results aren't sensitive to which versions of the variables are selected).

Only three variables (`diff_start_tot_pitches_30`, `diff_pen_tot_pitches_100`, and `temperature`) contribute significantly to the top four principal components. `wind` somewhat (but pretty minimally) contributes to the fourth component, so I add it in for good measure.

Perhaps unsurprisingly given the number and types of variables, the models using the PCA-selected variables are pretty terrible. MORE HERE