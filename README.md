---
layout: default
title: "Exploring early-game objectives in professional League of Legends: Does first dragon matter?"
---

# Exploring early-game objectives in professional League of Legends: Does first dragon matter?

**Author: Melissa Xiang**

This project uses professional League of Legends match data from [Oracle's Elixir](https://oracleselixir.com/) to explore if there is a significant relationship between obtaining the first dragon objective and ultimately winning a match. I also investigate whether any other early-game performance statistics can help predict match outcomes. The analysis focuses onnly on the matches from 2022.

## Introduction

In the gaming community, League of Legends (also known as League or LoL) is a 5v5 team-based multiplayer online battle arena (MOBA) game developed by Riot Games, first initially released in 2009 in the United States. It has since grown immensely in popularity, as League is now one of the most famous games worldwide with hundreds of thousands of people still tuning in to livestreams of the game. Although Riot does not provide an exact number of players, League is roughly estimated to have roughly 500,000 to 1 million live concurrent players.

The dataset used for this analysis uses match statistics from professional League of Legends games recorded by Oracle's Elixir from 2022. Each match recorded includes key statistics from a collection of different League games. There are player-level and team-level summary observations as well as statistics on the outcome of each match. One of these features includes a very important game mechanic, something called 'objectives'. While League is widely known to be a 5v5 game against other players, there are these 'objectives' in the form of neutral monsters and structures spread out across the map that give gold, special team-wide buffs (both temporary and permanent), and overall map control. Defeating these 'objectives', especially early on, can give teams advantages, so I wanted to explore whether defeating the first dragon is associated with winning a match. This is because many things do influence the outcome of a match, but getting an early buff from defeating the first dragon might still prove to be influential.


**__Research Question__**: Do teams that secure the first dragon have a higher win rate than teams that do not?

## Data Cleaning and Exploratory Data Analysis

<iframe
  src="assets/first-dragon-winrate.html"
  width="800"
  height="520"
  frameborder="0"
></iframe>

## Assessment of Missingness

*To be completed in the final report.*

## Hypothesis Testing

**Null Hypothesis**: Teams that get the first dragon have the same win rate as teams that do not. Any difference is due to random chance.

**Alternative hypothesis**: Teams that get the first dragon have a higher win rate than teams that do not.

**Test statistic**: Win rate of teams that got first dragon minus the win rate of teams that did not.

I used a one-sided permutation test with $n$ = 5000 simulations. Since each match has one winner and one loser, I decided that it would be best to swap which team is treated as having first dragon within each match under the null hypothesis to ensure randomness. The significance I used was 0.05.

The observed difference was approximately **15.7 percentage points**, with a simulated p-value of **0.0002**. At a 0.05 significance level, I reject the null hypothesis. The results provide evidence of an association between first dragon and winning.

## Framing a Prediction Problem

I plan to predict the `result` column (win or loss), making this a **binary classification** problem. To avoid using information from after the prediction time, my model uses statistics measured at 15 minutes rather than post-game totals.

## Baseline Model

My baseline model is a logistic regression (LR) classifier and I used the features `golddiffat15` (gold difference at 15 minutes) and `killsat15` (kills by 15 minutes)... For the final model, I plan to explore additional early-game features and tune model hyperparameters.

## Final Model

## Fairness Analysis

