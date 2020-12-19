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

This table combinatorically relates each feature to each of the other features. It displays joint unweighted and weighted difference with mean of response values as well as a joint weighted difference with mean of response heat map. Correlations between the variables are also listed.

### `top_PCA` and `PCA_contributors`

`brute_force.py` performs a principal component analysis on the features it classifies as continuous. `top_PCA` lists the top components ranked by variance explained for the components whose cumulative sum of variance explained is less than .99. `PCA_contributors` lists all of the features and their contribution to each of the components listed in `top_PCA`, color coded by absolute value of feature influence on the component.