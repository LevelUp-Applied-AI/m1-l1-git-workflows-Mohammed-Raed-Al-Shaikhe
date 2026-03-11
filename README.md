# Hospital Admission Records Analysis

## Team Members

- Mohammed Alshaikhe
- Eyad Abu Fares
- Ghaleb Shhab

## Project Overview

This project analyzes hospital admission records to identify
patterns in patient admissions and healthcare demand.

The goal is to clean and analyze hospital data using Python
and produce insights that can help healthcare administrators
better understand admission trends.

## Data Sources

The project uses hospital admission records stored as CSV files.

Data is not tracked in this repository. See the setup instructions
below for how to obtain and place the data files before running
any analysis.

Expected data location:

data/raw/admissions.csv

## Setup Instructions

Clone the repository:
git clone <https://github.com/LevelUp-Applied-AI/m1-l1-git-workflows-<Your-Name>.git>
cd m1-l1-git-workflows-<Your-Name>/

Create the virtual environment:
python -m venv .venv

Activate the environment:

Mac / Linux:
source .venv/bin/activate

Windows Git Bash:
source .venv/Scripts/activate

Windows CMD:
.venv\Scripts\activate.bat

Windows PowerShell:
.venv\Scripts\Activate.ps1

Install dependencies:
pip install -r requirements.txt

Verify the environment:
python test_environment.py

Expected output:
Environment OK

## Project Structure

m1-l1-git-workflows-<Your-Name>>/
├── README.md
├── CHANGELOG.md
├── AGENTS.md
├── requirements.txt
├── setup.sh
├── test_environment.py
├── .gitignore
├── src/
├── notebooks/
├── data/
│ └── raw/
└── tests/

## Contributing

Branch naming:
feature/<name>
setup/<name>
fix/<name>

Workflow:

1. Create a branch from `main`
2. Make changes
3. Commit with clear messages
4. Open a Pull Request

Example commit message:
Add data preprocessing script

Note:

`setup.sh` runs best in **Git Bash** on Windows.
