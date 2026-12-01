# Prompts of Week 9

**Artificial Intelligence with Python: A Hands-on Training Program for Cardiologists**<br>
Turkish Society of Cardiology · First version: November 2026

[Week 9](README.md) · [Türkçe](../../tr/hafta-09/PROMPTLAR.md)

This file holds every prompt of the Python notebook of Week 9: the prompts of the parts *Prompt and application* of the applications, the prompt of the weekly project and the fix prompt. Each prompt asks an AI tool for a whole application, from the download of the data to the result. On GitHub, every prompt has a copy button in its upper right corner.

The prompts contain no patient data, and no patient data may be added to them. Real patient data are processed only on the computer of the institution; they never go into a prompt, into Google Colab or into an AI tool.

1. [Working with a prompt](#working-with-a-prompt)
2. [Stop 1: Explaining the black box: SHAP and LIME](#stop-1-explaining-the-black-box-shap-and-lime)
   - [Application 1.1: Two models for coronary artery disease: One that can be read and a black box](#application-11-two-models-for-coronary-artery-disease-one-that-can-be-read-and-a-black-box)
   - [Application 1.2: The Shapley values of one patient, and from one patient to all patients](#application-12-the-shapley-values-of-one-patient-and-from-one-patient-to-all-patients)
   - [Application 1.3: LIME for patient 172 and the stability of LIME](#application-13-lime-for-patient-172-and-the-stability-of-lime)
3. [Stop 2: Explanations for images and tables: Grad-CAM and SHAP](#stop-2-explanations-for-images-and-tables-grad-cam-and-shap)
   - [Application 2.1: Where does the echocardiography network look? Grad-CAM](#application-21-where-does-the-echocardiography-network-look-grad-cam)
   - [Application 2.2: Mini project: SHAP in a CAD prediction model: Which clinical factor (LDL, age, EF?) influences the model most?](#application-22-mini-project-shap-in-a-cad-prediction-model-which-clinical-factor-ldl-age-ef-influences-the-model-most)
4. [Stop 3: Reliability: Drift, calibration and subgroups](#stop-3-reliability-drift-calibration-and-subgroups)
   - [Application 3.1: The distribution shift between two hospitals and observed minus expected events](#application-31-the-distribution-shift-between-two-hospitals-and-observed-minus-expected-events)
   - [Application 3.2: Calibration and the confidence score: When should a model decide alone?](#application-32-calibration-and-the-confidence-score-when-should-a-model-decide-alone)
   - [Application 3.3: Performance in subgroups: Sex and age](#application-33-performance-in-subgroups-sex-and-age)
5. [Weekly project: Visualising with Grad-CAM where an echocardiography model looks, compared with the reading of an expert](#weekly-project-visualising-with-grad-cam-where-an-echocardiography-model-looks-compared-with-the-reading-of-an-expert)
6. [Fix prompt](#fix-prompt)

## Working with a prompt

| Step | What to do |
|---|---|
| 1. Copy | Copy the prompt and send it to an AI tool: Gemini in Google Colab, or ChatGPT, Claude, Copilot or Gemini in another tab of the browser. |
| 2. Paste and run | Paste the code of the AI tool into the empty cell below the prompt in the Python notebook and run it. The code downloads its data itself. |
| 3. Check | Run the check cell. It prints whether the result is right. |
| 4. Fix | If the code stops with an error or the check cell prints *not yet*, send the fix prompt. If the result is still not right, open and run the *Ready code* cell. |
| 5. Explain and record | Ask the AI tool to explain the code in plain words, and write the tool, the prompt and what was checked in your AI usage log. |

## Stop 1: Explaining the black box: SHAP and LIME

### Application 1.1: Two models for coronary artery disease: One that can be read and a black box

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-09/NB09_reliability_and_explainable_ai.ipynb#scrollTo=stop-1-1-prompt) · [Topic 1 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-09/lecture.html#topic-1)

#### Prompt 1.1: A model that can be read and a black box

```text
Write an application that runs in a single code cell of Python.
1. Download the Cleveland file of the UCI Heart Disease data set from
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/uci-heart-disease/processed.cleveland.data
(do not download it again if the file is already there). The file has no header; the columns are
age, sex, cp,
trestbps, chol, fbs, restecg, thalach, exang, oldpeak, slope, ca, thal and num, and missing values
are written as ?.
Let disease be 1 when num is above 0, and 0 otherwise.
2. Use the columns age, sex, trestbps, chol, thalach, exang, oldpeak and cp; turn cp into indicator
columns with
pd.get_dummies, drop_first=True and dtype=int. Set 25 percent of the patients aside for the test,
keeping the
share with disease (random_state=2026).
3. Fit two models: a pipeline with StandardScaler and LogisticRegression(max_iter=1000), and a
RandomForestClassifier of 300 trees (random_state=2026). Print the test AUC of both models and keep
them as
auc_logistic and auc_forest.
4. Turn the coefficients of the logistic regression into odds ratios per standard deviation with
np.exp and
print them. Print the feature_importances_ of the forest from the largest to the smallest, adding
the three
columns of cp into one variable.
```

**Expected result.** The test AUCs of the logistic regression and of the forest lie between 0.85 and 0.97 (auc_logistic and auc_forest; 0.931 and 0.904 in the code of the course).

### Application 1.2: The Shapley values of one patient, and from one patient to all patients

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-09/NB09_reliability_and_explainable_ai.ipynb#scrollTo=stop-1-2-prompt) · [Topic 2 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-09/lecture.html#topic-2)

#### Prompt 1.2: The Shapley values of patient 172

```text
Write an application that runs in a single code cell of Python.
1. In memory there are the tables X_train and X_test made from the Cleveland data of Application 1.1
(columns: age, sex,
trestbps, chol, thalach, exang, oldpeak, cp_2.0, cp_3.0, cp_4.0) and forest, a trained
RandomForestClassifier.
The patient is the row X_test.loc[172].
2. Use eight variables: age, sex, trestbps, chol, thalach, exang, oldpeak and the chest pain type;
the three cp
columns of the chest pain type together are one variable.
3. Compute the value of each of the 256 coalitions of the eight variables: The variables in the
coalition keep
the values of the patient, and the other variables take the values of every patient of X_train; the
value is
the mean of the probabilities that the forest gives for these rows.
4. Compute the exact Shapley value of every variable as the sum of what it adds to every coalition
without it,
weighted by |S|! (n − |S| − 1)! / n!, and keep the values in a NumPy array of eight entries named
phi_forest.
5. Print the values from the largest to the smallest and show that their sum equals the prediction
for the
patient minus the mean of the predictions for X_train.
```

**Expected result.** The eight Shapley values of the forest for patient 172 add up to her prediction minus the mean prediction for the training patients, and the largest lies between 0.12 and 0.19 (phi_forest; 0.155 for the chest pain type in the code of the course).

### Application 1.3: LIME for patient 172 and the stability of LIME

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-09/NB09_reliability_and_explainable_ai.ipynb#scrollTo=stop-1-3-prompt) · [Topic 3 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-09/lecture.html#topic-3)

#### Prompt 1.3: LIME for patient 172

```text
Write an application that runs in a single code cell of Python.
1. In memory there are the tables X_train and X_test made from the Cleveland data of Application 1.1
(columns: age, sex,
trestbps, chol, thalach, exang, oldpeak, cp_2.0, cp_3.0, cp_4.0), forest, a trained
RandomForestClassifier, and
phi_forest, the eight Shapley values of patient 172 from Application 1.2. The patient is the row
X_test.loc[172]. The eight
variables are age, sex, trestbps, chol, thalach, exang, oldpeak and the chest pain type; the three
cp columns
together are one variable.
2. Apply LIME: Make 2,000 neighbours with np.random.default_rng(2026); in every neighbour each
variable either
keeps the value of the patient or takes the value of a patient chosen at random from X_train (with
equal chance).
The forest gives every neighbour a probability. The distance is the square root of the number of
variables
replaced, the weight exp(−distance² / width²), with the width 0.75 × √8.
3. Fit Ridge(alpha=1.0) to the 0/1 table of what each neighbour keeps, with these weights. Keep the
eight
coefficients as lime_coef, print them next to phi_forest, and keep the correlation of the two
vectors as lime_corr.
4. Repeat the computation with the seed values 1 to 20 for 2,000 and for 100 neighbours, and count
in each case
which variable has the coefficient with the largest absolute value.
```

**Expected result.** The correlation between the eight coefficients of LIME and the Shapley values of the forest is above 0.9 (lime_coef and lime_corr; 0.995 in the code of the course).

## Stop 2: Explanations for images and tables: Grad-CAM and SHAP

### Application 2.1: Where does the echocardiography network look? Grad-CAM

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-09/NB09_reliability_and_explainable_ai.ipynb#scrollTo=stop-2-1-prompt) · [Topic 4 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-09/lecture.html#topic-4)

#### Prompt 2.1: An EF network and Grad-CAM maps

```text
Write an application that runs in a single code cell of Python.
1. In memory there are the following arrays made from 300 patients of CAMUS: echo_x (600 × 2 × 96 ×
96, float32;
the end-diastolic and the end-systolic frame of every view, values from 0 to 1), echo_y (600; 1 when
the EF of the
patient lies below 45 percent), outline (600 × 96 × 96; True inside the expert outline of the left
ventricular
cavity and the myocardium) and echo_set (600; "training", "validation" or "test").
2. Build a small convolutional network with PyTorch: four blocks with the channels 2 → 16 → 32 → 64
→ 64, each block
Conv2d(3 × 3, padding=1), BatchNorm2d, ReLU and MaxPool2d(2); then AdaptiveAvgPool2d(1),
Dropout(0.3) and
Linear(64, 1). Build it with torch.manual_seed(2026) and train it for 30 epochs with Adam (learning
rate 0.001,
weight_decay 1e-4), shuffled groups of 32 views and BCEWithLogitsLoss; shift every group by up to 4
pixels in each
direction with torch.roll. Keep the weights of the epoch with the best validation AUC and keep the
test AUC as
auc_echo.
3. Apply Grad-CAM to the ReLU of the last block: catch the output of the layer with a hook, compute
the gradient of
the output of the network with respect to it, use the mean gradient of every channel as its weight,
pass the
weighted sum through a ReLU and enlarge it to 96 × 96 by bilinear interpolation.
4. For every test view compute the share of the weight of the map that falls inside outline. Keep
the mean of the
shares as inside_mean and the mean area of outline (the mean of the mask) over the test views as
area_mean, and
print them.
```

**Expected result.** The test AUC of the network lies between 0.70 and 0.95, and the share of the maps inside the outline is larger than the area of the outline (auc_echo, inside_mean and area_mean; 0.800, 0.319 and 0.213 in the code of the course).

### Application 2.2: Mini project: SHAP in a CAD prediction model: Which clinical factor (LDL, age, EF?) influences the model most?

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-09/NB09_reliability_and_explainable_ai.ipynb#scrollTo=stop-2-2-prompt) · [Topic 5 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-09/lecture.html#topic-5)

#### Prompt 2.2: LDL, age and EF in the CAD model of the registry

```text
Write an application that runs in a single code cell of Python.
1. Download the registry of the virtual clinic from
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/registry_2000.csv
(do not download it again if the file is already there) and read it. The column cad gives coronary
artery disease
(1 or 0).
2. Use nine factors: age, sex (a column male that is 1 for men), smoker, diabetes, hypertension,
family_history,
ldl, hdl and lvef. Set 25 percent of the patients aside for the test, keeping the share with CAD
(random_state=2026). Fit a RandomForestClassifier with 200 trees and min_samples_leaf=10
(random_state=2026); keep
its test AUC as auc_reg.
3. Choose 100 background patients from the training patients and 100 patients from the test patients
(sample,
random_state=2026). For every test patient compute the value of each of the 512 coalitions of the
nine factors
(the factors in the coalition take the value of the patient, the others that of every background
patient; the
value is the mean of the probabilities of the forest) and the exact Shapley values.
4. Keep the mean absolute Shapley value of every factor over the 100 patients as a pandas series
named ranking,
sorted from the largest to the smallest, and print it.
```

**Expected result.** The test AUC of the forest lies between 0.75 and 0.88, and the ranking starts with EF (auc_reg and ranking; 0.816 and EF with 0.177 in the code of the course).

## Stop 3: Reliability: Drift, calibration and subgroups

### Application 3.1: The distribution shift between two hospitals and observed minus expected events

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-09/NB09_reliability_and_explainable_ai.ipynb#scrollTo=stop-3-1-prompt) · [Topic 6 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-09/lecture.html#topic-6)

#### Prompt 3.1: Can the two hospitals be told apart, and when does the model drift?

```text
Write an application that runs in a single code cell of Python.
1. In memory there are the tables XA (4,000 rows) and XB (1,000 rows) with the inputs of hospitals A
and B of the
chest pain unit (the same 19 columns), the outcomes of B, yB (MACE within 30 days, 1 or 0), and pB,
the risks that
the risk model fitted on the training presentations of A gives for B. The rows of B are in the order
of arrival.
2. Domain classifier: Put XA and XB one under the other and make a target that is 0 for A and 1 for
B. With a
pipeline of StandardScaler and LogisticRegression(max_iter=5000), predict the probability of B with
cross_val_predict on the folds StratifiedKFold(5, shuffle=True, random_state=2026) and keep the AUC
as domain_auc.
Print the five columns with the largest AUC when each column is used alone, with their means at A
and B.
3. Observed minus expected events: D_m = the sum of (yB − pB) over the first m presentations, the
band ±1.96 × √(the
sum of pB(1 − pB) over the first m presentations). Keep the number (counting from 1) of the
presentation at which
|D_m| first exceeds the band as alarm_at, and draw D and the band against the order of arrival.
```

**Expected result.** The AUC of the domain classifier lies between 0.60 and 0.80, and the observed minus expected events leave the band between presentations 100 and 800 (domain_auc and alarm_at; 0.687 and presentation 344 in the code of the course).

### Application 3.2: Calibration and the confidence score: When should a model decide alone?

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-09/NB09_reliability_and_explainable_ai.ipynb#scrollTo=stop-3-2-prompt) · [Topic 7 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-09/lecture.html#topic-7)

#### Prompt 3.2: The calibration of the forest and selective prediction

```text
Write an application that runs in a single code cell of Python.
1. In memory there are the CAD forest of the registry of Application 2.2, forest_reg, the inputs of the test
patients,
Xr_test, and their outcomes, yr_test (coronary artery disease, 1 or 0).
2. Compute the test probabilities of the forest. Keep the Brier score as brier. Compute the
calibration slope as
the coefficient of a logistic regression with logit(p) as its only input, and the calibration
intercept as the
constant added to logit(p), with the slope fixed at 1, that gives the largest likelihood (limit p to
the range from
0.0001 to 0.9999).
3. Cut the probabilities into 10 equal intervals; print the mean probability and the observed share
in each.
4. Let the confidence score be max(p, 1 − p) and the decision be taken at the threshold of 0.5. For
each of the
levels of confidence 0.5, 0.6, 0.7, 0.8 and 0.9 keep the share of patients whose confidence reaches
the level and the
accuracy among them in a pandas table named coverage, and print it.
```

**Expected result.** The Brier score lies between 0.15 and 0.20, and the accuracy at a confidence of 0.8 is higher than for all patients (brier and coverage; 0.176, 0.885 and 0.736 in the code of the course).

### Application 3.3: Performance in subgroups: Sex and age

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-09/NB09_reliability_and_explainable_ai.ipynb#scrollTo=stop-3-3-prompt) · [Topic 8 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-09/lecture.html#topic-8)

#### Prompt 3.3: Subgroups at a threshold for discharge

```text
Write an application that runs in a single code cell of Python.
1. In memory there are the table A with the presentations of hospital A of the chest pain unit (its
columns include
sex, age, heart and mace30), the boolean arrays va and te of the validation and test sets, the
outcomes y and pA,
the risks that the risk model gives for A.
2. Choose the threshold for discharge on the validation set: Find the share of validation
presentations with a
HEART score of 3 or less, and take the percentile of the validation values of pA at this share as
the threshold.
Presentations with a risk at or below the threshold go home.
3. Make a table for seven groups of the test presentations: all, women, men, below 65, 65 and over,
women below 65
and men below 65. For every group give the numbers of presentations and events, the AUC, the mean
risk, the observed
share of events, the sensitivity (the share of events above the threshold) with its 95 percent
Wilson interval, the
specificity and the share sent home. Keep the table as subgroups, with the names of the groups as
row names, and
print it.
```

**Expected result.** The table of the subgroups holds at least five groups, the sensitivity in all test presentations lies between 0.85 and 0.97, and at least one subgroup is lower (subgroups; 0.918 in all presentations and 0.800 in men below 65 in the code of the course).

## Weekly project: Visualising with Grad-CAM where an echocardiography model looks, compared with the reading of an expert

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-09/NB09_reliability_and_explainable_ai.ipynb#scrollTo=project)

```text
Write an application that runs in a single code cell of Python.
1. Download the views, the expert outlines and the information files of the 300 patients of CAMUS as
in Application 2.1 and build the arrays echo_x, echo_y, outline, echo_set, views (patient, view) and info
(with the columns EF and ImageQuality). Train the small network of Application 2.1 as in prompt 2.1.
2. Compute the test AUC on the 100 views and on the 50 patients, with the probabilities of the two
views averaged; print 95 percent intervals from 2,000 bootstrap samples that draw patients with
replacement.
3. Compute the Grad-CAM maps of the 100 test views for the ReLU of the last block. For every map
find the share of its weight that falls inside outline, whether its strongest pixel lies inside
outline, and the area of outline. Print the means of these three measures in a table for the groups
all, low EF, normal EF, right prediction, wrong prediction and the image qualities Good, Medium and
Poor.
4. Sanity check: Make two copies of the network with the seed values 1 to 20; in one the last block
and the head ("top"), in the other every layer ("all") get new random weights with reset_parameters.
For every copy compute the Spearman rank correlation of its maps with those of the trained network
and its share inside the outline; keep the results in a table draws with the columns part, seed, rho
and inside, and print the median, the smallest and the largest value for every part.
5. For the two test views of patient0051 print the probability of the network, the share of the map
inside the outline and the place of the strongest pixel; keep the shares in a dictionary case_inside
with the name of the view as key. Draw the end-systolic frame of the two views with the map and the
expert outline.
```

**Expected result.** The shares of the maps of the two views of patient0051 inside the outline are kept in the dictionary case_inside, and the 40 rows of the sanity check in the table draws (0.426 for the 2CH and 0.150 for the 4CH view in the code of the course).

## Fix prompt

If the code of a prompt stops with an error, or if the check cell prints *not yet*, send the text below to the AI tool. Replace the square brackets with the whole error message, or with the text of the check cell.

```text
The code you wrote did not give the expected result: [error message or text of the check cell].
Explain the cause of the problem in two sentences and write the whole code again, corrected.
```

---

*Prof. Dr. Utku Kose · Süleyman Demirel University · [utkukose.com](https://www.utkukose.com) · Content CC BY 4.0, code MIT.*
