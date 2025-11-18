# NBA Team Performance Analysis

A data analysis project that examines NBA team performance using game statistics from multiple seasons.

## Overview

This project analyzes NBA game data to understand team performance metrics, identify factors that contribute to winning, and compare playoff teams versus non-playoff teams.

## Data Files

- `games.csv` - Game-by-game statistics including points, rebounds, assists, shooting percentages, and game outcomes
- `teams.csv` - Team information including names, cities, and other team details
- `ranking.csv` - Team rankings data

## Analysis Features

- **Team Statistics**: Calculates average points, rebounds, assists, and shooting percentages per team
- **Win Percentage Analysis**: Ranks teams by win percentage
- **Correlation Analysis**: Identifies which statistics best predict winning (e.g., 3-point percentage, field goal percentage)
- **Playoff vs Non-Playoff Comparison**: Compares statistical differences between playoff and non-playoff teams
- **Visualizations**: Creates charts and graphs to visualize team performance and relationships between statistics

## Requirements

- Python 3.x
- pandas
- matplotlib
- seaborn
- numpy

## Usage

Open and run the `nba_analysis.ipynb` Jupyter notebook to execute the analysis. The notebook contains all the code and visualizations.

## Key Insights

- 3-point shooting percentage (FG3_PCT) shows the strongest correlation with winning
- Playoff teams tend to score more points and have better shooting percentages
- Field goal percentage and assists are also strong predictors of team success

