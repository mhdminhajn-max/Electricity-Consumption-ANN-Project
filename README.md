# Electricity Consumption Prediction Using Artificial Neural Networks (ANN)

A beginner-friendly regression project using the **UCI Individual Household Electric Power Consumption** dataset. The notebook trains a feed-forward Artificial Neural Network (ANN) to predict the next chronological observation's `Global_active_power`.

## Project overview

Electricity consumption varies over time. This project demonstrates how historical household meter measurements and calendar features can be used to estimate the next minute's active power consumption.

- **Task:** supervised regression / one-step-ahead forecasting
- **Target:** next observation's `Global_active_power` (kilowatts)
- **Dataset subset:** up to 4,000 genuine, chronologically ordered UCI records
- **Framework:** TensorFlow / Keras

## Dataset

Source: [UCI Machine Learning Repository — Individual Household Electric Power Consumption](https://archive.ics.uci.edu/dataset/235/individual+household+electric+power+consumption)

The original dataset contains 2,075,259 one-minute measurements and 9 variables, collected from a household in Sceaux, France, from December 2006 to November 2010. The original text file is semicolon-delimited and uses `?` to represent missing measurement values.

The included `electricity_consumption.csv` was created from the original uploaded UCI text file:
1. Parsed the original semicolon-delimited data and interpreted `?` as missing.
2. Converted measurement columns to numeric values and combined `Date` and `Time` into a timestamp.
3. Removed rows with missing measurements or invalid timestamps.
4. Removed duplicate rows, sorted chronologically, and selected the first 4,000 valid observations.
5. Saved the selected records as a comma-separated CSV.

The included CSV has **4000 rows** and spans **2006-12-16 17:24:00** through **2006-12-19 12:03:00**. It contains real source records, not generated or synthetic observations.

### Dataset citation

Hebrail, G. and Berard, A. (2006). *Individual Household Electric Power Consumption*. UCI Machine Learning Repository. https://doi.org/10.24432/C58K54

The dataset is distributed under the **CC BY 4.0** license. Review the dataset page for attribution and license details.

## Technologies

- Python 3
- pandas, NumPy
- Matplotlib, Seaborn
- scikit-learn
- TensorFlow / Keras
- Jupyter Notebook

## ANN architecture

| Layer | Configuration |
|---|---|
| Input | One value per model feature |
| Dense | 128 neurons, ReLU |
| Dropout | 0.20 |
| Dense | 64 neurons, ReLU |
| Dropout | 0.15 |
| Dense | 32 neurons, ReLU |
| Output | 1 neuron, linear |

- Optimizer: Adam (`learning_rate=0.001`)
- Loss: Mean Squared Error (MSE)
- Tracked metrics: Mean Absolute Error (MAE), Root Mean Squared Error (RMSE)
- Early stopping: monitors validation loss, patience 15, restores best weights

## Methodology

1. Load and inspect the provided CSV.
2. Check missing values and duplicate rows.
3. Explore consumption trends, distributions and correlations.
4. Create calendar features and cyclical encodings.
5. Shift the target by one row: features at time *t* predict active power at time *t+1*.
6. Split chronologically into 70% training, 15% validation and 15% test sets.
7. Fit `StandardScaler` on training features only; transform validation and test data.
8. Train the ANN without shuffling time-ordered training rows.
9. Evaluate once on the held-out test set.
10. Save the trained model as `ann_electricity_model.keras`.

## Evaluation

The notebook reports MAE, MSE, RMSE and R² and plots training/validation loss and actual-versus-predicted values.

**No model performance numbers are pre-filled in this README.** Run the notebook to produce metrics in your environment; results depend on the TensorFlow version and training environment. Do not interpret this small subset as a benchmark for the full dataset.

## Installation and usage

### 1. Extract the project

Extract `Electricity_Consumption_ANN_Project.zip`.

### 2. Create and activate a virtual environment (recommended)

Windows PowerShell:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

macOS / Linux:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### 4. Launch Jupyter

```bash
jupyter notebook
```

Open `ANN_Electricity_Prediction.ipynb` and run the cells from top to bottom. Keep `electricity_consumption.csv` in the same directory as the notebook.

### 5. Saved model

After the final cell runs, the model is saved to `ann_electricity_model.keras` in the notebook's working directory. The saved model is generated at runtime and is not included in the starter ZIP.

## Project structure

```text
Electricity-Consumption-ANN/
├── electricity_consumption.csv
├── ANN_Electricity_Prediction.ipynb
├── README.md
├── requirements.txt
└── .gitignore
```

## Notes and limitations

- The project intentionally uses at most 4,000 real observations to keep it manageable.
- The prediction target is the next chronological row, not the current row.
- The chronological split avoids randomly mixing earlier and later records.
- Scaling is fitted on training data only to reduce leakage.
- The small subset limits generalisation; use a larger chronological sample and walk-forward validation for serious forecasting.
- This is an educational project, not an operational energy-management system.

## GitHub

Create a repository named `Electricity-Consumption-ANN` under your GitHub account, then from this project folder run:

```bash
git init
git add electricity_consumption.csv ANN_Electricity_Prediction.ipynb README.md requirements.txt .gitignore
git commit -m "Add electricity consumption ANN project"
git branch -M main
git remote add origin https://github.com/mhdminhajn-max/Electricity-Consumption-ANN.git
git push -u origin main
```

The commands above are provided for you to run; this project has **not** been pushed to GitHub.
