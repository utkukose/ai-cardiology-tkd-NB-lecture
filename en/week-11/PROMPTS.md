# Prompts of Week 11

**Artificial Intelligence with Python: A Hands-on Training Program for Cardiologists**<br>
Turkish Society of Cardiology · First version: November 2026

[Week 11](README.md) · [Türkçe](../../tr/hafta-11/PROMPTLAR.md)

This file holds every prompt of the Python notebook of Week 11: the prompts of the parts *Prompt and application* of the applications, the prompt of the weekly project and the fix prompt. Each prompt asks an AI tool for a whole application, from the download of the data to the result. On GitHub, every prompt has a copy button in its upper right corner.

The prompts contain no patient data, and no patient data may be added to them. Real patient data are processed only on the computer of the institution; they never go into a prompt, into Google Colab or into an AI tool.

1. [Working with a prompt](#working-with-a-prompt)
2. [Stop 1: The question, the data and the model: The first three steps of the worked final project](#stop-1-the-question-the-data-and-the-model-the-first-three-steps-of-the-worked-final-project)
   - [Application 1.1: The question and the data: A structured question and the Cleveland data](#application-11-the-question-and-the-data-a-structured-question-and-the-cleveland-data)
   - [Application 1.2: Preparing the data and choosing the model: Audit, split, sample size and a reference](#application-12-preparing-the-data-and-choosing-the-model-audit-split-sample-size-and-a-reference)
   - [Application 1.3: Training, optimising and explaining the model: Setting, bootstrap and contributions](#application-13-training-optimising-and-explaining-the-model-setting-bootstrap-and-contributions)
3. [Stop 2: Clinical validity and a reproducible pipeline](#stop-2-clinical-validity-and-a-reproducible-pipeline)
   - [Application 2.1: Evaluating the clinical validity: Calibration, a rule-out threshold and the size of an external validation](#application-21-evaluating-the-clinical-validity-calibration-a-rule-out-threshold-and-the-size-of-an-external-validation)
   - [Application 2.2: Mini project: Personal or group final project: An end-to-end AI pipeline on a real cardiology problem](#application-22-mini-project-personal-or-group-final-project-an-end-to-end-ai-pipeline-on-a-real-cardiology-problem)
4. [Stop 3: Presentation, evaluation and the certificate](#stop-3-presentation-evaluation-and-the-certificate)
   - [Application 3.1: Presenting the final project: A figure on one page and seven slides](#application-31-presenting-the-final-project-a-figure-on-one-page-and-seven-slides)
   - [Application 3.2: The evaluation by the jury and the participants: Rubric scores and the agreement between raters](#application-32-the-evaluation-by-the-jury-and-the-participants-rubric-scores-and-the-agreement-between-raters)
   - [Application 3.3: The certificate: Computing the grades and the conditions](#application-33-the-certificate-computing-the-grades-and-the-conditions)
5. [Weekly project: Final project presentation and the personal action plan 'How will I use AI in my clinical practice?'](#weekly-project-final-project-presentation-and-the-personal-action-plan-how-will-i-use-ai-in-my-clinical-practice)
6. [Fix prompt](#fix-prompt)

## Working with a prompt

| Step | What to do |
|---|---|
| 1. Copy | Copy the prompt and send it to an AI tool: Gemini in Google Colab, or ChatGPT, Claude, Copilot or Gemini in another tab of the browser. |
| 2. Paste and run | Paste the code of the AI tool into the empty cell below the prompt in the Python notebook and run it. The code downloads its data itself. |
| 3. Check | Run the check cell. It prints whether the result is right. |
| 4. Fix | If the code stops with an error or the check cell prints *not yet*, send the fix prompt. If the result is still not right, open and run the *Ready code* cell. |
| 5. Explain and record | Ask the AI tool to explain the code in plain words, and write the tool, the prompt and what was checked in your AI usage log. |

## Stop 1: The question, the data and the model: The first three steps of the worked final project

### Application 1.1: The question and the data: A structured question and the Cleveland data

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-11/NB11_final_project_workshop.ipynb#scrollTo=stop-1-1-prompt) · [Topic 1 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-11/lecture.html#topic-1)

#### Prompt 1.1: The question and the data of the project

```text
Write Python code that runs in a single code cell. Do not invent the value of any variable; the code
prints the result when it runs.
1. Read the Cleveland data of the UCI Heart Disease collection with pandas from this address:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/uci-heart-disease/processed.cleveland.data
   The file has no header; the column names are, in order, age, sex, cp, trestbps, chol, fbs,
restecg, thalach, exang, oldpeak, slope, ca, thal, num,
   and missing values are written as ?. Keep the table as heart.
2. Add the column disease, which is 1 when num is above 0 and 0 otherwise.
3. Keep the question of the project in a dictionary named question with the keys population, input,
output, decision, time and reference;
   the values describe a model that predicts the probability of a significant narrowing, to decide
after the exercise test whether to defer the angiography.
4. Compute the share of disease among all patients as prevalence, and the number of patients and the
share of disease by chest pain type (cp)
   in a table named by_chest_pain (columns: patients and share), and print both.
```

**Expected result.** The share with disease is 139/303, that is 0.459, the question is written in its six parts, and the share in the asymptomatic patients is 105/144, that is 0.729 (prevalence, question and by_chest_pain).

### Application 1.2: Preparing the data and choosing the model: Audit, split, sample size and a reference

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-11/NB11_final_project_workshop.ipynb#scrollTo=stop-1-2-prompt) · [Topic 2 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-11/lecture.html#topic-2)

#### Prompt 1.2: The audit, the split and the choice of the model family

```text
Write Python code that runs in a single code cell. Do not invent the value of any variable; the code
prints the result when it runs.
1. Read the Cleveland data with pandas from this address:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/uci-heart-disease/processed.cleveland.data
   There is no header; the columns are age, sex, cp, trestbps, chol, fbs, restecg, thalach, exang,
oldpeak, slope, ca, thal, num, and missing values are written as ?.
   Add the column disease, which is 1 when num is above 0.
2. Use the variables age, sex, trestbps, chol, thalach, exang, oldpeak and cp; turn cp into three
columns with pd.get_dummies, drop_first=True and dtype=int.
   Print the number of missing values in these eight variables as missing.
3. Split the patients with train_test_split, test_size=0.25, stratify=disease and random_state=2026,
into X_train, X_test, y_train, y_test.
4. On the training patients only, compute with StratifiedKFold (5 folds, shuffle=True,
random_state=2026) the cross-validated AUC of three models:
   a reference logistic regression on age, sex and the three columns of cp; a logistic regression on
the ten columns; a random forest of 300 trees with max_depth=4 on the ten columns.
   Use a pipeline with StandardScaler for the logistic regressions. Keep the results in a dictionary
named cv_auc with the keys reference, logistic and forest, and print it.
```

**Expected result.** The patients are split into 227 training and 76 test patients; the cross-validated AUC of the logistic regression lies between 0.84 and 0.90 and above that of the reference (cv_auc; reference 0.822, logistic regression 0.869 and random forest 0.848 in the code of the course).

### Application 1.3: Training, optimising and explaining the model: Setting, bootstrap and contributions

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-11/NB11_final_project_workshop.ipynb#scrollTo=stop-1-3-prompt) · [Topic 3 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-11/lecture.html#topic-3)

#### Prompt 1.3: The final model, the interval of the gain and the contributions of one patient

```text
Write Python code that runs in a single code cell. Do not invent the value of any variable; the code
prints the result when it runs.
1. Read the Cleveland data from this address:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/uci-heart-disease/processed.cleveland.data
   There is no header; the columns are age, sex, cp, trestbps, chol, fbs, restecg, thalach, exang,
oldpeak, slope, ca, thal, num; ? is a missing value. disease = (num > 0).
   Use age, sex, trestbps, chol, thalach, exang, oldpeak and cp; turn cp into three columns with
get_dummies, drop_first=True and dtype=int. Keep the index of the rows.
   Split with train_test_split, test_size=0.25, stratify=disease and random_state=2026 into X_train,
X_test, y_train, y_test.
2. Fit two pipelines of StandardScaler and LogisticRegression(max_iter=1000) on the training
patients: a reference on age, sex and the three columns of cp, and a model on the ten columns.
   Compute their AUCs on the test patients as auc_reference and auc_model.
3. Draw 2,000 bootstrap samples of the test patients with np.random.default_rng(2026); in each,
compute both AUCs and their difference (model minus reference),
   skip samples with one class only, and keep the 95 percent percentile interval of the difference
as gain_interval.
4. For the test patient with the index 172, compute the contribution of each column to the log-odds
as the z-score, found with the mean and the standard deviation of the scaler,
   times the coefficient, in a series named contrib_172. Print all results.
```

**Expected result.** The test AUC of the model lies between 0.92 and 0.94, the bootstrap interval of the gain includes zero, and the contributions with the intercept give the log-odds of Patient 172 (auc_model, gain_interval and contrib_172; 0.900 and 0.931, [−0.020, 0.094] and 0.212 in the code of the course).

## Stop 2: Clinical validity and a reproducible pipeline

### Application 2.1: Evaluating the clinical validity: Calibration, a rule-out threshold and the size of an external validation

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-11/NB11_final_project_workshop.ipynb#scrollTo=stop-2-1-prompt) · [Topic 4 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-11/lecture.html#topic-4)

#### Prompt 2.1: The rule-out threshold chosen on the training patients and its test results

```text
Write Python code that runs in a single code cell. Do not invent the value of any variable; the code
prints the result when it runs.
1. Read the Cleveland data from this address:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/uci-heart-disease/processed.cleveland.data
   There is no header; the columns are age, sex, cp, trestbps, chol, fbs, restecg, thalach, exang,
oldpeak, slope, ca, thal, num; ? is a missing value. disease = (num > 0).
   Use age, sex, trestbps, chol, thalach, exang, oldpeak and cp; turn cp into three columns with
get_dummies, drop_first=True and dtype=int.
   Split with train_test_split, test_size=0.25, stratify=disease and random_state=2026 into X_train,
X_test, y_train, y_test.
2. Fit a pipeline of StandardScaler and LogisticRegression(max_iter=1000) on the ten columns of the
training patients and compute the probabilities of the test patients.
3. Compute the cross-validated probabilities of the training patients with cross_val_predict
(StratifiedKFold, 5 folds, shuffle=True, random_state=2026).
   Among the thresholds from 0.01 to 0.50 in steps of 0.01, choose as threshold the highest one with
a sensitivity of at least 0.95 on these probabilities.
4. Count the test patients whose probability lies below the threshold as ruled out. Keep the numbers
TP, FN, TN and FP in a dictionary named counts,
   and compute the 95 percent Wilson intervals of the sensitivity and of the negative predictive
value as sensitivity_interval and npv_interval. Print them.
```

**Expected result.** The threshold lies between 0.10 and 0.30, at most 2 patients are missed, the two-by-two table holds 76 patients, and the lower bound of the negative predictive value is below 1 (threshold and counts; 0.18, TP 35, FN 0, TN 27 and FP 14 in the code of the course).

### Application 2.2: Mini project: Personal or group final project: An end-to-end AI pipeline on a real cardiology problem

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-11/NB11_final_project_workshop.ipynb#scrollTo=stop-2-2-prompt) · [Topic 5 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-11/lecture.html#topic-5)

#### Prompt 2.2: The whole project in one function

```text
Write Python code that runs in a single code cell. Do not invent the value of any variable; the code
prints the result when it runs.
1. Write a function named run_pipeline(seed) with a documentation text. The function reads the
Cleveland data from this address:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/uci-heart-disease/processed.cleveland.data
   (no header; the columns age, sex, cp, trestbps, chol, fbs, restecg, thalach, exang, oldpeak,
slope, ca, thal, num; ? is a missing value; disease = (num > 0)).
2. The function uses age, sex, trestbps, chol, thalach, exang, oldpeak and cp (cp: get_dummies,
drop_first=True, dtype=int), splits the patients with train_test_split,
   test_size=0.25, stratify=disease and random_state=seed, and fits two pipelines of StandardScaler
and LogisticRegression(max_iter=1000):
   a reference on age, sex and the three columns of cp, and a model on the ten columns.
3. The function returns these results as a dictionary: auc_reference and auc_model on the test
patients (three decimals); the highest threshold between 0.01 and 0.50
   with a sensitivity of at least 0.95 on the cross-validated probabilities of the training patients
from cross_val_predict (StratifiedKFold, 5 folds, shuffle=True, random_state=seed) as threshold;
   and TP, FN, TN and FP on the test patients, counting those below the threshold as ruled out
(counts).
4. Run it as results = run_pipeline(2026); write the result with json into the file
final_project/results/results.json, together with the seed and the versions of numpy, pandas and
scikit-learn.
   Run the function a second time and print whether both results are the same, as same.
```

**Expected result.** The model of the pipeline reaches an AUC between 0.92 and 0.94, a second run gives the same result, and results.json holds the seed (results and same; 0.931, 0.900 and 0.18 in the code of the course).

## Stop 3: Presentation, evaluation and the certificate

### Application 3.1: Presenting the final project: A figure on one page and seven slides

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-11/NB11_final_project_workshop.ipynb#scrollTo=stop-3-1-prompt) · [Topic 6 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-11/lecture.html#topic-6)

#### Prompt 3.1: The figure of the project on one page

```text
Write Python code that runs in a single code cell. Do not invent the value of any variable; the code
prints the result when it runs.
1. This Python notebook defines the variables yt (the outcomes of the test patients), p_ref and
p_model (the test probabilities of the reference and of the full model), threshold (the rule-out
threshold) and
   counts (a dictionary with the keys TP, FN, TN and FP); use them and do not compute them again.
2. Draw with matplotlib a figure of 10 × 7.6 inches with 2 × 2 panels: (1) the ROC curves of both
models with their AUCs; (2) the histogram of the difference of the two AUCs
   in 2,000 bootstrap samples drawn with np.random.default_rng(2026), with a vertical line at zero
and the 95 percent interval in the title; (3) a calibration plot with p_model cut into five equal
groups;
   (4) horizontal bars with the numbers of the ruled-out and the referred test patients by disease.
3. Save the figure at 300 dpi to the file final_project/figures/project_one_page.png (create the
folder if needed) and print the width of the saved file in pixels as width.
```

**Expected result.** The file project_one_page.png is at least 2,400 pixels wide (width; 3,000 pixels in the code of the course).

### Application 3.2: The evaluation by the jury and the participants: Rubric scores and the agreement between raters

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-11/NB11_final_project_workshop.ipynb#scrollTo=stop-3-2-prompt) · [Topic 7 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-11/lecture.html#topic-7)

#### Prompt 3.2: The scores of a presentation

```text
Write Python code that runs in a single code cell. Do not invent the value of any variable; the code
prints the result when it runs.
1. Keep the rubric of the final project as a pandas series named rubric: question 15, data 15,
methods 25, results 15, explanation and limits 15, presentation and reproducibility 15.
2. Keep the scores of three members of the jury, in the same order, in a table named jury: jury 1:
14, 13, 22, 13, 12, 14; jury 2: 13, 14, 20, 14, 13, 13; jury 3: 15, 12, 23, 12, 11, 14.
   Check that no score exceeds the highest points of its criterion.
3. Compute the total of each member of the jury as totals and the mean of the totals as jury_mean.
Keep the criteria on which the largest and the smallest score of the jury differ by more than 2
   in a list named disagreement.
4. The total scores of twelve participants are 82, 88, 90, 79, 85, 91, 87, 84, 80, 89, 86 and 83;
compute their median as participant_median. Print all results.
```

**Expected result.** The mean of the jury is 87.33, the jury differs by more than 2 points on one criterion only, and the median of the participants is 85.5 (jury_mean, disagreement and participant_median; the criterion is the methods in the code of the course).

### Application 3.3: The certificate: Computing the grades and the conditions

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-11/NB11_final_project_workshop.ipynb#scrollTo=stop-3-3-prompt) · [Topic 8 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-11/lecture.html#topic-8)

#### Prompt 3.3: The certificate status of three participants

```text
Write Python code that runs in a single code cell. Do not invent the value of any variable; the code
prints the result when it runs.
1. Define the rules of the assessment: weekly projects 40 percent, final project 40 percent,
participation 20 percent; every weekly project must reach at least 70, and at least 9 of the 11
sessions must be attended.
2. Keep the information of three participants in a dictionary:
   A: weekly projects 85, 78, 92, 88, 74, 81, 90, 86, 79, 84; final 87; participation 95; sessions
attended 11.
   B: weekly projects 90, 88, 65, 92, 85, 87, 91, 89, 84, 86; final 90; participation 90; sessions
attended 10.
   C: weekly projects 80, 82, 79, 85, 88, 76, 81, 83, 80, 78; final 84; participation 70; sessions
attended 8.
3. Write a function named certificate(record) with a documentation text that returns the overall
grade (the weighted sum of the mean of the weekly projects, the final and the participation, two
decimals),
   whether the certificate is given, and the conditions that are not met.
4. Gather the results of the three participants in a pandas table named results with the columns
grade, certified and reasons, and print it.
```

**Expected result.** The overall grade of A is 87.28, and only A receives the certificate (results; B stays at 88.28 with 65 points in Week 3, and C at 80.08 with 8 of the 11 sessions in the code of the course).

## Weekly project: Final project presentation and the personal action plan 'How will I use AI in my clinical practice?'

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-11/NB11_final_project_workshop.ipynb#scrollTo=project)

```text
Write an application that runs in a single code cell of Python.
1. Read the Cleveland data from the address of the stops, use the eight variables and the split of
Week 2 (test_size=0.25, stratify=disease, random_state=2026), and fit two logistic regressions: a
reference on age, sex and chest pain type, and a model on the ten columns of the eight variables.
2. On the test patients compute both AUCs and the 95 percent interval of their difference over 2,000
bootstrap samples, the calibration intercept and slope, the highest rule-out threshold with a
sensitivity of at least 0.95 on the cross-validated probabilities of the training patients, and the
two-by-two table of this threshold on the test patients with Wilson intervals.
3. For test patient 260, the case of the week, compute both probabilities, whether she lies below
the threshold and the contribution of each column to the log-odds (the coefficient times the
z-score) as p_case, ruled_out_case and c260; print the Wilson lower bound of the sensitivity in
women.
4. Save the figure of the results on one page with four panels to the file
final_project/figures/project_one_page.png at 300 dpi.
5. Write the personal action plan in a dictionary named action_plan with the keys use, first step
and date, data and permission, and colleague who checks.
```

**Expected result.** The probability of Patient 260, p_case, is about 0.032 and lies below the threshold; the personal action plan is written in its four parts in the dictionary action_plan (reference 0.049, log-odds −3.417 and a lower bound of the sensitivity in women of 0.646 in the code of the course).

## Fix prompt

If the code of a prompt stops with an error, or if the check cell prints *not yet*, send the text below to the AI tool. Replace the square brackets with the whole error message, or with the text of the check cell.

```text
The code you wrote did not give the expected result: [error message or text of the check cell].
Explain the cause of the problem in two sentences and write the whole code again, corrected.
```

---

*Prof. Dr. Utku Kose · Süleyman Demirel University · [utkukose.com](https://www.utkukose.com) · Content CC BY 4.0, code MIT.*
