# CISC7204 Assignment 02 — Data Visualisation with Python

Coursework repository for **CISC7204 Data Science and Data Visualization**, University of Macau,
2026–2027 Semester 1.

Cui Hengming · MC651144

Five modules of visualisation lab work, two dashboard exercises, and the revised pair project
proposal. The notebooks were executed before submission; the charts and tables in them are the
output of the code above them.

## Contents

| Folder | Notebooks | Topic |
|---|---|---|
| `Module01` | Lab01, Lab02 | Exploring and pre-processing a dataset in pandas; Matplotlib and line plots |
| `Module02` | Lab01, Lab02, Lab03 | Area plots, histograms, bar charts; pie, box, scatter and bubble plots; plotting directly from pandas |
| `Module03` | Lab01, Lab02 | Waffle charts, word clouds, regression plots; maps and geospatial data (choropleth) |
| `Module04` | Lab01 + three zipped Dash apps | Plotly basics (scatter, line, bar, bubble, histogram, pie, sunburst); Dash layouts, callbacks and interactive charts |
| `Module05` | Practice and Final notebooks + two zipped Dash apps | Practice project on Australian bushfires; final project dashboard on historical automobile sales |
| `ProjectProposal` | `Proposal_fulltext_EKC.md`, docx, verification notebook | Revised pair proposal (Pair 10): economic growth and urban air quality in China, 31 provinces |

The three `Module04` zips (`Lab02`, `Lab03`, `Lab04`) and the two `Module05` zips hold the Dash
applications, which ship as project folders rather than notebooks. `Module04/projects/` and
`Module05/projects/` are the unzipped copies: open one and run its script (`dash_basics.py`,
`dash_interactivity.py`, `flight_delay.py`, `Dash_wildfire.py`), then open
`http://127.0.0.1:8050`.

Each module keeps a `screenshots/` folder with the Jupyter run and, where the lab asked for it, the
dashboard running in a browser. The file names match the section headings of the notebooks.

## How to read the work

GitHub renders notebooks with their outputs. The Plotly and Dash figures are interactive in a live
notebook but appear as static images or empty frames on GitHub, so the screenshots folder is the
reliable record of what they looked like.

## How to run

```bash
pip install pandas numpy matplotlib seaborn folium plotly dash wordcloud squarify openpyxl jupyter
```

Run Jupyter from inside the module folder, because the notebooks read their CSV and JSON files by
relative path:

```bash
cd Module03
jupyter notebook "CISC7204 Assgn02 Module 03 - Lab02 MC651144 Cui Hengming.ipynb"
```

## About the data

The CSV, XLSX and JSON files beside the notebooks are the course-provided teaching datasets
(Canadian immigration, automobile sales, laptop pricing, wildfire and weather data, US state
boundaries). They are public, small, and contain no personal information.

Two files are not included because of their size: the IBTrACS tropical-cyclone extract used in the
practice dashboard (about 16 MB) and the Moodle page saved as HTML. Both are downloadable from the
course page.

## Note on scope

The lab notebooks follow the exercise instructions; the code, annotations and interpretation are
mine. The pair project proposal is joint work with Peng Longrui (MC649641); the collaboration
statement is included in `ProjectProposal/`. The same proposal idea was first drafted for
Assignment 01 and revised here after feedback.
