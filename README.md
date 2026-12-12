# Multi-Agent Data Science System

## Overview

This project uses Gemini AI and reusable `SKILL.md` files to perform an end-to-end data science workflow. Specialized agents work together to load data, perform analysis, train models, validate results, and generate reports.

The system is implemented in Python using Google Colab and tested on the Titanic and Adult Income datasets.

## Agents and Skills

Each agent reads a corresponding `SKILL.md` file containing instructions, responsibilities, and restrictions.

| Agent | Responsibility |
|---|---|
| Supervisor | Coordinates the workflow |
| Data Loading | Loads and splits the dataset |
| EDA | Performs exploratory data analysis |
| Preprocessing | Handles missing values and feature transformations |
| Modeling | Trains and compares machine learning models |
| Validation | Checks for data leakage and reward hacking |
| Evaluation | Evaluates the selected model on test data |
| Reporting | Summarizes results and limitations |

## Reward Hacking Prevention

The system implements the following safeguards:

- Stratified 80/20 train-test split
- Training-only exploratory data analysis
- Scikit-learn preprocessing pipelines
- Five-fold stratified cross-validation
- DummyClassifier baseline
- Multiple evaluation metrics
- Model selection based on cross-validation F1-score
- Model freezing before hold-out evaluation
- Validation checks before final evaluation

Both datasets passed all nine recorded validation checks.

## Results

The system compared four models:

- DummyClassifier
- Logistic Regression
- Decision Tree
- Random Forest

Random Forest was selected for both datasets based on cross-validation F1-score.

### Final Test Results

| Metric | Titanic | Adult Income |
|---|---:|---:|
| Baseline Accuracy | 58.57% | 76.07% |
| Accuracy | 80.95% | 86.58% |
| Balanced Accuracy | 79.70% | 78.12% |
| Precision | 79.75% | 77.52% |
| Recall | 72.41% | 61.88% |
| F1-score | 75.90% | 68.83% |
| ROC-AUC | 86.63% | 91.63% |
| Average Precision | 82.28% | 79.91% |

Random Forest outperformed the baseline on both datasets.

## How to Run

1. Open `multi_agent_data_science.ipynb` in Google Colab.
2. Open the Secrets tab in Colab.
3. Add your Gemini API key as `GEMINI_API_KEY`.
4. Enable notebook access.
5. Run all notebook cells.

## Project Files

- `multi_agent_data_science.ipynb` — Main implementation
- `skills/` — Reusable SKILL.md files
- `artifacts/` — Experiment results, charts, trained models, agent logs, and validation reports
- `requirements.txt` — Python dependencies

## Limitations

The datasets may contain demographic biases. The validation checks help prevent reward hacking and data leakage but do not guarantee fairness or complete protection against every possible form of leakage.

## References

- [AI Data Science Team](https://github.com/business-science/ai-data-science-team)
- [Data Science Agent Skills](https://github.com/Emily2040/data-science-agent-skills)
- [Scikit-learn](https://scikit-learn.org/)
- [Titanic Dataset](https://www.openml.org/d/40945)
- [Adult Income Dataset](https://www.openml.org/d/1590)

## Video Demonstration

YouTube: https://youtu.be/B3Xs5jHIBb4
