# Baseball Final Project Wiki

![](https://img.cinemablend.com/filter:scale/quill/2/b/3/f/0/2/2b3f02a31fd451e4b66e2710aadd97c36607087b.jpg?mw=600)

This is the wiki for my final project in BDA 696. I use [data](https://teaching.mrsharky.com/data/baseball.sql.tar.gz) from the 2007-2011 MLB seasons in an attempt to predict if the home team will win a given game.

Generally, my project involves three steps:
1. [Cleaning and preparing the data](https://github.com/my-cabbages/BDA_696/wiki/Baseball-Final-Project-Wiki:-Cleaning)
2. [Examining features](https://github.com/my-cabbages/BDA_696/wiki/Baseball-Final-Project-Wiki:-Examining-Features)
3. [Modeling](https://github.com/my-cabbages/BDA_696/wiki/Baseball-Final-Project-Wiki:-Modeling)

See the pages above for each step to explore the project.

## Details

The entire project is wrapped into two Docker containers, one for SQL and one for Python. The Python container acts as the managing container and handles all data management and commands.

The Python container installs all required libraries in `requirements.txt` and then `curl`s the data. Once the SQL container is spun up, it creates the baseball database and loads it in, then passes the main SQL script, `boxscore_2.sql`, to the SQL container. This script cleans the data and creates all the features, putting them all into one final table.

The Python container then runs the main Python scripts that analyze the features and create the final model. All one should need to do to replicate the project is clone the repo, navigate to the`baseball` directory, and then use `docker-compose up -d`.