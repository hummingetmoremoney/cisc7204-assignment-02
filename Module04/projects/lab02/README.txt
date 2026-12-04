CISC7204 Assignment 02 - Module 04 - Lab 02
Dash Basics - HTML and Core Components
MC651144 Cui Hengming

Files
  dash_basics.py             the dashboard as described in the lab (title: Airline Dashboard)
  dash_basics_exercise.py    the practice task (title: Airline On-time Performance Dashboard, font size 50)
  screenshots/               the running applications

How to run
  pip install pandas dash plotly
  python dash_basics.py
  then open the address printed in the terminal, which is http://127.0.0.1:8050

Answers to the practice questions
  1. New title, font size 50:
       html.H1('Airline On-time Performance Dashboard',
               style={'textAlign': 'center', 'color': '#503D36', 'font-size': 50})
     Saved in dash_basics_exercise.py.
  2. Save the file, stop the running app, start it again with python dash_basics.py
     and open the port printed in the terminal. The new title appears.
  3. To stop the running app from the terminal: press CTRL + C.

Note: the script reads airline_data.csv from the course URL, so it needs an internet
connection on first run.
