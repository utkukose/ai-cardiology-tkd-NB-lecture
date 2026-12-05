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
Write an application in Python that runs in a single code cell.
1. Download the table of the presentations to the chest pain unit of hospital A from this address;
do not download it again if the file is there:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/chest-pain/presentations_A.csv
Each row of the table is a presentation; the column set gives the set (training, validation or
test), and the column mace30 tells whether MACE occurred within 30 days (1 or 0).
2. Make tables of numbers for three modalities. Clinical table: age, a sex column that is 1 for men
(M in the column sex) and 0 for women, smoker, diabetes, hypertension, hyperlipidaemia, obesity,
family_history, known_cad, heart_rate, sbp and egfr. Troponin: divide troponin_0h and troponin_1h by
troponin_url to turn them into multiples of the upper reference limit, and make four columns: the
natural logarithm of the multiple at arrival, the natural logarithm of the multiple after one hour
(the multiple at arrival when the value after one hour is missing), the multiple after one hour
minus the multiple at arrival (0 when missing) and whether the value after one hour was measured (1
or 0). Echocardiogram: echo_done, lvef (60 when missing) and rwma (0 when missing).
3. Fit a logistic regression for each modality. Standardise the columns with the mean and standard
deviation of the training set, and for the regularisation choose C among 0.01, 0.1, 1 and 10 so that
the AUC on the validation set is largest.
4. Early fusion: put the columns of the three tables side by side and fit a logistic regression in
the same way. Late fusion: turn the probabilities of the three models into logits (ln(p / (1 − p))),
average the logits and turn the mean back into a probability.
5. Print the test AUC of the five models (the three modalities, early fusion and late fusion). Store
the test AUC of early fusion as auc_early and that of late fusion as auc_late.
```

**Expected result.** The test AUCs of early fusion and late fusion of the three modalities lie between 0.85 and 0.95 (auc_early and auc_late; 0.900 and 0.904 in the code of the course).

### Application 1.2: Five kinds of data, five models: Tables, numbers, text and the ECG signal

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-08/NB08_multimodal_ai_and_data_fusion.ipynb#scrollTo=stop-1-2-prompt) · [Topic 2 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-08/lecture.html#topic-2)

#### Prompt 1.2: The triage note and the ECG signal

```text
Write an application in Python that runs in a single code cell. Use PyTorch for deep learning.
1. Download the table of the presentations to the chest pain unit of hospital A and the median beats
of the ECGs recorded at arrival; do not download the files again if they are there. The table and
the ECGs are at these addresses:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/chest-pain/presentations_A.csv
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/chest-pain/ecg_beats_A.npz
Each row of the table is a presentation; the column set gives the set (training, validation or
test), the column mace30 tells whether MACE occurred within 30 days (1 or 0), and the column note_en
holds the triage note in English. The array beats in the ECG file has the shape presentation × 12
leads × 100 samples, in microvolts; its rows are in the same order as the presentations in the
table.
2. Triage note: turn the notes into numbers with TF-IDF; use single words and pairs of consecutive
words, drop the terms found in fewer than 3 notes, and use 1 + ln(term frequency) instead of the
term frequency. Reduce the TF-IDF table to 20 numbers with the singular value decomposition (SVD).
Learn the TF-IDF and the decomposition only from the notes of the training set. Fit a logistic
regression on these 20 numbers. Standardise the columns with the mean and standard deviation of the
training set, and for the regularisation choose C among 0.01, 0.1, 1 and 10 so that the AUC on the
validation set is largest. Store the test AUC as auc_note.
3. ECG: divide the beats by 1000 to turn them into millivolts. Build a one-dimensional convolutional
network: each of the 12 leads is one channel; three blocks with 32 channels each, every block with a
one-dimensional convolution with a kernel of 5 that keeps the length, batch normalisation, ReLU and
max pooling by 2; then the mean of each channel over time and a linear layer with one output. Train
the network with the Adam method (learning rate 0.001), in batches of 64 ECGs that are shuffled in
every epoch, with the binary cross entropy for 15 epochs. Shift the ECGs of every batch in time,
circularly, by a number of samples chosen at random between −3 and +3. After every epoch compute the
validation AUC, and use the weights of the epoch with the highest value. Store the test AUC as
auc_ecg. Use the number 2026 wherever randomness is needed.
```

**Expected result.** The test AUC of the triage note lies between 0.70 and 0.85 (auc_note; 0.775 in the code of the course), and that of the ECG network between 0.65 and 0.85 (auc_ecg; 0.740).

### Application 1.3: Attention-based fusion: Modalities as tokens

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-08/NB08_multimodal_ai_and_data_fusion.ipynb#scrollTo=stop-1-3-prompt) · [Topic 3 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-08/lecture.html#topic-3)

#### Prompt 1.3: Modalities as tokens

```text
Write an application in Python that runs in a single code cell. Use PyTorch for deep learning.
1. Download the table of the presentations to the chest pain unit of hospital A from this address;
do not download it again if the file is there:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/chest-pain/presentations_A.csv
Each row of the table is a presentation; the column set gives the set (training, validation or
test), and the column mace30 tells whether MACE occurred within 30 days (1 or 0).
2. Make tables of numbers for three modalities. Clinical table: age, a sex column that is 1 for men
(M in the column sex) and 0 for women, smoker, diabetes, hypertension, hyperlipidaemia, obesity,
family_history, known_cad, heart_rate, sbp and egfr. Troponin: divide troponin_0h and troponin_1h by
troponin_url to turn them into multiples of the upper reference limit, and make four columns: the
natural logarithm of the multiple at arrival, the natural logarithm of the multiple after one hour
(the multiple at arrival when the value after one hour is missing), the multiple after one hour
minus the multiple at arrival (0 when missing) and whether the value after one hour was measured (1
or 0). Echocardiogram: echo_done, lvef (60 when missing) and rwma (0 when missing). Standardise each
table with the mean and standard deviation of the training set. In the presentations without an
echocardiogram (echo_done is 0), the echocardiogram token is masked.
3. Build an attention-based fusion network: the numbers of each modality are turned into a token of
32 numbers by a linear layer of their own, and a learned vector that shows the type of the modality
is added to each token. A learned class token is put in front of the tokens. The tokens pass through
two Transformer blocks; each block has first layer normalisation and self-attention with 4 heads,
then layer normalisation and a two-layer network (32 → 64 → 32, with GELU between); both are added
to their input through residual connections. In the self-attention, the scores of masked tokens are
set to minus infinity before the softmax, and the attention weights are kept. After a last layer
normalisation, the class token goes to a linear layer with one output.
4. Train the network with the Adam method (learning rate 0.001, weight decay 0.0001), in batches of
64 presentations that are shuffled in every epoch, with the binary cross entropy for 40 epochs.
During training, mask each available modality with a probability of 0.15 in every batch; when all
modalities of a presentation are masked, leave the token of the clinical table open. After every
epoch compute the validation AUC, and use the weights of the epoch with the highest value. Store the
test AUC as auc_attention. Use the number 2026 wherever randomness is needed.
5. In the test presentations, take from the attention weights of the last block the weights that go
from the class token to the three modality tokens, average them over the heads, and scale the three
weights of each presentation so that they sum to 1. Store the mean share of each modality in a
dictionary named attention_share with the keys "clinical table", "troponin" and "echocardiogram".
```

**Expected result.** The test AUC of attention-based fusion lies between 0.85 and 0.95 (auc_attention; 0.901 in the code of the course). The shares of the modalities in the attention are in a dictionary that sums to 1 (attention_share; clinical table 0.51, troponin 0.30, echocardiogram 0.19).

## Stop 2: Missing modalities and the risk of heart failure

### Application 2.1: Missing modalities: The second troponin and the bedside echocardiogram

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-08/NB08_multimodal_ai_and_data_fusion.ipynb#scrollTo=stop-2-1-prompt) · [Topic 4 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-08/lecture.html#topic-4)

#### Prompt 2.1: When a modality is missing at test time

```text
Write an application in Python that runs in a single code cell.
1. Download the table of the presentations to the chest pain unit of hospital A from this address;
do not download it again if the file is there:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/chest-pain/presentations_A.csv
Each row of the table is a presentation; the column set gives the set (training, validation or
test), and the column mace30 tells whether MACE occurred within 30 days (1 or 0).
2. Make tables of numbers for three modalities. Clinical table: age, a sex column that is 1 for men
(M in the column sex) and 0 for women, smoker, diabetes, hypertension, hyperlipidaemia, obesity,
family_history, known_cad, heart_rate, sbp and egfr. Troponin: divide troponin_0h and troponin_1h by
troponin_url to turn them into multiples of the upper reference limit, and make four columns: the
natural logarithm of the multiple at arrival, the natural logarithm of the multiple after one hour
(the multiple at arrival when the value after one hour is missing), the multiple after one hour
minus the multiple at arrival (0 when missing) and whether the value after one hour was measured (1
or 0). Echocardiogram: echo_done, lvef (60 when missing) and rwma (0 when missing).
3. Early fusion: put the columns of the three tables side by side and fit a logistic regression.
Standardise the columns with the mean and standard deviation of the training set, and for the
regularisation choose C among 0.01, 0.1, 1 and 10 so that the AUC on the validation set is largest.
4. Evaluate the model on the test set and put its test AUC into a dictionary named hidden_auc under
the key "none".
5. For the clinical table, troponin and the echocardiogram in turn, in a copy of the test table,
write into every column of that modality the mean of the column in the training set. Compute the
test AUC without retraining the model and put it into hidden_auc under the keys "clinical table",
"troponin" and "echocardiogram". Print the dictionary with three decimals.
```

**Expected result.** The test AUC of early fusion drops when a modality is hidden (hidden_auc; in the code of the course 0.900 with nothing hidden, 0.888 without the clinical table, 0.817 without troponin and 0.893 without the echocardiogram).

### Application 2.2: Mini project: Heart failure risk from the ECG signal, the echocardiogram and the laboratory

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-08/NB08_multimodal_ai_and_data_fusion.ipynb#scrollTo=stop-2-2-prompt) · [Topic 5 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-08/lecture.html#topic-5)

#### Prompt 2.2: Three modalities for the risk of heart failure

```text
Write an application in Python that runs in a single code cell. Use PyTorch for deep learning.
1. Download the table of the 2,000 patients in the registry of the virtual clinic, the follow-up
table and the median beats of the ECGs; do not download the files again if they are there. The files
are at these addresses:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/registry_2000.csv
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/followup.csv
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/ecg_beats_2000.npz
Join the two tables on the column patient_id. The array beats in the ECG file has the shape patient
× 12 leads × 100 samples, in microvolts; its rows are in the same order as the patients in the
registry table. Divide the beats by 1000 to turn them into millivolts.
2. Outcome: 1 for the patients whose event is 1 and whose followup_months is at most 36, 0 for the
other patients whose followup_months is at least 36. Remove from the table and from the ECG array
the patients followed for less than 36 months without an event. The patients whose number in the
column patient_id (for example 1 for VC-0001) is up to 1,000 form the training set, those from 1,001
to 1,400 the validation set, and the others the test set.
3. Fit a logistic regression for the echocardiogram (lvef, lvedd_mm, lavi, e_e_prime, tapse_mm and
lv_mass_index) and one for the laboratory (the natural logarithm of ntprobnp, egfr and the natural
logarithm of troponin). Standardise the columns with the mean and standard deviation of the training
set, and for the regularisation choose C among 0.01, 0.1, 1 and 10 so that the AUC on the validation
set is largest.
4. ECG: Build a one-dimensional convolutional network: each of the 12 leads is one channel; three
blocks with 32 channels each, every block with a one-dimensional convolution with a kernel of 5 that
keeps the length, batch normalisation, ReLU and max pooling by 2; then the mean of each channel over
time and a linear layer with one output. Train the network with the Adam method (learning rate
0.001), in batches of 64 ECGs that are shuffled in every epoch, with the binary cross entropy for 30
epochs. Shift the ECGs of every batch in time, circularly, by a number of samples chosen at random
between −3 and +3. After every epoch compute the validation AUC, and use the weights of the epoch
with the highest value.
5. Early fusion: add to the columns of the echocardiogram and the laboratory the logit (ln(p / (1 −
p))) of the probability of the ECG network, and fit a logistic regression in the same way. Late
fusion: average the logits of the probabilities of the three models and turn the mean back into a
probability. Stacking: on the validation set, fit a logistic regression on the logits of the three
models. Use the number 2026 wherever randomness is needed.
6. Store the test AUC of the six models in a dictionary named auc_hf with the keys "echocardiogram",
"laboratory", "ECG network", "early fusion", "late fusion" and "stacking", and print it.
```

**Expected result.** The test AUCs of the six models lie between 0.55 and 0.95 (auc_hf; in the code of the course echocardiogram 0.828, laboratory 0.848, ECG network 0.636, early fusion 0.854, late fusion 0.856, stacking 0.855).

## Stop 3: Fusion in chest pain: The HEART score, biomarkers and calibration

### Application 3.1: The HEART score and the early warning model at arrival

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-08/NB08_multimodal_ai_and_data_fusion.ipynb#scrollTo=stop-3-1-prompt) · [Topic 7 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-08/lecture.html#topic-7)

#### Prompt 3.1: The HEART score and the model at arrival

```text
Write an application in Python that runs in a single code cell.
1. Download the table of the presentations to the chest pain unit of hospital A from this address;
do not download it again if the file is there:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/chest-pain/presentations_A.csv
Each row of the table is a presentation; the column set gives the set (training, validation or
test), the column mace30 tells whether MACE occurred within 30 days (1 or 0), and the column heart
holds the recorded HEART score.
2. Compute the five items of the HEART score. History: hx_pressure, hx_radiation, hx_exertion,
hx_sweating and hx_nausea are typical, hx_sharp, hx_pleuritic, hx_positional and hx_palpation
atypical features (1 present, 0 absent); 2 when there are at least three typical and no atypical
features, 0 when there is at most one typical and at least one atypical feature, 1 otherwise. ECG: 2
when ecg_reading is "ST elevation" or "ST depression"; 1 when it is "LBBB", "LVH with repolarisation
changes" or "T-wave inversion"; 0 otherwise. Age: 2 for 65 and over, 1 for 45-64, 0 otherwise. Risk
factors: 2 when known_cad is 1 or when at least three of the columns smoker, diabetes, hypertension,
hyperlipidaemia, obesity and family_history are 1; 1 when at least one of these columns is 1; 0
otherwise. Troponin: 2 when the ratio troponin_0h / troponin_url is above 3, 1 when it is above 1, 0
otherwise. Check that the sum of the five items equals the value in the column heart.
3. In the test set, print the number of presentations and the MACE rate in the groups with a HEART
score of 0-3, 4-6 and 7-10. Store the test AUC of the HEART score as auc_heart.
4. Early warning model at arrival: fit a logistic regression with these columns: age, a sex column
that is 1 for men (M in the column sex) and 0 for women, smoker, diabetes, hypertension,
hyperlipidaemia, obesity, family_history, known_cad, heart_rate, sbp, egfr, the nine columns whose
names start with hx_, for each of the five readings of ecg_reading other than normal a column that
is 1 when that reading is present and 0 otherwise, and ln(troponin_0h / troponin_url). Standardise
the columns with the mean and standard deviation of the training set, and for the regularisation
choose C among 0.01, 0.1, 1 and 10 so that the AUC on the validation set is largest. Store the test
AUC as auc_arrival.
```

**Expected result.** The test AUC of the HEART score is 0.903 (auc_heart), and that of the model at arrival lies between 0.85 and 0.95 (auc_arrival; 0.913 in the code of the course).

### Application 3.2: Biomarker, clinical table and imaging: Fusion against the HEART score

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-08/NB08_multimodal_ai_and_data_fusion.ipynb#scrollTo=stop-3-2-prompt) · [Topic 8 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-08/lecture.html#topic-8)

#### Prompt 3.2: Fusion against the HEART score and troponin

```text
Write an application in Python that runs in a single code cell.
1. Download the table of the presentations to the chest pain unit of hospital A from this address;
do not download it again if the file is there:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/chest-pain/presentations_A.csv
Each row of the table is a presentation; the column set gives the set (training, validation or
test), the column mace30 tells whether MACE occurred within 30 days (1 or 0), and the column heart
holds the recorded HEART score.
2. Make tables of numbers for three modalities. Clinical table: age, a sex column that is 1 for men
(M in the column sex) and 0 for women, smoker, diabetes, hypertension, hyperlipidaemia, obesity,
family_history, known_cad, heart_rate, sbp and egfr. Troponin: divide troponin_0h and troponin_1h by
troponin_url to turn them into multiples of the upper reference limit, and make four columns: the
natural logarithm of the multiple at arrival, the natural logarithm of the multiple after one hour
(the multiple at arrival when the value after one hour is missing), the multiple after one hour
minus the multiple at arrival (0 when missing) and whether the value after one hour was measured (1
or 0). Echocardiogram: echo_done, lvef (60 when missing) and rwma (0 when missing).
3. Fit two logistic regressions: early fusion, which puts the columns of the three tables side by
side, and a troponin model with only the columns of the troponin table. For both, standardise the
columns with the mean and standard deviation of the training set, and for the regularisation choose
C among 0.01, 0.1, 1 and 10 so that the AUC on the validation set is largest.
4. Draw 2,000 bootstrap samples from the test presentations with replacement; skip the samples
without any event or with events only. In each sample compute two differences: the AUC of early
fusion minus the AUC of the HEART score in the column heart, and the AUC of early fusion minus the
AUC of the troponin model. Use the number 2026 wherever randomness is needed.
5. For each comparison, store the mean, the 2.5th percentile and the 97.5th percentile of the
differences, in this order, in a dictionary named diffs with the keys "HEART" and "troponin", and
print it.
```

**Expected result.** The differences of fusion to the HEART score and to troponin are in a dictionary with their means and 95 percent intervals (diffs; in the code of the course −0.002, from −0.026 to 0.020, against HEART and +0.018, from 0.002 to 0.035, against troponin).

### Application 3.3: Calibration, intervals and another hospital

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-08/NB08_multimodal_ai_and_data_fusion.ipynb#scrollTo=stop-3-3-prompt) · [Topic 9 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-08/lecture.html#topic-9)

#### Prompt 3.3: Calibration and an update for hospital B

```text
Write an application in Python that runs in a single code cell.
1. Download the tables of the presentations to the chest pain units of hospitals A and B; do not
download the files again if they are there. The tables are at these addresses:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/chest-pain/presentations_A.csv
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/chest-pain/presentations_B.csv
Each row is a presentation; the column mace30 tells whether MACE occurred within 30 days (1 or 0).
In the table of hospital A, the column set gives the set (training, validation or test); all
presentations of hospital B are for external validation.
2. Make tables of numbers for three modalities. Clinical table: age, a sex column that is 1 for men
(M in the column sex) and 0 for women, smoker, diabetes, hypertension, hyperlipidaemia, obesity,
family_history, known_cad, heart_rate, sbp and egfr. Troponin: divide troponin_0h and troponin_1h by
troponin_url to turn them into multiples of the upper reference limit, and make four columns: the
natural logarithm of the multiple at arrival, the natural logarithm of the multiple after one hour
(the multiple at arrival when the value after one hour is missing), the multiple after one hour
minus the multiple at arrival (0 when missing) and whether the value after one hour was measured (1
or 0). Echocardiogram: echo_done, lvef (60 when missing) and rwma (0 when missing). Make the tables
for both hospitals with the same rules.
3. Fit early fusion with the presentations of hospital A: put the columns of the three tables side
by side and fit a logistic regression. Standardise the columns with the mean and standard deviation
of the training set, and for the regularisation choose C among 0.01, 0.1, 1 and 10 so that the AUC
on the validation set is largest. Apply the model to the presentations of hospital B without
retraining it.
4. Measure calibration with two numbers. The calibration intercept is the shift that, added to the
logits of the probabilities, makes the mean risk equal to the observed event rate; find it with
Newton's method. The calibration slope is the coefficient obtained when the observed outcome is
modelled by a logistic regression without regularisation whose only variable is the logit. In the
test set of hospital A and in all presentations of hospital B, print the mean risk, the observed
event rate, the calibration intercept, the calibration slope and the Brier score.
5. Compute the calibration intercept in the first 300 presentations of hospital B (in the order of
the table) and store it as shift_B. Add this shift to the logits computed for all presentations of
hospital B to obtain new risks.
6. In the next 700 presentations of hospital B, print the mean risk, the observed event rate, the
calibration intercept, the calibration slope, the Brier score and the AUC before and after the
update.
```

**Expected result.** The first 300 patients of hospital B shift the logits by an amount between 0.2 and 0.9 (shift_B; 0.222 in the code of the course).

## Weekly project: Real-time MACE prediction: A triage scenario simulation

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-08/NB08_multimodal_ai_and_data_fusion.ipynb#scrollTo=project)

```text
Write an application in Python that runs in a single code cell. Use PyTorch for deep learning.
1. Download the tables of the presentations to the chest pain units of hospitals A and B and the
median beats of the ECGs recorded at arrival; do not download the files again if they are there. The
files are at these addresses:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/chest-pain/presentations_A.csv
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/chest-pain/presentations_B.csv
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/chest-pain/ecg_beats_A.npz
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/chest-pain/ecg_beats_B.npz
Each row is a presentation; the column patient_id holds the number of the presentation (for example
CP-3304), the column mace30 tells whether MACE occurred within 30 days (1 or 0), the column heart
holds the HEART score and the column note_en the triage note in English. In the table of hospital A,
the column set gives the set (training, validation or test); all presentations of hospital B are for
external validation. The arrays beats in the ECG files have the shape presentation × 12 leads × 100
samples, in microvolts; their rows are in the same order as the presentations in the tables. Divide
the beats by 1000 to turn them into millivolts. Make all tables for both hospitals with the same
rules, and fit all models with the training set of hospital A.
2. Fit five single-modality models. Clinical table: age, a sex column that is 1 for men (M in the
column sex) and 0 for women, smoker, diabetes, hypertension, hyperlipidaemia, obesity,
family_history, known_cad, heart_rate, sbp and egfr. Troponin: divide troponin_0h and troponin_1h by
troponin_url to turn them into multiples of the upper reference limit, and make four columns: the
natural logarithm of the multiple at arrival, the natural logarithm of the multiple after one hour
(the multiple at arrival when the value after one hour is missing), the multiple after one hour
minus the multiple at arrival (0 when missing) and whether the value after one hour was measured (1
or 0). Echocardiogram: echo_done, lvef (60 when missing) and rwma (0 when missing). Fit a logistic
regression for each of these three tables. Standardise the columns with the mean and standard
deviation of the training set, and for the regularisation choose C among 0.01, 0.1, 1 and 10 so that
the AUC on the validation set is largest. Triage note: turn the notes into numbers with TF-IDF; use
single words and pairs of consecutive words, drop the terms found in fewer than 3 notes, and use 1 +
ln(term frequency) instead of the term frequency. Reduce the TF-IDF table to 20 numbers with the
singular value decomposition (SVD). Learn the TF-IDF and the decomposition only from the notes of
the training set. Fit a logistic regression on these 20 numbers. Standardise the columns with the
mean and standard deviation of the training set, and for the regularisation choose C among 0.01,
0.1, 1 and 10 so that the AUC on the validation set is largest. ECG: Build a one-dimensional
convolutional network: each of the 12 leads is one channel; three blocks with 32 channels each,
every block with a one-dimensional convolution with a kernel of 5 that keeps the length, batch
normalisation, ReLU and max pooling by 2; then the mean of each channel over time and a linear layer
with one output. Train the network with the Adam method (learning rate 0.001), in batches of 64 ECGs
that are shuffled in every epoch, with the binary cross entropy for 15 epochs. Shift the ECGs of
every batch in time, circularly, by a number of samples chosen at random between −3 and +3. After
every epoch compute the validation AUC, and use the weights of the epoch with the highest value. Use
the number 2026 wherever randomness is needed.
3. Model at arrival: fit one more troponin model with only the natural logarithm of the multiple at
arrival. On the validation set, fit a logistic regression (stacking) on the logits (ln(p / (1 − p)))
of the probabilities of the clinical table model, this troponin model, the ECG network and the
triage note model. Model after one hour: on the validation set, fit a logistic regression in the
same way on the logits of the five single-modality models. Print the test AUC of the two models with
95 percent intervals from 2,000 bootstrap samples drawn from the test presentations with
replacement.
4. Choose three thresholds on the validation set. t0: the largest risk at arrival for which the
number of events among the presentations with a risk at or below t0 does not exceed 1 percent of all
events of the validation set. t1: the value that, in the risks after one hour sorted from smallest
to largest, leaves as many presentations at or below it as there are presentations with a HEART
score of 0-3 in the validation set. The admission threshold is a risk of 20 percent.
5. Decide the test presentations of hospital A in the order of the table: "home at arrival" when the
risk at arrival is at or below t0; otherwise "home after one hour" when the risk after one hour is
at or below t1, "admission" when it is at or above 20 percent, and "observation" in the other cases.
For each decision, print the number of presentations, the number of MACE and the MACE rate with a 95
percent Wilson interval; compare the total sent home with the presentations with a HEART score of
0-3. Store the number of MACE and the number of presentations among those sent home, in this order,
as home_mace.
6. In the test set of hospital A, draw the net benefit curves of three options at threshold
probabilities (t) from 1 to 30 percent: the model after one hour, the rule that admits a HEART score
of 4 and above, and admitting everyone. The net benefit is the number of true positives per
presentation among the admitted presentations minus the number of false positives per presentation
multiplied by t / (1 − t).
7. Compute the calibration intercept of the two models in the first 300 presentations of hospital B;
the calibration intercept is the shift that, added to the logits, makes the mean risk equal to the
observed event rate, and it is found with Newton's method. Add the shifts to the logits of hospital
B, decide the next 700 presentations in the same way with the same thresholds, and print the
summary.
8. Print the risk at arrival, the risk after one hour and the decision for presentation CP-3304 in
the test set of hospital A; store the decision as case_decision.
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
