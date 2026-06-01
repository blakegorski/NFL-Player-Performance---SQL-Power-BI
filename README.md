NFL Player Performance Analytics — Design Spec
Date: 2026-05-31
Goal: Build a multi-season NFL player performance database with SQL and a Power BI dashboard to strengthen a data analytics resume.

Overview
A portfolio project analyzing NFL player performance across the 2020–2024 seasons. The project demonstrates SQL skills (JOINs, CTEs, window functions, aggregations) and data visualization skills (Power BI), which are core requirements for most data analyst roles.

Data Source
Source: Kaggle NFL datasets or Pro Football Reference (free, publicly available)
Seasons: 2020–2024 (5 seasons)
Positions covered: QB, RB, WR
Format: CSV files downloaded and loaded into a local SQL database
Database
Engine: SQLite (no server setup required) or PostgreSQL (more enterprise-friendly for resume)
Schema: Four tables
Tables
players

Column	Type	Description
player_id	INTEGER PK	Unique player identifier
name	TEXT	Full name
position	TEXT	QB, RB, or WR
draft_year	INTEGER	Year drafted
team	TEXT	Most recent team
teams

Column	Type	Description
team_id	INTEGER PK	Unique team identifier
name	TEXT	Team name
city	TEXT	City
conference	TEXT	AFC or NFC
division	TEXT	e.g., NFC East
games

Column	Type	Description
game_id	INTEGER PK	Unique game identifier
season	INTEGER	Season year
week	INTEGER	Week number
home_team_id	INTEGER FK	References teams
away_team_id	INTEGER FK	References teams
home_score	INTEGER	Final score
away_score	INTEGER	Final score
player_stats

Column	Type	Description
stat_id	INTEGER PK	Unique stat row identifier
player_id	INTEGER FK	References players
game_id	INTEGER FK	References games
pass_yards	INTEGER	Passing yards (QBs)
pass_tds	INTEGER	Passing touchdowns
rush_yards	INTEGER	Rushing yards
rush_tds	INTEGER	Rushing touchdowns
rec_yards	INTEGER	Receiving yards
rec_tds	INTEGER	Receiving touchdowns
targets	INTEGER	Targets (WRs/RBs)
Analytical Queries
Six queries ordered from foundational to advanced, demonstrating a range of SQL skills:

#	Question	SQL Concepts
1	Top 10 passers by total yards (2020–2024)	GROUP BY, SUM, ORDER BY
2	RBs with year-over-year rushing yard improvement	CTE, LAG window function
3	Most consistent WRs by game-to-game variance	AVG, STDDEV aggregation
4	Top performers by position per season	RANK() OVER PARTITION BY
5	Players who peaked above their career average in a specific season	CTE, subquery comparison
6	Teams whose players scored the most combined TDs	Multi-table JOIN across all four tables
Power BI Dashboard
Three-page report connecting directly to the SQL database via native connector (live refresh).

Page 1 — League Overview

Bar chart: Top 10 players by total yards, filterable by position
Slicer: Season (2020–2024)
Page 2 — Player Deep Dive

Line chart: Selected player's yards and TDs by season
Card visuals: Career totals, peak season
Slicers: Player name, position
Page 3 — Rankings

Table: Season rankings by position with conditional formatting (top 5 highlighted)
Bar chart: Most consistent WRs ranked by lowest variance
Project Structure
NFL-Analytics/
├── data/
│   └── raw/              # Downloaded CSV source files
├── sql/
│   ├── schema.sql        # CREATE TABLE statements
│   ├── load_data.sql     # Data import scripts
│   └── queries.sql       # All 6 analytical queries with comments
├── powerbi/
│   └── nfl_dashboard.pbix
└── README.md             # Description, setup instructions, dashboard screenshot
Resume Bullet
Built a multi-season NFL player performance database in SQL, writing queries using CTEs, window functions, and multi-table JOINs to surface player trends across 5 seasons. Visualized findings in a Power BI dashboard with dynamic filters by player, position, and season.

Success Criteria
All four tables populated with 2020–2024 data
All 6 queries run without errors and return meaningful results
Power BI dashboard has all 3 pages with working slicers and live SQL connection
Project is on GitHub with a README and dashboard screenshot
