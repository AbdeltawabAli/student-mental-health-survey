# Student Mental Health Survey

Exploratory analysis and decision-tree exercise on an external survey table.

## How it works

1. Inspect the survey fields and plot selected distributions.
2. Encode categories, scale features as in the notebook, and split labeled rows.
3. Fit a decision tree to demonstrate a basic classification workflow.

## Run locally

**Stack:** Python, Jupyter Notebook, numpy, pandas, matplotlib, seaborn, scikit-learn.

1. Open a local copy of the repository in a terminal.
2. Supply an authorized `MentalHealthSurvey.csv` and replace the Kaggle path. Do not publish individual responses.
3. Install the dependencies and start Jupyter:

   ```bash
   python -m pip install notebook numpy pandas matplotlib seaborn scikit-learn
   jupyter notebook student-mental-health-survey.ipynb
   ```

4. Select the notebook you want to run, review any platform-specific paths or setup cells, then execute it from the top. Previously saved outputs are not required.

## Repository layout

- [`LICENSE`](LICENSE): License and its terms.
- [`student-mental-health-survey.ipynb`](student-mental-health-survey.ipynb): Project notebook.

## Scope

The archive contains no respondent records or validated performance. It is not a clinical screening or assessment tool.

## Source

Public Kaggle notebooks by Abdeltawab Ali, licensed under Apache-2.0:

- https://www.kaggle.com/code/abdeltawabali/student-mental-health-survey

Code cells match the public notebook views. Saved outputs, environment metadata, datasets and model files are not included. Text cells were reconstructed from their public rendering where applicable.
