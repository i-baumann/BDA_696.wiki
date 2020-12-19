# Modeling

![](https://metsmerizedonline.com/wp-content/uploads/2012/12/simpsons-sabermetrics.jpg)

## Strategy

I use principal component analysis, some manual variable selection, and different train/test splits and a cross validation technique to select variables for the final models.

I run the same models in three different groups based on variable selection and data splitting:

1. A PCA group
2. A group with a simple train/test split with hand-picked variables
3. A group 5-split time series train/test split with hand-picked variables.

For each group I use a [random forest](https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.RandomForestClassifier.html) model, a basic [logistic regression](https://scikit-learn.org/stable/modules/generated/sklearn.linear_model.LogisticRegression.html) model, [SVM](https://scikit-learn.org/stable/modules/svm.html), [k-nearest neighbors](https://scikit-learn.org/stable/modules/generated/sklearn.neighbors.KNeighborsClassifier.html) with 3 neighbors, [decision tree classification](https://scikit-learn.org/stable/modules/generated/sklearn.tree.DecisionTreeClassifier.html), and [linear discriminant analysis](https://scikit-learn.org/stable/modules/generated/sklearn.discriminant_analysis.LinearDiscriminantAnalysis.html), and [Gaussian Naive Bayes](https://scikit-learn.org/stable/modules/generated/sklearn.naive_bayes.GaussianNB.html). 

I also used [XGBoost](https://xgboost.ai/) for the second and third groups. Based on the performance of everything else in the first model I decided it wouldn't be worth the time and effort to implement XGBoost and tune it in the first group.

## Splitting the data and concerns with test data leakage

All final modeling scripts split the data before filling missing values in the train/test subsets independently. In `pca_models.py` and `non-pca_models.py` I use a simple custom splitting strategy, where I just split off the first 70% of the predictor and response dataframes as the training sets, leaving the remaining 30% for testing. `non-pca_models.py` uses [TimeSeriesSplit](https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.TimeSeriesSplit.html) with five folds. This essentially does the same thing as the simple custom method, but sequentially with splits in a [K-fold](https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.KFold.html#sklearn.model_selection.KFold) variation, keeping the test set size constant. I use five splits, with results being qualitatively if not quantitatively similar to results from the simple custom method.

In all cases, data are L2 [normalized](https://scikit-learn.org/stable/modules/generated/sklearn.preprocessing.normalize.html) after splitting.

## Principal component analysis

During the feature engineering process, `brute_force.py` performs a [PCA](https://scikit-learn.org/stable/modules/generated/sklearn.decomposition.PCA.html) of continuous variables and outputs results of the top principal components that, cumulatively, explain < .99 of the variation in the training set produced by the 70% simple custom split detailed in the data leakage section as well as the variable composition of those components. The script produces `top_PCA.html`, which reports the top components and their explained variances, as well as `PCA_contributors.html`, which includes a color-coded table of the variable contributions to each component listed in the `top_PCA.html` report, recreated here:

<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Var of Prin. Comp.</th>
      <th>Cum. Sum</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>0.520046</td>
      <td>0.520046</td>
    </tr>
    <tr>
      <th>1</th>
      <td>0.269784</td>
      <td>0.789830</td>
    </tr>
    <tr>
      <th>2</th>
      <td>0.072323</td>
      <td>0.862153</td>
    </tr>
    <tr>
      <th>3</th>
      <td>0.062104</td>
      <td>0.924257</td>
    </tr>
    <tr>
      <th>4</th>
      <td>0.042601</td>
      <td>0.966858</td>
    </tr>
    <tr>
      <th>5</th>
      <td>0.008632</td>
      <td>0.975490</td>
    </tr>
    <tr>
      <th>6</th>
      <td>0.003853</td>
      <td>0.979343</td>
    </tr>
    <tr>
      <th>7</th>
      <td>0.003565</td>
      <td>0.982908</td>
    </tr>
    <tr>
      <th>8</th>
      <td>0.003465</td>
      <td>0.986373</td>
    </tr>
    <tr>
      <th>9</th>
      <td>0.002064</td>
      <td>0.988437</td>
    </tr>
  </tbody>
</table>

I arbitrarily use 90% variance explained as a cutoff for selecting principal components. The top four principal components explain around 92% of the variance in the data, so I use those components. There are very few variables that contribute to those components (see `PCA_contributors.html`) and most of them are 30- and 100-day versions of the same base variable. Because these pairs are obviously likely to be highly correlated, I select only one for inclusion in the PCA models (e.g., both `diff_start_tot_pitches_30` and `diff_start_tot_pitches_100` contribute to the first component, so I select only one - results aren't sensitive to which versions of the variables are selected).

Only three variables (`diff_start_tot_pitches_30`, `diff_pen_tot_pitches_100`, and `temperature`) contribute significantly to the top four principal components. `wind` somewhat (but pretty minimally) contributes to the fourth component, so I add it in for good measure. Because there are so few categorical features in the data and because essentially none of them contributed to the non-PCA models, I only included the continuous variables selected by PCA in these models.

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
      <th>Decision Trees</th>
      <td>0.500250</td>
      <td>0.499070</td>
      <td>0.499750</td>
      <td>0.499287</td>
    </tr>
    <tr>
      <th>Gaussian Naive Bayes</th>
      <td>0.484266</td>
      <td>0.493737</td>
      <td>0.515734</td>
      <td>0.410940</td>
    </tr>
    <tr>
      <th>KNN</th>
      <td>0.497752</td>
      <td>0.500429</td>
      <td>0.502248</td>
      <td>0.500445</td>
    </tr>
    <tr>
      <th>LDA</th>
      <td>0.478022</td>
      <td>0.520347</td>
      <td>0.521978</td>
      <td>0.369776</td>
    </tr>
    <tr>
      <th>Logistic</th>
      <td>0.478521</td>
      <td>0.511331</td>
      <td>0.521479</td>
      <td>0.367439</td>
    </tr>
    <tr>
      <th>Random Forest</th>
      <td>0.486763</td>
      <td>0.510151</td>
      <td>0.513237</td>
      <td>0.508509</td>
    </tr>
    <tr>
      <th>SVM</th>
      <td>0.478272</td>
      <td>0.750529</td>
      <td>0.521728</td>
      <td>0.358026</td>
    </tr>
  </tbody>
</table>

Also not surprisingly, the ROC curves are pretty bad, too.

<a href="https://raw.githubusercontent.com/my-cabbages/BDA_696/baseball/baseball/wiki_assets/svm_pca_roc.png" target="_blank"><img src="https://github.com/my-cabbages/BDA_696/blob/baseball/baseball/wiki_assets/svm_pca_roc.png" width=600></img></a>

## Simple test/train split with hand-picked variables

In the hackiest result of the entire project, I found that running a simple linear regression (and logit) of all features did the best job of picking variables for the final model to start with. Turns out Gauss was a pretty smart guy. In what I would call a Not Very Reproducible Process, I simply picked the variables that had significant p-values (for alpha = 0.05) and then selectively added other features that ranked highly in difference with mean of response based on how they contributed to the linear model's MSE and the ML models' accuracy scores while keeping an eye out for strong correlations between features. Interestingly, very few of the creative features made the cut. Most of the final features that performed relatively well are sabermetric statistics or game averages.

Not many of the features had joint relationships as evidenced by the brute-force difference with mean of response (DMR) plots, and many of them that did were already individually ranked highly in terms of DMR. I ended up combining only six features into three variables, since performance diminished quickly going down the list of feature pairs ranked by joint DMR.

Final features:
* `diff_bat_babip_100`
* `diff_start_groundouts_100`
* `diff_start_lineouts_100`
* `diff_start_flyouts_100`
* `diff_pen_rest_days`
* `diff_pen_k_30`
* `diff_pen_popouts_100`
* `diff_bat_sac_fly_30`
* `diff_bat_caught_30`
* `diff_bat_sac_bunt_100`
* `diff_start_k_per_9_30`
* `diff_bat_hr_per_pa_30`
* `diff_pen_mean_pitches_100`
* `diff_pen_sac_fly_100`
* `diff_pen_pfr_30`
* `diff_start_k_walk_ratio_30`
* `diff_bat_sac_fly_100`
* `diff_bat_sac_bunt_30`
* `diff_pen_sac_fly_100`
* `diff_pen_rest_days`
* `diff_def_dp_100`
* `diff_start_innings_pitched_100`
* `diff_bat_hr_per_ab_100`
* `overcast`
* `diff_def_field_err_30`
* `gametime`
* `bat_steals_x_bat_k` (`diff_bat_steals_100` + `diff_bat_k_100`)
* `start_k_x_start_groundouts` (`diff_start_k_100` + `diff_start_groundouts_100`)
* `start_k_x_bat_sac_bunt` (`diff_start_k_100` + `diff_bat_sac_bunt_100`)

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
      <th>Decision Trees</th>
      <td>0.370130</td>
      <td>0.629543</td>
      <td>0.629870</td>
      <td>0.629600</td>
    </tr>
    <tr>
      <th>Gaussian Naive Bayes</th>
      <td>0.309690</td>
      <td>0.690076</td>
      <td>0.690310</td>
      <td>0.689993</td>
    </tr>
    <tr>
      <th>KNN</th>
      <td>0.323427</td>
      <td>0.676428</td>
      <td>0.676573</td>
      <td>0.675750</td>
    </tr>
    <tr>
      <th>LDA</th>
      <td>0.276973</td>
      <td>0.723241</td>
      <td>0.723027</td>
      <td>0.722307</td>
    </tr>
    <tr>
      <th>Logistic</th>
      <td>0.273227</td>
      <td>0.726952</td>
      <td>0.726773</td>
      <td>0.726115</td>
    </tr>
    <tr>
      <th>Random Forest</th>
      <td>0.282468</td>
      <td>0.717924</td>
      <td>0.717532</td>
      <td>0.716616</td>
    </tr>
    <tr>
      <th>SVM</th>
      <td>0.269481</td>
      <td>0.730647</td>
      <td>0.730519</td>
      <td>0.729934</td>
    </tr>
    <tr>
      <th>XGBoost</th>
      <td>0.268731</td>
      <td>0.731576</td>
      <td>0.731269</td>
      <td>0.730547</td>
    </tr>
  </tbody>
</table>

In general, the F1 score tops out around .73. SVM and XGBoost basically tied, with the random forest, linear discriminant analysis, and logistic models coming in close seconds. K-nearest neighbor, the decision tree classifier, and Gaussian Naive Bayes were much further behind in the .60s.

ROC curves for the top-performing models aren't too bad. The SVM and XGBoost curves, not surprisingly, look pretty similar and are a big improvement over the PCA models:

<a href="https://raw.githubusercontent.com/my-cabbages/BDA_696/baseball/baseball/wiki_assets/svm_non-pca_roc.png" target="_blank"><img src="https://github.com/my-cabbages/BDA_696/blob/baseball/baseball/wiki_assets/svm_non-pca_roc.png" width=600></img></a>

<a href="https://raw.githubusercontent.com/my-cabbages/BDA_696/baseball/baseball/wiki_assets/xgb_non-pca_roc.png" target="_blank"><img src="https://github.com/my-cabbages/BDA_696/blob/baseball/baseball/wiki_assets/xgb_non-pca_roc.png" width=600></img></a>

### XGBoost

Without any tuning, XGBoost performed as well as the random forest model. I spent a day tuning it and was able to get it just on par with SVM. While I only spent a day tuning - so I'm sure XGBoost could be tuned to do a bit better - it really seemed to be topping out around .73.

To tune, I used [randomized searching](https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.RandomizedSearchCV.html) to get the final parameters for the XGBoost model. This was a highly me-tinkering-with-things-and-praying-I-wasn't-finding-local-max's process, so I simply passed the final parameters to the model and commented out the randomized grid searching lines in the final script since there's no further need to run it locally. Generally, though, I started with a relatively wide net for the parameters and manually narrowed down over successive runs.

For at least this project, it doesn't seem worth it to go through the effort of using XGBoost and tuning since SVM did just as well.

**To be clear, I only tuned XGBoost. All other models just use default parameters for the most part.**

## Time series train/test split with hand-picked variables

In this group, I use the same features but split the data using [TimeSeriesSplit](https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.TimeSeriesSplit.html) with five splits. For context, the 2008 season starts at observation 2,450, the 2009 season at observation 4,905, the 2010 season at 7,361, the 2011 season at 9,803, and the 2012 season at 12,259. I used the same parameters for the XGBoost model as I did in the non-TimeSeriesSplit group. While this probably isn't ideal, I didn't want to tune the model multiple times.

The splits generated by Time Series Splits are plotted below, with blue representing training sets and orange representing testing sets:

<img src="https://github.com/my-cabbages/BDA_696/blob/baseball/baseball/wiki_assets/time_series_tts.png" width=600></img>

### General Results

As mentioned before, results for models in this group are similar to the last group. Across splits, results remain fairly consistent though arguably performance improves slightly in some models as the training set becomes larger, which shouldn't be much of a surprise.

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
      <th>Decision Trees Split 1</th>
      <td>0.381295</td>
      <td>0.620515</td>
      <td>0.618705</td>
      <td>0.619323</td>
    </tr>
    <tr>
      <th>Decision Trees Split 2</th>
      <td>0.364209</td>
      <td>0.635337</td>
      <td>0.635791</td>
      <td>0.635539</td>
    </tr>
    <tr>
      <th>Decision Trees Split 3</th>
      <td>0.384442</td>
      <td>0.615817</td>
      <td>0.615558</td>
      <td>0.615681</td>
    </tr>
    <tr>
      <th>Decision Trees Split 4</th>
      <td>0.362410</td>
      <td>0.638397</td>
      <td>0.637590</td>
      <td>0.637845</td>
    </tr>
    <tr>
      <th>Decision Trees Split 5</th>
      <td>0.353417</td>
      <td>0.646442</td>
      <td>0.646583</td>
      <td>0.646487</td>
    </tr>
    <tr>
      <th>Gaussian Naive Bayes Split 1</th>
      <td>0.326888</td>
      <td>0.673140</td>
      <td>0.673112</td>
      <td>0.673126</td>
    </tr>
    <tr>
      <th>Gaussian Naive Bayes Split 2</th>
      <td>0.319694</td>
      <td>0.681443</td>
      <td>0.680306</td>
      <td>0.680725</td>
    </tr>
    <tr>
      <th>Gaussian Naive Bayes Split 3</th>
      <td>0.317446</td>
      <td>0.681543</td>
      <td>0.682554</td>
      <td>0.681804</td>
    </tr>
    <tr>
      <th>Gaussian Naive Bayes Split 4</th>
      <td>0.303507</td>
      <td>0.696581</td>
      <td>0.696493</td>
      <td>0.696533</td>
    </tr>
    <tr>
      <th>Gaussian Naive Bayes Split 5</th>
      <td>0.310252</td>
      <td>0.689718</td>
      <td>0.689748</td>
      <td>0.689160</td>
    </tr>
    <tr>
      <th>KNN Split 1</th>
      <td>0.350270</td>
      <td>0.648590</td>
      <td>0.649730</td>
      <td>0.648894</td>
    </tr>
    <tr>
      <th>KNN Split 2</th>
      <td>0.358813</td>
      <td>0.641121</td>
      <td>0.641187</td>
      <td>0.641153</td>
    </tr>
    <tr>
      <th>KNN Split 3</th>
      <td>0.349820</td>
      <td>0.649451</td>
      <td>0.650180</td>
      <td>0.649739</td>
    </tr>
    <tr>
      <th>KNN Split 4</th>
      <td>0.327338</td>
      <td>0.672264</td>
      <td>0.672662</td>
      <td>0.672356</td>
    </tr>
    <tr>
      <th>KNN Split 5</th>
      <td>0.356115</td>
      <td>0.643617</td>
      <td>0.643885</td>
      <td>0.643147</td>
    </tr>
    <tr>
      <th>LDA Split 1</th>
      <td>0.281475</td>
      <td>0.717677</td>
      <td>0.718525</td>
      <td>0.717206</td>
    </tr>
    <tr>
      <th>LDA Split 2</th>
      <td>0.280576</td>
      <td>0.719011</td>
      <td>0.719424</td>
      <td>0.719170</td>
    </tr>
    <tr>
      <th>LDA Split 3</th>
      <td>0.286871</td>
      <td>0.712174</td>
      <td>0.713129</td>
      <td>0.712259</td>
    </tr>
    <tr>
      <th>LDA Split 4</th>
      <td>0.273831</td>
      <td>0.725918</td>
      <td>0.726169</td>
      <td>0.725966</td>
    </tr>
    <tr>
      <th>LDA Split 5</th>
      <td>0.266637</td>
      <td>0.734185</td>
      <td>0.733363</td>
      <td>0.732480</td>
    </tr>
    <tr>
      <th>Logistic Split 1</th>
      <td>0.284622</td>
      <td>0.714488</td>
      <td>0.715378</td>
      <td>0.714277</td>
    </tr>
    <tr>
      <th>Logistic Split 2</th>
      <td>0.279227</td>
      <td>0.720305</td>
      <td>0.720773</td>
      <td>0.720474</td>
    </tr>
    <tr>
      <th>Logistic Split 3</th>
      <td>0.284622</td>
      <td>0.714361</td>
      <td>0.715378</td>
      <td>0.714289</td>
    </tr>
    <tr>
      <th>Logistic Split 4</th>
      <td>0.273381</td>
      <td>0.726350</td>
      <td>0.726619</td>
      <td>0.726385</td>
    </tr>
    <tr>
      <th>Logistic Split 5</th>
      <td>0.266637</td>
      <td>0.734185</td>
      <td>0.733363</td>
      <td>0.732480</td>
    </tr>
    <tr>
      <th>Random Forest Split 1</th>
      <td>0.290018</td>
      <td>0.709190</td>
      <td>0.709982</td>
      <td>0.707977</td>
    </tr>
    <tr>
      <th>Random Forest Split 2</th>
      <td>0.286871</td>
      <td>0.712514</td>
      <td>0.713129</td>
      <td>0.712708</td>
    </tr>
    <tr>
      <th>Random Forest Split 3</th>
      <td>0.290468</td>
      <td>0.708411</td>
      <td>0.709532</td>
      <td>0.708177</td>
    </tr>
    <tr>
      <th>Random Forest Split 4</th>
      <td>0.271133</td>
      <td>0.728615</td>
      <td>0.728867</td>
      <td>0.728259</td>
    </tr>
    <tr>
      <th>Random Forest Split 5</th>
      <td>0.277878</td>
      <td>0.722540</td>
      <td>0.722122</td>
      <td>0.721390</td>
    </tr>
    <tr>
      <th>SVM Split 1</th>
      <td>0.289119</td>
      <td>0.710204</td>
      <td>0.710881</td>
      <td>0.710365</td>
    </tr>
    <tr>
      <th>SVM Split 2</th>
      <td>0.289119</td>
      <td>0.710701</td>
      <td>0.710881</td>
      <td>0.710784</td>
    </tr>
    <tr>
      <th>SVM Split 3</th>
      <td>0.276978</td>
      <td>0.722154</td>
      <td>0.723022</td>
      <td>0.722219</td>
    </tr>
    <tr>
      <th>SVM Split 4</th>
      <td>0.263040</td>
      <td>0.736687</td>
      <td>0.736960</td>
      <td>0.736640</td>
    </tr>
    <tr>
      <th>SVM Split 5</th>
      <td>0.268435</td>
      <td>0.732123</td>
      <td>0.731565</td>
      <td>0.730817</td>
    </tr>
    <tr>
      <th>XGBoost Split 1</th>
      <td>0.283723</td>
      <td>0.715465</td>
      <td>0.716277</td>
      <td>0.714654</td>
    </tr>
    <tr>
      <th>XGBoost Split 2</th>
      <td>0.272482</td>
      <td>0.727158</td>
      <td>0.727518</td>
      <td>0.727300</td>
    </tr>
    <tr>
      <th>XGBoost Split 3</th>
      <td>0.279227</td>
      <td>0.719793</td>
      <td>0.720773</td>
      <td>0.719622</td>
    </tr>
    <tr>
      <th>XGBoost Split 4</th>
      <td>0.267986</td>
      <td>0.731733</td>
      <td>0.732014</td>
      <td>0.731721</td>
    </tr>
    <tr>
      <th>XGBoost Split 5</th>
      <td>0.272482</td>
      <td>0.727790</td>
      <td>0.727518</td>
      <td>0.726929</td>
    </tr>
  </tbody>
</table>

For this group, I plot ROC curves for each model across splits. As before, SVM and XGBoost look decent:

<a href="https://raw.githubusercontent.com/my-cabbages/BDA_696/baseball/baseball/wiki_assets/svm_time_roc.png" target="_blank"><img src="https://github.com/my-cabbages/BDA_696/blob/baseball/baseball/wiki_assets/svm_time_roc.png" width=600></img></a>

<a href="https://raw.githubusercontent.com/my-cabbages/BDA_696/baseball/baseball/wiki_assets/xgb_time_roc.png" target="_blank"><img src="https://github.com/my-cabbages/BDA_696/blob/baseball/baseball/wiki_assets/xgb_time_roc.png" width=600></img></a>

Even the curves for the lower-performing models, like Gaussian Naive Bayes, don't look superficially awful:

<a href="https://raw.githubusercontent.com/my-cabbages/BDA_696/baseball/baseball/wiki_assets/gnb_time_roc.png" target="_blank"><img src="https://github.com/my-cabbages/BDA_696/blob/baseball/baseball/wiki_assets/gnb_time_roc.png" width=600></img></a>

## What I Didn't Do/Would Like To Do

Probability calibration of the models seems like an obvious next step. This wouldn't be difficult to implement, but I wanted to at least try out the basics before going down that road.

Given time, I'd also like to perform full grid search cross validations for the XGBoost models. I was a bit surprised to see that XGBoost just barely beat out SVM in some instances, even with the relatively small amount of tuning I did.