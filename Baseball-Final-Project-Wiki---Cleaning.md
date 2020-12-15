# Cleaning the data

This page details the data cleaning and feature creation I did in the first part of the project. See `boxscore_2.sql` in this repo for the script itself. I use [MySQL 8.0.16](https://dev.mysql.com/doc/relnotes/mysql/8.0/en/news-8-0-16.html) to clean the data and create features.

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

## Feature creation

In total, the final table includes around 230 features. I won't list them all here, but will highlight some of the custom features I created before detailing some of the features I use straight from the data without calculation (aside from creating rolling averages of them).

### Custom features

* [Pythagorean expectation](https://en.wikipedia.org/wiki/Pythagorean_expectation): a sabermetric stat that is an expectation of games won given how many runs a team scored vs. how many runs they allowed