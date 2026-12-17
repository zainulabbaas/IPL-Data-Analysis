# 🏏 IPL 2022 Match Data Analysis & Visualization

An exploratory data analysis (EDA) of **all 74 matches of the Indian Premier League (IPL) 2022 season** using Python. The project answers 12 questions about teams, tosses, players and venues, and presents the answers as charts.

---

## 📌 Project Overview

Does winning the toss help a team win the match? Which team, players and venues stood out? This project uses match-level data from IPL 2022 to answer questions like these with **Pandas** for analysis and **Matplotlib / Seaborn** for visualization.

## 📂 Dataset

- **File:** `IPL.csv`
- **Size:** 74 rows (one per match) × 20 columns
- **Season:** 26 March 2022 – 29 May 2022 (70 group matches, 3 playoffs, 1 final)
- **Missing values:** none

| Column | Description |
|---|---|
| `match_id`, `date`, `venue` | Match details |
| `team1`, `team2`, `stage` | Teams playing and stage (Group / Playoff / Final) |
| `toss_winner`, `toss_decision` | Who won the toss and whether they chose to bat or field |
| `first_ings_score`, `first_ings_wkts`, `second_ings_score`, `second_ings_wkts` | Innings scores and wickets |
| `match_winner`, `won_by`, `margin` | Result of the match (by runs or wickets, and the margin) |
| `player_of_the_match` | Player of the Match award |
| `top_scorer`, `highscore` | Top run-scorer of the match and their score |
| `best_bowling`, `best_bowling_figure` | Best bowler of the match and their figures (e.g. `3--20`) |

## 🛠️ Tools & Libraries

- **Python 3**
- **Pandas**: data loading, cleaning, grouping and aggregation
- **NumPy**: numerical operations
- **Matplotlib & Seaborn**: data visualization
- **Jupyter Notebook**

## ❓ Questions Answered

1. Load the dataset and inspect its structure
2. How many rows and columns does the dataset have?
3. Are there any missing values?
4. Which team won the most matches?
5. After winning the toss, did teams prefer to bat or to field?
6. In what percentage of matches did the toss winner also win the match?
7. Were more matches won by runs (batting first) or by wickets (chasing)?
8. Who won the most Player of the Match awards?
9. Which players scored the most runs as their team's top scorer?
10. Visualize the top run-scorers
11. Who are the top 10 bowlers by wickets (extracted from bowling figures)?
12. Which venues hosted the most matches?

## 📊 Key Insights

- 🏆 **Gujarat Titans won the most matches (12)** and went on to win the final against Rajasthan Royals by 7 wickets.
- 🪙 **Captains chose to field in 80% of tosses** (59 of 74), but **toss winners won only 48.6% of matches**. Winning the toss gave no real advantage.
- ⚖️ **Results were split evenly:** 37 matches were won by runs and 37 by wickets.
- ⭐ **Kuldeep Yadav won the most Player of the Match awards (4)**, followed by Jos Buttler (3).
- 🏏 **Jos Buttler stood out as top scorer**, with 651 runs across the matches where he was his team's top scorer, far ahead of Quinton de Kock (377).
- 🎯 **Yuzvendra Chahal ranked first among bowlers**, with 17 wickets from his best-bowling performances.
- 🏟️ **Mumbai hosted the most matches:** Wankhede Stadium (21) and Dr DY Patil Sports Academy (20).

## 🔧 Techniques Used

- Exploratory data analysis (`head`, `info`, `shape`, `isnull`)
- Counting and ranking with `value_counts()`
- Boolean filtering to compare toss winners with match winners
- `groupby()` with aggregation and sorting
- **Feature extraction:** splitting the text in `best_bowling_figure` (e.g. `3--20`) to get wickets as integers
- Bar charts, horizontal bar charts and count plots with Seaborn and Matplotlib

## 🚀 How to Run

1. Clone the repository:
   ```bash
   git clone https://github.com/<zainulabbaas>/<IPL-Data-Analysis>.git
   cd <IPL-Data-Analysis>
   ```
2. Install the required libraries:
   ```bash
   pip install pandas numpy matplotlib seaborn jupyter
   ```
3. Open the notebook:
   ```bash
   jupyter notebook iplproject.ipynb
   ```
4. Run all cells (**Kernel → Restart & Run All**).

## 📁 Project Structure

```
├── IPL.csv              # IPL 2022 match dataset
├── iplproject.ipynb     # Analysis notebook with questions and charts
└── README.md            # Project documentation
```

## 🔮 Future Improvements

- Add ball-by-ball data for deeper batting and bowling analysis (strike rate, economy)
- Compare win rates when batting first vs chasing at each venue
- Build an interactive dashboard with Plotly or Streamlit

## 👤 Author

**Zainul Abbas**
B.Tech Computer Science & Engineering, AKTU Lucknow
- GitHub:(https://github.com/zainulabbaas)
- LinkedIn:(https://linkedin.com/in/zainul-abbas-862517381/)

---

⭐ If you found this project useful, consider giving it a star!
