# Early-Game Advantage in Pro League of Legend Games
 
**Author:** Angela Wu | DSC 80 Final Project , UCSD
 
---
 
## Introduction
 
The dataset in this project contains professional League of Legends (LoL) esports match data. Each row represents a player or team performance within a single game, containing stats like kills, deaths, gold earned, damage dealt, position, and match outcome. 

LoL, a 5 player team game, is one of the most popular esports in the world, with millions of players and viewers. There are a lot of different aspects of the match (KDA, gold, damage dealt) that contribute to a match outcome. One topic is how early game stats can affect the outcome of a game. 

**Central Question:** *Which early-game team statistics are most strongly associated with winning professional League of Legends matches?*

This question is important because players often debate on which aspects of gameply contribute most to success. By analyzing match, this project seeks to identify which stats are most linked to victory.

Relevant columns include: gameid, position, firstmidtower, xpat10, killsat10, deathsat10, firstdragon, firsthearld, goldat10, result. 
 

The dataset contains **150,348 rows** and **165 columns**. After filtering to team-level rows (one row per team per game), the dataset has **~21,000 rows**. The columns most relevant to this project are:
 
| Column | Description |
|---|---|
| `goldat10` | Total team gold at 10 minutes |
| `xpat10` | Total team experience at 10 minutes |
| `killsat10` | Total team kills at 10 minutes |
| `deathsat10` | Total team deaths at 10 minutes |
| `firstdragon` | Whether the team secured the first dragon  |
| `firstherald` | Whether the team secured the first Rift Herald |
| `firstmidtower` | Whether the team destroyed the first mid-lane tower |
| `result` | Match outcome: 1 = win, 0 = loss |
 
---
 
## Data Cleaning and Exploratory Data Analysis
 
### Data Cleaning

The original dataset contained 150348 rows and 165 columns, where each game was represented by 6 rows per team: five player-level rows, and one team-level row. Since this project focuses on identifying team statistics associated with winning, I filtered out the dataset to include rows where `position == "team"`. 

After filtering, I also kept the columns that were relevant to my analysis, which were early game stats.

I added and computed a new column, `kda`, which is `killsat10 / deathsat10`.

I also found missing values in firstmidtower, goldat10, and monsterkillsenemyjungle. These missing values might occur because older matches didn't record these statistics. I dropped the rows with missing values because if they weren't recorded, I shouldn't use those entries in my analysis. 

The resulting dataset now has one row per team per game, and can be the dataset for EDA and hypothesis testing, as well as predictive modeling. 

Here is the head:

| gameid                |   xpat10 |   killsat10 |   deathsat10 |   dragons | firstdragon   |   goldat10 | firstherald   |   firstmidtower | won   |      kda |
|:----------------------|---------:|------------:|-------------:|----------:|:--------------|-----------:|:--------------|----------------:|:------|---------:|
| ESPORTSTMNT01_2690210 |    18213 |           3 |            0 |         1 | False         |      16218 | True          |               1 | False | 3        |
| ESPORTSTMNT01_2690210 |    18076 |           0 |            3 |         3 | True          |      14695 | False         |               0 | True  | 0        |
| ESPORTSTMNT01_2690219 |    17462 |           1 |            3 |         1 | False         |      14939 | True          |               0 | False | 0.333333 |
| ESPORTSTMNT01_2690219 |    19048 |           3 |            1 |         4 | True          |      16558 | False         |               1 | True  | 3        |
| ESPORTSTMNT01_2690227 |    19600 |           0 |            1 |         4 | True          |      15466 | False         |               1 | True  | 0        |
 
 
### Univariate Analysis
 
<iframe
  src="team_kda.html"
  width="800"
  height="450"
  frameborder="0"
></iframe>
The distribution of team KDA at 10 minutes is strongly right-skewed. The vast majority of teams have a KDA below 2, while a small number of games feature extremely dominant early performances. This suggests that one-sided early games are pretty rare..
 
### Bivariate Analysis
 
<iframe
  src="gold_vs_kda.html"
  width="800"
  height="450"
  frameborder="0"
></iframe>
Teams with higher gold at 10 minutes tend to also have higher KDA values, and this combined advantage is very strongly associated with winning. The winning (blue) and losing (red) clusters are separated in the upper-right and lower-left.
 
### Interesting Aggregates
 
The table below shows mean values of key early-game statistics, grouped by match outcome:
 
| won   |   kda |   xpat10 |   firstdragon |   goldat10 |   firstherald |   firstmidtower |
|:------|------:|---------:|--------------:|-----------:|--------------:|----------------:|
| False |  0.82 |  17986.2 |          0.42 |    15343.1 |          0.42 |            0.27 |
| True  |  1.58 |  18412.9 |          0.58 |    16035.2 |          0.58 |            0.73 |
 
Winning teams consistently show higher values across every early-game metric (more gold, more experience, higher KDA, and more first-objective control). The gap in `goldat10` is particularly interesting given that gold is the primary provider for getting items and powerups in the game.
 
---
 
## Assessment of Missingness
 
### NMAR Analysis
 
### NMAR Analysis

I think the `goldat10` column and other columns that measure stats at 10 min could be NMAR. One possible reason is that some leagues at some regions might not have submitted 10 min mark data, maybe due to different data sharing policies in regions. Since the missingess could be related to which region in the column, the missingness could be NMAR.

Thus, I'll test whether the missingness of `goldat10` depends on:

- **`league`** — the regional league the match was played in.

The hypothesis is that missingness does depend on this, since some leagues didn't submit timeline data.

 
### Missingness Dependency
 
Next, I analyze whether the missingness of `goldat10` depends on:
**`league`** — the regional league the match was played in (null hypothesis: no, alterantive hypothesis: yes). I expect **yes**
**Test statistic:** Total Variation Distance (TVD) between the distribution of the column when `goldat10` is missing vs. present.
 
<iframe
  src="missingness.html"
  width="800"
  height="450"
  frameborder="0"
></iframe>
The observed p-value is **0.0000** across 1,000 permutations. Thus, we reject the null hypothesis — the missingness of `goldat10` **is dependent on `league`**. Specifically, leagues like LDL, LPL, DCup, and ASCI account missing rows, consistent with the idea that certain regional leagues did not submit timeline data.
 
---
 
## Hypothesis Testing
 
**Question:** Do winning teams have significantly more gold at 10 minutes than losing teams?
 
- **Null Hypothesis:** The average `goldat10` for winning and losing teams is the same; any observed difference is due to random chance.
- **Alternative Hypothesis:** Winning teams have a higher average `goldat10` than losing teams.
- **Test Statistic:** Mean `goldat10` of winning teams − mean `goldat10` of losing teams.
- **Significance Level:** a = 0.05
This is a one-sided permutation test, since the test statistic directly measures the direction of the claim.
 
Using 5,000 permutation simulations, the observed mean difference was approximately **+1,295 gold**, and the **p-value was 0.0002**.
 
**Conclusion:** Because the p-value is below 0.05, we reject the null hypothesis. The data provides strong evidence that winning teams have more gold at 10 minutes than losing teams on average. This does not prove causation, follows with the idea that gold control is an important early-game advantage in LoL matches.
 
---
 
## Framing a Prediction Problem
 
**Prediction Problem:** Predict whether a LoL team will win a match, using only statistics available at the 10-minute mark.
 
This is a **binary classification** problem. The **response variable** is `won` (True/False), which represents the match outcome. This is the variable chosen because it is what measures success in a LoL match.
 
Features used are all available at at 10 minute mark or before:
- `goldat10`, `xpat10`, `kda` (quantitative)
- `firstdragon`, `firstherald` (nominal/binary)
I do **not** use features like total game gold, total dragons, or final kills, since those are only available after the game ends.
 
**Evaluation metric:** Accuracy, since the dataset contains an equal number of wins and losses (one win and one loss per game), they are perfectly balanced, making accuracy a fair metric without needing F1 score.
 
---
 
## Baseline Model
 
The baseline model is a **Logistic Regression** classifier trained on five features:
 
- `goldat10` — quantitative
- `xpat10` — quantitative
- `kda` — quantitative
- `firstdragon` — nominal (binary integer: 0/1)
- `firstherald` — nominal (binary integer: 0/1)
All five features were passed through a `SimpleImputer` (median strategy) inside a single `sklearn` `Pipeline`. The binary columns required no additional encoding since they were already represented as 0/1 integers.
 
The model was evaluated on a test set (80/20 train/test split, `random_state=42`).
 
**Baseline accuracy: 67.1%**
 
This is better than random guessing (50%), showing that early-game statistics can somewhat predict the result. But a linear boundary may not fully capture the interactions between features — motivating a more expressive final model.
 
---
 
## Final Model
 
The biggest improvement in the final model comes from switching from **absolute stats** to **opponent-relative stats**. The three diff columns added ,`golddiffat10`, `xpdiffat10`, and `csdiffat10` are important, and when I tested and switched out different columns these helped the accuracy the most. This is important, because having 10 gold for instance is different when your opponent has 12 gold vs 30 gold. So the difference is more important than the actual amount. 

I looked through other columns and added in: `firsttower`, `turretplates`, `firstblood`, `assistsat10`, which just provided more data on early game statistics. 

Feature Engineering:

Since gold and xp were grouped easily together, one new feature is: 
1. **`gold_xp_ratio`** - important to see how a team relates gold to higher xp (different team strats might value xp differently )
Also, a column for early objectives: 
2. **`early_objectives`** — a single count of first-objectives secured

Finally, resource differences to sum up the gold and XP leads:
3. **`resource_diff_combo`**

Here is a list of features:
 
| Feature | Type | Notes |
|---|---|---|
| `goldat10` | Quantitative |
| `xpat10` | Quantitative | 
| `kda` | Quantitative |
| `csat10` | Quantitative | 
| `assistsat10` | Quantitative |
| `golddiffat10` | Quantitative |
| `xpdiffat10` | Quantitative |
| `csdiffat10` | Quantitative |
| `turretplates` | Quantitative |
| `opp_turretplates` | Quantitative | 
| `firstdragon` | Nominal |
| `firstherald` | Nominal |
| `firsttower` | Nominal |
| `firstblood` | Nominal |

**Hyperparameter tuning** was done via`GridSearchCV` over:
- `n_estimators`: [100, 200]
- `max_depth`: [5, 10, None]
- `min_samples_leaf`: [3, 5, 10]

Why: 
- n_estimators: more trees mean more stable predictors which reduces variance
- max_depth: limiting the depth of tree, as too shallow could mean underfitting
- min_samples_leaf: higher values could make the tree broader for more general splits
**Best hyperparameters:** `max_depth=10`, `min_samples_leaf=5`, `n_estimators=200`
 
**Final model accuracy: ~71.7%** vs. the baseline's **67.1%** — was a 4.6 percentage point improvement on the same test set. The remaining misclassifications could reflect the actual games where the teams with more gold at the 10 minute mark still lost. 
 
---
 
## Fairness Analysis
 
**Question:** Does the model perform equally well for teams with high early gold versus teams with low early gold?
 
This split is meaningful because `goldat10` is the most important feature in the model. If the model is less accurate for teams that are behind in gold early, it could be misleading when applied to games where teams start on unequal footing.
 
- **Group X:** High-gold teams
- **Group Y:** Low-gold teams
- **Metric:** Accuracy
- **Null Hypothesis:** The model is fair. Its accuracy for high-gold and low-gold teams is the same, any observed difference is due to random chance.
- **Alternative Hypothesis:** The model is unfair. Its accuracy differs significantly between high-gold and low-gold teams.
- **Test Statistic:** |accuracy(high-gold) − accuracy(low-gold)|
- **Significance Level:** a = 0.05
<iframe
  src="assets/fairness_perm.html"
  width="800"
  height="450"
  frameborder="0"
></iframe>
**Results:**
- Accuracy on high-gold teams: **68.0%**
- Accuracy on low-gold teams: **68.3%**
- Observed |difference|: **~0.003**
- **p-value: 0.851**
We **fail to reject the null hypothesis**. There is no statistically significant evidence that the model performs differently for high-gold versus low-gold teams. Despite `goldat10` being a central feature, the model generalizes equally well to both groups.
 

