# Cleaning the data

![](https://sportsfieldmanagementonline.com/wp-content/uploads/2016/04/ommen-4.jpg)

This page details the data cleaning and feature creation I did in the first part of the project. See `boxscore_2.sql` in this repo for the script itself. I use [MySQL 8.0.16](https://dev.mysql.com/doc/relnotes/mysql/8.0/en/news-8-0-16.html) to clean the data and create features.


## Docker details

As mentioned previously, this project makes use of a MySQL container (baseball_db) and a Python container (baseball_py) using the [python 3.8 slim](https://hub.docker.com/_/python) image.

baseball_py downloads the data and creates the database in baseball_db, then runs `boxscore_2.sql` in baseball_db.

## The data

The [raw data](https://teaching.mrsharky.com/data/baseball.sql.tar.gz) consists of several tables of game- and player-specific information for the 2007-2011 MLB seasons. Of particular interest are the `game`, `boxscore`, `team`, `team_batter_counts`, `pitching_counts`, and `inning` tables.

* `game`: includes basic game ID information as well as which teams played and who the starting pitchers were
* `boxscore`: includes score and weather information per game
* `team`: matches numeric team IDs to team names
* `team_batter_counts`: includes team-level batting statistics per game
* `pitching_counts`: individual-level pitching statistics per game
* `inning`: play-by-play-level information (who was batting, who was pitching, if the hitter struck out and made it to second on a line drive, etc.)

### Issues with/reworking the data

These issues may make more sense having read the feature creation section, but are listed here nonetheless.

1. The `lineup` table is missing data for around the last quarter of all games in the data. I instead use the `inning` table to gather lineup information (e.g., who bats cleanup in a given game for each team, which I will use in some features later).

2. I create a more simplified version of the `team_results` table to better facilitate team-game matching in later steps.

3. The batter and pitcher stats tables do not record steals correctly. I use the `desc` field in the `inning` table to calculate steals per team per game.

## General strategy

At the end of the script, the plan is to have a single table of features with one row per game for all **regular-season** MLB games in the data. The code joining the final table together is not the greatest because SQL was being finnicky, but it works.

Nearly all of my features will be rolling averages of team or individual statistics. Because [a baseball team's performance can change quickly](https://www.mlb.com/news/worst-to-first-mlb-teams-c212138822), I create 30-day and 100-day versions of almost all of the rolling average features. Rather than using the self-join method in SQL to create rolling averages I use [window functions](https://dev.mysql.com/doc/refman/8.0/en/window-functions-usage.html) with `PARTITION BY`. To my knowledge, MariaDB can't do this, which is why I use MySQL instead. For shorter queries, this method is significantly faster than self-joining, although this advantage diminishes as queries get larger.

Predicting home wins is kind of boring, so I do 30 and 100 day averages because I'm interesting in seeing if shorter- or longer-term performance matters more in predicting wins (*spoiler alert*: it doesn't really matter).

## Feature creation

In total, the final table includes around 230 features. I won't list them all here, but will highlight some of the custom features I created before detailing some of the features I use straight from the data without calculation (aside from creating rolling averages of them).

As mentioned above, nearly all features have a 30-day and 100-day rolling average version. Most features are team-level, with the exception of pitching statistics and cleanup hitter statistics. For pitching features, identical versions of each feature are calculated for the [starting pitcher](https://en.wikipedia.org/wiki/Starting_pitcher) and the [bullpen](https://en.wikipedia.org/wiki/Relief_pitcher) in general.

For most performance features, I calculate the home team and away version of each. I then take the difference between the two (home minus away) for the final table (with the exception of features that should stay specific to the game, such as ballpark factor).

### Custom features

* **[Pythagorean expectation](https://en.wikipedia.org/wiki/Pythagorean_expectation)**: a sabermetric stat that is an expectation of games won given how many runs a team scored vs. how many runs they allowed

* **[Ballpark factor](https://en.wikipedia.org/wiki/Batting_park_factor)**: measures how much a home stadium is an advantage for the home team based on the home team's total runs (runs and runs allowed) at home vs. total runs when playing away. Also helps measure how hitter-friendly or pitcher-friendly a park is. This feature is only calculated as a 100 day average since ballpark advantages are likely to be pretty static.

* **[Time zones](https://noahveltman.com/mlbschedule/)**

* **Month, day of week, time of game**: I create time of day categories for if the game is early, in the afternoon, evening, or at night. I also create a fixed effect for differences in time zones between teams.

* **Rest time**: how many rest hours each time has had from their previous game. I use the start times in each game and calculate the difference, in hours, from the start of their previous game and then adjust for time zone differences and subtract [three hours](https://www.espn.com/mlb/story/_/id/27733430/average-9-inning-mlb-game-record-30535) to account for the previous game. I also calculate an extra-innings-adjusted version of the feature that adds 20 minutes for each inning over 9 innings played in the previous game.

* **Cleanup hitter stats**: using the `inning` table, I identify the cleanup hitter for each team in each game. Then using the `scores` field in that table, I calculate the rate at which they score runners on plate appearances. I also calculate batting averages for the cleanup hitter.

* **Home/away ratio**: I calculate a 2-week ratio of home games played to away games played. In the long run, teams play roughly as many home games as they do away games. But in the short run, teams may play two away series in a row. If there's an advantage to playing at home, this feature would theoretically capture some of it.

* **Unearned runs**: I wasn't able to calculate [earned runs](https://en.wikipedia.org/wiki/Earned_run) from the `inning` table, but used errors in the `desc` column of that table to calculate runs scored on errors. While this isn't a substitute for earned run statistics, I include in to hopefully capture one aspect of (lack of) pitcher quality. I calculate both total unearned runs and unearned run average (as opposed to [earned run average](https://en.wikipedia.org/wiki/Earned_run_average)).

### [Sabermetric](https://en.wikipedia.org/wiki/Sabermetrics) features

* [Runs](https://en.wikipedia.org/wiki/Run_(baseball)) ([hits](https://en.wikipedia.org/wiki/Hit_(baseball))) / runs allowed (hits allowed)
* Team [batting average](https://en.wikipedia.org/wiki/Batting_average_(baseball))
* [BABIP](https://en.wikipedia.org/wiki/Batting_average_on_balls_in_play) (hitting and pitching)
* [On-base percentage](https://en.wikipedia.org/wiki/On-base_percentage)
* [Total bases](https://en.wikipedia.org/wiki/Total_bases)
* [Plate appearances per strikeout](https://en.wikipedia.org/wiki/Plate_appearances_per_strikeout)
* [Isolated power](https://en.wikipedia.org/wiki/Isolated_Power)
* [Slugging percentage](https://en.wikipedia.org/wiki/Slugging_percentage)
* [Walks](https://en.wikipedia.org/wiki/Base_on_balls) per [at-bat](https://en.wikipedia.org/wiki/At_bat) (hitting and pitching)
* Hits per at-bat
* [Intentional walks](https://en.wikipedia.org/wiki/Intentional_base_on_balls) per at-bat
* [Home runs](https://en.wikipedia.org/wiki/Home_run) per at-bat
* [Runs created](https://en.wikipedia.org/wiki/Runs_created)
* [Base runs](https://en.wikipedia.org/wiki/Base_runs)
* [Gross production average](https://en.wikipedia.org/wiki/Gross_production_average)
* [Innings pitched](https://en.wikipedia.org/wiki/Innings_pitched)
* Mean pitches per game
* [Strikeout rate](http://m.mlb.com/glossary/advanced-stats/strikeout-rate)
* [Strikeouts per nine innings](http://m.mlb.com/glossary/advanced-stats/strikeouts-per-nine-innings)
* [Walk rate](http://m.mlb.com/glossary/advanced-stats/walk-rate)
* [Walks per nine innings](http://m.mlb.com/glossary/advanced-stats/walks-per-nine-innings)
* [WHIP](https://en.wikipedia.org/wiki/Walks_plus_hits_per_inning_pitched)
* [Power finesse ratio](https://en.wikipedia.org/wiki/Power_finesse_ratio)

### Features from the data

* [Plate appearances](https://en.wikipedia.org/wiki/Plate_appearance) (hitting and pitching)
* [At-bats](https://en.wikipedia.org/wiki/At_bat) (hitting and pitching)
* Average bases (the average number of bases on a scoring play) per game
* Average stolen base attempts caught per game (for team/against pitcher)
* Average stolen bases per game (for team/against pitcher)
* Hits (hitting and pitching)
* [Bunts](https://en.wikipedia.org/wiki/Bunt_(baseball)) resulting in groundouts and pop-outs
* [Double plays](https://en.wikipedia.org/wiki/Double_play) and [triple plays](https://en.wikipedia.org/wiki/Triple_play)
* [Hit by pitches](https://en.wikipedia.org/wiki/Hit_by_pitch) (for team/pitcher)
* [Intentional walks](https://en.wikipedia.org/wiki/Intentional_base_on_balls)
* [Strikeouts](https://en.wikipedia.org/wiki/Strikeout) (hitting and pitching)
* [Sacrifice](https://www.baseball-reference.com/bullpen/Sacrifice_hit) bunts and fly balls (hitting and pitching)
* Singles, doubles, triples, home runs, and walks (hitting and pitching)
* [Groundouts](https://en.wikipedia.org/wiki/Ground_out_(baseball)), [popouts](http://m.mlb.com/glossary/standard-stats/flyout), [lineouts](https://en.wikipedia.org/wiki/Glossary_of_baseball_(L)#line_drive), and [flyouts](http://m.mlb.com/glossary/standard-stats/flyout) (pitching)
* Fielding [errors](https://en.wikipedia.org/wiki/Error_(baseball))

### Next: [examining features](https://github.com/my-cabbages/BDA_696/wiki/Baseball-Final-Project-Wiki:-Examining-Features)