CISC7204 Assignment 02 - Module 04 - Lab 04
Flight Delay Time Statistics Dashboard
MC651144 Cui Hengming

Files
  flight_delay.py    the five chart dashboard as described in the lab
  flight_details.py  the practice task (renamed file, title Flight Details Statistics Dashboard, font size 35)
  screenshots/       the running applications, with the default year and with 2018

How to run
  pip install pandas dash plotly
  python flight_delay.py
  then open the address printed in the terminal, which is http://127.0.0.1:8050

Answers to the practice questions
  1. New title, font size 35:
       html.H1('Flight Details Statistics Dashboard',
               style={'textAlign': 'center', 'color': '#503D36', 'font-size': 35})
  2. Save as flight_details.py, then run python flight_details.py and open the printed port.
  3. To stop the running app from the terminal: press CTRL + C.

Note: the script reads airline_data.csv from the course URL, so it needs an internet
connection on first run.
