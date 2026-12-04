# Credit Risk Modeling

The task is to predict whether a loan reached 30 or more days past due (30+ DPD), using information intended to be available when a customer applies.

The target is derived from `max_dpd`: `target_30dpd = 1` when `max_dpd >= 30`, and `0` otherwise. It records delinquency observed by the dataset's 1 July 2022 snapshot; it does not establish whether a loan would ever become delinquent after that date.

## Project contents

```text
credit-risk-modeling/
├── .gitignore
├── README.md
├── main.ipynb
├── requirements.txt
├── data/                     # local data folder; excluded from Git
│   ├── data.csv              # full assignment dataset
│   └── data_sample.csv       # optional smaller sample
└── .venv/                    # local Python environment; excluded from Git
```

The repository contains the notebook and dependency list. 
**Note:** _I deliberately didn't include the dataset in the online repo to keep them confidential.
I also didn't include them in the local package. To test my solution locally, you've got to put the dataset file inside the data folder, naming it data.csv

I also didn't - clearly - include the virtual environment.

## Data setup

Obtain the assignment dataset separately and place the full file here:

```text
data/data.csv
```

The notebook reads this path in its first code cell. If you want to work with the smaller sample instead, place it in `data/` and change `DATA_PATH` in that cell to `Path("data") / "data_sample.csv"`.

## Run locally

The commands below are for Windows PowerShell, from the project root. If you already created the project’s `.venv`, activate that environment and continue with the installation step.

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python -m pip install notebook
```

Start the local Jupyter Notebook server:

```powershell
python -m notebook
```

Open the local URL printed in the terminal (usually `http://localhost:8888/tree`) and select `main.ipynb`. In the notebook, restart the kernel and run all cells from top to bottom. The analysis uses the full dataset by default and may take several minutes to complete. Stop the server from the terminal with **Ctrl+C**.

## Analysis and results

The notebook covers data exploration, target and feature design, preprocessing, chronological model evaluation, and diagnostic visualizations. Loans issued in May and June 2022 were excluded because they had little time for delinquency to be recorded by the snapshot. The remaining data was split by issue date: March 2020–September 2021 for training, October–December 2021 for validation, and January–April 2022 for the final holdout.

The notebook compares regularized logistic regression with a fixed histogram gradient-boosting model. The boosting candidate performed modestly better on validation, while logistic regression provides a more interpretable reference. Both models predicted an average risk below the observed 30+ DPD rate in the final holdout. That comparison is descriptive: the period had already been inspected during the logistic-regression diagnostics and was not used for further tuning or threshold selection. The notebook contains the detailed metrics, figures, conclusions, and assumptions.

## Limitations

The target reflects outcomes recorded by the 1 July 2022 snapshot, and loans had different amounts of follow-up time. The dataset does not provide repayment due dates or delinquency-event dates to establish equal observation windows. It also lacks loan amounts and terms, income and expenses, and scheduled payment details, which would help represent affordability and repayment exposure.

Gender was excluded from scoring and reviewed separately. This comparison is a limited fairness check and does not establish that the model is fair. The work is an assignment prototype, not a production lending model or an approval policy.
