# Hospital Admission Records Analysis Environment

## 1. Project Title
Hospital Admission Records Analysis Environment

---

## 2. Team Members
- Naseem Migdadi

---

## 3. Project Overview
This project prepares a shared and reproducible Python environment for analyzing hospital admission records for a regional health authority. The goal is to ensure that every team member can quickly recreate the same development environment and run the project without dependency issues. The environment includes required Python packages and a validation script to confirm that the setup works correctly before any analysis code is written.

---

## 4. Data Sources
This project will analyze hospital admission records provided by a regional health authority. The dataset will contain information such as admission dates, patient diagnoses, hospital departments, and treatment outcomes.

Data is not tracked in this repository. See the setup instructions below
for how to obtain and place the data files before running any analysis.

Expected data location:

```
data/raw/admissions.csv
```

Directory structure for data:

```
data/
└── raw/
    └── admissions.csv
```

---

## 5. Setup Instructions

Follow these steps to set up the project environment.

### Clone the Repository

```bash
git clone <repo-url>
cd aispire-foundations-<your-username>
```

### Create a Virtual Environment

```bash
python -m venv .venv
```

### Activate the Virtual Environment

Mac / Linux
```bash
source .venv/bin/activate
```

Windows Git Bash
```bash
source .venv/Scripts/activate
```

Windows CMD
```bash
.venv\Scripts\activate.bat
```

Windows PowerShell
```bash
.venv\Scripts\Activate.ps1
```

After activation, your terminal prompt should show:

```
(.venv)
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Verify the Environment

Run the validation script:

```bash
python test_environment.py
```

Expected output:

```
Environment OK
```

If this message appears, the environment setup is correct.

---

## 6. Project Structure

```
aispire-foundations/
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
```

Description of key directories:

- **src/** – Production Python modules used in the project  
- **notebooks/** – Exploratory data analysis and experimentation  
- **data/** – Stores datasets used in the project (not committed to Git)  
- **tests/** – Automated tests for verifying project functionality  

---

## 7. Contributing

### Branch Naming Convention

Use clear branch prefixes based on the type of change:

```
feature/<feature-name>
setup/<environment-task>
fix/<bug-description>
docs/<documentation-update>
```

Examples:

```
setup/environment
feature/data-cleaning
fix/import-error
```

---

### Pull Request Process

1. Create a new branch from `main`

```bash
git checkout -b setup/environment
```

2. Make your changes and stage the files

```bash
git add requirements.txt .gitignore README.md
```

3. Commit with a descriptive message

```bash
git commit -m "Add requirements and configure project environment"
```

4. Push the branch to GitHub

```bash
git push --set-upstream origin setup/environment
```

5. Open a Pull Request on GitHub.

The PR description should include:
- What changes were made
- How to activate the environment
- How to run `test_environment.py`
- Confirmation that it prints **Environment OK**

---

### Commit Message Format

Use clear and descriptive commit messages:

```
Add project environment configuration
Update README setup instructions
Fix .gitignore to exclude virtual environment
```

Avoid vague commit messages such as:

```
done
update
fix
```

---

## Environment Validation

After completing setup, contributors should be able to:

1. Activate the virtual environment  
2. Install dependencies  
3. Run:

```bash
python test_environment.py
```

If the output is:

```
Environment OK
```

the environment is correctly configured.