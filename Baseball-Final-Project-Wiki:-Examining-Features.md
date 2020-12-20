# Examining features

<img src="https://www.baseballmonkey.com/media/wysiwyg/Homerun/Guides/Catcher_Signal.jpg" width=800>

I use the `brute_force.py` script to analyze features. This script creates a number of tables and plots that examine correlations between features and the response variable (`home_win`) as well as between pairs of features. The script also performs [principal component analysis](https://en.wikipedia.org/wiki/Principal_component_analysis) in an attempt to aid in feature selection for the final models and provides the [random forest variable importance](https://www.stat.berkeley.edu/~breiman/RandomForests/cc_home.htm#varimp) metrics from an RF model of all features.

## Docker details

Once baseball_py is finished running `boxscore_2.sql` to create the features, it runs `brute_force.py` to produce all of the plots and tables for analysis.

I use [`pymysql`](https://pypi.org/project/PyMySQL/) to connect to the baseball database inside baseball_db and extract the main table for analysis, `baseball_features`. baseball_py outputs all assets to two volumes, `brute_force_plots` and `results/pre-analysis`.

## `brute_force.py` outputs

The `brute_force.py` script produces several tables describing the relationship between the features and the response, `home_win`, as well as between the features themselves. These tables, in the `pre-analysis` sub-folder of the `results` folder, are described below.

### `results_resp_x_pred`

This table relates each feature to the response variable, displaying correlations between each feature and the response, univariate regression plots, appropriate correlation statistics, unweighted and weighted difference with mean of response values, a weighted difference with mean of response plot, and a random forest variable importance ranking for a random forest of all variables.

### `results_brute_force`

This table combinatorically relates each feature to each of the other features on a choose two basis. It displays joint unweighted and weighted difference with mean of response values as well as a joint weighted difference with mean of response heat map. Correlations between the variables are also listed.

### `top_PCA` and `PCA_contributors`

`brute_force.py` performs a principal component analysis on the features it classifies as continuous. `top_PCA` lists the top components ranked by variance explained for the components whose cumulative sum of variance explained is less than .99. `PCA_contributors` lists all of the features and their contribution to each of the components listed in `top_PCA`, color coded by absolute value of feature influence on the component.

## Feature examination

I don't include the main results tables here because they're too large, but will instead highlight some key variables and variable combinations that make it into the final models.

### Principal component analysis and feature typing

The modeling section of this wiki contains more information on the PCA portion of this project than will be presented here.

`brute_force.py` classifies variables as continuous or categorical. Variables are considered categorical if they're [string-type](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.api.types.is_string_dtype.html) or if the number of unique values in the variables is less than three. This is not an arbitrary number: the lowest number of unique values for a variable in `baseball_features` is four and this number should be changed if `brute_force.py` is used for other datasets. For this reason, I proactively kept as many known categorical variables as strings during the feature creation step in `boxscore_2.sql` as possible (e.g., for a teams feature, I would keep values as "NYY, CHC, STL," etc. in the SQL tables rather than encoding them in SQL. `brute_force.py` [factorizes](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.factorize.html) variables determined to be categorical in a separate dataframe (combined with the continuous variables) apart from the main dataframe.

`brute_force.py` creates a separate processed dataframe of continuous variables for PCA, performed in `pca.py`. PCA is only performed on a training set (70% of the dataframe) of the continuous features. `pca_py` [standardizes](https://scikit-learn.org/stable/modules/generated/sklearn.preprocessing.StandardScaler.html) the variables before performing the PCA. This produces two tables: `top_PCA.html` returns the top principal components ranked by explained variance whose cumulative sum of explained variance is less than .99 and `PCA_contributors.html` is a table of all continuous variables and their contributions to those components. The modeling page of this wiki goes more in-depth about selecting features from the PCA.

### Difference with mean of response (DMR) and random forest variable important

For individual features, `brute_force.py` calculates and produces difference with mean of response metrics and plots. This involves binning each variable (the script uses 10 bins for continuous variables, although this can be easily changed, and as many bins as their are categories for continuous variables). Features that perform well generally have a clear linear relationship with the response in DMR plots. For example, starting pitcher strikeouts (the 30- and 100-day variables are essentially identical) exhibits a pretty good DMR relationship:

<a href="https://raw.githubusercontent.com/my-cabbages/BDA_696/baseball/baseball/wiki_assets/start_k_dmr.png"><img src="https://raw.githubusercontent.com/my-cabbages/BDA_696/baseball/baseball/wiki_assets/start_k_dmr.png" width=600></img></a>

Sure, the green line didn't show but you can use your imagination where y = 0 on the right-hand axis.

`brute_force.py` also throws everything and the kitchen sink into a random forest model (using a 70/30 non-random, time-dependent train/test split as explained in the modeling page) to get random forest variable importance statistics for each feature. The main output table, `resp_x_pred.html`, assigns these statistics rankings for easier visualization (with a higher ranking meaning more importance).

Many of the starting pitcher statistics, some of the team batting statistics, and some of the bullpen pitching statistics ranked fairly highly in DMR (see `resp_x_pred.html` in the project's `results` directory after running). Surprisingly to me, most of the "creative" features (like those involving differences in rest time, pythagorean expectation, and ballpark factor) performed in the middle of the road, if not poorly, based on DMR and random forest variable importance.

### Brute force and joint DMR

As its name suggests, `brute_force.py` also performs a brute-force combinatoric analysis of all features. Each feature is paired with every other feature and corresponding joint DMR statistics and a three-dimensional joint DMR plot is produced for each combination. The idea here is to identify variables that have a joint relationship and can therefore be combined in some way (adding, dividing, etc., although I find simply adding performs best in my models) to reduce dimensionality. In joint DMR plots, there should be a clear relationship between the variables and the response along both axes/dimensions. Difference in starting pitchers' strikeouts and starting pitchers' groundouts is a good example (no, these features are surprisingly not very correlated):

<a href="https://raw.githubusercontent.com/my-cabbages/BDA_696/baseball/baseball/wiki_assets/start_k_start_ground_jdmr.png"><img src="https://raw.githubusercontent.com/my-cabbages/BDA_696/baseball/baseball/wiki_assets/start_k_start_ground_jdmr.png" width = 600></img></a>

The main output table for the brute-force combinations of variables, `results_brute_force.html`, also includes the correlations between the variables being combined. Combining variables that are highly correlated is kind of defeating the purpose of reducing dimensionality while identifying features that will contribute to the model, so I use both the joint DMR plots and feature correlation measures to select features in some models detailed in the next step of the project.

## Overall impressions

There are too many features and feature combinations to cover in a wiki page, so I'll briefly discuss general impressions about the features that stood out and surprises re: my priors.

As I mention before, the starting pitcher statistics seem to be very important. This makes sense given how key starting pitchers are in baseball. Some batting statistics also ranked highly, but not as much as I expected. I was surprised that many of the offensive statistics that stood out seemingly had little to do with batting and more with base running (`diff_bat_steals`), negative rather than positive hitting performance (`diff_bat_k`), and sacrificing (`diff_bat_sac_bunt` and `diff_bat_sac_fly`).

I was especially surprised that there seems to be almost no difference whatsoever in likely performance between 30- and 100-day rolling averages of the same features. Given that baseball can be quite volatile from week to week, I thought that 30-day statistics might perform better. However, the `resp_x_pred.html` and `results_brute_force.html` tables are full of consecutive 30- and 100-day features by DMR ranking.

Also as I mentioned before, essentially none of the "creative" features performed particularly well. Given [Pythagorean expectation](https://en.wikipedia.org/wiki/Pythagorean_expectation)'s supposed predictive prowess I especially thought this variable would stand out in the feature analysis. Even the cleanup hitter statistics didn't really make noise. Most of the high-performing features were simple rolling averages of basic baseball statistics (strikeouts, hits, etc.) or fairly low-level sabermetrics stats (K/walk ratio, home runs per at-bat, etc.)

### Next: [modeling](https://github.com/my-cabbages/BDA_696/wiki/Baseball-Final-Project-Wiki:-Modeling)