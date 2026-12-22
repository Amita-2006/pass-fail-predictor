# Pass-or-fail predictor

A small web app that estimates the chance that a student passes an exam (final score 40 or more) from
five study habits. It is a practice project built on made-up data.

A student learning machine learning, or a teacher explaining it, could use this app to see how changing study habits changes a model's prediction.

## About the model

- Model: logistic regression (scikit-learn), trained on 400 made-up students.
- Inputs: study hours per week, attendance, sleep hours, practice tests taken, previous score.
- Output: the chance of passing, and "likely to pass" or "at risk of failing".
- Test results (80 students the model never saw): accuracy 0.900, precision for fail 0.857, recall for fail 0.667.
- Repeated cross-validation gives a more cautious picture: accuracy about 0.85, recall for fail about 0.55.

Full details, weaknesses and fairness concerns: see [model-report.pdf](model-report.pdf).

## Start the app on your own computer

You need Python 3.10 or newer.

```bash
python -m venv .venv
# Windows PowerShell:  .venv\Scripts\Activate.ps1
# Windows cmd.exe:     .venv\Scripts\activate.bat
# macOS or Linux:      source .venv/bin/activate
pip install -r requirements.txt
python train_model.py        # saves model.joblib and model_info.json
streamlit run app.py         # opens the app in your browser
```

Gradio version: `pip install gradio`, then `python app_gradio.py` and open the address it prints.

## Files

| File | What it is |
|---|---|
| app.py | the Streamlit app |
| app_gradio.py | the same app with Gradio |
| train_model.py | trains, tests and saves the model |
| requirements.txt | the Python packages the app needs |
| ml_student_scores_v1.csv | the made-up training data |
| model-report.pdf | the model report |

## Limits

Do not use this app to grade, rank, select or label real students. It was trained on made-up data,
it misses many students who fail, and it knows nothing about health, family or exam day.
Its fairness across groups of students has not been tested.

## Demo
https://pass-fail-predictor-ayvenwm55fp92gnjhxuj5i.streamlit.app/
