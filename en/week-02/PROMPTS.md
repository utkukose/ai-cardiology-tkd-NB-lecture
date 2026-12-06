# Prompts of Week 2

**Artificial Intelligence with Python: A Hands-on Training Program for Cardiologists**<br>
Turkish Society of Cardiology · First version: November 2026

[Week 2](README.md) · [Türkçe](../../tr/hafta-02/PROMPTLAR.md)

This file holds every prompt of the Python notebook of Week 2: the prompts of the parts *Prompt and application* of the applications, the prompt of the weekly project and the fix prompt. Each prompt asks an AI tool for a whole application, from the download of the data to the result. On GitHub, every prompt has a copy button in its upper right corner.

The prompts contain no patient data, and no patient data may be added to them. Real patient data are processed only on the computer of the institution; they never go into a prompt, into Google Colab or into an AI tool.

1. [Working with a prompt](#working-with-a-prompt)
2. [Stop 1: Mini project: A CAD prediction model, ROC curve and AUC](#stop-1-mini-project-a-cad-prediction-model-roc-curve-and-auc)
   - [Application 1.1: The Cleveland data ready for a model](#application-11-the-cleveland-data-ready-for-a-model)
   - [Application 1.2: The CAD model of the registry](#application-12-the-cad-model-of-the-registry)
   - [Application 1.3: Measuring the CAD model](#application-13-measuring-the-cad-model)
   - [Application 1.4: Mini project: The CAD model of the Cleveland data](#application-14-mini-project-the-cad-model-of-the-cleveland-data)
3. [Stop 2: Testing a model honestly](#stop-2-testing-a-model-honestly)
   - [Application 2.1: A decision tree and a random forest](#application-21-a-decision-tree-and-a-random-forest)
   - [Application 2.2: A rare outcome: The event within 12 months](#application-22-a-rare-outcome-the-event-within-12-months)
4. [Stop 3: Subgroups and survival](#stop-3-subgroups-and-survival)
   - [Application 3.1: Subgroups of heart failure and their maps](#application-31-subgroups-of-heart-failure-and-their-maps)
   - [Application 3.2: Kaplan-Meier curves of heart failure](#application-32-kaplan-meier-curves-of-heart-failure)
5. [Weekly project: The risk outpatient clinic](#weekly-project-the-risk-outpatient-clinic)
6. [Fix prompt](#fix-prompt)

## Working with a prompt

| Step | What to do |
|---|---|
| 1. Copy | Copy the prompt and send it to an AI tool: Gemini in Google Colab, or ChatGPT, Claude, Copilot or Gemini in another tab of the browser. |
| 2. Paste and run | Paste the code of the AI tool into the empty cell below the prompt in the Python notebook and run it. The code downloads its data itself. |
| 3. Check | Run the check cell. It prints whether the result is right. |
| 4. Fix | If the code stops with an error or the check cell prints *not yet*, send the fix prompt. If the result is still not right, open and run the *Ready code* cell. |
| 5. Explain and record | Ask the AI tool to explain the code in plain words, and write the tool, the prompt and what was checked in your AI usage log. |

## Stop 1: Mini project: A CAD prediction model, ROC curve and AUC

### Application 1.1: The Cleveland data ready for a model

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-02/NB02_machine_learning_fundamentals.ipynb#scrollTo=stop-1-1-prompt) · [Topic 1 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-02/lecture.html#topic-1)

#### Prompt 1.1: The Cleveland data, a regression line and a pipeline

```text
Write an application in Python that runs in a single code cell. Use the number 2026 wherever
randomness is needed.
1. Download the Cleveland file of the UCI Heart Disease data set into the folder uci-heart-disease;
do not download it again if the file is there. The file is at this address:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/uci-heart-disease/processed.cleveland.data
The file has no header line, and each row is a patient; its 14 columns are, in order, age, sex, cp,
trestbps, chol, fbs, restecg, thalach, exang, oldpeak, slope, ca, thal and num, and missing values
are written as a question mark (?). The disease column (disease) is 1 when num is above 0 and 0
otherwise.
2. Print the number of missing values in every column that has missing values.
3. Put 25 percent of the patients into the test set, keeping the share of disease, and the rest into
the training set.
4. Fit a linear regression that predicts the highest heart rate (thalach) from age on the training
set. Print its slope, its intercept and its R² on the test set; keep the slope under the name
line_slope and the R² under the name line_r2.
5. On the test set, compare the mean absolute error of the line with that of the rule 220 − age and
of the equation 208 − 0.7 × age.
6. Build a pipeline of three steps for thalach with the variables age, sex, trestbps, chol, ca,
exang and oldpeak: the missing values are filled with the median of the training set, the variables
are standardised with the mean and the standard deviation of the training set, and a linear
regression is fitted. Fit the pipeline on the training set and keep its R² on the test set under the
name pipeline_r2.
7. Draw the test patients with age on the x axis and thalach on the y axis, together with the line
and the two rules.
```

**Expected result.** line_slope is −0.964 bpm per year, line_r2 is 0.164 and pipeline_r2 is 0.314.

### Application 1.2: The CAD model of the registry

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-02/NB02_machine_learning_fundamentals.ipynb#scrollTo=stop-1-2-prompt) · [Topic 2 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-02/lecture.html#topic-2)

#### Prompt 1.2: The model of CAD of the registry

```text
Write an application in Python that runs in a single code cell. Use the number 2026 wherever
randomness is needed.
1. Download the registry of 2,000 patients of a virtual cardiology clinic into the folder
virtual-clinic as registry_2000.csv; do not download it again if the file is there. The file is at
this address:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/registry_2000.csv
The registry has one row per patient; the columns used here are patient_id (number of the patient),
age (years), sex (F or M), smoker, diabetes, hypertension and family_history (1 yes, 0 no), ldl and
hdl (mg/dL) and cad (coronary artery disease at angiography, 1 yes, 0 no).
2. Make a table of eight risk factors with these names and this coding:
age_per_10y = (age − 60) / 10, male (1 for sex M, 0 otherwise), smoker, diabetes, hypertension,
ldl_per_40 = (ldl − 130) / 40, hdl_per_15 = (hdl − 50) / 15 and family_history.
3. Put 30 percent of the patients into the test set, keeping the share of cad, and the rest into the
training set.
4. Fit a logistic regression without a penalty (without regularisation) with these eight variables
on the training set, and keep its intercept under the name intercept.
5. The true effects with which the data were generated are: intercept −1.15, age_per_10y 0.55, male
0.90, smoker 0.60, diabetes 0.50, hypertension 0.40, ldl_per_40 0.45, hdl_per_15 −0.35 and
family_history 0.40. Print a table with the learned and the true coefficients and their odds ratios,
and draw them side by side in a horizontal bar chart.
6. Compute the probability of CAD of patient VC-0246 with the model, keep it under the name p_case,
and print it together with the probability from the true effects and the value of cad of this
patient.
```

**Expected result.** p_case, the probability of VC-0246 from the model, is 0.779, and intercept, the intercept of the model, is −1.153.

### Application 1.3: Measuring the CAD model

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-02/NB02_machine_learning_fundamentals.ipynb#scrollTo=stop-1-3-prompt) · [Topic 3 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-02/lecture.html#topic-3)

#### Prompt 1.3: The confusion matrix, the ROC curve and cross-validation

```text
Write an application in Python that runs in a single code cell. Use the number 2026 wherever
randomness is needed.
1. Download the registry of 2,000 patients of a virtual cardiology clinic into the folder
virtual-clinic as registry_2000.csv; do not download it again if the file is there. The file is at
this address:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/registry_2000.csv
The registry has one row per patient; the columns used here are age (years), sex (F or M), smoker,
diabetes, hypertension and family_history (1 yes, 0 no), ldl and hdl (mg/dL) and cad (coronary
artery disease at angiography, 1 yes, 0 no).
2. Make a table of eight risk factors with these names and this coding:
age_per_10y = (age − 60) / 10, male (1 for sex M, 0 otherwise), smoker, diabetes, hypertension,
ldl_per_40 = (ldl − 130) / 40, hdl_per_15 = (hdl − 50) / 15 and family_history. Put 30 percent of
the patients into the test set, keeping the share of cad, and the rest into the training set, and
fit a logistic regression without a penalty (without regularisation) with these eight variables on
the training set.
3. On the test set, print the confusion matrix at the threshold 0.5 and the sensitivity,
specificity, PPV and NPV.
4. Draw the ROC curve with the point of the threshold 0.5 and the point where the Youden index
(sensitivity + specificity − 1) is largest; print the AUC and keep it under the name cad_test_auc.
5. Test the same model on all patients with a stratified five-fold cross-validation (the patients
are shuffled before they are split into folds), and compute the AUC in each fold. Print the five
values, their mean and their standard deviation, and keep the mean under the name cad_cv_auc.
```

**Expected result.** cad_test_auc is 0.733 and cad_cv_auc is 0.753.

### Application 1.4: Mini project: The CAD model of the Cleveland data

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-02/NB02_machine_learning_fundamentals.ipynb#scrollTo=stop-1-4-prompt) · [Topic 4 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-02/lecture.html#topic-4)

#### Prompt 1.4: A CAD prediction model with the Cleveland data, ROC curve and AUC analysis

```text
Write an application in Python that runs in a single code cell. Use the number 2026 wherever
randomness is needed.
1. Download the Cleveland file of the UCI Heart Disease data set into the folder uci-heart-disease;
do not download it again if the file is there. The file is at this address:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/uci-heart-disease/processed.cleveland.data
The file has no header line, and each row is a patient; its 14 columns are, in order, age, sex, cp,
trestbps, chol, fbs, restecg, thalach, exang, oldpeak, slope, ca, thal and num, and missing values
are written as a question mark (?). The disease column (disease) is 1 when num is above 0 and 0
otherwise.
2. Make the table of the model with the variables age, sex, trestbps, chol, thalach, exang and
oldpeak and three indicator columns made from the column cp, which gives the type of chest pain: for
each of the values 2, 3 and 4 of cp, a column that is 1 when the patient has that type and 0
otherwise; type 1 is the reference type. Put 25 percent of the patients into the test set, keeping
the share of disease, and the rest into the training set.
3. Fit on the training set a pipeline that standardises the variables with the mean and the standard
deviation of the training set and then fits a logistic regression (C = 1 for the regularisation).
Compute its AUC on the test set and keep it under the name mini_test_auc; print the confusion matrix
at the threshold 0.5 with the sensitivity, specificity, PPV and NPV.
4. Draw the ROC curve with the points of the threshold 0.5 and of the largest Youden index, and save
it as cleveland_roc.png.
5. Print and draw the odds ratios per standard deviation of the variables, sorted from the largest
to the smallest.
6. Test the pipeline on all patients with a stratified five-fold cross-validation (the patients are
shuffled before they are split into folds), and compute the AUC in each fold; keep the mean under
the name mini_cv_auc.
```

**Expected result.** mini_test_auc is 0.931 and mini_cv_auc is 0.871.

## Stop 2: Testing a model honestly

### Application 2.1: A decision tree and a random forest

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-02/NB02_machine_learning_fundamentals.ipynb#scrollTo=stop-2-1-prompt) · [Topic 5 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-02/lecture.html#topic-5)

#### Prompt 2.1: A tree, a forest and logistic regression for CAD

```text
Write an application in Python that runs in a single code cell. Use the number 2026 wherever
randomness is needed.
1. Download the registry of 2,000 patients of a virtual cardiology clinic into the folder
virtual-clinic as registry_2000.csv; do not download it again if the file is there. The file is at
this address:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/registry_2000.csv
The registry has one row per patient; the columns used here are age (years), sex (F or M), smoker,
diabetes, hypertension and family_history (1 yes, 0 no), ldl and hdl (mg/dL) and cad (coronary
artery disease at angiography, 1 yes, 0 no).
2. Make a table with the columns age, male (1 for sex M, 0 otherwise), smoker, diabetes,
hypertension, ldl, hdl and family_history, and take the column cad as the outcome. Put 30 percent of
the patients into the test set, keeping the share of cad, and the rest into the training set.
3. Fit a decision tree with a depth of at most 3 on the training set, draw it with the numbers of
patients in its nodes, and keep its test AUC under the name tree_test_auc.
4. Print the training and the test AUC of trees with the depths 1, 2, 3, 4, 5, 6, 8 and 10 and of a
tree without a limit on the depth.
5. Fit a random forest of 300 trees with at least 20 patients in each leaf, keep its test AUC under
the name forest_test_auc, and draw its permutation importance on the test set with the AUC as the
measure.
6. Compare three models in one table: a pipeline that standardises the variables and then fits a
logistic regression without a penalty, the tree and the forest. For each, give the test AUC, the
sensitivity and the specificity at the threshold 0.5, and the mean and the standard deviation of the
AUC in a stratified five-fold cross-validation on all patients (the patients are shuffled before
they are split into folds).
```

**Expected result.** tree_test_auc is 0.695 and forest_test_auc is 0.720.

### Application 2.2: A rare outcome: The event within 12 months

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-02/NB02_machine_learning_fundamentals.ipynb#scrollTo=stop-2-2-prompt) · [Topic 6 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-02/lecture.html#topic-6)

#### Prompt 2.2: A rare event, class weights and SMOTE

```text
Write an application in Python that runs in a single code cell. Use the number 2026 wherever
randomness is needed.
1. Download the registry of 2,000 patients (registry_2000.csv) and the follow-up file (followup.csv)
of a virtual cardiology clinic into the folder virtual-clinic, skipping files that already exist.
The address of a file is built by adding its name to the end of this address:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/
Join the two files by the column patient_id. The follow-up file has the columns followup_months
(months) and event (1 for death or hospitalisation for heart failure, 0 for a censored patient).
2. Define the outcome event_12m: 1 when event is 1 and followup_months is at most 12, otherwise 0.
Print how many patients have this outcome.
3. Use the six variables age, egfr, lvef, ntprobnp (use its natural logarithm), af and diabetes. Put
30 percent of the patients into the test set, keeping the share of event_12m, and the rest into the
training set.
4. Compare three models fitted on the training set. In all three, the variables are first
standardised with the mean and the standard deviation of the training set, and the model is a
logistic regression (C = 1 for the regularisation). The first model has no correction. In the
second, the two classes are balanced with weights that are inversely proportional to their
frequencies. In the third, after the standardisation, the SMOTE method (with 5 neighbours) makes
synthetic patients until the events of the training set are as many as the patients without an
event; SMOTE is not applied to the test set. On the test set, give for each model the AUC, the
average precision, the accuracy, the sensitivity and the PPV at the threshold 0.5 and the mean
predicted risk, and print the observed rate of the outcome.
5. Keep the sensitivity of the model with SMOTE under the name smote_sensitivity and its mean
predicted risk under the name smote_mean_risk.
6. Draw the precision-recall curves of the three models with the prevalence as a dashed line.
```

**Expected result.** smote_sensitivity is 0.65 and smote_mean_risk is 0.267.

## Stop 3: Subgroups and survival

### Application 3.1: Subgroups of heart failure and their maps

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-02/NB02_machine_learning_fundamentals.ipynb#scrollTo=stop-3-1-prompt) · [Topic 8 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-02/lecture.html#topic-8)

#### Prompt 3.1: Subgroups of heart failure with k-means, PCA, t-SNE and UMAP

```text
Write an application in Python that runs in a single code cell. Use the number 2026 wherever
randomness is needed.
1. Download the registry of 2,000 patients of a virtual cardiology clinic into the folder
virtual-clinic as registry_2000.csv; do not download it again if the file is there. The file is at
this address:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/registry_2000.csv
Keep the patients whose main_diagnosis is HFrEF or HFpEF in a table named hf.
2. Standardise the nine variables age (years), bmi (kg/m²), egfr (mL/min/1.73 m²), lvef (%),
ntprobnp (pg/mL; use its natural logarithm), lavi (mL/m²), e_e_prime, lv_mass_index (g/m²) and
tapse_mm (mm), so that each has a mean of 0 and a standard deviation of 1.
3. Run k-means clustering for every k from 2 to 6, each time with 10 different starts, and keep the
best result. Print a table with the sum of the squared distances within the clusters (WCSS) and the
mean silhouette, and plot both against k.
4. Run k-means clustering in the same way with k = 3 and store the cluster of every patient in the
column cluster of hf. Name the clusters from their means: the cluster with the lowest mean lvef is
"low ejection fraction", the older of the other two "older, cardiorenal" and the younger "younger,
metabolic"; store the names in the column cluster_name of hf. Keep the numbers of patients of the
three clusters, sorted from the smallest, in a list named cluster_sizes.
5. Print for each cluster the number of patients, the number with HFpEF, the means of age, bmi,
egfr, lvef and lavi, the share of patients with af in percent and the median of ntprobnp.
6. Draw the patients in three maps side by side, coloured by the column cluster_name: a PCA with two
components; a t-SNE with a perplexity of 30 that takes its starting positions from a PCA; and a UMAP
with 15 neighbours and a minimum distance of 0.1. Write the silhouette of each map in its title.
```

**Expected result.** cluster_sizes is [104, 127, 176].

### Application 3.2: Kaplan-Meier curves of heart failure

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-02/NB02_machine_learning_fundamentals.ipynb#scrollTo=stop-3-2-prompt) · [Topic 9 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-02/lecture.html#topic-9)

#### Prompt 3.2: Kaplan-Meier curves of HFrEF and HFpEF

```text
Write an application in Python that runs in a single code cell.
1. Download the registry of 2,000 patients (registry_2000.csv) and the follow-up file (followup.csv)
of a virtual cardiology clinic into the folder virtual-clinic, skipping files that already exist.
The address of a file is built by adding its name to the end of this address:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/
Join the two files by the column patient_id. The follow-up file has the columns followup_months
(months), event (1 for death or hospitalisation for heart failure, 0 for a censored patient) and
event_type.
2. Take the patients whose main_diagnosis is HFrEF or HFpEF.
3. With the lifelines library, draw the Kaplan-Meier curves of the patients with HFrEF and with
HFpEF with their confidence bands in one figure, and print the estimates at 12, 24 and 36 months.
Keep the estimates at 24 months under the names km24_hfref and km24_hfpef.
4. Compare the two groups with the log-rank test, print the statistic and the p value, and keep the
p value under the name logrank_p.
```

**Expected result.** km24_hfref is 0.733, km24_hfpef is 0.788 and logrank_p is 0.19.

## Weekly project: The risk outpatient clinic

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-02/NB02_machine_learning_fundamentals.ipynb#scrollTo=project)

```text
Write an application in Python that runs in a single code cell. Use the number 2026 wherever
randomness is needed.
1. Download the registry of 2,000 patients (registry_2000.csv), the follow-up file (followup.csv)
and the file of the phenogroups (phenogroups.csv) of a virtual cardiology clinic into the folder
virtual-clinic, skipping files that already exist. The address of a file is built by adding its name
to the end of this address:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/
Join the registry and the follow-up by the column patient_id. The follow-up file has the columns
followup_months (months) and event (1 for death or hospitalisation for heart failure, 0 for a
censored patient). Keep the patients whose main_diagnosis is HFrEF or HFpEF in a table named hf.
2. Standardise the nine variables age, bmi, egfr, lvef, ntprobnp (use its natural logarithm), lavi,
e_e_prime, lv_mass_index and tapse_mm, so that each has a mean of 0 and a standard deviation of 1.
Run k-means clustering for every k from 2 to 6, each time with 10 different starts, and keep the
best result. Print the WCSS and the mean silhouette for each k.
3. Run k-means clustering in the same way with k = 3. Name the clusters from their means: the
cluster with the lowest mean lvef is "low ejection fraction", the older of the other two "older,
cardiorenal" and the younger "younger, metabolic"; store the names in the column cluster_name of hf.
4. With the lifelines library, estimate the Kaplan-Meier curve of each cluster. Print a table with,
for each cluster, the number of patients, the number with HFpEF, the means of age, lvef, egfr and
lavi, the share of patients with af in percent, the number of events and the estimates at 12 and 24
months. Compare the three clusters with a log-rank test for three groups, and HFrEF with HFpEF with
the log-rank test.
5. Join the file of the phenogroups (columns patient_id and phenogroup) to hf. Print a cross table
of the columns cluster_name and phenogroup and the adjusted Rand index, and draw the Kaplan-Meier
curves of the clusters next to the cross table.
6. Make a small interactive interface: a selection list holds the 407 patients and starts with
VC-0303. Below it, the age, sex, diagnosis, lvef, egfr, ntprobnp, lavi, e_e_prime, af and diabetes
of the selected patient, its cluster and the estimates of its cluster at 12 and 24 months are shown;
next to them, the Kaplan-Meier curves of the three clusters appear, with the cluster of the patient
as a thick line with its confidence band.
7. Keep the name of the cluster of patient VC-0303 under the name case_cluster_name.
```

**Expected result.** The table hf holds the 407 patients with heart failure, case_cluster_name is the older, cardiorenal cluster, and the screen of the heart failure service appears below the cell.

## Fix prompt

If the code of a prompt stops with an error, or if the check cell prints *not yet*, send the text below to the AI tool. Replace the square brackets with the whole error message, or with the text of the check cell.

```text
The code you wrote did not give the expected result: [error message or text of the check cell].
Explain the cause of the problem in two sentences and write the whole code again, corrected.
```

---

*Prof. Dr. Utku Kose · Süleyman Demirel University · [utkukose.com](https://www.utkukose.com) · Content CC BY 4.0, code MIT.*
