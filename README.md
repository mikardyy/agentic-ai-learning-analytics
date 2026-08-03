# Role-Based Agentic AI for Personalized Learning Recommendation

Source code for **A Role-Based Agentic AI Framework for Personalized Learning Recommendation Using LMS Learning Analytics**.

This project develops a role-based Agentic AI pipeline that transforms Learning Management System (LMS) data into personalized learning recommendations. The implementation combines learning analytics feature engineering, Random Forest-based student final-result prediction, structured recommendation planning, and an LLM-based recommendation writer.

## System Pipeline

```text
OULAD Dataset
    -> Learning Analytics Feature Engineering
    -> Random Forest Prediction
    -> Learning Analytics Agent
    -> Prediction Interpretation Agent
    -> Recommendation Planning Agent
    -> Recommendation Writer Agent
    -> Guardrails
    -> Personalized Learning Recommendations
```

## Main Components

The notebook contains:

- OULAD data loading and preprocessing
- LMS engagement, assessment, submission, and student-profile feature engineering
- Multi-class student final-result prediction
- Baseline model comparison and stratified cross-validation
- Random Forest holdout evaluation
- Fail-class error analysis and mitigation experiments
- Four-role Agentic AI recommendation pipeline
- CrewAI and Ollama integration
- Automated agentic evaluation
- Ablation, groundedness, robustness, and alternative LLM-writer experiments

## Repository Structure

```text
.
├── agentic-ai-learning-analytics.ipynb
├── README.md
├── requirements.txt
├── .gitignore
└── .python-version
```

Generated experiment files are written to the `outputs/` directory and are excluded from version control by default.

## Dataset

This project uses the **Open University Learning Analytics Dataset (OULAD)**.

Download the dataset from:

- Kaggle: https://www.kaggle.com/datasets/thedevastator/open-university-learning-analytics-dataset/data
- Official OULAD information: https://analyse.kmi.open.ac.uk/open_dataset

Extract the dataset into a folder named:

```text
uci-open-university-learning-analytics-dataset/
```

Place that folder in the repository root. The notebook expects these primary files:

```text
studentInfo.csv
studentVle.csv
studentAssessment.csv
assessments.csv
vle.csv
```

The dataset folder is intentionally excluded from GitHub because it should be downloaded separately from its original source.

## Environment

Recommended environment:

```text
Python 3.11.9
JupyterLab
Ollama
```

The main local LLM is:

```text
qwen2.5:7b
```

The optional writer-comparison experiment uses:

```text
llama3.1:8b
```

## Installation

### 1. Clone the repository

```bash
git clone https://github.com/YOUR-USERNAME/agentic-ai-learning-analytics.git
cd agentic-ai-learning-analytics
```

### 2. Create a virtual environment

Windows PowerShell:

```powershell
py -3.11 -m venv .venv
.\.venv\Scripts\Activate.ps1
```

Windows Command Prompt:

```bat
py -3.11 -m venv .venv
.venv\Scripts\activate
```

macOS or Linux:

```bash
python3.11 -m venv .venv
source .venv/bin/activate
```

### 3. Install Python dependencies

```bash
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

### 4. Install and prepare Ollama

Install Ollama from its official website, then pull the required model:

```bash
ollama pull qwen2.5:7b
```

Optional model for the comparison experiment:

```bash
ollama pull llama3.1:8b
```

Start Ollama if it is not already running:

```bash
ollama serve
```

### 5. Run the notebook

```bash
jupyter lab
```

Open:

```text
agentic-ai-learning-analytics.ipynb
```

Run the notebook sequentially from the first cell. Make sure the dataset folder is available before running the data-loading section.

## Main Reported Results

The final paper reports the following holdout performance for the selected Random Forest model:

| Metric | Value |
|---|---:|
| Accuracy | 0.7300 |
| Balanced accuracy | 0.6886 |
| Macro precision | 0.6822 |
| Macro ROC-AUC OvR | 0.9147 |

The role-based Agentic AI evaluation processed 30 student cases across three repeated runs, resulting in 90 successful executions.

| Metric | Value |
|---|---:|
| Output success rate | 1.0000 |
| Format validity rate | 1.0000 |
| Guardrail pass rate | 1.0000 |
| Plan-tag alignment | 0.9917 |
| Risk-recommendation consistency | 0.9667 |

These results evaluate technical reliability, structured validity, guardrail adherence, and recommendation consistency within the proof-of-concept setting. They do not replace instructor or student validation.

## Important Notes

- Do not upload Kaggle credentials, API keys, `.env` files, or local dataset files.
- Ollama is an external application and is not installed through `requirements.txt`.
- The notebook uses a local Ollama endpoint, normally available at `http://127.0.0.1:11434`.
- Running all CrewAI and LLM evaluation cells may take considerable time depending on the computer.
- For exact environment replication, create a lock file on the original machine after activating the working environment:

```bash
python -m pip freeze > requirements-lock.txt
```

## Author

**Mikail Ardyas Wibowo**  
School of Computing, Telkom University

## Academic Use

This repository accompanies an undergraduate final-project implementation and related conference paper. Cite the paper and the OULAD dataset when using or discussing this work.
