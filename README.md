# Credit Risk Modeling

This project addresses a data science assignment on consumer-loan credit risk. The notebook estimates whether a loan reached 30 or more days past due (30+ DPD), using information intended to be available when a customer applies.

The target is derived from `max_dpd`: `target_30dpd = 1` when `max_dpd >= 30`, and `0` otherwise. It records delinquency observed by the dataset's 1 July 2022 snapshot; it does not establish whether a loan would ever become delinquent after that date.

## Project contents

```text
credit-risk-modeling/
├── .gitignore
├── README.md
├── main.ipynb
├── requirements.txt
├── data/                     # local data folder; excluded from Git
│   └── data.csv              # assignment dataset, provided separately
└── .venv/                    # local Python environment; excluded from Git
```

The dataset and virtual environment are not included in the repository or ZIP package. The notebook uses the full assignment dataset; it does not use `data_sample.csv`.

## Data setup

Obtain the assignment dataset separately. Create a `data` folder in the project root if needed, then place the full file here:

```text
data/data.csv
```

The notebook reads this path in its first code cell.

## Run locally

Clone the repository and move into its folder:

```text
git clone https://github.com/IyadKhuder/credit-risk-modeling.git
cd credit-risk-modeling
```

Create and activate a virtual environment. Use the commands for your operating system; if `.venv` already exists, skip the creation command.

**Windows PowerShell**

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
```

**macOS or Linux**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

With the environment active, install the project libraries and Jupyter Notebook:

```bash
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python -m pip install notebook
```

From the project root, start the local Jupyter Notebook server:

```bash
python -m notebook
```

Open the local URL printed in the terminal (usually `http://localhost:8888/tree`) and select `main.ipynb`. Restart the kernel and run all cells from top to bottom. The analysis uses the full dataset by default and may take several minutes to complete. Stop the server from the terminal with **Ctrl+C**.

## Analysis and results

The notebook covers data exploration, target and feature design, preprocessing, chronological model evaluation, and diagnostic visualizations. Loans issued in May and June 2022 were excluded because they had little time for delinquency to be recorded by the snapshot. The remaining data was split by issue date: March 2020–September 2021 for training, October–December 2021 for validation, and January–April 2022 for the final holdout.

The notebook compares regularized logistic regression with a fixed histogram gradient-boosting model. The boosting candidate performed modestly better on validation, while logistic regression provides a more interpretable reference. Both models predicted an average risk below the observed 30+ DPD rate in the final holdout. That comparison is descriptive: the period had already been inspected during the logistic-regression diagnostics and was not used for further tuning or threshold selection. See `main.ipynb` for detailed metrics, figures, conclusions, and assumptions.

## Limitations

The target reflects outcomes recorded by the 1 July 2022 snapshot, and loans had different amounts of follow-up time. The dataset does not provide repayment due dates or delinquency-event dates to establish equal observation windows. It also lacks loan amounts and terms, income and expenses, and scheduled payment details, which would help represent affordability and repayment exposure.

Gender was excluded from scoring and reviewed separately. This is a limited fairness check and does not establish that the model is fair. The work is an assignment prototype, not a production lending model or an approval policy.
