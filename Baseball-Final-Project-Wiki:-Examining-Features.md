# Examining features

<img src="https://www.baseballmonkey.com/media/wysiwyg/Homerun/Guides/Catcher_Signal.jpg" width=800>

I use the `brute_force.py` script to analyze features. This script creates a number of tables and plots that examine correlations between features and the response variable (`home_win`) as well as between pairs of features. The script also performs [principal component analysis](https://en.wikipedia.org/wiki/Principal_component_analysis) in an attempt to aid in feature selection for the final models and provides the [random forest variable importance](https://www.stat.berkeley.edu/~breiman/RandomForests/cc_home.htm#varimp) metrics from an RF model of all features.