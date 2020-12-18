# Modeling

![](https://metsmerizedonline.com/wp-content/uploads/2012/12/simpsons-sabermetrics.jpg)

## Strategy

I use principal component analysis, some manual variable selection, and different train/test splits and a cross validation technique to select variables for the final models.

I run the same models in three different groups based on variable selection and data splitting:

1. A PCA group
2. A group with a simple train/test split with hand-picked variables
3. A group 3-fold time series train/test split with hand-picked variables.

For each group I use a [random forest](https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.RandomForestClassifier.html) model, a basic [logistic regression](https://scikit-learn.org/stable/modules/generated/sklearn.linear_model.LogisticRegression.html) model, [SVM](https://scikit-learn.org/stable/modules/svm.html), [k-nearest neighbors](https://scikit-learn.org/stable/modules/generated/sklearn.neighbors.KNeighborsClassifier.html) with 3 neighbors, [decision tree classification](https://scikit-learn.org/stable/modules/generated/sklearn.tree.DecisionTreeClassifier.html), and [linear discriminant analysis](https://scikit-learn.org/stable/modules/generated/sklearn.discriminant_analysis.LinearDiscriminantAnalysis.html). 

I also used [XGBoost](https://xgboost.ai/) for the second and third groups. Based on the performance of everything else in the first model I decided it wouldn't be worth the time and effort to implement XGBoost and tune it in the first group.

## Splitting the data and concerns with test data leakage

During initial modeling I was an idiot and replaced missing values with variable medians from the entire dataset. I was also doing typical random train/test splits with [train_test_split](https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.train_test_split.html), which is probably not appropriate for these data.

All final modeling scripts split the data before filling missing values in the train/test subsets independently. In `pca_models.py` and `non-pca_models.py` I use a simple custom splitting strategy, where I simply split off the first 70% of the predictor and response dataframes as the training sets, leaving the remaining 30% for testing. `non-pca_models.py` uses [TimeSeriesSplit](https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.TimeSeriesSplit.html) with three folds. This essentially does the same thing as the simple custom method, but with random splits in a [K-fold](https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.KFold.html#sklearn.model_selection.KFold) variation. I use three folds, with results being qualitatively if not quantitatively similar to results from the simple custom method.

In all cases, data are L2 [normalized](https://scikit-learn.org/stable/modules/generated/sklearn.preprocessing.normalize.html) after splitting.

## Principal component analysis

During the feature engineering process, `brute_force.py` performs a [PCA](https://scikit-learn.org/stable/modules/generated/sklearn.decomposition.PCA.html) of continuous variables and outputs results of the top principal components that, cumulatively, explain < .99 of the variation in the training set produced by the 70% simple custom split detailed in the data leakage section as well as the variable composition of those components. The script produces `top_PCA.html`, which reports the top components and their explained variances, as well as `PCA_contributors.html`, which includes a color-coded table of the variable contributions to each component listed in the `top_PCA.html` report.

I arbitrarily use 90% variance explained as a cutoff for selecting principal components. The top four principal components explain around 92% of the variance in the data, so I use those components. There are very few variables that contribute to those components (see `PCA_contributors.html`) and most of them are 30- and 100-day versions of the same base variable. Because these pairs are highly correlated, I select only one for inclusion in the PCA models (e.g., both `diff_start_tot_pitches_30` and `diff_start_tot_pitches_100` contribute to the first component, so I select only one - results aren't sensitive to which versions of the variables are selected).

Only three variables (`diff_start_tot_pitches_30`, `diff_pen_tot_pitches_100`, and `temperature`) contribute significantly to the top four principal components. `wind` somewhat (but pretty minimally) contributes to the fourth component, so I add it in for good measure.

Perhaps unsurprisingly given the number and types of variables, the models using the PCA-selected variables are pretty terrible. 

<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Brier Score</th>
      <th>Precision</th>
      <th>Recall</th>
      <th>F1</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>Random Forest</th>
      <td>0.486763</td>
      <td>0.510151</td>
      <td>0.513237</td>
      <td>0.508509</td>
    </tr>
    <tr>
      <th>Logistic</th>
      <td>0.478521</td>
      <td>0.511331</td>
      <td>0.521479</td>
      <td>0.367439</td>
    </tr>
    <tr>
      <th>SVM</th>
      <td>0.478272</td>
      <td>0.750529</td>
      <td>0.521728</td>
      <td>0.358026</td>
    </tr>
    <tr>
      <th>KNN</th>
      <td>0.497752</td>
      <td>0.500429</td>
      <td>0.502248</td>
      <td>0.500445</td>
    </tr>
    <tr>
      <th>Decision Trees</th>
      <td>0.500250</td>
      <td>0.499070</td>
      <td>0.499750</td>
      <td>0.499287</td>
    </tr>
    <tr>
      <th>LDA</th>
      <td>0.478022</td>
      <td>0.520347</td>
      <td>0.521978</td>
      <td>0.369776</td>
    </tr>
    <tr>
      <th>Gaussian Naive Bayes</th>
      <td>0.484266</td>
      <td>0.493737</td>
      <td>0.515734</td>
      <td>0.410940</td>
    </tr>
  </tbody>
</table>

## Simple test/train split with hand-picked variables

In the hackiest result of the entire project, I found that running a simple linear regression (and logit) of all features did the best job of picking variables for the final model to start with. Turns out Gauss was a pretty smart guy. In what I would call a Not Very Reproducible Process, I simply picked the variables that had significant p-values (for alpha = 0.05) and then selectively added other features that ranked highly in difference with mean of response based on how they contributed to the linear model's MSE and the ML models' accuracy scores while keeping an eye out for strong correlations between features. I can't really document my decision process for all this since most of it happened between the hours of 12 AM and 2 AM on any given day in mid December, but you can see the final variables in `non-pca_models.py` and `non-pca_models_time.py`. Interestingly, very few of the creative features made the cut. Most of the final features that performed relatively well are sabermetric statistics or game averages.

Not many of the features had joint relationships as evidenced by the brute-force difference with mean of response (DMR) plots, and many of them that did were individually ranked highly in terms of DMR. I ended up combining only six features into three variables, since performance diminished quickly going down the list of feature pairs ranked by joint DMR.

### General results

<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Brier Score</th>
      <th>Precision</th>
      <th>Recall</th>
      <th>F1</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>Random Forest</th>
      <td>0.282468</td>
      <td>0.717924</td>
      <td>0.717532</td>
      <td>0.716616</td>
    </tr>
    <tr>
      <th>Logistic</th>
      <td>0.273227</td>
      <td>0.726952</td>
      <td>0.726773</td>
      <td>0.726115</td>
    </tr>
    <tr>
      <th>SVM</th>
      <td>0.269481</td>
      <td>0.730647</td>
      <td>0.730519</td>
      <td>0.729934</td>
    </tr>
    <tr>
      <th>KNN</th>
      <td>0.323427</td>
      <td>0.676428</td>
      <td>0.676573</td>
      <td>0.675750</td>
    </tr>
    <tr>
      <th>Decision Trees</th>
      <td>0.370130</td>
      <td>0.629543</td>
      <td>0.629870</td>
      <td>0.629600</td>
    </tr>
    <tr>
      <th>LDA</th>
      <td>0.276973</td>
      <td>0.723241</td>
      <td>0.723027</td>
      <td>0.722307</td>
    </tr>
    <tr>
      <th>XGBoost</th>
      <td>0.268731</td>
      <td>0.731576</td>
      <td>0.731269</td>
      <td>0.730547</td>
    </tr>
    <tr>
      <th>Gaussian Naive Bayes</th>
      <td>0.309690</td>
      <td>0.690076</td>
      <td>0.690310</td>
      <td>0.689993</td>
    </tr>
  </tbody>
</table>

In general, the F1 score tops out around .73. SVM and XGBoost basically tied, with the random forest, linear discriminant analysis, and logistic models coming in close seconds.. K-nearest neighbor and the decision tree classifier were much further behind in the .60s.

### XGBoost

Without any tuning, XGBoost performed as well as the random forest model. I spent a day tuning it and was able to get it just on par with SVM. While I only spent a day tuning - so I'm sure XGBoost could be tuned to do a bit better - it really seemed to be topping out around .73.

To tune, I used [randomized searching](https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.RandomizedSearchCV.html) to get the final parameters for the XGBoost model. This was a highly me-tinkering-with-things-and-praying-I-wasn't-finding-local-max's process, so I simply passed the final parameters to the model and commented out the randomized grid searching lines in the final script since there's no further need to run it locally. Generally, though, I started with a relatively wide net for the parameters and manually narrowed down over successive runs.

For at least this project, it doesn't seem worth it to go through the effort of using XGBoost and tuning since SVM did just as well.

**To be clear, I only tuned XGBoost. All other models just use default parameters for the most part.**

## Time series train/test split with hand-picked variables

In this group, I use the same features but split the data using [TimeSeriesSplit](https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.TimeSeriesSplit.html) with three folds.

## What I Didn't Do/Would Like To Do

Probability calibration seems like an obvious next step. This wouldn't be difficult to implement, but I wanted to at least try out the basics before going down that road.