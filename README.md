
# 🏀 Bobcat Analytics Lab

### Basketball Intelligence & Performance Analytics Platform

An independent, end-to-end basketball analytics platform designed to explore Montana State men's basketball performance, player efficiency, opponent matchups, and coaching decision support.

[**Launch Interactive Dashboard**](https://bobcat-analytics-lab.streamlit.app/)

![Python](https://img.shields.io/badge/Python-3.13-3776AB?logo=python&logoColor=white)
![SQLite](https://img.shields.io/badge/Database-SQLite-003B57?logo=sqlite)
![Streamlit](https://img.shields.io/badge/Streamlit-Dashboard-FF4B4B?logo=streamlit&logoColor=white)
![Plotly](https://img.shields.io/badge/Visualization-Plotly-3F4F75)
![Status](https://img.shields.io/badge/Status-Deployed-success)

> **Public demonstration:** The hosted application uses synthetic basketball data to demonstrate its functionality. Fictional statistics do not represent actual Montana State basketball performance.

---

## Dashboard Preview

The following screenshots showcase the publicly deployed application using synthetic demonstration data.

### Executive Overview

![Executive Overview](assets/screenshots/executive-overview.png)

### Interactive Analytics Modules

| Team Analytics | Game Analysis |
|---|---|
| ![Team Analytics](assets/screenshots/team-analytics.png) | ![Game Analysis](assets/screenshots/game-analysis.png) |

| Player Evaluation | Opponent Scouting |
|---|---|
| ![Player Evaluation](assets/screenshots/player-evaluation.png) | ![Opponent Scouting](assets/screenshots/opponent-scouting.png) |

### Season Comparison

![Season Comparison](assets/screenshots/season-comparison.png)

[Explore the Interactive Dashboard](https://bobcat-analytics-lab.streamlit.app/)

---


## Project Overview

Bobcat Analytics Lab was developed to bridge the gap between traditional basketball box scores and actionable performance analysis.

The platform transforms raw basketball statistics into structured datasets, advanced performance metrics, interactive visualizations, historical scouting profiles, and downloadable postgame reports.

The project combines basketball knowledge with data engineering, statistical analysis, database management, software development, and business intelligence.

## Project Objectives

- Identify statistical strengths and weaknesses.
- Evaluate offensive and defensive efficiency.
- Analyze factors associated with winning basketball games.
- Assess player production and scoring efficiency.
- Support opponent preparation and film review.
- Automate data collection, validation, and reporting.
- Present complex basketball statistics in an accessible format.

## Platform Features

| Dashboard Module | Functionality |
|---|---|
| Executive Overview | Season performance, efficiency ratings, trends, and coaching priorities |
| Team Analytics | Four Factors analysis, statistical relationships, and win-loss comparisons |
| Game Analysis | Individual game breakdowns, opponent comparisons, and postgame reports |
| Player Evaluation | Scoring volume, shooting efficiency, playmaking, and player profiles |
| Opponent Scouting | Historical matchup profiles and potential film review priorities |
| Season Comparison | Year-over-year team performance and returning player development |

## Technical Architecture

```mermaid
flowchart TD
    A[Public Basketball Statistics] --> B[Python Data Collection]
    B --> C[Data Cleaning and Validation]
    C --> D[Advanced Basketball Metrics]
    D --> E[SQLite Database]
    F[Synthetic Demo Generator] --> G[Demo Database]
    E --> H[Streamlit Application]
    G --> H
    H --> I[Interactive Plotly Visualizations]
    H --> J[Coaching Intelligence]
    H --> K[Automated PDF Reports]
```

## Advanced Basketball Metrics

The analytical framework includes:

### Team Efficiency

- Estimated possessions
- Offensive rating
- Defensive rating
- Net rating
- Points per possession
- Effective field goal percentage
- True shooting percentage
- Three-point attempt rate
- Assist-to-turnover ratio

### Four Factors

The platform evaluates four fundamental components of basketball performance:

1. **Shooting:** Effective field goal percentage
2. **Turnovers:** Turnover percentage
3. **Rebounding:** Offensive rebounding percentage
4. **Free throws:** Free throws made per field goal attempt

Each factor is evaluated relative to the opponent to identify statistical advantages and potential areas for film review.

### Player Evaluation

- Points, rebounds, and assists per game
- Shooting efficiency
- Scoring volume
- Shot distribution
- Playmaking efficiency
- Returning player performance comparisons

## Analytical Findings

The local analytical dataset initially covered 38 games across the 2025–26 and 2026–27 seasons.

The project examines how shooting efficiency, turnover differentials, rebounding, and free throw production relate to game outcomes.

Historical results are descriptive and are not presented as causal findings or validated predictions.

## Automated Coaching Intelligence

The application identifies the largest statistical disadvantages and generates potential film review topics, including:

- Shot selection and finishing
- Defensive shot contests
- Ball security and passing decisions
- Defensive pressure
- Box-outs and rebounding positioning
- Foul discipline and free throw opportunities

These recommendations are intended to support further investigation rather than replace coaching judgment.

## Automated PDF Reporting

Users can generate a one-page postgame performance report containing:

- Final score and scoring margin
- Offensive and defensive ratings
- Four Factors matchup breakdown
- Statistical advantages
- Prioritized film review topics
- Head-to-head box score comparison
- Methodology and source information

Demonstration reports are clearly identified as synthetic.

## Technology Stack

| Category | Technologies |
|---|---|
| Programming | Python |
| Data Manipulation | pandas, NumPy |
| Data Collection | Requests, Beautiful Soup, lxml |
| Database | SQLite, SQL |
| Visualization | Plotly, Matplotlib |
| Application Development | Streamlit |
| Reporting | ReportLab |
| Version Control | Git, GitHub |
| Deployment | Streamlit Community Cloud |

## Database Design

The application uses three analytical SQLite tables:

| Table | Purpose |
|---|---|
| games | Game results, team statistics, opponent statistics, and advanced metrics |
| player_seasons | Season-level player performance and efficiency statistics |
| opponent_scouting | Historical opponent matchup summaries |

Database validation includes duplicate checks, scoring reconciliation, record-count verification, and SQLite integrity checks.

## Repository Structure

```text
Bobcat-Basketball-Analytics/
├── .streamlit/
│   └── config.toml
├── demo/
│   └── bobcat_demo.db
├── src/===========
│   ├── 01_collect_data.py
│   ├── 02_clean_data.py
│   ├── 03_advanced_metrics.py
│   ├── 04_team_analysis.py
│   ├── 05_player_analysis.py
│   ├── 06_collect_box_scores.py
│   ├── 07_build_game_database.py
│   ├── 08_four_factors.py
│   ├── 09_opponent_scouting.py
│   ├── 10_collect_current_season.py
│   ├── 11_process_season.py
│   ├── 12_build_database.py
│   ├── 13_update_platform.py
│   ├── 14_bootstrap_platform.py
│   └── 15_build_demo_database.py
├── app.py
├── report_generator.py
├── requirements.txt
├── LICENSE
└── README.md
```

## Run the Demonstration Locally

Python 3.13 is the tested development environment.

### Clone the repository

```bash
git clone https://github.com/colby-fisher/Bobcat-Basketball-Analytics.git
cd Bobcat-Basketball-Analytics
```

### Create a virtual environment

```bash
python3.13 -m venv .venv
source .venv/bin/activate
```

### Install dependencies

```bash
pip install -r requirements.txt
```

### Launch the demonstration

```bash
BOBCAT_DEMO=1 python -m streamlit run app.py
```

The application can also regenerate its synthetic database:

```bash
python src/15_build_demo_database.py
```

## Data Engineering and Automation

The project includes a reproducible initialization pipeline and an automated season-update pipeline for the local real-data installation.

The workflows perform data extraction, transformation, metric calculation, validation, and database generation.

Original source datasets and the real-data SQLite database are excluded from the public repository.

## Testing and Validation

Development testing included:

- Historical box-score extraction
- Team and player scoring reconciliation
- Duplicate-record validation
- SQLite integrity verification
- Clean repository initialization
- Independent Python environment installation
- Interactive dashboard testing
- PDF report generation
- Public cloud accessibility testing

## Methodology and Limitations

- Possession counts are estimated from box-score statistics.
- Efficiency ratings are calculated using estimated game possessions.
- Historical matchup profiles have limited sample sizes.
- Team statistics are not adjusted for opponent strength.
- Box-score statistics cannot establish tactical or causal explanations.
- Player comparisons may be affected by role, minutes, and schedule differences.
- The hosted demonstration contains fictional data.
- The platform is not an official Montana State Athletics product.

## Future Development

Potential extensions include:

- Expanded historical datasets
- Current-season opponent scouting
- Strength-of-schedule adjustments
- Player-level game logs
- Shot-location analysis
- Lineup and possession-level analytics
- Validated predictive modeling
- Additional coaching report formats

## About the Developer

**Colby Fisher**

Data Analytics student at Western Governors University with an interest in basketball analytics, data engineering, statistical modeling, and sports performance.

Expected graduation: May 2027.

This independent project was developed to demonstrate how data analytics and software development can support basketball decision-making.

- [LinkedIn](https://www.linkedin.com/in/colby-fisher-23178337b/)
- [GitHub](https://github.com/colby-fisher)
- [Interactive Dashboard](https://bobcat-analytics-lab.streamlit.app/)

## Data Attribution

Montana State Athletics is the source of statistics used in the local research version.

The public demonstration uses independently generated synthetic data. No affiliation, endorsement, or partnership with Montana State University is implied.

---

*Built at the intersection of basketball, data science, and technology.*
