\# Tennis Match Outcome Prediction 🎾



A machine learning model that predicts ATP tennis match outcomes using historical data, player rankings, and match statistics.



\## Problem Statement

Predict the probability that Player 1 defeats Player 2 in an ATP tour match, given:

\- Current rankings and points

\- Player attributes (height, age, handedness)

\- Match context (surface, tournament level)



\## Dataset

\- \*\*Source:\*\* \[Jeff Sackmann's ATP Tennis Dataset](https://github.com/JeffSackmann/tennis\_atp)

\- \*\*Period:\*\* 2015-2023

\- \*\*Matches:\*\* ~30,000 tour-level matches

\- \*\*Features:\*\* Rankings, serve statistics, player attributes, surface



\## Feature Engineering

Key features created from raw data:

\- \*\*Ranking-based:\*\* rank\_diff, log\_rank\_diff, rank\_ratio

\- \*\*Physical:\*\* height\_diff, age\_diff

\- \*\*Contextual:\*\* surface, tournament level, best-of format

\- \*\*Psychological:\*\* seeding status, top-10 indicator



\## Results

| Model | CV AUC | Test AUC |

|-------|--------|----------|

| Baseline (higher rank wins) | - | 0.65 |

| Logistic Regression | 0.71 | 0.72 |

| Random Forest | 0.72 | 0.73 |

| Gradient Boosting | 0.73 | 0.74 |



\## Key Findings

1\. \*\*Ranking difference\*\* is the strongest single predictor (unsurprisingly)

2\. \*\*Surface matters:\*\* Clay produces more upsets than hard courts

3\. \*\*Grand Slams:\*\* Best-of-5 format slightly favours higher-ranked players

4\. \*\*Lefties:\*\* Small advantage due to opponent unfamiliarity



\## Tech Stack

\- Python, pandas, scikit-learn

\- Gradient Boosting Classifier

\- Feature engineering with domain expertise



\## Usage

```python

from tennis\_predictor import predict\_match



\# Predict #1 vs #50 on hard court

probability = predict\_match(

&nbsp;   player1\_rank=1, player2\_rank=50,

&nbsp;   player1\_points=10000, player2\_points=1000,

&nbsp;   surface='Hard'

)

print(f"#1 has {probability:.1%} chance of winning")

```



\## Future Improvements

\- Add head-to-head record features

\- Include recent form (last 5 matches)

\- Surface-specific ranking

\- Fatigue indicators (days since last match)



\## Author

Built by a former GB Top 200 tennis player with domain expertise in performance analytics.

