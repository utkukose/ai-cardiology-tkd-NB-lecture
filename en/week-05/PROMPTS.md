# Prompts of Week 5

**Artificial Intelligence with Python: A Hands-on Training Program for Cardiologists**<br>
Turkish Society of Cardiology · First version: November 2026

[Week 5](README.md) · [Türkçe](../../tr/hafta-05/PROMPTLAR.md)

This file holds every prompt of the Python notebook of Week 5: the prompts of the parts *Prompt and application* of the applications, the prompt of the weekly project and the fix prompt. Each prompt asks an AI tool for a whole application, from the download of the data to the result. On GitHub, every prompt has a copy button in its upper right corner.

The prompts contain no patient data, and no patient data may be added to them. Real patient data are processed only on the computer of the institution; they never go into a prompt, into Google Colab or into an AI tool.

1. [Working with a prompt](#working-with-a-prompt)
2. [Stop 1: Rhythm on PTB-XL: A rule, a 1D CNN and an LSTM](#stop-1-rhythm-on-ptb-xl-a-rule-a-1d-cnn-and-an-lstm)
   - [Application 1.1: The 12-lead ECGs of PTB-XL](#application-11-the-12-lead-ecgs-of-ptb-xl)
   - [Application 1.2: The RR rule and a one-dimensional convolutional network for six labels](#application-12-the-rr-rule-and-a-one-dimensional-convolutional-network-for-six-labels)
   - [Application 1.3: GRU and LSTM on the RR intervals](#application-13-gru-and-lstm-on-the-rr-intervals)
3. [Stop 2: Multi-label classification and nine rhythm classes](#stop-2-multi-label-classification-and-nine-rhythm-classes)
   - [Application 2.1: Label by label, AUC and thresholds](#application-21-label-by-label-auc-and-thresholds)
   - [Application 2.2: Mini project: The nine classes of the PhysioNet 2020 Challenge](#application-22-mini-project-the-nine-classes-of-the-physionet-2020-challenge)
4. [Stop 3: Clinical measurements and alarms: ST, QTc and Holter](#stop-3-clinical-measurements-and-alarms-st-qtc-and-holter)
   - [Application 3.1: The median beat, the J point and the STEMI alarm](#application-31-the-median-beat-the-j-point-and-the-stemi-alarm)
   - [Application 3.2: The QT interval and a risk score for QTc prolongation](#application-32-the-qt-interval-and-a-risk-score-for-qtc-prolongation)
   - [Application 3.3: A 24-hour Holter recording: Windows, AF burden and false alarms](#application-33-a-24-hour-holter-recording-windows-af-burden-and-false-alarms)
5. [Weekly project: Rhythm and STEMI alarm](#weekly-project-rhythm-and-stemi-alarm)
6. [Fix prompt](#fix-prompt)

## Working with a prompt

| Step | What to do |
|---|---|
| 1. Copy | Copy the prompt and send it to an AI tool: Gemini in Google Colab, or ChatGPT, Claude, Copilot or Gemini in another tab of the browser. |
| 2. Paste and run | Paste the code of the AI tool into the empty cell below the prompt in the Python notebook and run it. The code downloads its data itself. |
| 3. Check | Run the check cell. It prints whether the result is right. |
| 4. Fix | If the code stops with an error or the check cell prints *not yet*, send the fix prompt. If the result is still not right, open and run the *Ready code* cell. |
| 5. Explain and record | Ask the AI tool to explain the code in plain words, and write the tool, the prompt and what was checked in your AI usage log. |

## Stop 1: Rhythm on PTB-XL: A rule, a 1D CNN and an LSTM

### Application 1.1: The 12-lead ECGs of PTB-XL

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-05/NB05_time_series_and_ecg_ai.ipynb#scrollTo=stop-1-1-prompt) · [Topic 1 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-05/lecture.html#topic-1)

#### Prompt 1.1: The records of PTB-XL and the 12 leads of one record

```text
Write an application in Python that runs in a single code cell.
1. Download the table of the records of the PTB-XL data set from
https://physionet.org/files/ptb-xl/1.0.3/ptbxl_database.csv into the ptbxl folder; do not download
it again if the file is already there. Read the table with the column ecg_id as the index and keep
only the records whose strat_fold is 1, 2, 9 or 10. Add a column split that is "training" for 1 and
2, "validation" for 9 and "test" for 10. Turn the texts of the column scp_codes into dictionaries
with ast.literal_eval and write them into a column codes.
2. Print the number of records and the number of different patients (patient_id) of each split as a
table, and keep the numbers of records in a dictionary n_records whose keys are training, validation
and test.
3. Print a table of the number of records of each split in which the statements SR, AFIB, STACH,
SBRAD, SARRH and PVC occur.
4. Download the file of record 13913 at 100 Hz into the same path in the ptbxl folder; its address
is https://physionet.org/files/ptb-xl/1.0.3/ followed by the path in the column filename_lr and the
extension ".dat". The file consists of little-endian signed 16-bit integers: For each of its 1,000
samples, the values of the leads I, II, III, aVR, aVL, aVF and V1-V6 follow in this order, and the
values divided by 1000 give mV. Keep the record as a NumPy array of size 12 × 1000 named case_ecg.
5. Draw the 12 leads of case_ecg in 6 × 2 subplots with the time in seconds on the horizontal axis,
and print the age, the sex and the report of the record.
```

**Expected result.** n_records holds 4,356 records for training, 2,183 for validation and 2,198 for the test, and case_ecg has the size 12 × 1000.

### Application 1.2: The RR rule and a one-dimensional convolutional network for six labels

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-05/NB05_time_series_and_ecg_ai.ipynb#scrollTo=stop-1-2-prompt) · [Topic 2 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-05/lecture.html#topic-2)

#### Prompt 1.2: A one-dimensional convolutional network for six rhythm labels

```text
Write an application in Python that runs in a single code cell.
1. Download the table of the records of the PTB-XL data set from
https://physionet.org/files/ptb-xl/1.0.3/ptbxl_database.csv into the ptbxl folder (do not download
it again if the file is there), read it with the column ecg_id as the index and keep the records
whose strat_fold is 1, 2 or 9: 1 and 2 are the training split, 9 the validation split. Turn the
texts of the column scp_codes into dictionaries with ast.literal_eval.
2. Download the files of these records at 100 Hz into the same paths in the ptbxl folder; the
address of a file is https://physionet.org/files/ptb-xl/1.0.3/ followed by the path in the column
filename_lr and the extension ".dat". Skip the files that are already there and download with 16
threads (ThreadPoolExecutor). Each file consists of little-endian signed 16-bit integers: For each
of the 1,000 samples, the 12 leads follow one after the other, and the values divided by 1000 give
mV. Put the records into a float32 array of size records × 12 × 1000 and clip the values to the
range from −5 to 5 mV.
3. Prepare six labels for each record that are 1 when the statements SR, AFIB, STACH, SBRAD, SARRH
and PVC are in its dictionary, and otherwise 0.
4. Build a network in PyTorch: four Conv1d layers with a stride of 2 along time, each followed by
batch normalization and ReLU (32 kernels of 7 samples over the 12 channels, then 64 kernels of 5, 64
of 5 and 128 of 3 samples; the padding is half the length of the kernel, rounded down), the mean of
each of the 128 channels along time and a linear layer with six outputs. Keep the number of its
parameters as n_params.
5. Start with torch.manual_seed(2026). Train the network on the training records for 15 epochs in
batches of 64 records shuffled in every epoch: the loss BCEWithLogitsLoss, the optimization
algorithm Adam and a OneCycleLR learning rate with a highest value of 0.003. At the end of every
epoch print the mean of the AUCs of the six labels on the validation records; keep the highest mean
as best_auc and its epoch as best_epoch.
```

**Expected result.** The network has 59,622 parameters (n_params), and the best mean AUC on the validation set (best_auc) lies between 0.80 and 0.97.

### Application 1.3: GRU and LSTM on the RR intervals

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-05/NB05_time_series_and_ecg_ai.ipynb#scrollTo=stop-1-3-prompt) · [Topic 3 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-05/lecture.html#topic-3)

#### Prompt 1.3: A GRU that reads the RR intervals

```text
Write an application in Python that runs in a single code cell.
1. Download the table of the records of the PTB-XL data set from
https://physionet.org/files/ptb-xl/1.0.3/ptbxl_database.csv into the ptbxl folder (do not download
it again if the file is there), read it with the column ecg_id as the index and keep the records
whose strat_fold is 1, 2, 9 or 10: 1 and 2 are the training split, 9 the validation split and 10 the
test split. Turn the texts of the column scp_codes into dictionaries with ast.literal_eval; prepare
six labels that are 1 when the statements SR, AFIB, STACH, SBRAD, SARRH and PVC are in the
dictionary, and otherwise 0.
2. Download the files of the records at 100 Hz into the same paths in the ptbxl folder with 16
threads; the address of a file is https://physionet.org/files/ptb-xl/1.0.3/ followed by the path in
the column filename_lr and the extension ".dat". Skip the files that are already there. Each file
consists of little-endian signed 16-bit integers: For each of the 1,000 samples, the 12 leads follow
one after the other, and the values divided by 1000 give mV.
3. Find the R peaks of each record: Filter each lead with a second-order Butterworth filter of 5-15
Hz using filtfilt, take its derivative with np.gradient and multiply it by 100, square it and smooth
it with a moving average of 15 samples. Divide the result of each lead by its own 99th percentile
and add the 12 leads. With scipy.signal.find_peaks find the peaks of the sum that are higher than
0.3 times its 99th percentile and at least 25 samples apart. Compute the RR intervals in seconds.
4. Scale the first 32 RR intervals of each record with (RR - 0.8) / 0.2, pad the shorter sequences
with zeros at their ends to 32, and keep the true length of each sequence.
5. Start with torch.manual_seed(2026). Build a GRU with one input and a hidden state of 16 numbers
(batch_first=True) and a linear layer from its last state to the six labels; give it the sequences
with pack_padded_sequence. Keep the number of parameters as n_params. Train the network on the
training split for 60 epochs in shuffled batches of 64 records with BCEWithLogitsLoss and Adam with
a learning rate of 0.01; keep the weights of the epoch with the highest mean AUC on the validation
split.
6. With this network compute the AUC of each label on the test split, print them as a table and keep
the AUC of the label AFIB as auc_af.
```

**Expected result.** The GRU has 1,014 parameters (n_params), and the AUC of AF on the test set (auc_af) is at least 0.90.

## Stop 2: Multi-label classification and nine rhythm classes

### Application 2.1: Label by label, AUC and thresholds

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-05/NB05_time_series_and_ecg_ai.ipynb#scrollTo=stop-2-1-prompt) · [Topic 4 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-05/lecture.html#topic-4)

#### Prompt 2.1: Each label on the test split and the thresholds chosen on fold 9

```text
Write an application in Python that runs in a single code cell.
1. Build and train the network of Prompt 1.2 as in its steps 1-5, but also keep and download the
test records whose strat_fold is 10. After the training, load the weights of the best epoch back
into the network.
2. Compute the probabilities of the six labels with the sigmoid function for the validation (fold 9)
and the test (fold 10) records.
3. For each label choose, with sklearn.metrics.roc_curve, the threshold at which the sum of
sensitivity and specificity is largest on the validation records. Apply this threshold to the test
records: A label is given when its probability reaches the threshold.
4. For each label keep the AUC on the test records, the chosen threshold, and the sensitivity,
specificity and positive predictive value at this threshold in a table label_table whose index is
the name of the label and whose columns are auc, threshold, se, sp and ppv, and print the table.
5. Draw the ROC curves of the six labels on the test records in one plot, with the AUC of each label
in its legend.
```

**Expected result.** label_table holds one row for each of the six labels. The AUC of AFIB on the test set is at least 0.93, and every threshold lies between 0 and 1.

### Application 2.2: Mini project: The nine classes of the PhysioNet 2020 Challenge

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-05/NB05_time_series_and_ecg_ai.ipynb#scrollTo=stop-2-2-prompt) · [Topic 5 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-05/lecture.html#topic-5)

#### Prompt 2.2: The nine classes of the PhysioNet 2020 Challenge

```text
Write an application in Python that runs in a single code cell.
1. Download and read the records of Prompt 1.2 as in its steps 1 and 2, but also keep and download
the test records whose strat_fold is 10.
2. Give each record nine labels for the nine classes of CPSC 2018, one of the databases of the
PhysioNet 2020 Challenge: 1 when the statement NORM for Normal, AFIB for AF, 1AVB for I-AVB, CLBBB
for LBBB, CRBBB for RBBB, PAC for PAC, PVC for PVC, STD_ for STD and STE_ for STE is in the
dictionary of the record, and otherwise 0.
3. Build the network of Prompt 1.2 with nine outputs and train it as in its step 5; load the weights
of the epoch with the highest mean AUC of the nine classes on the validation split back into the
network.
4. Keep the number of records and the AUC of each class on the test split in a table class_table
whose index is the name of the class and whose columns are records and auc, and print it. Draw the
nine AUCs as a horizontal bar chart sorted from the lowest to the highest, with a dashed line at
0.5.
5. Keep the mean AUC of the nine classes as mean_auc.
```

**Expected result.** class_table holds one row for each of the nine classes. The mean AUC (mean_auc) lies between 0.75 and 0.95, and the AUC of left bundle branch block (LBBB) is at least 0.95.

## Stop 3: Clinical measurements and alarms: ST, QTc and Holter

### Application 3.1: The median beat, the J point and the STEMI alarm

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-05/NB05_time_series_and_ecg_ai.ipynb#scrollTo=stop-3-1-prompt) · [Topic 6 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-05/lecture.html#topic-6)

#### Prompt 3.1: ST deviation in the median beat and the STEMI alarm

```text
Write an application in Python that runs in a single code cell.
1. Download the table of the records of the PTB-XL data set from
https://physionet.org/files/ptb-xl/1.0.3/ptbxl_database.csv into the ptbxl folder (do not download
it again if the file is there), read it with the column ecg_id as the index and keep the records
whose strat_fold is 9 or 10. The table stores the sex as 0 for male and 1 for female, and the ages
of 90 or more as 300; turn the ages of 300 into 90. Count a record as an acute infarction when its
column infarction_stadium1 or infarction_stadium2 is "Stadium I" or "Stadium I-II".
2. Download the files of these records at 100 Hz into the same paths in the ptbxl folder with 16
threads; the address of a file is https://physionet.org/files/ptb-xl/1.0.3/ followed by the path in
the column filename_lr and the extension ".dat". Skip the files that are already there. Each file
consists of little-endian signed 16-bit integers: For each of the 1,000 samples, the leads I, II,
III, aVR, aVL, aVF, V1-V6 follow one after the other, and the values divided by 1000 give mV.
3. Find the R peaks of each record with the method of step 3 of Prompt 1.3. Build the median beat
(12 × 86) as the sample-by-sample median of all windows from 30 samples before to 55 samples after
an R peak that lie inside the record.
4. Find the QRS onset and the J point of the median beat: Filter each lead with a second-order
Butterworth filter of 1-40 Hz using filtfilt, take its derivative with np.gradient, add the absolute
values over the leads and multiply by 100 (the global slope). The R peak is at sample 30. The level
is 8 percent of the largest global slope between samples 18 and 44. For the QRS onset, go backwards
from the sample with the largest global slope between samples 18 and 30 and stop at the first sample
below the level (at sample 18 at the latest). For the J point, go forwards from the sample with the
largest global slope between samples 30 and 38 and stop at the first sample below the level (at
sample 44 at the latest).
5. Compute the ST deviation of each lead as the value at the J point minus the mean of the range
that starts 6 samples and ends 2 samples before the QRS onset. The cut-point of a lead is 0.2 mV in
V2 and V3 for men of 40 years or older, 0.25 mV for men under 40 and 0.15 mV for women; it is 0.1 mV
in the other leads. Give an alarm when at least two leads of the anterior (V1-V6), inferior (II,
III, aVF) or lateral (I, aVL) group reach their cut-points.
6. Keep a table st_table with one row per record and the columns acute (acute infarction) and alarm.
Print the sensitivity, specificity and positive predictive value of the alarm against the acute
infarctions, and keep the alarm of record 13913 as case_alarm.
```

**Expected result.** st_table holds close to 4,381 rows for the records of folds 9 and 10. The alarm fires a few hundred times, finds at least 30 percent of the acute infarctions and also fires on record 13913 (case_alarm).

### Application 3.2: The QT interval and a risk score for QTc prolongation

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-05/NB05_time_series_and_ecg_ai.ipynb#scrollTo=stop-3-2-prompt) · [Topic 7 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-05/lecture.html#topic-7)

#### Prompt 3.2: QTc and the risk score for four inpatients

```text
Write an application in Python that runs in a single code cell.
1. Download the table of the four inpatients of the virtual clinic from
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/ward.csv
(columns: patient_id, age, sex (F or M), main_diagnosis (none, CCS, ACS, HFrEF, HFpEF),
loop_diuretic (1 or 0), potassium (mmol/L), qt_drugs (number of drugs that prolong the QT), sepsis
(1 or 0)). Download the ECG of each patient from the file ecg/<patient_id>.csv at the same address:
The file has 12 columns named I, II, III, aVR, aVL, aVF, V1-V6 and 5,000 rows of 10 seconds at 500
Hz; the values are in mV.
2. Find the R peaks of each ECG with the method of step 3 of Prompt 1.3, scaling the numbers to 500
Hz (a moving average of 75 samples, at least 125 samples between peaks), and compute the mean RR
interval in seconds. Build the median beat as the median of the windows from 0.30 s before to 0.55 s
after an R peak.
3. Find the QRS onset as in step 4 of Prompt 3.1, with the times turned into 500 Hz (the global
slope between 60 ms before and 70 ms after the R peak, smoothed over 10 ms). Find the end of the T
wave in lead V5 with the tangent method: Take the point farthest from the baseline in the range that
starts 80 ms after the J point and ends at 70 percent of the way to the next R peak as the peak of
the T wave; extend the tangent of the steepest descent within 200 ms after the peak to the baseline.
The baseline is the mean of the range that starts 60 ms and ends 20 ms before the QRS onset. The QT
is the time from the QRS onset to the end of the T wave.
4. Compute the QTc with the formula of Bazett (QT / RR^0.5). Compute the risk score of Tisdale: age
of 68 or more 1, female 1, loop diuretic 1, potassium of 3.5 mmol/L or less 2, QTc of 450 ms or more
2, acute myocardial infarction (ACS) 2, one QT drug 3, two or more drugs 6, sepsis 3, heart failure
(HFrEF or HFpEF) 3 points. 6 points or less is low, 7-10 moderate and 11 or more high risk.
5. Keep and print a table ward_table whose index is patient_id and whose columns are qtc, points and
risk.
```

**Expected result.** ward_table holds the four patients. Their QTc values lie between 350 and 550 ms, and patient VC-0335 has at least 10 points.

### Application 3.3: A 24-hour Holter recording: Windows, AF burden and false alarms

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-05/NB05_time_series_and_ecg_ai.ipynb#scrollTo=stop-3-3-prompt) · [Topic 8 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-05/lecture.html#topic-8)

#### Prompt 3.3: Windows and AF burden in the Holter recording

```text
Write an application in Python that runs in a single code cell.
1. Download the 24-hour Holter recording of patient VC-0128 of the virtual clinic from
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/holter/VC-0128_beats.csv.
The file has one row for every beat detected by the recorder: time_s (seconds from the start of the
recording), rr_s (time since the previous beat, s; empty in the first row) and af (1 when the beat
lies in an episode of AF confirmed by the cardiologist, otherwise 0). The recording starts at 08:00.
The file VC-0128_events.csv in the same folder gives the start_s and end_s of the episodes of AF in
its rows whose column event is "af".
2. Divide the recording into windows of 30 seconds. For each window compute the coefficient of
variation of the RR intervals (standard deviation / mean), the truth of the window (AF when more
than half of its beats are in AF) and a quality rule (bad when it has an RR interval shorter than
0.3 s or longer than 1.6 s).
3. Give an AF alarm in the windows whose coefficient of variation exceeds 0.10 and which are not bad
by the quality rule. Print the number of alarms, the false alarms and the missed windows of AF;
count the false alarms by the hour of the day.
4. Keep the share of the 24 hours covered by the windows with an alarm as burden_est and the share
covered by the episodes of AF as true_burden, both in percent, and print them.
5. Draw the RR intervals over the 24 hours as a dot plot, show the episodes of AF as shaded areas
and write the clock times on the horizontal axis starting from 08:00.
```

**Expected result.** The true AF burden (true_burden) is 15.4 percent, and the burden estimated from the windows (burden_est) lies between 10 and 20 percent.

## Weekly project: Rhythm and STEMI alarm

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-05/NB05_time_series_and_ecg_ai.ipynb#scrollTo=project)

```text
Write an application in Python that runs in a single code cell.
1. Build the STEMI alarm of Prompt 3.1 as in its steps 1-5 for the records of folds 9 and 10 of
PTB-XL; keep for each record the 12 ST deviations at the J point, the QRS onset, the J point, the
alarm and the groups that give the alarm.
2. Build and train the network of Prompt 1.2 as in its steps 1-5 (download folds 1 and 2 as well for
the training). Compute the AF probability of each record and choose on fold 9 the threshold of AF at
which the sum of sensitivity and specificity is largest.
3. Keep a table report whose index is ecg_id and whose columns are split, sex, age, acute, the 12 ST
columns from I to V6, alarm, groups, af_prob and af. Print the sensitivity, specificity and positive
predictive value of the alarm against the acute infarctions.
4. Count the statements of the false alarms and print the eight most frequent ones.
5. Compute the alarm again with all cut-points multiplied by 0.5, 0.75, 1, 1.25, 1.5 and 2; print a
table with the number of alarms, the sensitivity, the specificity and the positive predictive value
for each factor.
6. Print the three values again after leaving out the records with the statement CLBBB, PACE or WPW.
7. Build a screen with ipywidgets: a Dropdown that starts with 13913 and holds the records with an
alarm, an HTML widget that shows the age, sex, alarm, alarming groups, AF probability and statements
of the chosen record, and an Image widget that shows the median beat of its 12 leads with the PR
level and the J point; when another record is chosen, update the two widgets with observe. Do not
use the Output widget. Add the note "PTB-XL, CC BY 4.0" to the figures.
8. Keep the groups that give the alarm for record 13913 as case_groups (as text).
```

**Expected result.** The table report holds close to 4,381 rows, one for each record of folds 9 and 10 that can be read. The alarm fires on a few hundred records, on record 13913 in the anterior group, and the screen of the room appears below the cell.

## Fix prompt

If the code of a prompt stops with an error, or if the check cell prints *not yet*, send the text below to the AI tool. Replace the square brackets with the whole error message, or with the text of the check cell.

```text
The code you wrote did not give the expected result: [error message or text of the check cell].
Explain the cause of the problem in two sentences and write the whole code again, corrected.
```

---

*Prof. Dr. Utku Kose · Süleyman Demirel University · [utkukose.com](https://www.utkukose.com) · Content CC BY 4.0, code MIT.*
