%%writefile README.md
# CO2 Emissions Prediction using Linear Regression

This repository contains a machine learning project that predicts CO2 emissions of vehicles based on their engine size and fuel consumption. The model is built using Python, Scikit-Learn, and standard data science libraries.

## Project Highlights
- **Exploratory Data Analysis (EDA):** Visualized relationships between vehicle features and CO2 emissions using scatter matrices.
- **Rigorous Data Preprocessing:** Followed strict machine learning best practices by splitting the dataset into training and testing partitions *before* fitting and applying the `StandardScaler` to prevent data leakage.
- **Modeling:** Built and evaluated multiple Linear Regression models to establish baseline and optimized prediction parameters.

## Dataset
The dataset contains model-specific fuel consumption ratings and estimated carbon dioxide emissions for light-duty vehicles.
Key features utilized:
- `ENGINESIZE` (Engine displacement in liters)
- `FUELCONSUMPTION_COMB_MPG` (Combined fuel consumption rating in miles per gallon)
- `CO2EMISSIONS` (Carbon dioxide emissions in grams per kilometer - Target)

## Getting Started

### Prerequisites
Install the required packages using pip:
```bash
pip install -r requirements.txt
```

### Usage
Run the Jupyter notebook to step through the preprocessing, visualization, and modeling pipeline:
```bash
jupyter notebook
