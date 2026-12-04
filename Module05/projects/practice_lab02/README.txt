CISC7204 Assignment 02 - Module 05 Practice Project - Lab 02
Dashboard to display charts based on selected Region and Year
MC651144 Cui Hengming

Files
  Dash_wildfire.py    the dashboard as described in the lab
  screenshots/        the running application, with the default selection and with another one

How to run
  pip install pandas dash plotly
  python Dash_wildfire.py
  then open the address printed in the terminal, which is http://127.0.0.1:8050

What the dashboard does
  The radio items choose one of the seven regions, the dropdown chooses a year.
  Both charts are rebuilt by one callback:
    left  - pie chart, monthly average estimated fire area for that region and year
    right - bar chart, monthly average count of pixels for presumed vegetation fires

Note: the script reads Historical_Wildfires.csv from the course URL, so it needs an
internet connection on first run.
