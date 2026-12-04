CISC7204 Assignment 02 - Module 05 Final Project - Lab 02
Automobile Sales Statistics Dashboard
MC651144 Cui Hengming

Files
  DV0101EN-Final-Assign-Part-2-Questions.py   the completed dashboard
  screenshots/                                the running application, one screenshot per report

How to run
  pip install pandas dash plotly
  python DV0101EN-Final-Assign-Part-2-Questions.py
  then open the address printed in the terminal, which is http://127.0.0.1:8050

How to use it
  1. Pick "Yearly Statistics" or "Recession Period Statistics" in the first dropdown.
  2. The second dropdown is enabled only for Yearly Statistics; choose the year there.
  3. Four charts are drawn in a 2 by 2 grid:
       Yearly Statistics      - yearly sales for the whole period, total monthly sales of
                                the chosen year, average vehicles sold by vehicle type,
                                advertising expenditure by vehicle type
       Recession Period       - average sales per recession year, average vehicles sold by
                                vehicle type, expenditure share by vehicle type,
                                unemployment rate against sales by vehicle type

Note: the second dropdown starts on the placeholder "Select-year", so the charts appear
after a year is chosen, as the lab describes. The script reads automobile-sales.csv from
the course URL, so it needs an internet connection on first run.
