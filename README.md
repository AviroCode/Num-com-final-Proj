Updated todo list

I’m reviewing the repository files so I can summarize the project accurately.

Read [](file:///workspaces/Num-com-final-Proj)

Read [](file:///workspaces/Num-com-final-Proj/README.md)

I’m inspecting the notebook and data files to pull out the main purpose and structure.

Read [](file:///workspaces/Num-com-final-Proj/data/er_schedule_lp.csv)

Read [](file:///workspaces/Num-com-final-Proj/main.ipynb#1-1), lines 1 to 260

## Project overview

This repository is a numerical-methods project focused on improving emergency-room operations. The main work is in main.ipynb, with a small dataset in er_schedule_lp.csv and a basic project description in README.md.

### What it aims to solve
The project tackles two related problems:

- Predicting patient severity from vital signs
- Scheduling patients to doctors and rooms efficiently

### Main approach
It combines two optimization techniques:

- Gradient descent for a linear regression model that predicts a severity score
- Mixed-integer linear programming for scheduling patients while reducing weighted wait times

### Data used
The notebook generates synthetic patient data with features such as:
- Age
- Heart rate
- Blood pressure
- Pain level
- Oxygen saturation

It then creates a severity score and uses that to prioritize treatment.

### Key outputs
The notebook includes:
- A trained regression model
- Performance metrics like R², MSE, RMSE, and MAE
- Visualizations of cost history and predicted-vs-actual severity
- A scheduling optimization example using a sample of patients

### In short
This is essentially a small applied optimization project that shows how numerical methods can support:
- triage/priority assessment, and
- resource allocation in a hospital setting.

If you want, I can also give you a more technical breakdown of the notebook cells or explain the math behind the optimization.
