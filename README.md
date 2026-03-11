# Hospital Admission Records Analysis

## 1. Project Title

Hospital Admission Records Analysis

## 2. Team Members

* Ibrahim Yasin
* Amer Almajali
* Bashar Albdour

## 3. Project Overview

This project analyzes hospital admission records to better understand patterns in patient intake and healthcare utilization. The goal is to help healthcare analysts and decision-makers explore trends such as admission frequency, patient demographics, and common admission causes. The final output will include cleaned datasets and basic analysis that can be extended by future contributors.

## 4. Data Sources

This project uses hospital admission datasets containing information about patient admissions, admission dates, and related healthcare details used for exploratory analysis and future modeling work.

Data is not tracked in this repository. See the setup instructions below
for how to obtain and place the data files before running any analysis.

Expected data location:

data/raw/admissions.csv

Contributors should place the dataset inside the `data/raw/` directory before running any analysis scripts.

## 5. Setup Instructions

Clone the repository and move into the project directory:

```bash
git clone <repo-url>
cd <repo-name>
```

Create a Python virtual environment:

```bash
python -m venv .venv
```

Activate the environment depending on your platform:

```bash
# Mac / Linux
source .venv/bin/activate

# Windows Git Bash
source .venv/Scripts/activate

# Windows CMD
.venv\Scripts\activate.bat

# Windows PowerShell
.venv\Scripts\Activate.ps1
```

Install project dependencies:

```bash
pip install -r requirements.txt
```

Verify the environment setup:

```bash
python test_environment.py
```

If the setup is successful, the script will confirm that the Python environment and dependencies are configured correctly.

## 6. Project Structure

project-name/
├── README.md             — Project overview and setup instructions
├── CHANGELOG.md          — Record of notable changes
├── AGENTS.md             — AI contribution policy
├── requirements.txt      — Python dependencies
├── setup.sh              — Automated environment setup script
├── test_environment.py   — Environment validation
├── .gitignore            — Files excluded from version control
├── src/                  — Production source code (importable modules)
├── notebooks/            — Exploratory analysis notebooks
├── data/                 — Data directory (contents not committed to Git)
│   └── raw/              — Original unmodified data files
└── tests/                — Automated tests

## 7. Running the Project

After completing the setup instructions and activating the virtual environment, you can run the environment test to ensure everything is configured correctly:

```bash
python test_environment.py
```

Future analysis scripts will be added to process the hospital admission data and generate insights from the dataset.
