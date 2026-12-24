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
Write an application in Python that runs in a single code cell.
1. Download the Cleveland file of the UCI Heart Disease data set from this address; do not download
it again if the file is there:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/uci-heart-disease/processed.cleveland.data
The file has no header line; the columns are, in order, age, sex, cp, trestbps, chol, fbs, restecg,
thalach, exang, oldpeak, slope, ca, thal and num, and missing values are written as a question mark
(?). The disease column (disease) is 1 when num is above 0 and 0 otherwise.
2. The variables are age, sex, trestbps, chol, thalach, exang, oldpeak and cp. Turn the column cp,
which gives the type of chest pain (1, 2, 3 or 4), into indicator columns: for each of the types 2,
3 and 4, make a column that is 1 when the patient has that type and 0 otherwise; type 1 is the
reference type. Put 25 percent of the patients into the test set, keeping the share of disease.
3. Fit two models: a logistic regression that standardises the columns with the mean and standard
deviation of the training set, and a random forest with 300 trees. Print the test AUC of the two
models; store the value of the logistic regression as auc_logistic and that of the random forest as
auc_forest. Use the number 2026 wherever randomness is needed.
4. Turn the coefficients of the logistic regression into odds ratios per standard deviation with the
exponential function (e to the power of the coefficient) and print them. Print the importance that
the random forest gives to each variable (the mean decrease in impurity in the trees) from largest
to smallest, adding up the three indicator columns of the type of chest pain into one variable.
```

**Expected result.** The test AUCs of the logistic regression and of the forest lie between 0.85 and 0.97 (auc_logistic and auc_forest; 0.931 and 0.904 in the code of the course).

### Application 1.2: The Shapley values of one patient, and from one patient to all patients

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-09/NB09_reliability_and_explainable_ai.ipynb#scrollTo=stop-1-2-prompt) · [Topic 2 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-09/lecture.html#topic-2)

#### Prompt 1.2: The Shapley values of patient 172

```text
Write an application in Python that runs in a single code cell.
1. Download the Cleveland file of the UCI Heart Disease data set from this address; do not download
it again if the file is there:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/uci-heart-disease/processed.cleveland.data
The file has no header line; the columns are, in order, age, sex, cp, trestbps, chol, fbs, restecg,
thalach, exang, oldpeak, slope, ca, thal and num, and missing values are written as a question mark
(?). The disease column (disease) is 1 when num is above 0 and 0 otherwise.
2. The variables are age, sex, trestbps, chol, thalach, exang, oldpeak and cp. Turn the column cp,
which gives the type of chest pain (1, 2, 3 or 4), into indicator columns: for each of the types 2,
3 and 4, make a column that is 1 when the patient has that type and 0 otherwise; type 1 is the
reference type. Put 25 percent of the patients into the test set, keeping the share of disease.
Train a random forest with 300 trees. Use the number 2026 wherever randomness is needed.
3. The patient is the patient in row 172 of the file when the rows are numbered from 0 (the 173rd
row of the file). Use eight variables: age, sex, trestbps, chol, thalach, exang, oldpeak and the
type of chest pain; the three indicator columns of the type of chest pain together form one
variable.
4. For this patient, compute the value of each of the 256 coalitions that the eight variables can
form: the variables in the coalition keep the values of the patient, while the other variables take
the values of each patient of the training set in turn; the value of the coalition is the mean of
the probabilities of the random forest for these rows. Compute the exact Shapley value of each
variable as the sum, over every coalition S without the variable, of the increase in value when the
variable is added, weighted by |S|! (n − |S| − 1)! / n! (n = 8), and store them in an array of eight
elements named phi_forest.
5. Print the values from largest to smallest. Store the probability of the random forest for the
patient as pred_172 and the mean of its probabilities for the patients of the training set as
pred_mean, and show that the sum of the eight values equals pred_172 − pred_mean.
```

**Expected result.** The eight Shapley values of the forest for patient 172 sum to the difference between the prediction for the patient and the mean prediction for the training patients, and the largest value lies between 0.12 and 0.19 (phi_forest, pred_172 and pred_mean; 0.155 for the type of chest pain in the code of the course).

### Application 1.3: LIME for patient 172 and the stability of LIME

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-09/NB09_reliability_and_explainable_ai.ipynb#scrollTo=stop-1-3-prompt) · [Topic 3 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-09/lecture.html#topic-3)

#### Prompt 1.3: LIME for patient 172

```text
Write an application in Python that runs in a single code cell.
1. Download the Cleveland file of the UCI Heart Disease data set from this address; do not download
it again if the file is there:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/uci-heart-disease/processed.cleveland.data
The file has no header line; the columns are, in order, age, sex, cp, trestbps, chol, fbs, restecg,
thalach, exang, oldpeak, slope, ca, thal and num, and missing values are written as a question mark
(?). The disease column (disease) is 1 when num is above 0 and 0 otherwise.
2. The variables are age, sex, trestbps, chol, thalach, exang, oldpeak and cp. Turn the column cp,
which gives the type of chest pain (1, 2, 3 or 4), into indicator columns: for each of the types 2,
3 and 4, make a column that is 1 when the patient has that type and 0 otherwise; type 1 is the
reference type. Put 25 percent of the patients into the test set, keeping the share of disease.
Train a random forest with 300 trees. Use the number 2026 wherever randomness is needed.
3. The patient is the patient in row 172 of the file when the rows are numbered from 0 (the 173rd
row of the file). Use eight variables: age, sex, trestbps, chol, thalach, exang, oldpeak and the
type of chest pain; the three indicator columns of the type of chest pain together form one
variable. For this patient, compute the value of each of the 256 coalitions that the eight variables
can form: the variables in the coalition keep the values of the patient, while the other variables
take the values of each patient of the training set in turn; the value of the coalition is the mean
of the probabilities of the random forest for these rows. Compute the exact Shapley value of each
variable as the sum, over every coalition S without the variable, of the increase in value when the
variable is added, weighted by |S|! (n − |S| − 1)! / n! (n = 8), and store these eight values as
phi_forest.
4. Apply LIME: generate 2,000 neighbours; in each neighbour, each variable either keeps the value of
the patient or takes the value of a patient chosen at random from the training set (with equal
probability for each variable). The random forest gives a probability for each neighbour. The
distance of a neighbour is the square root of the number of changed variables, and its weight is
exp(−distance² / width²), with a width of 0.75 × √8. Fit a ridge regression (L2 regularisation
coefficient 1) with these weights on the keep table of the neighbours, which is 1 for a kept
variable and 0 for a changed one. Store the eight coefficients as lime_coef, print them next to the
Shapley values, and store the correlation of the two arrays as lime_corr. Use the number 2026
wherever randomness is needed.
5. Repeat the same LIME computation with each number from 1 to 20 for the randomness, for 2,000 and
for 100 neighbours, and count in each case which variable has the coefficient with the largest
absolute value.
```

**Expected result.** The correlation between the eight coefficients of LIME and the Shapley values of the forest is above 0.9 (lime_coef and lime_corr; 0.995 in the code of the course).

## Stop 2: Explanations for images and tables: Grad-CAM and SHAP

### Application 2.1: Where does the echocardiography network look? Grad-CAM

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-09/NB09_reliability_and_explainable_ai.ipynb#scrollTo=stop-2-1-prompt) · [Topic 4 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-09/lecture.html#topic-4)

#### Prompt 2.1: An EF network and Grad-CAM maps

```text
Write an application in Python that runs in a single code cell. Use PyTorch for deep learning.
1. Download the list of the files of the CAMUS echocardiography data set from this address:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/camus/camus_files.csv
The list gives for each file the patient (patient), the set of the patient (split: training,
validation or testing), the name of the file (file) and its identifier (item_id). Take the first 200
patients of the set training, with the names sorted, and all patients of the sets validation and
testing. Download the end-diastolic (ED) and end-systolic (ES) frames of the views 2CH and 4CH of
these patients (for example patient0001_2CH_ED.nii.gz), the outlines that the experts drew on these
frames (the files whose names end with _gt, for example patient0001_2CH_ED_gt.nii.gz) and the files
Info_2CH.cfg and Info_4CH.cfg. The download address of a file is built from its patient and file
values in the list; for example, the file patient0001_2CH_ED.nii.gz is at this address:
https://huggingface.co/datasets/miyuki17/CAMUS_public/resolve/main/database_nifti/patient0001/patient0001_2CH_ED.nii.gz
Save the files of each patient in a folder named after the patient inside the folder camus (for
example camus/patient0001); do not download files again that are already there.
2. Read the frames and the outlines in the NIfTI format and transpose them (rows and columns swap
places). Shrink the frames to 96 × 96 pixels with bilinear interpolation and divide them by 255;
shrink the outlines to 96 × 96 pixels with the nearest neighbour method. In the outline files, 1
marks the left ventricular cavity, 2 the myocardium and 3 the left atrium. Each view (2CH or 4CH) of
each patient is one sample: the ED and ES frames are its two channels. The inside of the expert
outline of a sample is made of the pixels whose value is 1 or 2 in the ED or the ES outline file.
The label is whether the value in the line starting with "EF:" of the information file of the view
(Info_2CH.cfg or Info_4CH.cfg) is below 45. Split the samples into training, validation and test
sets by the set of the patient.
3. Build a convolutional network: four blocks, each with a 3 × 3 convolution that keeps the size,
batch normalisation, ReLU and 2 × 2 max pooling, with 16, 32, 64 and 64 channels; then the mean of
each channel over the positions, dropout with a rate of 0.3 and a linear layer with one output.
Train the network with the Adam method (learning rate 0.001, weight decay 0.0001), in batches of 32
images that are shuffled in every epoch, with the binary cross entropy for 30 epochs. Shift the
images of every batch at random and circularly by at most 4 pixels in each direction. After every
epoch compute the validation AUC, and use the weights of the epoch with the highest value. Store the
test AUC as auc_echo. Use the number 2026 wherever randomness is needed.
4. Compute the Grad-CAM maps of the test images. Apply Grad-CAM to the output of the ReLU layer of
the last block: take this output and the gradient of the output of the network (the logit) with
respect to it; use the mean of the gradients of each channel over the positions as the weight of
that channel; pass the weighted sum of the channels through ReLU and enlarge it to 96 × 96 pixels
with bilinear interpolation.
5. For each map, compute the share of its total weight that falls inside the expert outline. Over
the test images, store the mean of these shares as inside_mean and the mean area of the expert
outline (the share of the pixels inside the outline) as area_mean, and print them.
```

**Expected result.** The test AUC of the network lies between 0.70 and 0.95, and the share of the maps inside the outline is larger than the area of the outline (auc_echo, inside_mean and area_mean; 0.800, 0.319 and 0.213 in the code of the course).

### Application 2.2: Mini project: SHAP in a CAD prediction model: Which clinical factor (LDL, age, EF?) influences the model most?

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-09/NB09_reliability_and_explainable_ai.ipynb#scrollTo=stop-2-2-prompt) · [Topic 5 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-09/lecture.html#topic-5)

#### Prompt 2.2: LDL, age and EF in the CAD model of the registry

```text
Write an application in Python that runs in a single code cell.
1. Download the table of the patients in the registry of the virtual clinic from this address; do
not download it again if the file is there:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/registry_2000.csv
Each row of the table is a patient; the column cad gives coronary artery disease (1 or 0).
2. Use nine factors: age, a sex column that is 1 for men (M in the column sex) and 0 for women,
smoker, diabetes, hypertension, family_history, ldl, hdl and lvef. Put 25 percent of the patients
into the test set, keeping the share of cad. Train a random forest with 200 trees and at least 10
patients in each leaf. Use the number 2026 wherever randomness is needed. Store the test AUC as
auc_reg.
3. Choose 100 background patients at random from the training set and 100 patients at random from
the test set. For each test patient, compute the value of each of the 512 coalitions that the nine
factors can form: the factors in the coalition keep the values of the patient, while the other
factors take the values of each background patient in turn; the value of the coalition is the mean
of the probabilities of the random forest for these rows. Compute the exact Shapley value of each
factor as the sum, over every coalition S without the factor, of the increase in value when the
factor is added, weighted by |S|! (n − |S| − 1)! / n! (n = 9).
4. For each factor, compute the mean of the absolute Shapley values over the 100 patients. Store
these means, labelled with the names of the factors (age, sex, smoker, diabetes, hypertension,
family_history, ldl, hdl and lvef) and sorted from largest to smallest, as a series named ranking,
and print it.
```

**Expected result.** The test AUC of the forest lies between 0.75 and 0.88, and the ranking starts with EF (auc_reg and ranking; 0.816 and EF with 0.177 in the code of the course).

## Stop 3: Reliability: Drift, calibration and subgroups

### Application 3.1: The distribution shift between two hospitals and observed minus expected events

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-09/NB09_reliability_and_explainable_ai.ipynb#scrollTo=stop-3-1-prompt) · [Topic 6 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-09/lecture.html#topic-6)

#### Prompt 3.1: Can the two hospitals be told apart, and when does the model drift?

```text
Write an application in Python that runs in a single code cell.
1. Download the tables of the presentations to the chest pain units of hospitals A and B; do not
download the files again if they are there. The tables are at these addresses:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/chest-pain/presentations_A.csv
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/chest-pain/presentations_B.csv
Each row is a presentation; the column set gives the set (training, validation or test), and the
column mace30 tells whether MACE occurred within 30 days (1 or 0). All presentations of hospital B
are for external validation and are in the table in the order of arrival.
2. Make 19 inputs for each presentation. Clinical table: age, a sex column that is 1 for men (M in
the column sex) and 0 for women, smoker, diabetes, hypertension, hyperlipidaemia, obesity,
family_history, known_cad, heart_rate, sbp and egfr. Troponin: divide troponin_0h and troponin_1h by
troponin_url to turn them into multiples of the upper reference limit, and make four columns: the
natural logarithm of the multiple at arrival, the natural logarithm of the multiple after one hour
(the multiple at arrival when the value after one hour is missing), the multiple after one hour
minus the multiple at arrival (0 when missing) and whether the value after one hour was measured (1
or 0). Echocardiogram: echo_done, lvef (60 when missing) and rwma (0 when missing). Make the inputs
for both hospitals with the same rules.
3. Risk model: on the training set of hospital A, fit a logistic regression that standardises the 19
inputs with the mean and standard deviation of the training set and uses C = 0.1 for the
regularisation. Compute the risks of the presentations of hospital B with the model.
4. Domain classifier: put the inputs of the presentations of the two hospitals one under the other,
and make a target that is 0 for hospital A and 1 for hospital B. With a logistic regression that
standardises the inputs, in a five-fold stratified cross-validation (with shuffled folds), predict
for each presentation the probability of coming from hospital B with the model trained on the folds
that do not contain it. Compute the AUC of these probabilities and store it as domain_auc. Compute
the AUC with which each input alone separates the two hospitals (take 1 minus the value when it is
below 0.5); print the five inputs with the largest AUC together with their means in the two
hospitals. Use the number 2026 wherever randomness is needed.
5. Observed minus expected events: D_m is the number of MACE observed in the first m presentations
of hospital B minus the sum of their risks; the band is ±1.96 × √(the sum of p(1 − p) over the first
m presentations), with p the risk. Store the position (counting from 1) of the presentation at which
|D_m| first leaves the band as alarm_at. Draw D_m and the band against the order of the
presentations.
```

**Expected result.** The AUC of the domain classifier lies between 0.60 and 0.80, and the observed minus expected events leave the band between presentations 100 and 800 (domain_auc and alarm_at; 0.687 and presentation 344 in the code of the course).

### Application 3.2: Calibration and the confidence score: When should a model decide alone?

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-09/NB09_reliability_and_explainable_ai.ipynb#scrollTo=stop-3-2-prompt) · [Topic 7 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-09/lecture.html#topic-7)

#### Prompt 3.2: The calibration of the forest and selective prediction

```text
Write an application in Python that runs in a single code cell.
1. Download the table of the patients in the registry of the virtual clinic from this address; do
not download it again if the file is there:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/registry_2000.csv
Each row of the table is a patient; the column cad gives coronary artery disease (1 or 0).
2. Use nine factors: age, a sex column that is 1 for men (M in the column sex) and 0 for women,
smoker, diabetes, hypertension, family_history, ldl, hdl and lvef. Put 25 percent of the patients
into the test set, keeping the share of cad. Train a random forest with 200 trees and at least 10
patients in each leaf. Use the number 2026 wherever randomness is needed.
3. Compute the probabilities (p) of the random forest for the patients of the test set and clip p to
the range from 0.0001 to 0.9999. Store the Brier score as brier. The calibration slope is the
coefficient of a logistic regression without regularisation whose only input is logit(p) = ln(p / (1
− p)). The calibration intercept is the constant that, added to logit(p) with the slope fixed at 1,
makes the likelihood largest. Compute and print both.
4. Divide the probabilities into 10 equal intervals between 0 and 1; print the mean probability and
the observed rate in each interval.
5. The confidence score is max(p, 1 − p), and the decision is made at a threshold of 0.5. For each
of the confidence levels 0.5, 0.6, 0.7, 0.8 and 0.9, compute the share of patients whose confidence
reaches that level and the accuracy of the decision in these patients. Store the results as a table
named coverage, with these five levels as rows and the share of patients and the accuracy, in this
order, as columns, and print it.
```

**Expected result.** The Brier score lies between 0.15 and 0.20, and the accuracy at a confidence of 0.8 is higher than for all patients (brier and coverage; 0.176, 0.885 and 0.736 in the code of the course).

### Application 3.3: Performance in subgroups: Sex and age

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-09/NB09_reliability_and_explainable_ai.ipynb#scrollTo=stop-3-3-prompt) · [Topic 8 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-09/lecture.html#topic-8)

#### Prompt 3.3: Subgroups at a threshold for discharge

```text
Write an application in Python that runs in a single code cell.
1. Download the table of the presentations to the chest pain unit of hospital A from this address;
do not download it again if the file is there:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/chest-pain/presentations_A.csv
Each row is a presentation; the column set gives the set (training, validation or test), the column
mace30 tells whether MACE occurred within 30 days (1 or 0), and the column heart holds the HEART
score; the column sex is M or F, and the column age is the age.
2. Make 19 inputs for each presentation. Clinical table: age, a sex column that is 1 for men (M in
the column sex) and 0 for women, smoker, diabetes, hypertension, hyperlipidaemia, obesity,
family_history, known_cad, heart_rate, sbp and egfr. Troponin: divide troponin_0h and troponin_1h by
troponin_url to turn them into multiples of the upper reference limit, and make four columns: the
natural logarithm of the multiple at arrival, the natural logarithm of the multiple after one hour
(the multiple at arrival when the value after one hour is missing), the multiple after one hour
minus the multiple at arrival (0 when missing) and whether the value after one hour was measured (1
or 0). Echocardiogram: echo_done, lvef (60 when missing) and rwma (0 when missing).
3. Risk model: on the training set of hospital A, fit a logistic regression that standardises the 19
inputs with the mean and standard deviation of the training set and uses C = 0.1 for the
regularisation. Compute the risks of all presentations with the model.
4. Choose the discharge threshold on the validation set: find the share of the validation
presentations with a HEART score of 3 or below, and take the percentile of the risks of the
validation presentations that matches this share as the threshold. The presentations whose risk is
at or below the threshold are sent home.
5. Make a table for seven groups of the test presentations: all, women, men, under 65, 65 and over,
women under 65 and men under 65. For each group, give these columns in this order: the number of
presentations, the number of events, the AUC, the mean risk, the observed event rate, the
sensitivity (the share of the events whose risk is above the threshold), the lower and upper limits
of the 95 percent Wilson interval of the sensitivity, the specificity and the share of presentations
sent home. Store the table as subgroups, with the names of the groups as row names, and print it.
```

**Expected result.** The table of the subgroups holds at least five groups, the sensitivity in all test presentations lies between 0.85 and 0.97, and at least one subgroup is lower (subgroups; 0.918 in all presentations and 0.800 in men below 65 in the code of the course).

## Weekly project: Visualising with Grad-CAM where an echocardiography model looks, compared with the reading of an expert

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-09/NB09_reliability_and_explainable_ai.ipynb#scrollTo=project)

```text
Write an application in Python that runs in a single code cell. Use PyTorch for deep learning.
1. Download the list of the files of the CAMUS echocardiography data set from this address:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/camus/camus_files.csv
The list gives for each file the patient (patient), the set of the patient (split: training,
validation or testing), the name of the file (file) and its identifier (item_id). Take the first 200
patients of the set training, with the names sorted, and all patients of the sets validation and
testing. Download the end-diastolic (ED) and end-systolic (ES) frames of the views 2CH and 4CH of
these patients (for example patient0001_2CH_ED.nii.gz), the outlines that the experts drew on these
frames (the files whose names end with _gt, for example patient0001_2CH_ED_gt.nii.gz) and the files
Info_2CH.cfg and Info_4CH.cfg. The download address of a file is built from its patient and file
values in the list; for example, the file patient0001_2CH_ED.nii.gz is at this address:
https://huggingface.co/datasets/miyuki17/CAMUS_public/resolve/main/database_nifti/patient0001/patient0001_2CH_ED.nii.gz
Save the files of each patient in a folder named after the patient inside the folder camus (for
example camus/patient0001); do not download files again that are already there.
2. Read the frames and the outlines in the NIfTI format and transpose them (rows and columns swap
places). Shrink the frames to 96 × 96 pixels with bilinear interpolation and divide them by 255;
shrink the outlines to 96 × 96 pixels with the nearest neighbour method. In the outline files, 1
marks the left ventricular cavity, 2 the myocardium and 3 the left atrium. Each view (2CH or 4CH) of
each patient is one sample: the ED and ES frames are its two channels. The inside of the expert
outline of a sample is made of the pixels whose value is 1 or 2 in the ED or the ES outline file.
The label is whether the value in the line starting with "EF:" of the information file of the view
(Info_2CH.cfg or Info_4CH.cfg) is below 45. Split the samples into training, validation and test
sets by the set of the patient. Also read the quality of each image (Good, Medium or Poor) from the
line ImageQuality of the information files.
3. Build a convolutional network: four blocks, each with a 3 × 3 convolution that keeps the size,
batch normalisation, ReLU and 2 × 2 max pooling, with 16, 32, 64 and 64 channels; then the mean of
each channel over the positions, dropout with a rate of 0.3 and a linear layer with one output.
Train the network with the Adam method (learning rate 0.001, weight decay 0.0001), in batches of 32
images that are shuffled in every epoch, with the binary cross entropy for 30 epochs. Shift the
images of every batch at random and circularly by at most 4 pixels in each direction. After every
epoch compute the validation AUC, and use the weights of the epoch with the highest value. Use the
number 2026 wherever randomness is needed.
4. Compute the test AUC on the 100 images and on the 50 patients, averaging the probabilities of the
two images of each patient; print 95 percent intervals from 2,000 bootstrap samples that draw
patients with replacement.
5. Compute the Grad-CAM maps of the 100 test images. Apply Grad-CAM to the output of the ReLU layer
of the last block: take this output and the gradient of the output of the network (the logit) with
respect to it; use the mean of the gradients of each channel over the positions as the weight of
that channel; pass the weighted sum of the channels through ReLU and enlarge it to 96 × 96 pixels
with bilinear interpolation. For each map compute three measures: the share of the weight that falls
inside the expert outline, whether the strongest pixel lies inside the outline (1 or 0) and the area
of the outline. Print the means of the three measures in a table for these groups: all, low EF,
normal EF, correct prediction, wrong prediction and the image qualities Good, Medium and Poor.
6. Robustness test: for each seed from 1 to 20, make two copies of the trained network. In the first
copy ("top"), re-initialise at random with that seed only the weights of the last block and the
output layer; in the second copy ("all"), re-initialise the weights of all layers. Compute the 100
test maps of each copy; find rho, the mean over the images of the Spearman rank correlation between
the map of the copy and the map of the trained network, and inside, the mean share of the weight of
the maps inside the outline. Store the results in a table of 40 rows with the columns part, seed,
rho and inside, named draws, and print for each part the median, the minimum and the maximum of rho
and inside.
7. For the two test images (2CH and 4CH) of patient patient0051, print the probability of the
network, the share of the weight inside the outline and the position of the strongest pixel. Store
the shares in a dictionary named case_inside with the names of the views (2CH and 4CH) as keys. Draw
the end-systolic frame of the two images with its map and the expert outline.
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
