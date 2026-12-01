# Prompts of Week 8

**Artificial Intelligence with Python: A Hands-on Training Program for Cardiologists**<br>
Turkish Society of Cardiology · First version: November 2026

[Week 8](README.md) · [Türkçe](../../tr/hafta-08/PROMPTLAR.md)

This file holds every prompt of the Python notebook of Week 8: the prompts of the parts *Prompt and application* of the applications, the prompt of the weekly project and the fix prompt. Each prompt asks an AI tool for a whole application, from the download of the data to the result. On GitHub, every prompt has a copy button in its upper right corner.

The prompts contain no patient data, and no patient data may be added to them. Real patient data are processed only on the computer of the institution; they never go into a prompt, into Google Colab or into an AI tool.

1. [Working with a prompt](#working-with-a-prompt)
2. [Stop 1: Three ways of fusion: Early, late and attention-based](#stop-1-three-ways-of-fusion-early-late-and-attention-based)
   - [Application 1.1: The chest pain unit and early and late fusion of three modalities](#application-11-the-chest-pain-unit-and-early-and-late-fusion-of-three-modalities)
   - [Application 1.2: Five kinds of data, five models: Tables, numbers, text and the ECG signal](#application-12-five-kinds-of-data-five-models-tables-numbers-text-and-the-ecg-signal)
   - [Application 1.3: Attention-based fusion: Modalities as tokens](#application-13-attention-based-fusion-modalities-as-tokens)
3. [Stop 2: Missing modalities and the risk of heart failure](#stop-2-missing-modalities-and-the-risk-of-heart-failure)
   - [Application 2.1: Missing modalities: The second troponin and the bedside echocardiogram](#application-21-missing-modalities-the-second-troponin-and-the-bedside-echocardiogram)
   - [Application 2.2: Mini project: Heart failure risk from the ECG signal, the echocardiogram and the laboratory](#application-22-mini-project-heart-failure-risk-from-the-ecg-signal-the-echocardiogram-and-the-laboratory)
4. [Stop 3: Fusion in chest pain: The HEART score, biomarkers and calibration](#stop-3-fusion-in-chest-pain-the-heart-score-biomarkers-and-calibration)
   - [Application 3.1: The HEART score and the early warning model at arrival](#application-31-the-heart-score-and-the-early-warning-model-at-arrival)
   - [Application 3.2: Biomarker, clinical table and imaging: Fusion against the HEART score](#application-32-biomarker-clinical-table-and-imaging-fusion-against-the-heart-score)
   - [Application 3.3: Calibration, intervals and another hospital](#application-33-calibration-intervals-and-another-hospital)
5. [Weekly project: Real-time MACE prediction: A triage scenario simulation](#weekly-project-real-time-mace-prediction-a-triage-scenario-simulation)
6. [Fix prompt](#fix-prompt)

## Working with a prompt

| Step | What to do |
|---|---|
| 1. Copy | Copy the prompt and send it to an AI tool: Gemini in Google Colab, or ChatGPT, Claude, Copilot or Gemini in another tab of the browser. |
| 2. Paste and run | Paste the code of the AI tool into the empty cell below the prompt in the Python notebook and run it. The code downloads its data itself. |
| 3. Check | Run the check cell. It prints whether the result is right. |
| 4. Fix | If the code stops with an error or the check cell prints *not yet*, send the fix prompt. If the result is still not right, open and run the *Ready code* cell. |
| 5. Explain and record | Ask the AI tool to explain the code in plain words, and write the tool, the prompt and what was checked in your AI usage log. |

## Stop 1: Three ways of fusion: Early, late and attention-based

### Application 1.1: The chest pain unit and early and late fusion of three modalities

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-08/NB08_multimodal_ai_and_data_fusion.ipynb#scrollTo=stop-1-1-prompt) · [Topic 1 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-08/lecture.html#topic-1)

#### Prompt 1.1: Early and late fusion of three modalities

```text
Write an application that runs in a single code cell of Python.
1. Download the presentations of hospital A of the chest pain unit from
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/chest-pain/presentations_A.csv
(do not download it again if the file is already there) and read it. The column set gives the sets
training,
validation and test, and the column mace30 gives MACE within 30 days (1 or 0).
2. Make tables of numbers for three modalities. Clinical table: age, male (1 for men), smoker,
diabetes,
hypertension, hyperlipidaemia, obesity, family_history, known_cad, heart_rate, sbp and egfr.
Troponin: divide
troponin_0h and troponin_1h by troponin_url to get multiples; the log of the multiple at arrival,
the log of the
multiple after one hour (the multiple at arrival when it is missing), the change in one hour (0 when
missing)
and whether the second value exists (1 or 0). Echocardiogram: echo_done, lvef (60 when missing) and
rwma
(0 when missing).
3. For each modality fit a logistic regression that standardises the columns (max_iter=5000); choose
C among
0.01, 0.1, 1 and 10 by the largest validation AUC.
4. Early fusion: put the columns of the three tables side by side and fit a logistic regression in
the same
way. Late fusion: take the mean of the logits (ln(p/(1−p))) of the probabilities of the three models
and turn
it back into a probability.
5. Print the test AUC of the five models; keep the one of early fusion as auc_early and the one of
late fusion
as auc_late.
```

**Expected result.** The test AUCs of early fusion and late fusion of the three modalities lie between 0.85 and 0.95 (auc_early and auc_late; 0.900 and 0.904 in the code of the course).

### Application 1.2: Five kinds of data, five models: Tables, numbers, text and the ECG signal

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-08/NB08_multimodal_ai_and_data_fusion.ipynb#scrollTo=stop-1-2-prompt) · [Topic 2 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-08/lecture.html#topic-2)

#### Prompt 1.2: The triage note and the ECG signal

```text
Write an application that runs in a single code cell of Python.
1. Download presentations_A.csv and ecg_beats_A.npz from
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/chest-pain/
(do not download a file again if it is already there). In the CSV, the column set gives the sets
training,
validation and test, the column mace30 MACE within 30 days and the column note_en the English triage
note.
The array beats of the NPZ file (presentation × 12 leads × 100 samples, microvolts) holds the median
beats of
the ECG at arrival, in the same order of rows as the CSV.
2. Triage note: Let TfidfVectorizer(ngram_range=(1, 2), min_df=3, sublinear_tf=True) and
TruncatedSVD(n_components=20, random_state=2026) learn from the training notes only. Fit a logistic
regression
that standardises the 20 columns; choose C among 0.01, 0.1, 1 and 10 by the validation AUC. Keep the
test AUC
as auc_note.
3. ECG: Divide the beats by 1000 to get millivolts. Build a one-dimensional convolutional network
with
PyTorch: three blocks of 12 → 32 → 32 → 32 channels, each made of Conv1d (kernel 5, padding 2),
BatchNorm1d,
ReLU and MaxPool1d(2), the mean of the channels over time and a linear layer with one output. Build
it with
torch.manual_seed(2026); train it with Adam (learning rate 0.001), groups of 64 ECGs,
BCEWithLogitsLoss and
15 epochs; shift every group at random in time by −3 to +3 samples (torch.roll), and keep the
weights of the
epoch with the best validation AUC. Keep the test AUC as auc_ecg.
```

**Expected result.** The test AUC of the triage note lies between 0.70 and 0.85 (auc_note; 0.775 in the code of the course), and that of the ECG network between 0.65 and 0.85 (auc_ecg; 0.740).

### Application 1.3: Attention-based fusion: Modalities as tokens

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-08/NB08_multimodal_ai_and_data_fusion.ipynb#scrollTo=stop-1-3-prompt) · [Topic 3 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-08/lecture.html#topic-3)

#### Prompt 1.3: Modalities as tokens

```text
Write an application that runs in a single code cell of Python.
1. Download and read presentations_A.csv as in prompt 1.1 and make the same three tables of numbers
for the
clinical table, troponin and the echocardiogram. Standardise every table with a StandardScaler
learned on the
training set. Make a mask of patient × 3 values of True and False that masks the echocardiogram
token in the
patients whose echo_done is 0.
2. Write an attention-based fusion network with PyTorch: Turn every modality into a token of 32
numbers with
its own linear layer and add a learned vector that tells the kind of the modality; put a learned
class token
at the start. Pass the tokens through two transformer blocks with 4 heads, layer normalisation and
residual
connections; in the attention scores, set the tokens that are False in the mask to minus infinity
before the
softmax, and keep the attention weights. Send the class token to a layer with one output.
3. Build the network with torch.manual_seed(2026); train it with Adam (learning rate 0.001,
weight_decay 1e-4),
groups of 64 patients, BCEWithLogitsLoss and 40 epochs; during training hide every present modality
with a
probability of 0.15, and keep the weights of the epoch with the best validation AUC. Keep the test
AUC as
auc_attention.
4. In the test patients, take the weights of the class token over the three modality tokens from the
attention
of the last block, averaged over the heads, scale them to add up to 1 for every patient, and keep
the mean share
of every modality in a dictionary named attention_share.
```

**Expected result.** The test AUC of attention-based fusion lies between 0.85 and 0.95 (auc_attention; 0.901 in the code of the course). The shares of the modalities in the attention are in a dictionary that sums to 1 (attention_share; clinical table 0.51, troponin 0.30, echocardiogram 0.19).

## Stop 2: Missing modalities and the risk of heart failure

### Application 2.1: Missing modalities: The second troponin and the bedside echocardiogram

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-08/NB08_multimodal_ai_and_data_fusion.ipynb#scrollTo=stop-2-1-prompt) · [Topic 4 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-08/lecture.html#topic-4)

#### Prompt 2.1: When a modality is missing at test time

```text
Write an application that runs in a single code cell of Python.
1. Download and read presentations_A.csv as in prompt 1.1, make the same three tables of numbers for
the
clinical table, troponin and the echocardiogram, put them side by side and fit an early fusion
logistic
regression as in prompt 1.1 (choose C by the validation AUC).
2. Evaluate the model on the test set and put its test AUC into a dictionary named hidden_auc under
the key
"none".
3. For each modality, in a copy of the test table, put the means of the training set into all
columns of that
modality; compute the test AUC without retraining the model and put it into hidden_auc under the
name of the
modality. Print the dictionary with three decimals.
```

**Expected result.** The test AUC of early fusion drops when a modality is hidden (hidden_auc; in the code of the course 0.900 with nothing hidden, 0.888 without the clinical table, 0.817 without troponin and 0.893 without the echocardiogram).

### Application 2.2: Mini project: Heart failure risk from the ECG signal, the echocardiogram and the laboratory

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-08/NB08_multimodal_ai_and_data_fusion.ipynb#scrollTo=stop-2-2-prompt) · [Topic 5 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-08/lecture.html#topic-5)

#### Prompt 2.2: Three modalities for the risk of heart failure

```text
Write an application that runs in a single code cell of Python.
1. Download registry_2000.csv, followup.csv and ecg_beats_2000.npz from
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/
(do not download a file again if it is already there). Join the two tables on patient_id. The array
beats of
the NPZ file (patient × 12 × 100, microvolts) is in the same order as the table; divide it by 1000
to get
millivolts.
2. Outcome: 1 for the patients whose event is 1 and whose followup_months is at most 36, 0 for the
other
patients whose followup_months is at least 36; remove the patients followed for less than 36 months
without an
event from the table and the array. Patients whose number (1 in VC-0001) is at most 1,000 form the
training set,
those up to 1,400 the validation set and the others the test set.
3. Fit a logistic regression that standardises its columns for the echocardiogram (lvef, lvedd_mm,
lavi,
e_e_prime, tapse_mm, lv_mass_index) and one for the laboratory (the log of ntprobnp, egfr, the log
of troponin);
choose C among 0.01, 0.1, 1 and 10 by the validation AUC.
4. For the ECG, train the one-dimensional convolutional network of prompt 2.1 on the median beats
for 30 epochs.
5. Early fusion: add the logit of the probability of the ECG network to the columns of the
echocardiogram and
the laboratory and fit a logistic regression. Late fusion: the mean of the logits of the three
models.
Stacking: a logistic regression on the three logits, fitted on the validation set.
6. Keep the test AUC of the six models in a dictionary named auc_hf and print it.
```

**Expected result.** The test AUCs of the six models lie between 0.55 and 0.95 (auc_hf; in the code of the course echocardiogram 0.828, laboratory 0.848, ECG network 0.636, early fusion 0.854, late fusion 0.856, stacking 0.855).

## Stop 3: Fusion in chest pain: The HEART score, biomarkers and calibration

### Application 3.1: The HEART score and the early warning model at arrival

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-08/NB08_multimodal_ai_and_data_fusion.ipynb#scrollTo=stop-3-1-prompt) · [Topic 7 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-08/lecture.html#topic-7)

#### Prompt 3.1: The HEART score and the model at arrival

```text
Write an application that runs in a single code cell of Python.
1. Download and read presentations_A.csv as in prompt 1.1.
2. Compute the five items of the HEART score. History: hx_pressure, hx_radiation, hx_exertion,
hx_sweating and
hx_nausea are typical, hx_sharp, hx_pleuritic, hx_positional and hx_palpation atypical features; 2
with at least
three typical and no atypical features, 0 with at most one typical and at least one atypical
feature, 1
otherwise. ECG: 2 if ecg_reading is "ST elevation" or "ST depression", 1 if it is "LBBB", "LVH with
repolarisation changes" or "T-wave inversion", 0 otherwise. Age: 2 for 65 and older, 1 for 45 to 64,
0
otherwise. Risk: 2 if known_cad is 1 or at least three of smoker, diabetes, hypertension,
hyperlipidaemia,
obesity and family_history are 1, 1 if at least one is 1, 0 otherwise. Troponin: 2 if troponin_0h /
troponin_url is above 3, 1 if above 1, 0 otherwise. Check that the sum equals the column heart.
3. Print the number of presentations and the share of MACE of the groups HEART 0-3, 4-6 and 7-10 in
the test
set; keep the test AUC of HEART as auc_heart.
4. The early warning model at arrival: add the nine columns that start with hx_, 1/0 columns for the
five
readings of ecg_reading other than "normal" and log(troponin_0h / troponin_url) to the clinical
table of prompt
1.1; fit a logistic regression as in prompt 1.1. Keep the test AUC as auc_arrival.
```

**Expected result.** The test AUC of the HEART score is 0.903 (auc_heart), and that of the model at arrival lies between 0.85 and 0.95 (auc_arrival; 0.913 in the code of the course).

### Application 3.2: Biomarker, clinical table and imaging: Fusion against the HEART score

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-08/NB08_multimodal_ai_and_data_fusion.ipynb#scrollTo=stop-3-2-prompt) · [Topic 8 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-08/lecture.html#topic-8)

#### Prompt 3.2: Fusion against the HEART score and troponin

```text
Write an application that runs in a single code cell of Python.
1. Download and read presentations_A.csv as in prompt 1.1 and make the same three tables of numbers
for the
clinical table, troponin and the echocardiogram.
2. Fit early fusion of the three tables and a model of troponin alone as in prompt 1.1.
3. Make 2,000 bootstrap samples of the test presentations drawn with replacement
(np.random.default_rng(2026);
skip samples without events or with events only). In every sample compute the AUC of fusion minus
the AUC of the
HEART score (the column heart) and the AUC of fusion minus the AUC of troponin.
4. For each comparison keep the mean of the differences and their 2.5 and 97.5 percentiles in a
dictionary named
diffs under the keys "HEART" and "troponin", and print it.
```

**Expected result.** The differences of fusion to the HEART score and to troponin are in a dictionary with their means and 95 percent intervals (diffs; in the code of the course −0.002, from −0.026 to 0.020, against HEART and +0.018, from 0.002 to 0.035, against troponin).

### Application 3.3: Calibration, intervals and another hospital

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-08/NB08_multimodal_ai_and_data_fusion.ipynb#scrollTo=stop-3-3-prompt) · [Topic 9 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-08/lecture.html#topic-9)

#### Prompt 3.3: Calibration and an update for hospital B

```text
Write an application that runs in a single code cell of Python.
1. Download and read presentations_A.csv and presentations_B.csv as in prompt 1.1. Fit early fusion
of three
modalities (clinical table, troponin, echocardiogram) at A as in prompt 1.1; make the tables of B
with the same
functions and apply the model to B without retraining it.
2. Write a function that measures calibration: The calibration intercept is the shift that, added to
the logits
with the slope fixed at 1, makes the mean risk equal to the observed share (find it with Newton's
method); the
calibration slope is the coefficient of a logistic regression of the outcome on the logits. Print
the mean risk,
the observed share, the intercept, the slope and the Brier score in the test set of A and at B.
3. Compute the calibration intercept in the first 300 patients of B and keep it as shift_B. Add this
shift to the
logits of all patients of B to get new risks.
4. In the next 700 patients of B, print the mean risk, the observed share, the intercept, the slope,
the Brier
score and the AUC before and after the update.
```

**Expected result.** The first 300 patients of hospital B shift the logits by an amount between 0.2 and 0.9 (shift_B; 0.222 in the code of the course).

## Weekly project: Real-time MACE prediction: A triage scenario simulation

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-08/NB08_multimodal_ai_and_data_fusion.ipynb#scrollTo=project)

```text
Write an application that runs in a single code cell of Python.
1. Download the presentations of hospitals A and B of the chest pain unit and the median beats of
their ECGs as in prompts 1.1 and 2.1. Fit the five single-modality models of prompts 1.1 and 2.1 for
the clinical table, troponin (both values), the echocardiogram, the ECG network and the triage note
on the training set of A.
2. The model at arrival: a logistic regression, fitted on the validation set, on the logits of the
probabilities of the clinical table, of a troponin model with log(troponin_0h / troponin_url) only,
of the ECG network and of the triage note (stacking). The model after one hour: stacking in the same
way on the logits of the five single-modality models. Print the test AUC of the two models with
intervals from 2,000 bootstrap samples.
3. Choose three thresholds on the validation set: for the model at arrival, the largest threshold
that keeps at least 99 percent of the events above it (t0); for the model after one hour, the
threshold that sends home as many validation patients as have a HEART score of 0 to 3 (t1); a risk
of 20 percent for admission.
4. Decide the test presentations of A in the order of arrival: home at arrival if the risk at
arrival is at most t0; otherwise home after one hour if the risk after one hour is at most t1,
admission if it is at least 20 percent, and observation otherwise. For every decision print the
number of presentations, the number of MACE and the share of MACE with its 95 percent Wilson
interval; compare the total sent home with HEART 0-3. Keep the numbers (MACE, presentations) of
those sent home as home_mace.
5. Draw the net benefit curves of the model after one hour, of the rule "admit HEART 4 and above"
and of admitting everyone for threshold probabilities from 1 to 30 percent.
6. At B, compute the calibration intercept of the two models in the first 300 patients, add it to
the logits and decide the next 700 patients with the same thresholds. Print the risk at arrival and
after one hour and the decision for patient CP-3304; keep the decision as case_decision.
```

**Expected result.** The share of MACE among the presentations sent home is below 5 percent (home_mace; 7 MACE among 380 presentations in the code of the course), and the decision for patient CP-3304 is kept as case_decision (admission in the code of the course).

## Fix prompt

If the code of a prompt stops with an error, or if the check cell prints *not yet*, send the text below to the AI tool. Replace the square brackets with the whole error message, or with the text of the check cell.

```text
The code you wrote did not give the expected result: [error message or text of the check cell].
Explain the cause of the problem in two sentences and write the whole code again, corrected.
```

---

*Prof. Dr. Utku Kose · Süleyman Demirel University · [utkukose.com](https://www.utkukose.com) · Content CC BY 4.0, code MIT.*
