# Wind Power Machine Learning

Seminar project for the **Machine Learning** course (Mašinsko učenje) at the Faculty of Information Technologies, Džemal Bijedić University of Mostar, 2026/2027.

The goal of the project is to predict the electricity production of wind turbines using real SCADA data from a wind farm with 134 turbines.

The work is done in stages. Reports and notebooks are written in Bosnian.

## Dataset

**SDWPF** (Spatial Dynamic Wind Power Forecasting), released by Baidu for the ACM KDD Cup 2022.

- 134 turbines, 245 days, one measurement every 10 minutes
- 4,727,520 rows, 13 columns
- columns: turbine ID, day, time, wind speed, wind direction, outside and nacelle temperature, nacelle direction, three blade pitch angles, reactive and active power

The dataset is not included in this repository because of its size (334 MB). Download it from figshare:

https://figshare.com/articles/dataset/SDWPF_dataset/24798654

Then place it in the root of the repository so the notebooks can find it:

```
wind-power-machine-learning/
└── SDWPF_dataset/
    └── sdwpf_kddcup/
        ├── sdwpf_245days_v1.csv
        └── sdwpf_baidukddcup2022_turb_location.csv
```

## Project stages

| Stage | Folder | Description | Status |
|---|---|---|---|
| Z1 | `01_eda` | Exploratory data analysis: structure, missing and invalid values, distributions, relationships | Done |
| Z2 | `02_problem_definition` | Analysis of the assigned 8th variable and definition of three possible ML problems | Done |
| Z3 | `03_feature_engineering` | Variable selection, feature groups, new features, feature selection methods | Next |

### Z1: Exploratory data analysis

- 1.05 % of rows have no measurements; turbine 126 has a gap of almost 20 days
- invalid values: outside temperature above 300 °C, nacelle temperature down to -273 °C, wind direction down to -3,030°, negative active power
- strong but non-linear relationship between wind speed and active power (Spearman 0.85)

### Z2: Possible machine learning problems

- the assigned 8th column (`Ndir`, nacelle direction) is **not suitable** as a target: it is an accumulated circular angle with a different zero reference for each turbine and no relationship with other variables
- three proposed problems:
  1. **Regression**: predicting active power for the next 10 minutes (chosen for Z3)
  2. **Binary classification**: early warning of a turbine stop within the next hour
  3. **Clustering**: grouping the 134 turbines by their operating profile

## Running the notebooks

```
pip install pandas numpy matplotlib seaborn scipy scikit-learn ipykernel
```

Open a notebook in VS Code (Python and Jupyter extensions) or Jupyter and run all cells. Loading the dataset takes 10-20 seconds and around 1 GB of RAM.

## Author

Meho Ćatić
