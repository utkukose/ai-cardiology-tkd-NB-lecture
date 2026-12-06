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
Write an application in Python that runs in a single code cell.
1. Download the Cleveland file of the UCI Heart Disease data set from this address; do not download
it again if the file is there:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/uci-heart-disease/processed.cleveland.data
The file has no header line, and each row is a patient; the columns are, in order, age, sex (1 male,
0 female), cp (type of chest pain: 1 typical angina, 2 atypical angina, 3 non-anginal pain, 4
asymptomatic), trestbps, chol, fbs, restecg, thalach, exang, oldpeak, slope, ca, thal and num, and
missing values are written as a question mark (?). The number of a patient is the number of its row
when the rows of the file are numbered from 0. The disease column (disease) is 1 when num is above 0
and 0 otherwise.
2. Store the question of the project in a dictionary named question with the keys population, input,
output, decision, time and reference. The values describe a model that predicts the probability of a
significant stenosis at angiography after the exercise test, to decide whether the angiography is
deferred; the reference is the pretest probability from age, sex and type of chest pain.
3. Store the share of disease in all patients as prevalence. Collect the number of patients and the
share of disease by type of chest pain (from 1 to 4, in order) in a table named by_chest_pain with
the columns patients and share. Print the share, the table and the six parts of the question.
```

**Expected result.** The share with disease is 139/303, that is 0.459, the question is written in its six parts, and the share in the asymptomatic patients is 105/144, that is 0.729 (prevalence, question and by_chest_pain).

### Application 1.2: Preparing the data and choosing the model: Audit, split, sample size and a reference

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-11/NB11_final_project_workshop.ipynb#scrollTo=stop-1-2-prompt) · [Topic 2 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-11/lecture.html#topic-2)

#### Prompt 1.2: The audit, the split and the choice of the model family

```text
Write an application in Python that runs in a single code cell. Use the number 2026 wherever
randomness is needed.
1. Download the Cleveland file of the UCI Heart Disease data set from this address; do not download
it again if the file is there:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/uci-heart-disease/processed.cleveland.data
The file has no header line, and each row is a patient; the columns are, in order, age, sex (1 male,
0 female), cp (type of chest pain: 1 typical angina, 2 atypical angina, 3 non-anginal pain, 4
asymptomatic), trestbps, chol, fbs, restecg, thalach, exang, oldpeak, slope, ca, thal and num, and
missing values are written as a question mark (?). The number of a patient is the number of its row
when the rows of the file are numbered from 0. The disease column (disease) is 1 when num is above 0
and 0 otherwise.
2. The variables are age, sex, trestbps, chol, thalach, exang, oldpeak and cp; these eight variables
have no missing values, and no patient is left out. Turn the column cp, which gives the type of
chest pain, into indicator columns: for each of the types 2, 3 and 4, make a column that is 1 when
the patient has that type and 0 otherwise; type 1 is the reference type. This gives ten columns, in
this order: age, sex, trestbps, chol, thalach, exang, oldpeak and the three indicator columns. Put
25 percent of the patients into the test set, keeping the share of disease (227 training and 76 test
patients), and keep the numbers of the patients. Print the number of missing values in these eight
variables. Store the ten-column tables of the training and test patients as X_train and X_test.
3. Only on the training patients, compute the AUC of three models with a stratified five-fold
cross-validation (the patients are shuffled before they are split into folds) and take the mean of
the five folds: a reference logistic regression with age, sex and the three indicator columns of the
type of chest pain; a logistic regression with the ten columns; a random forest with the ten
columns, 300 trees and a tree depth of at most 4. In the logistic regressions, use C = 1 for the
regularisation and turn the columns in each fold into z values with the mean and standard deviation
of the training patients of that fold. Store the mean AUCs in a dictionary named cv_auc with the
keys reference, logistic and forest, and print it.
```

**Expected result.** The patients are split into 227 training and 76 test patients; the cross-validated AUC of the logistic regression lies between 0.84 and 0.90 and above that of the reference (X_train, X_test and cv_auc; reference 0.822, logistic regression 0.869 and random forest 0.848 in the code of the course).

### Application 1.3: Training, optimising and explaining the model: Setting, bootstrap and contributions

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-11/NB11_final_project_workshop.ipynb#scrollTo=stop-1-3-prompt) · [Topic 3 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-11/lecture.html#topic-3)

#### Prompt 1.3: The final model, the interval of the gain and the contributions of one patient

```text
Write an application in Python that runs in a single code cell. Use the number 2026 wherever
randomness is needed.
1. Download the Cleveland file of the UCI Heart Disease data set from this address; do not download
it again if the file is there:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/uci-heart-disease/processed.cleveland.data
The file has no header line, and each row is a patient; the columns are, in order, age, sex (1 male,
0 female), cp (type of chest pain: 1 typical angina, 2 atypical angina, 3 non-anginal pain, 4
asymptomatic), trestbps, chol, fbs, restecg, thalach, exang, oldpeak, slope, ca, thal and num, and
missing values are written as a question mark (?). The number of a patient is the number of its row
when the rows of the file are numbered from 0. The disease column (disease) is 1 when num is above 0
and 0 otherwise.
2. The variables are age, sex, trestbps, chol, thalach, exang, oldpeak and cp; these eight variables
have no missing values, and no patient is left out. Turn the column cp, which gives the type of
chest pain, into indicator columns: for each of the types 2, 3 and 4, make a column that is 1 when
the patient has that type and 0 otherwise; type 1 is the reference type. This gives ten columns, in
this order: age, sex, trestbps, chol, thalach, exang, oldpeak and the three indicator columns. Put
25 percent of the patients into the test set, keeping the share of disease (227 training and 76 test
patients), and keep the numbers of the patients.
3. Fit two logistic regressions (C = 1 for the regularisation): the reference model with age, sex
and the three indicator columns of the type of chest pain, and the full model with the ten columns.
In each model, turn the columns into z values with the mean and standard deviation of the training
patients, train the model on the training patients and compute the probability of disease of the
test patients. Store the AUCs on the test patients as auc_reference and auc_model.
4. Make 2,000 bootstrap samples of the test patients by drawing as many patients as there are, with
replacement; skip the samples that hold only patients with disease or only patients without disease.
In each sample, compute the AUC of both models and their difference (full model minus reference);
the 2.5th and 97.5th percentiles of the differences are the 95 percent interval of the gain. Store
these two numbers as gain_interval.
5. For test patient 172, compute the contribution of each column to the log-odds of the full model:
the contribution is the z value of the column times its coefficient. Store the contributions with
the names of the columns as contrib_172, the intercept of the full model as intercept and the
probability that the model gives this patient as p_172. Print the results.
```

**Expected result.** The test AUC of the model lies between 0.92 and 0.94, the bootstrap interval of the gain includes zero, and the contributions with the intercept give the probability of Patient 172 (auc_model, gain_interval, contrib_172, intercept and p_172; 0.900 and 0.931, [−0.020, 0.094], a log-odds of 0.212 and a probability of 0.553 in the code of the course).

## Stop 2: Clinical validity and a reproducible pipeline

### Application 2.1: Evaluating the clinical validity: Calibration, a rule-out threshold and the size of an external validation

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-11/NB11_final_project_workshop.ipynb#scrollTo=stop-2-1-prompt) · [Topic 4 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-11/lecture.html#topic-4)

#### Prompt 2.1: The rule-out threshold chosen on the training patients and its test results

```text
Write an application in Python that runs in a single code cell. Use the number 2026 wherever
randomness is needed.
1. Download the Cleveland file of the UCI Heart Disease data set from this address; do not download
it again if the file is there:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/uci-heart-disease/processed.cleveland.data
The file has no header line, and each row is a patient; the columns are, in order, age, sex (1 male,
0 female), cp (type of chest pain: 1 typical angina, 2 atypical angina, 3 non-anginal pain, 4
asymptomatic), trestbps, chol, fbs, restecg, thalach, exang, oldpeak, slope, ca, thal and num, and
missing values are written as a question mark (?). The number of a patient is the number of its row
when the rows of the file are numbered from 0. The disease column (disease) is 1 when num is above 0
and 0 otherwise.
2. The variables are age, sex, trestbps, chol, thalach, exang, oldpeak and cp; these eight variables
have no missing values, and no patient is left out. Turn the column cp, which gives the type of
chest pain, into indicator columns: for each of the types 2, 3 and 4, make a column that is 1 when
the patient has that type and 0 otherwise; type 1 is the reference type. This gives ten columns, in
this order: age, sex, trestbps, chol, thalach, exang, oldpeak and the three indicator columns. Put
25 percent of the patients into the test set, keeping the share of disease (227 training and 76 test
patients), and keep the numbers of the patients.
3. Fit a logistic regression with the ten columns (C = 1 for the regularisation): turn the columns
into z values with the mean and standard deviation of the training patients, train the model on the
training patients and compute the probabilities of the test patients.
4. Rule-out threshold: with this full model, run a stratified five-fold cross-validation on the
training patients (the patients are shuffled before they are split into folds, and in each fold the
columns are turned into z values with the training patients of that fold); the probability of each
training patient comes from the model trained on the other four folds, without that patient. Find
the highest threshold from 0.01 to 0.50 in steps of 0.01 for which this probability is equal to or
above the threshold in at least 95 percent of the training patients with disease. A test patient
whose probability from the full model lies below the threshold counts as ruled out. Store the
threshold as threshold.
5. Count on the test patients TP (not ruled out, with disease), FN (ruled out, with disease), TN
(ruled out, without disease) and FP (not ruled out, without disease). Store the counts in a
dictionary named counts with the keys TP, FN, TN and FP; compute the 95 percent Wilson intervals of
the sensitivity (TP / (TP + FN)) and of the negative predictive value (TN / (TN + FN)) with three
decimals, and store them as sensitivity_interval and npv_interval. Print the results.
```

**Expected result.** The threshold lies between 0.10 and 0.30, at most 2 patients are missed, the two-by-two table holds 76 patients, and the lower bound of the negative predictive value is below 1 (threshold, counts and npv_interval; 0.18, TP 35, FN 0, TN 27 and FP 14 in the code of the course).

### Application 2.2: Mini project: Personal or group final project: An end-to-end AI pipeline on a real cardiology problem

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-11/NB11_final_project_workshop.ipynb#scrollTo=stop-2-2-prompt) · [Topic 5 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-11/lecture.html#topic-5)

#### Prompt 2.2: The whole project in one function

```text
Write an application in Python that runs in a single code cell.
1. Gather the whole project in a single function that takes the seed and has a documentation text
(docstring); name the function run_pipeline. The function carries out steps 2 to 5 below and uses
this seed wherever randomness is needed.
2. Download the Cleveland file of the UCI Heart Disease data set from this address; do not download
it again if the file is there:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/uci-heart-disease/processed.cleveland.data
The file has no header line, and each row is a patient; the columns are, in order, age, sex (1 male,
0 female), cp (type of chest pain: 1 typical angina, 2 atypical angina, 3 non-anginal pain, 4
asymptomatic), trestbps, chol, fbs, restecg, thalach, exang, oldpeak, slope, ca, thal and num, and
missing values are written as a question mark (?). The number of a patient is the number of its row
when the rows of the file are numbered from 0. The disease column (disease) is 1 when num is above 0
and 0 otherwise.
3. The variables are age, sex, trestbps, chol, thalach, exang, oldpeak and cp; these eight variables
have no missing values, and no patient is left out. Turn the column cp, which gives the type of
chest pain, into indicator columns: for each of the types 2, 3 and 4, make a column that is 1 when
the patient has that type and 0 otherwise; type 1 is the reference type. This gives ten columns, in
this order: age, sex, trestbps, chol, thalach, exang, oldpeak and the three indicator columns. Put
25 percent of the patients into the test set, keeping the share of disease (227 training and 76 test
patients), and keep the numbers of the patients. Fit two logistic regressions (C = 1 for the
regularisation): the reference model with age, sex and the three indicator columns of the type of
chest pain, and the full model with the ten columns. In each model, turn the columns into z values
with the mean and standard deviation of the training patients, train the model on the training
patients and compute the probability of disease of the test patients.
4. Rule-out threshold: with this full model, run a stratified five-fold cross-validation on the
training patients (the patients are shuffled before they are split into folds, and in each fold the
columns are turned into z values with the training patients of that fold); the probability of each
training patient comes from the model trained on the other four folds, without that patient. Find
the highest threshold from 0.01 to 0.50 in steps of 0.01 for which this probability is equal to or
above the threshold in at least 95 percent of the training patients with disease. A test patient
whose probability from the full model lies below the threshold counts as ruled out. Count on the
test patients TP (not ruled out, with disease), FN (ruled out, with disease), TN (ruled out, without
disease) and FP (not ruled out, without disease).
5. The function returns the results as a dictionary: auc_reference and auc_model (the AUCs on the
test patients, with three decimals), threshold (the threshold) and counts (the counts TP, FN, TN and
FP).
6. Run the function with the seed 2026 and store the result as results. Write the result as JSON to
the file final_project/results/results.json, together with the seed and the versions of Python and
of the packages used (make the folder if needed). Run the function a second time with the same seed;
store whether both results are the same as same, and print it.
```

**Expected result.** The model of the pipeline reaches an AUC between 0.92 and 0.94, a second run gives the same result, and results.json holds the seed (results and same; 0.931, 0.900 and 0.18 in the code of the course).

## Stop 3: Presentation, evaluation and the certificate

### Application 3.1: Presenting the final project: A figure on one page and seven slides

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-11/NB11_final_project_workshop.ipynb#scrollTo=stop-3-1-prompt) · [Topic 6 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-11/lecture.html#topic-6)

#### Prompt 3.1: The figure of the project on one page

```text
Write an application in Python that runs in a single code cell. Use the number 2026 wherever
randomness is needed.
1. Download the Cleveland file of the UCI Heart Disease data set from this address; do not download
it again if the file is there:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/uci-heart-disease/processed.cleveland.data
The file has no header line, and each row is a patient; the columns are, in order, age, sex (1 male,
0 female), cp (type of chest pain: 1 typical angina, 2 atypical angina, 3 non-anginal pain, 4
asymptomatic), trestbps, chol, fbs, restecg, thalach, exang, oldpeak, slope, ca, thal and num, and
missing values are written as a question mark (?). The number of a patient is the number of its row
when the rows of the file are numbered from 0. The disease column (disease) is 1 when num is above 0
and 0 otherwise.
2. The variables are age, sex, trestbps, chol, thalach, exang, oldpeak and cp; these eight variables
have no missing values, and no patient is left out. Turn the column cp, which gives the type of
chest pain, into indicator columns: for each of the types 2, 3 and 4, make a column that is 1 when
the patient has that type and 0 otherwise; type 1 is the reference type. This gives ten columns, in
this order: age, sex, trestbps, chol, thalach, exang, oldpeak and the three indicator columns. Put
25 percent of the patients into the test set, keeping the share of disease (227 training and 76 test
patients), and keep the numbers of the patients.
3. Fit two logistic regressions (C = 1 for the regularisation): the reference model with age, sex
and the three indicator columns of the type of chest pain, and the full model with the ten columns.
In each model, turn the columns into z values with the mean and standard deviation of the training
patients, train the model on the training patients and compute the probability of disease of the
test patients.
4. Make 2,000 bootstrap samples of the test patients by drawing as many patients as there are, with
replacement; skip the samples that hold only patients with disease or only patients without disease.
In each sample, compute the AUC of both models and their difference (full model minus reference);
the 2.5th and 97.5th percentiles of the differences are the 95 percent interval of the gain.
5. Rule-out threshold: with this full model, run a stratified five-fold cross-validation on the
training patients (the patients are shuffled before they are split into folds, and in each fold the
columns are turned into z values with the training patients of that fold); the probability of each
training patient comes from the model trained on the other four folds, without that patient. Find
the highest threshold from 0.01 to 0.50 in steps of 0.01 for which this probability is equal to or
above the threshold in at least 95 percent of the training patients with disease. A test patient
whose probability from the full model lies below the threshold counts as ruled out. Count on the
test patients TP (not ruled out, with disease), FN (ruled out, with disease), TN (ruled out, without
disease) and FP (not ruled out, without disease).
6. Draw a figure of 10 × 7.6 inches with 2 × 2 panels: (1) the ROC curves of both models on the test
patients, with their AUCs; (2) the histogram of the bootstrap differences, with a vertical line at
zero and the 95 percent interval of the gain in the title; (3) the share with disease against the
mean probability in five groups of equal size of the test patients, formed by the probability of the
full model (calibration); (4) horizontal bars with the numbers of patients ruled out with disease,
ruled out without disease, referred with disease and referred without disease.
7. Save the figure to the file final_project/figures/project_one_page.png at 300 dots per inch (make
the folder if needed). Read the saved file again, and store and print its width in pixels as width.
```

**Expected result.** The file project_one_page.png is at least 2,400 pixels wide (width; 3,000 pixels in the code of the course).

### Application 3.2: The evaluation by the jury and the participants: Rubric scores and the agreement between raters

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-11/NB11_final_project_workshop.ipynb#scrollTo=stop-3-2-prompt) · [Topic 7 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-11/lecture.html#topic-7)

#### Prompt 3.2: The scores of a presentation

```text
Write an application in Python that runs in a single code cell.
1. Store the rubric of the final project as rubric: question 15, data 15, methods 25, results 15,
explanation and limits 15, presentation and reproducibility 15 points.
2. Store the scores of three members of the jury, in the same order, in a table named jury whose
rows are the criteria and whose columns are the members: jury 1: 14, 13, 22, 13, 12, 14; jury 2: 13,
14, 20, 14, 13, 13; jury 3: 15, 12, 23, 12, 11, 14. Check that no score exceeds the highest points
of its criterion.
3. Store the total of each member of the jury as totals and the mean of the totals as jury_mean.
Store the names of the criteria on which the largest and the smallest score of the members differ by
more than 2 in a list named disagreement.
4. The total scores of twelve participants are 82, 88, 90, 79, 85, 91, 87, 84, 80, 89, 86 and 83;
store their median as participant_median. Print all results.
```

**Expected result.** The mean of the jury is 87.33, the jury differs by more than 2 points on one criterion only, and the median of the participants is 85.5 (jury_mean, disagreement and participant_median; the criterion is the methods in the code of the course).

### Application 3.3: The certificate: Computing the grades and the conditions

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-11/NB11_final_project_workshop.ipynb#scrollTo=stop-3-3-prompt) · [Topic 8 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-11/lecture.html#topic-8)

#### Prompt 3.3: The certificate status of three participants

```text
Write an application in Python that runs in a single code cell.
1. Define the rules of the assessment: the overall grade is the sum of 40 percent of the mean of the
weekly projects, 40 percent of the final project and 20 percent of the participation score. The
certificate requires at least 70 points in every weekly project and attendance at no fewer than 9 of
the 11 sessions.
2. Store the data of three participants:
- A: weekly projects 85, 78, 92, 88, 74, 81, 90, 86, 79, 84; final project 87; participation score
95; sessions attended 11.
- B: weekly projects 90, 88, 65, 92, 85, 87, 91, 89, 84, 86; final project 90; participation score
90; sessions attended 10.
- C: weekly projects 80, 82, 79, 85, 88, 76, 81, 83, 80, 78; final project 84; participation score
70; sessions attended 8.
3. Write a function with a documentation text (docstring) that takes the data of a participant and
returns the overall grade (with two decimals), whether the certificate is given and the conditions
that are not met.
4. Collect the results of the three participants in a table named results: the rows are A, B and C,
and the columns are grade (the overall grade), certified (True when the certificate is given, False
otherwise) and reasons (the conditions that are not met). Print the table.
```

**Expected result.** The overall grade of A is 87.28, and only A receives the certificate (results; B stays at 88.28 with 65 points in Week 3, and C at 80.08 with 8 of the 11 sessions in the code of the course).

## Weekly project: Final project presentation and the personal action plan 'How will I use AI in my clinical practice?'

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-11/NB11_final_project_workshop.ipynb#scrollTo=project)

```text
Write an application in Python that runs in a single code cell. Use the number 2026 wherever
randomness is needed.
1. Download the Cleveland file of the UCI Heart Disease data set from this address; do not download
it again if the file is there:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/uci-heart-disease/processed.cleveland.data
The file has no header line, and each row is a patient; the columns are, in order, age, sex (1 male,
0 female), cp (type of chest pain: 1 typical angina, 2 atypical angina, 3 non-anginal pain, 4
asymptomatic), trestbps, chol, fbs, restecg, thalach, exang, oldpeak, slope, ca, thal and num, and
missing values are written as a question mark (?). The number of a patient is the number of its row
when the rows of the file are numbered from 0. The disease column (disease) is 1 when num is above 0
and 0 otherwise.
2. The variables are age, sex, trestbps, chol, thalach, exang, oldpeak and cp; these eight variables
have no missing values, and no patient is left out. Turn the column cp, which gives the type of
chest pain, into indicator columns: for each of the types 2, 3 and 4, make a column that is 1 when
the patient has that type and 0 otherwise; type 1 is the reference type. This gives ten columns, in
this order: age, sex, trestbps, chol, thalach, exang, oldpeak and the three indicator columns. Put
25 percent of the patients into the test set, keeping the share of disease (227 training and 76 test
patients), and keep the numbers of the patients.
3. Fit two logistic regressions (C = 1 for the regularisation): the reference model with age, sex
and the three indicator columns of the type of chest pain, and the full model with the ten columns.
In each model, turn the columns into z values with the mean and standard deviation of the training
patients, train the model on the training patients and compute the probability of disease of the
test patients.
4. Make 2,000 bootstrap samples of the test patients by drawing as many patients as there are, with
replacement; skip the samples that hold only patients with disease or only patients without disease.
In each sample, compute the AUC of both models and their difference (full model minus reference);
the 2.5th and 97.5th percentiles of the differences are the 95 percent interval of the gain. On the
test patients, also compute the calibration intercept and slope of the full model without
regularisation: the intercept comes from a logistic regression that takes the log-odds of the model
as a term with its coefficient fixed at 1 and estimates only the intercept, and the slope is the
coefficient in the logistic regression of the disease on the log-odds of the model.
5. Rule-out threshold: with this full model, run a stratified five-fold cross-validation on the
training patients (the patients are shuffled before they are split into folds, and in each fold the
columns are turned into z values with the training patients of that fold); the probability of each
training patient comes from the model trained on the other four folds, without that patient. Find
the highest threshold from 0.01 to 0.50 in steps of 0.01 for which this probability is equal to or
above the threshold in at least 95 percent of the training patients with disease. A test patient
whose probability from the full model lies below the threshold counts as ruled out. Count on the
test patients TP (not ruled out, with disease), FN (ruled out, with disease), TN (ruled out, without
disease) and FP (not ruled out, without disease). Then compute the 95 percent Wilson intervals of
the sensitivity (TP / (TP + FN)) and of the negative predictive value (TN / (TN + FN)) with three
decimals.
6. The case of the week is test patient 260. For this patient, store the probability of the full
model as p_case, the probability of the reference model as p_case_ref and whether the patient lies
below the threshold as ruled_out_case. Store the contribution of each column to the log-odds of this
patient (the z value of the column times its coefficient) as c260, and print the four contributions
with the largest absolute values. Print the lower bound of the Wilson interval of the sensitivity in
the women among the test patients.
7. Draw a figure of 10 × 7.6 inches with 2 × 2 panels: (1) the ROC curves of both models on the test
patients, with their AUCs; (2) the histogram of the bootstrap differences, with a vertical line at
zero and the 95 percent interval of the gain in the title; (3) the share with disease against the
mean probability in five groups of equal size of the test patients, formed by the probability of the
full model (calibration); (4) horizontal bars with the numbers of patients ruled out with disease,
ruled out without disease, referred with disease and referred without disease. Save the figure to
the file final_project/figures/project_one_page.png at 300 dots per inch (make the folder if
needed).
8. Store the personal action plan in a dictionary named action_plan with the keys use, first step
and date, data and permission, and colleague who checks. The plan describes a silent run of the
rule-out model in the chest pain clinic that does not change the decision of the physician. Print
the plan.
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
