## Exploring early-game objectives in professional League of Legends: Does first dragon matter?

**Name(s)**: Melissa Xiang

**Website Link**: [Exploring early-game objectives in professional League of Legends: Does first dragon matter?](https://melxng.github.io/project04-firstdragon/)

## Introduction

In the gaming community, League of Legends (also known as League or LoL) is a 5v5 team-based multiplayer online battle arena (MOBA) game developed by Riot Games, first initially released in 2009 in the United States. It has since grown immensely in popularity, as League is now one of the most famous games worldwide with hundreds of thousands of people still tuning in to livestreams of the game. Although Riot does not provide an exact number of players, League is roughly estimated to have roughly 500,000 to 1 million live concurrent players.

The dataset used for this analysis uses match statistics from professional League of Legends games recorded by [Oracle's Elixir](https://oracleselixir.com/) from 2022. Each match recorded includes key statistics from a collection of different League games.

There are player-level and team-level summary observations as well as statistics on the outcome of each match. One of these features includes a very important game mechanic, something called 'objectives'. While League is widely known to be a 5v5 game against other players, there are these 'objectives' in the form of neutral monsters and structures spread out across the map that give gold, special team-wide buffs (both temporary and permanent), and overall map control. Defeating these 'objectives', especially early on, can give teams advantages, so I wanted to explore whether defeating the first dragon is associated with winning a match. This is because many things do influence the outcome of a match, but getting an early buff from defeating the first dragon might still prove to be influential.

**Research Question**: Do teams that secure the first dragon have a higher win rate than teams that do not?

I will first explore the relationship between these early-game objective advantages and the match outcomes (whether the team wins or not), then test whether the win rate differences based on that is statistically significant. After doing all this, then I will build a model that will help predict winning or losing based on the early-game advantages/information that we have at 15 minutes.

## Data Cleaning and Exploratory Data Analysis

To get a good understanding of the data before we do anything, there are certain columns that are going to be more relevant than others for our data wrangling/analysis. We will drop or ignore the other ones.


| **Column** | **Description** |
| :--- | :--- |
| `'gameid'` | Unique identifier for the game match, each match has a Blue and Red team summary depending on what side they started on |
| `'position'` | Row type - 'team' column identifies the team-summary rows instead of individual players |
| `'league'` | 	Name of the professional league or competition in which the match took place |
| `'datacompleteness'` | Describes how much of the match data is recorded, is either 'complete' or 'partial' |
| `'side'` | Which side of the game the team played on (Blue or Red) |
| `'firstdragon'` | Describes whether or not the team obtained the first dragon objective in binary values, (1 = yes, 0 = no) |
| `'result'` | Match outcome for the team given in binary values (1 = win, 0 = loss) |
| `'golddiffat10'` | Gold difference relative to the opposing team at 10 minutes |
| `'golddiffat15'` | Gold difference relative to the opposing team at 15 minutes |
| `'xpdiffat15'` | Experience difference relative to the opposing team at 10 minutes (maximum is level 18) |
| `'csdiffat15'` | 'CS' in League refers to 'creep score' or how many times you have last hit a neutral creature. Last hitting one of these neutral monsters gives gold. This is the creep score or farming disfference relative to the opposing team at the 15 minute mark |
| `'killsat15', 'deathsat15'` | Team kills and deaths by 15 minutes |
| `'goldat15', 'opp_goldat15'` | Team and opponent gold at 15 minutes |
| `'gamelength'` | Match duration (in seconds) |

Every individual `'gameid'` has 12 corresponding observations/rows in the csv file. 10 players total (5 for each team) and then 2 rows for team summaries. We want to clean this up because using each row given in the dataset (all 150228 rows) means that we would count each of the matches multiple times, so we should only keep the team summaries for the sake of condensing the data (where `position == team`).

The data in the csv file is organized by calendar date in 2022, although some of the later matches are labelled `year = 2023` which might be indicative of a match from that labeled competitive year and not the year itself, not from a separate dataset. This is all still from the 2022 competitive match data.

### Data Cleaning

Again, to reiterate, we are keeping one row per team since wecan use the unit of analysis is a team's performance within a match, not necessarily focusing on the individual player's statistics themselves. As detailed earlier, I kept the columns that I thought were most necessary for the research question. I also converted the values in the `firstdragon` column to integers and changed `date` to be a datetime format in order to handle the values easier.

Then, I decided to do a summary on the missing values. For the first dragon analysis section, I'll only be focusing on `firstdragon` and `result`. Later for when I build the model, I'll use the complete rows for the 10 and 15 minute statistics. The hypothesis test and the model can have different sample sizes, which is important to keep in mind when comparing the results later.

#### Missing-value summary

| Unnamed: 0   |   missing_count |   missing_percent |
|:-------------|----------------:|------------------:|
| firstdragon  |            2174 |              8.68 |
| golddiffat10 |            3776 |             15.08 |
| golddiffat15 |            3776 |             15.08 |
| xpdiffat15   |            3776 |             15.08 |
| killsat15    |            3776 |             15.08 |
| result       |               0 |              0    |

#### First five rows of the cleaned dataset

|   Unnamed: 0 | gameid                | league   | side   |   firstdragon |   result |   golddiffat15 |
|-------------:|:----------------------|:---------|:-------|--------------:|---------:|---------------:|
|           10 | ESPORTSTMNT01_2690210 | LCKC     | Blue   |             0 |        0 |            107 |
|           11 | ESPORTSTMNT01_2690210 | LCKC     | Red    |             1 |        1 |           -107 |
|           22 | ESPORTSTMNT01_2690219 | LCKC     | Blue   |             0 |        0 |          -1763 |
|           23 | ESPORTSTMNT01_2690219 | LCKC     | Red    |             1 |        1 |           1763 |
|           34 | 8401-8401_game_1      | LPL      | Blue   |             0 |        1 |            nan |

### EDA

For my first point of analysis, I thought it would be best to look at the average gold difference at 15 minutes since that would be most indicative of having an early game advantage, especially in a game like League where snowballing heavily influences the outcome of a match.

<iframe src="assets/gold-difference-15.html" width="100%" height="510" frameborder="0"></iframe>

This second plot looks at how many kills a team has at 15 minutes because kills generate gold for whoever/whichever team obtains the kills. Kills are another early game advantage that can indicate which team might win.

<iframe src="assets/kills-15.html" width="100%" height="510" frameborder="0"></iframe>

Looking at both of these plots, the gold-difference gives us a sense of how far ahead or behind a team can be early in a match, but the kill distributino plot shows that some matches have much more fighting/kills than others by 15 minutes. Neither plot really tells us who wins, so I'll compare these statistics with the outcome variable `result`.

<iframe src="assets/first-dragon-winrate.html" width="100%" height="510" frameborder="0"></iframe>

<iframe src="assets/gold-difference-vs-result.html" width="100%" height="510" frameborder="0"></iframe>

After looking at these graphs, we can see that a team can secure the first dragon objective and still be behind in gold overall at 15 minutes.

To see whether or not the first dragon association is just another way of describing a gold lead and not really correlated to winning/losing a match, I will group teams by both first dragon status and whether they were ahead in gold at 15 minutes. This is still a descriptive comparison, not a causal adjustment. This is because there's not no data on the exact time when teams claim the firstdragon objective in the dataset.

#### Win Rates (%)

| Gold status at 15 | First dragon | No first dragon |
| :--- | ---: | ---: |
| Ahead at 15 | 79.7 | 67.9 |
| Not ahead at 15 | 32.1 | 20.3 |

#### Number of team observations

| Gold status at 15 | First dragon | No first dragon |
| :--- | ---: | ---: |
| Ahead at 15 | 5721 | 4910 |
| Not ahead at 15 | 4908 | 5723 |

## Assessment of Missingness

### NMAR (Not Missing At Random) Analysis

There's not really any strong evidence I have that the missingnness that we have in any of the observed columns is NMAR. For example, the column `golddiffat15` is missing 15.08% of the values (as are the other ones, so that might be related to just differences in how match statistics were collected rather than the actual gold differential themselves.

When we look at the column `datacompleteness`, all matches that are labeled as 'partial' are missing the 15 minute gold difference values and every match that has 'complete' still has these values. Same with the `firstdragon` values, as everything with 'partial' value in `datacompleteness` is missing values and everything with the 'complete' one has the first dragon value. The `datacompleteness` column alone doesn't really explain why the data was missing in the first place, so we can't know for sure. 

It is still possible that a recording failure was more likely in games with unusual early-game events, which would be a possible NMAR explanation. However, I cannot claim that just by looking at the missing values. If I was to confirm further, I'd have to individually go and obtain data on the League 2022 tournament recording methods or see if there were any collection errors. This information can help explain missingness using observed variables so MAR could be a more plausible explanation for the missingness.

### Missingness Dependency Test

For the missingness dependency test, I decided to use the column that we were talking about above, `golddiffat15`, which is missing for a non-trivial proportion of team rows.

**Null Hypothesis:** Missingness of `golddiffat15` *DOES NOT* depend on the comparison column
**Alternative Hypothesis:** Missingness of `golddiffat15` *DOES* depend on the comparison column

**Test Statistic**: Absolute difference in missingness rate
**Significance Level:** 0.05

I compare it to (1) whether the match is in the LPL league and then (2) the team's side. For league comparisons I kept one observation per match, since both team rows refer to the same recorded game. For side comparisons I thought it best to Blue and Red labels within each game, respecting the paired match structure.

<iframe src="assets/missing-gold-by-league.html" width="100%" height="510" frameborder="0"></iframe>

### Results

**League Comparison**: Looking at the results for this, for the league comparison, we can see that approx. 100% of LPL matches were missing golddiffat15 compared to 9.4% of matches from other leagues. The permutation test that I did produced a p-value of approximately 0.0005, we reject the null hypothesis. This provides evidence that missingness depends on the league in which a match took place.

**Side Comparison:** Both the Blue and Red teams had missingness rate for 15.1% and a p-value of 1. This means that we fail to reject the null hypothesis, since the p-value is exactly 1, suggesting that the missingness isn't dependent on what side of the Summoner's Rift (the map that League matches are played on) the team is on.

Overall, what these results are telling us is that missingness may be related to the match data and how it is collected, not necessarily the other factors such as NMAR or MAR, because there may be other factors influencing the missingness that are not accounted for.

## Hypothesis Testing

For the hypothesis testing, we now go back to the main research question focusing on the objective of killing the first dragon. 

**Null Hypothesis**: Teams that get the first dragon have the same win rate as teams that do not. Any difference is due to random chance.

**Alternative hypothesis**: Teams that get the first dragon have a higher win rate than teams that do not.

**Test statistic**: Win rate of teams that got first dragon minus the win rate of teams that did not

I used a one-sided permutation test with $n$ = 5,000 simulations. Since each match has one winner and one loser, I decided that it would be best to swap which team is treated as having first dragon within each match under the null hypothesis to ensure randomness. The significance I used was 0.05.

<iframe src="assets/first-dragon-permutation.html" width="100%" height="510" frameborder="0"></iframe>

### Results
This hypothesis test rejects the null hypothesis at the 0.05 significance level. The teams that won the first dragon objective won approx. 57.8% of games compared to the 42.2% win rate for the opposing team, which is a difference of about 15.7% that we have observed. The simulated one sided p-value is 0.0002.

This does provide that there is an association between whether a team obtains the first dragon objective and winning the overall match. However, it doesn't state that getting the first dragon ensures a win. Something to also keep in mind is that the dataset also doesn't randomize which team gets the first dragon.

## Framing a Prediction Problem

Now here, we will move onto describing match outcomes to actually predicting the match outcome. For this, we will come up with another question.

**Question:** Does a team's early game performance accurately predict whether they win or lose the match?

We want to predict `result` column, which is the column that gives us the 'result' of the match: the team won (1) or lost (0). Looking at the data itself, it already signals that this is a binary classification problem. The prediction would be made at the 15 minute mark given the information already available by then from columns `golddiffat15`, `killsat15`, `xpdiffat15`. Unfortunately, the `firstdragon` column values might be taken after the 15 minute mark (such as the teams were fighting over it past 15 minutes, although it is unlikely but not impossible) because we don't know the exact timing of when the first dragon objective is taken. This means `result` and `first dragon` are not model inputs.

Accuracy will be used to evaluate the models because each model always will have one winner and one loser which will make the classes balanced in the paired team data. Accuracy is a metirc that tells us the percentage of correct wins and losses the model predicts and is easier to interpret.

$$\text{Accuracy} = \frac{TP + TN}{TP + TN + FP + FN}$$

We will also look at the F1 score + recall because they are helpful classification metrics, but they are not as relevant here because the dataset is not imbalanced (there is no rarer positive class that we want to prioritize one outcome over the other just because they should be pretty even outcomes across the board).

## Baseline Model

My baseline model is a **logistic regression (LR) classifier** using two quantitative features: gold difference `golddiffat15` and kills at 15 minutes `killsat15`. I dropped rows missing either feature. I also split by `gameid` column so that both teams from the same match stay in the same training or test set. I also standardized the numeric columns with StandardScaler inside the same Pipeline as the classifier.

The baseline model achieves about a 74.9% accuracy on matches that it has not seen. That's arleady substantially above the 50% balanced-class reference, so the two early-game statistics already contain useful information about the outcome. Despite this information, this baseline model doesn't consider some things such as EXP or farming (creep score or cs)

## Final Model

### Feature Engineering

For the final model, it would be best to account for more than just a team's gold differential at 15 minutes in. As I mentioned earlier, I'm adding two more features `xpdiffat15` and `csdiffat15` to help engineer some new features. Luckily, the seven features we are using are numeric/quantitative so we don't need to do any one-hot encoding.

* `'killdiffat15'`: calculated by doing: `killsat15 - deathsat15` $\Rightarrow$ this describes a team's net kills by 15 minutes rather than just listing the number of kills alone. This is because having a team with 4 kills and 1 death is different than a team with 4 kills as well but 6 deaths, and the difference in kills to deaths would be more indicative of their position in the game
* `'gold_swing_10_to_15'`: calculated by doing `golddiffat15 - golddiffat10` $\Rightarrow$ this describes how much the gold advantage changed from 10 minutes in to 15 minutes in giving us an idea of the early game momentum shifts
* `'relative_gold_lead_at15'`: calculated by `golddiffat15 / (goldat15 + opp_goldat15`$\Rightarrow$ this describes the gold lead relative to how much gold the teams have earned ... the same absolute gold advantage can be more significant to look at when the teams both don't have a lot of gold overall (such as less kills in the early game or less objectives won)


These features will be created using a function inside sklearn `Pipeline` with `FunctionTransformer`. Then I will use `StandardScaler` to scale, then run `LogisticRegression` (all from sklearn) similarly to what we did in class.

### Best Hyperparameter Search

Here, I wanted to do some hyperparameter tuning using `GridSearchCV`. I'll do some tuning on the LR's `C` which controls the strength of the regularization. We want to have a smaller `C` because that would indicate a stronger regularization which might help if some of the gold, experience, and kill features contain overlapping information. The search will go over these values of C: `[0.001, 0.01, 0.1, 1, 10]` using what I mentioned before, the `GridSearchCV` as well as the 3-fold GroupKFold with `'gameid'` values as the group. We will only use the training data for the search and not the testing data.

Now I'll compare the baseline model with the final model to test performance. Remember that the final model uses the tuned LR Pipeline.

<iframe src="assets/model-accuracy.html" width="100%" height="510" frameborder="0"></iframe>

### Results

Both of the models have extremely similar test accuracy, both very close to **75%** with the improvement only being around 0.07% favoring the final model, which is so minute that the difference doesn't really mean anything. Technically this is still an improvement from the baseline model. This result being really similar might suggest that having a gold advantage, kill difference/advantage, and gold momentum might provide some *very slight* relevant information beyond the two baseline features that we were looking at. Despite this, we cannot say that each new feature that we added indepedently improves or doesn't improve performance.

## Fairness Analysis

For this last section, I want to see whether the final model performs equally well on different kinds of matches. Instead of splitting by the different Blue and Red sides (which we saw earlier that the sides didn't seem to suggest a difference on the outcome), I'll compare lower action games to higher-action games which will be determined based on how much fighting happened during the first 15 minutes.

Because each team has its own number of kills and deaths recorded, I can then make a calculation for total kills for the match (for both teams) by doing `'killsat15' + 'deathsat15'`. The median for the training matches will define the threshold, and that threshold will be applied to the testing matches. 

**Null Hypothesis**: Model's accuracy is the same for both higher action and lower action matches and any observed difference is due to random chance

**Alternative Hypothesis**: Model's accuracy will have lower accuracy for the lower action matches and higher accuracy for the higher action matches

**Test Statistic**: Accuracy on higher action matches - accuracy on lower action matches 

For this, I will use a one sided permutation test with $n = 5000$ shuffles. To make sure that I avoid counting the same match twice in one permutation test, I'll compute the mean correctness of the two team predictions first within each match. After that, I'll shuffle the action group labels across the matches. The alpha will be 0.05.

<iframe src="assets/fairness-by-action.html" width="100%" height="510" frameborder="0"></iframe>

### Results

The final model seems to have more accuracy for higher action matches than lower action matches by about 6% and the permutatino test gives a small p-val of 0.0006. At the significance level of 0.05, I then will reject the null hypothesis.

This suggests that there is evidence of unequal predictive performance across match types. An explanation for why this might be is that games that have higher early kills give the model more information about which team is ahead whereas having less information will still be more uncertain at the early game marker of 15 minutes.

## Takeaways

Overall, across the 2022 match file, it seems that securing the first dragon objective does have an associatino with higher win rates, but that doesn't necessarily mean that getting the first dragon objective guarantees any sort of outcome. Additionally, when I tried to predict the outcome of a match at 15 minute mark using certain features, the gold and number of kills provided enough information to establish that prediction without needing any further feature engineering of other early game characteristics on my end. I can say that, from my results, I can see that whatever kind of early game advantage was obtained and how much has happened so far in the game in terms of action both matter to interpreting the professional League of Legends esports matches in 2022. 
