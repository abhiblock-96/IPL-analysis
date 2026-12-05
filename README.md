# 🏏 IPL Data Analysis (2022)

An exploratory data analysis (EDA) project on the Indian Premier League (IPL) 2022 season using Python. This project explores match statistics, team performance, toss decisions, player achievements, and bowling records through data analysis and visualization.

## 📌 Project Overview

The objective of this project is to analyze IPL 2022 match data and extract meaningful insights using Python's data analysis and visualization libraries.

The analysis focuses on understanding team performance, identifying top-performing players, exploring toss trends, and visualizing important match statistics.

## 🛠️ Technologies & Libraries

- **Python** – Programming language
- **NumPy** – Numerical operations
- **Pandas** – Data manipulation and analysis
- **Matplotlib** – Data visualization
- **Seaborn** – Statistical data visualization
- **Jupyter Notebook** – Interactive analysis

## 📂 Project Structure

```text
IPL-analysis/
│
├── IPL.csv
├── ipl_analysis.ipynb
├── requirements.txt
└── README.md
```

## 📊 Dataset

The project uses IPL 2022 match data containing:

- 74 matches
- 20 columns
- Match details, teams, venues, toss information, scores, winners, and player performances.

### Important Features

| Column | Description |
|---|---|
| match_id | Unique match identifier |
| date | Match date |
| venue | Stadium where the match was played |
| team1, team2 | Participating teams |
| toss_winner | Team winning the toss |
| toss_decision | Batting or fielding decision |
| first_ings_score | First innings score |
| second_ings_score | Second innings score |
| match_winner | Winning team |
| player_of_the_match | Player of the match |
| top_scorer | Highest scorer |
| best_bowling | Best bowling performer |

## 🔍 Analysis Performed

The notebook explores the following questions:

1. **Team Performance**
   - Which team won the most matches?
   - How many matches did each team win?

2. **Toss Analysis**
   - What was the most common toss decision?
   - How often did the toss-winning team also win the match?

3. **Match Results**
   - How many matches were won by runs versus wickets?
   - What were the winning margins?

4. **Player Performance**
   - Which players received the most Player of the Match awards?
   - Who were the leading top scorers?

5. **Bowling Performance**
   - What were the top 10 bowling figures?

6. **Venue Analysis**
   - Which venues hosted the most matches?

## 📈 Visualizations

The project uses Seaborn and Matplotlib to create visual representations of IPL statistics, including:

- Team-wise match wins
- Toss decision distribution
- Runs vs wickets victory distribution
- Top Player of the Match performers
- Top scorers
- Best bowling figures
- Venue-wise match distribution

## ⚙️ Installation & Setup

**1. Clone the repository**

```bash
git clone https://github.com/abhiblock-96/IPL-analysis.git
```

**2. Navigate to the project directory**

```bash
cd IPL-analysis
```

**3. Create a virtual environment (recommended)**

```bash
python -m venv venv
```

**4. Activate the environment**

Windows:

```bash
venv\Scripts\activate
```

**5. Install dependencies**

```bash
pip install -r requirements.txt
```

Open `ipl_analysis.ipynb` and run the cells to explore the analysis.

## 🎯 Key Learnings

Through this project, I gained practical experience in:

- Loading and exploring datasets using Pandas.
- Understanding dataset structure and data types.
- Performing exploratory data analysis (EDA).
- Working with categorical and numerical data.
- Applying aggregation and grouping operations.
- Analyzing trends using statistical visualizations.
- Extracting insights from real-world sports data.

## 🚀 Future Improvements

- Perform deeper statistical analysis of team and player performance.
- Explore relationships between toss decisions and match outcomes.
- Build an interactive IPL dashboard using Streamlit.
- Extend the analysis to multiple IPL seasons.

---

⭐ If you find this project interesting, consider giving the repository a star!

