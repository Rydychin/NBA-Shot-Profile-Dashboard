# 🏀 NBA Shot Analytics Dashboard

An end-to-end basketball analytics project that automatically collects, processes, and visualizes NBA shot-level data using **Python**, the **NBA API**, **Pandas**, and **Tableau**. The dashboard enables interactive exploration of player shooting performance through dynamic filters, shot maps, and key performance indicators.

## Features

* Automated ETL pipeline to collect shot-level data from the NBA API
* Data cleaning and transformation using Pandas
* Interactive Tableau dashboard with dynamic player filtering
* Shot location visualization using shot charts
* Key performance indicators including:

  * Field Goal %
  * Games Played
  * Shot Attempts
  * Total Makes
  * Points Scored
* Multi-player performance comparisons

---

## Tech Stack

* Python
* Pandas
* NBA API
* Tableau
* ETL
* Data Visualization

---

## Project Structure

```text
NBA-Shot-Profile-Dashboard/
│
├── data/
│   ├── raw/
│   └── processed/
│
├── notebooks/
│   └── build_dataset.ipynb
│
├── tableau/
│   └── CourtVision.twbx
│
├── README.md
├── requirements.txt
└── .gitignore
```

---

## Dashboard Metrics

The interactive dashboard currently includes:

* Field Goal Percentage (FG%)
* Games Played
* Total Shot Attempts
* Total Makes
* Total Points
* Interactive Shot Map
* Player Selection Filter

Additional visualizations such as shot zone efficiency, shot distance distribution, and performance trends are planned for future updates.

---

## Getting Started

Clone the repository:

```bash
git clone https://github.com/Rydychin/NBA-Shot-Profile-Dashboard.git
```

Install the required packages:

```bash
pip install -r requirements.txt
```

Run the data pipeline to generate the processed dataset before opening the Tableau dashboard.
