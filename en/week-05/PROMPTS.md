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
1. Download the table of the records of the PTB-XL data set into the folder ptbxl from this address;
do not download it again if the file is there:
https://physionet.org/files/ptb-xl/1.0.3/ptbxl_database.csv
Read the table with the column ecg_id, which holds the record numbers, as the row names, and keep
only the records whose strat_fold is 1, 2, 9 or 10. Add a column split that is training for the
folds 1 and 2, validation for fold 9 and test for fold 10. The text in the column scp_codes is
written as a dictionary that gives the statements of the record and their likelihoods (for example
{'NORM': 100.0, 'SR': 0.0}); turn these texts into dictionaries and write them into a column codes.
2. Print as a table the number of records and the number of different patients (patient_id) in each
set. Store the numbers of records in a dictionary named n_records with the keys training, validation
and test.
3. Print as a table in how many records of each set the statements SR, AFIB, STACH, SBRAD, SARRH and
PVC appear.
4. Download the file of record 13913 at 100 Hz. The addresses of the record files are built by
adding the path in the column filename_lr and the extension .dat to the address of the folder that
holds the table; the file of this record is at this address:
https://physionet.org/files/ptb-xl/1.0.3/records100/13000/13913_lr.dat
Save it under the same path in the folder ptbxl (ptbxl/records100/13000/13913_lr.dat). For each of
the 1,000 time points, every file holds the values of the 12 leads (I, II, III, aVR, aVL, aVF,
V1-V6) in this order, one after the other, as signed 16-bit integers with little-endian byte order.
The values divided by 1000 give mV. Store the record as an array of numbers with 12 rows and 1000
columns named case_ecg.
5. Plot the 12 leads of case_ecg in a 6 × 2 layout of plots with the time in seconds on the
horizontal axis, and print the age and sex of the patient and the report of the record (column
report).
```

**Expected result.** n_records holds 4,356 records for training, 2,183 for validation and 2,198 for the test, and case_ecg has the size 12 × 1000.

### Application 1.2: The RR rule and a one-dimensional convolutional network for six labels

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-05/NB05_time_series_and_ecg_ai.ipynb#scrollTo=stop-1-2-prompt) · [Topic 2 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-05/lecture.html#topic-2)

#### Prompt 1.2: A one-dimensional convolutional network for six rhythm labels

```text
Write an application in Python that runs in a single code cell. Use PyTorch for deep learning.
1. Download the table of the records of the PTB-XL data set into the folder ptbxl from this address;
do not download it again if the file is there:
https://physionet.org/files/ptb-xl/1.0.3/ptbxl_database.csv
Read the table with the column ecg_id, which holds the record numbers, as the row names, and keep
only the records whose strat_fold is 1, 2 or 9: 1 and 2 are the training set and 9 the validation
set. The text in the column scp_codes is written as a dictionary that gives the statements of the
record and their likelihoods (for example {'NORM': 100.0, 'SR': 0.0}); turn these texts into
dictionaries.
2. Download the files of these records at 100 Hz. The addresses of the record files are built by
adding the path in the column filename_lr and the extension .dat to the address of the folder that
holds the table; for example, the file of record 13913 is at this address:
https://physionet.org/files/ptb-xl/1.0.3/records100/13000/13913_lr.dat
Save the files under the same path in the folder ptbxl (for example
ptbxl/records100/13000/13913_lr.dat). Do not download again files that are already there, and
download several files at the same time to make it faster. For each of the 1,000 time points, every
file holds the values of the 12 leads (I, II, III, aVR, aVL, aVF, V1-V6) in this order, one after
the other, as signed 16-bit integers with little-endian byte order. The values divided by 1000 give
mV. Put the records into an array of size record × 12 × 1000 and clip the values to the range −5 to
5 mV.
3. For every record, prepare six labels that show whether the statements SR, AFIB, STACH, SBRAD,
SARRH and PVC are in the dictionary of the record: The label is 1 when the statement is there and 0
when it is not.
4. Build a one-dimensional convolutional network. It has four convolution layers with a stride of 2
along time: The first layer turns the 12 channels into 32 channels with kernels of 7 samples, the
second into 64 channels with kernels of 5 samples, the third again into 64 channels with kernels of
5 samples and the fourth into 128 channels with kernels of 3 samples. Each layer uses a padding of
half the kernel length (rounded down) and is followed by batch normalisation and ReLU. Then the mean
of each of the 128 channels over time is taken, and a linear layer with six outputs follows. Store
the number of weights of the network, biases included, as n_params.
5. Train the network on the training records for 15 epochs, in batches of 64 records that are
shuffled in every epoch. The loss is the binary cross entropy of each label; use the Adam method and
a learning rate that first rises and then falls, with a highest value of 0.003. After every epoch,
print the mean of the AUC values of the six labels on the validation records. Use the number 2026
wherever randomness is needed. Store the highest mean AUC as best_auc and the epoch in which it was
reached as best_epoch.
```

**Expected result.** The network has about 59,600 parameters (n_params; 59,622 in the course code), and the best mean AUC on the validation set (best_auc) lies between 0.80 and 0.97.

### Application 1.3: GRU and LSTM on the RR intervals

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-05/NB05_time_series_and_ecg_ai.ipynb#scrollTo=stop-1-3-prompt) · [Topic 3 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-05/lecture.html#topic-3)

#### Prompt 1.3: A GRU that reads the RR intervals

```text
Write an application in Python that runs in a single code cell. Use PyTorch for deep learning.
1. Download the table of the records of the PTB-XL data set into the folder ptbxl from this address;
do not download it again if the file is there:
https://physionet.org/files/ptb-xl/1.0.3/ptbxl_database.csv
Read the table with the column ecg_id, which holds the record numbers, as the row names, and keep
only the records whose strat_fold is 1, 2, 9 or 10: 1 and 2 are the training set, 9 the validation
set and 10 the test set. The text in the column scp_codes is written as a dictionary that gives the
statements of the record and their likelihoods (for example {'NORM': 100.0, 'SR': 0.0}); turn these
texts into dictionaries. For every record, prepare six labels that show whether the statements SR,
AFIB, STACH, SBRAD, SARRH and PVC are in the dictionary of the record: The label is 1 when the
statement is there and 0 when it is not.
2. Download the files of these records at 100 Hz. The addresses of the record files are built by
adding the path in the column filename_lr and the extension .dat to the address of the folder that
holds the table; for example, the file of record 13913 is at this address:
https://physionet.org/files/ptb-xl/1.0.3/records100/13000/13913_lr.dat
Save the files under the same path in the folder ptbxl (for example
ptbxl/records100/13000/13913_lr.dat). Do not download again files that are already there, and
download several files at the same time to make it faster. For each of the 1,000 time points, every
file holds the values of the 12 leads (I, II, III, aVR, aVL, aVF, V1-V6) in this order, one after
the other, as signed 16-bit integers with little-endian byte order. The values divided by 1000 give
mV.
3. Find the R peaks of every record: Filter each lead in both directions (without phase shift) with
a second-order Butterworth filter that passes the frequencies between 5 and 15 Hz. Take the
derivative of the filtered signal and multiply it by 100, square it and smooth it with a moving
average of 15 samples. Divide the result of each lead by its own 99th percentile and add the leads;
leave out a lead whose value never changes during the recording (a flat lead). Take as R peaks the
peaks of the sum that are higher than 0.3 times its 99th percentile and at least 25 samples apart.
Compute the RR intervals in seconds.
4. Scale the first 32 RR intervals of every record with (RR − 0.8) / 0.2; fill shorter sequences up
to 32 with zeros at their end and keep the real length of every sequence.
5. Build a GRU with one input and a hidden state of 16 numbers, and a linear layer from the last
value of the hidden state to the six labels. The network receives only the real length of each
sequence; the zeros added to fill it up are not used. Store the number of weights of the network,
biases included, as n_params. Train the network on the training set for 60 epochs, in shuffled
batches of 64 records, with the binary cross entropy of each label as the loss and the Adam method
with a learning rate of 0.01. Use the weights of the epoch with the highest mean AUC on the
validation set. Use the number 2026 wherever randomness is needed.
6. With this network, compute the AUC of every label on the test set and print it as a table. Store
the AUC of the label AFIB as auc_af.
```

**Expected result.** The GRU has 1,014 parameters (n_params), and the AUC of AF on the test set (auc_af) is at least 0.90.

## Stop 2: Multi-label classification and nine rhythm classes

### Application 2.1: Label by label, AUC and thresholds

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-05/NB05_time_series_and_ecg_ai.ipynb#scrollTo=stop-2-1-prompt) · [Topic 4 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-05/lecture.html#topic-4)

#### Prompt 2.1: Each label on the test split and the thresholds chosen on fold 9

```text
Write an application in Python that runs in a single code cell. Use PyTorch for deep learning.
1. Download the table of the records of the PTB-XL data set into the folder ptbxl from this address;
do not download it again if the file is there:
https://physionet.org/files/ptb-xl/1.0.3/ptbxl_database.csv
Read the table with the column ecg_id, which holds the record numbers, as the row names, and keep
only the records whose strat_fold is 1, 2, 9 or 10: 1 and 2 are the training set, 9 the validation
set and 10 the test set. The text in the column scp_codes is written as a dictionary that gives the
statements of the record and their likelihoods (for example {'NORM': 100.0, 'SR': 0.0}); turn these
texts into dictionaries.
2. Download the files of these records at 100 Hz. The addresses of the record files are built by
adding the path in the column filename_lr and the extension .dat to the address of the folder that
holds the table; for example, the file of record 13913 is at this address:
https://physionet.org/files/ptb-xl/1.0.3/records100/13000/13913_lr.dat
Save the files under the same path in the folder ptbxl (for example
ptbxl/records100/13000/13913_lr.dat). Do not download again files that are already there, and
download several files at the same time to make it faster. For each of the 1,000 time points, every
file holds the values of the 12 leads (I, II, III, aVR, aVL, aVF, V1-V6) in this order, one after
the other, as signed 16-bit integers with little-endian byte order. The values divided by 1000 give
mV. Put the records into an array of size record × 12 × 1000 and clip the values to the range −5 to
5 mV.
3. For every record, prepare six labels that show whether the statements SR, AFIB, STACH, SBRAD,
SARRH and PVC are in the dictionary of the record: The label is 1 when the statement is there and 0
when it is not.
4. Build a one-dimensional convolutional network. It has four convolution layers with a stride of 2
along time: The first layer turns the 12 channels into 32 channels with kernels of 7 samples, the
second into 64 channels with kernels of 5 samples, the third again into 64 channels with kernels of
5 samples and the fourth into 128 channels with kernels of 3 samples. Each layer uses a padding of
half the kernel length (rounded down) and is followed by batch normalisation and ReLU. Then the mean
of each of the 128 channels over time is taken, and a linear layer with six outputs follows.
5. Train the network on the training records for 15 epochs, in batches of 64 records that are
shuffled in every epoch. The loss is the binary cross entropy of each label; use the Adam method and
a learning rate that first rises and then falls, with a highest value of 0.003. After every epoch,
print the mean of the AUC values of the six labels on the validation records. Use the number 2026
wherever randomness is needed. Use the weights of the epoch with the highest mean AUC on the
validation records.
6. Compute the probabilities of the six labels for the validation and test records. For each label,
choose the threshold with the highest sum of sensitivity and specificity on the validation records,
and apply it to the test records: The label is given when the probability reaches the threshold.
7. For each label, store the AUC on the test records, the chosen threshold and the sensitivity,
specificity and positive predictive value at this threshold in a table named label_table, with the
names of the labels as row names and auc, threshold, se, sp and ppv as columns, and print the table.
8. Plot the ROC curves of the six labels on the test records in one plot, with the AUC of each label
in the legend.
```

**Expected result.** label_table holds one row for each of the six labels. The AUC of AFIB on the test set is at least 0.93, and every threshold lies between 0 and 1.

### Application 2.2: Mini project: The nine classes of the PhysioNet 2020 Challenge

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-05/NB05_time_series_and_ecg_ai.ipynb#scrollTo=stop-2-2-prompt) · [Topic 5 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-05/lecture.html#topic-5)

#### Prompt 2.2: The nine classes of the PhysioNet 2020 Challenge

```text
Write an application in Python that runs in a single code cell. Use PyTorch for deep learning.
1. Download the table of the records of the PTB-XL data set into the folder ptbxl from this address;
do not download it again if the file is there:
https://physionet.org/files/ptb-xl/1.0.3/ptbxl_database.csv
Read the table with the column ecg_id, which holds the record numbers, as the row names, and keep
only the records whose strat_fold is 1, 2, 9 or 10: 1 and 2 are the training set, 9 the validation
set and 10 the test set. The text in the column scp_codes is written as a dictionary that gives the
statements of the record and their likelihoods (for example {'NORM': 100.0, 'SR': 0.0}); turn these
texts into dictionaries.
2. Download the files of these records at 100 Hz. The addresses of the record files are built by
adding the path in the column filename_lr and the extension .dat to the address of the folder that
holds the table; for example, the file of record 13913 is at this address:
https://physionet.org/files/ptb-xl/1.0.3/records100/13000/13913_lr.dat
Save the files under the same path in the folder ptbxl (for example
ptbxl/records100/13000/13913_lr.dat). Do not download again files that are already there, and
download several files at the same time to make it faster. For each of the 1,000 time points, every
file holds the values of the 12 leads (I, II, III, aVR, aVL, aVF, V1-V6) in this order, one after
the other, as signed 16-bit integers with little-endian byte order. The values divided by 1000 give
mV. Put the records into an array of size record × 12 × 1000 and clip the values to the range −5 to
5 mV.
3. CPSC 2018, one of the databases of the PhysioNet 2020 Challenge, has nine classes. Give every
record nine labels for these classes: The label is 1 when the statement NORM for Normal, AFIB for
AF, 1AVB for I-AVB, CLBBB for LBBB, CRBBB for RBBB, PAC for PAC, PVC for PVC, STD_ for STD or STE_
for STE is in the dictionary of the record, and 0 when it is not.
4. Build a one-dimensional convolutional network. It has four convolution layers with a stride of 2
along time: The first layer turns the 12 channels into 32 channels with kernels of 7 samples, the
second into 64 channels with kernels of 5 samples, the third again into 64 channels with kernels of
5 samples and the fourth into 128 channels with kernels of 3 samples. Each layer uses a padding of
half the kernel length (rounded down) and is followed by batch normalisation and ReLU. Then the mean
of each of the 128 channels over time is taken, and a linear layer with nine outputs follows.
5. Train the network on the training records for 15 epochs, in batches of 64 records that are
shuffled in every epoch. The loss is the binary cross entropy of each label; use the Adam method and
a learning rate that first rises and then falls, with a highest value of 0.003. After every epoch,
print the mean of the AUC values of the nine classes on the validation records. Use the number 2026
wherever randomness is needed. Use the weights of the epoch with the highest mean AUC on the
validation records.
6. Store the number of records and the AUC of every class on the test set in a table named
class_table, with the names of the classes (Normal, AF, I-AVB, LBBB, RBBB, PAC, PVC, STD and STE) as
row names and records and auc as columns, and print it. Draw the nine AUC values as a horizontal bar
chart sorted from the lowest to the highest, with a dashed line at 0.5.
7. Store the mean AUC of the nine classes as mean_auc.
```

**Expected result.** class_table holds one row for each of the nine classes. The mean AUC (mean_auc) lies between 0.75 and 0.95, and the AUC of left bundle branch block (LBBB) is at least 0.95.

## Stop 3: Clinical measurements and alarms: ST, QTc and Holter

### Application 3.1: The median beat, the J point and the STEMI alarm

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-05/NB05_time_series_and_ecg_ai.ipynb#scrollTo=stop-3-1-prompt) · [Topic 6 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-05/lecture.html#topic-6)

#### Prompt 3.1: ST deviation in the median beat and the STEMI alarm

```text
Write an application in Python that runs in a single code cell.
1. Download the table of the records of the PTB-XL data set into the folder ptbxl from this address;
do not download it again if the file is there:
https://physionet.org/files/ptb-xl/1.0.3/ptbxl_database.csv
Read the table with the column ecg_id, which holds the record numbers, as the row names, and keep
only the records whose strat_fold is 9 or 10. The table stores the sex as 0 (male) and 1 (female),
and the ages of 90 or more as 300; turn the ages of 300 into 90. Count a record as an acute
infarction when its column infarction_stadium1 or infarction_stadium2 is "Stadium I" or "Stadium
I-II".
2. Download the files of these records at 100 Hz. The addresses of the record files are built by
adding the path in the column filename_lr and the extension .dat to the address of the folder that
holds the table; for example, the file of record 13913 is at this address:
https://physionet.org/files/ptb-xl/1.0.3/records100/13000/13913_lr.dat
Save the files under the same path in the folder ptbxl (for example
ptbxl/records100/13000/13913_lr.dat). Do not download again files that are already there, and
download several files at the same time to make it faster. For each of the 1,000 time points, every
file holds the values of the 12 leads (I, II, III, aVR, aVL, aVF, V1-V6) in this order, one after
the other, as signed 16-bit integers with little-endian byte order. The values divided by 1000 give
mV.
3. Find the R peaks of every record: Filter each lead in both directions (without phase shift) with
a second-order Butterworth filter that passes the frequencies between 5 and 15 Hz. Take the
derivative of the filtered signal and multiply it by 100, square it and smooth it with a moving
average of 15 samples. Divide the result of each lead by its own 99th percentile and add the leads;
leave out a lead whose value never changes during the recording (a flat lead). Take as R peaks the
peaks of the sum that are higher than 0.3 times its 99th percentile and at least 25 samples apart.
For every record, build the median beat (12 × 86) as the sample-by-sample median of all windows from
30 samples before to 55 samples after an R peak that lie inside the record.
4. Find the QRS onset and the J point of the median beat. First compute the global slope: Filter
each lead in both directions with a second-order Butterworth filter that passes the frequencies
between 1 and 40 Hz, take its derivative, add the absolute values of the derivative over the leads
and multiply by 100. The R peak is at sample 30 of the median beat. The level is 8 percent of the
largest global slope between samples 18 and 44. For the QRS onset, go backwards from the sample with
the largest global slope between samples 18 and 30 and stop at the first sample below the level (at
sample 18 at the latest). For the J point, go forwards from the sample with the largest global slope
between samples 30 and 38 and stop at the first sample below the level (at sample 44 at the latest).
5. Compute the ST deviation of each lead as the value at the J point minus the mean of the range
that starts 6 samples and ends 2 samples before the QRS onset. The cut-point of a lead is 0.2 mV in
V2 and V3 for men of 40 years or older, 0.25 mV for men under 40 and 0.15 mV for women; it is 0.1 mV
in the other leads. Give an alarm when at least two leads of the anterior (V1-V6), inferior (II,
III, aVF) or lateral (I, aVL) group reach their cut-points.
6. Build a table named st_table with one row for every record, the numbers of the records (ecg_id)
as row names and the columns acute (acute infarction) and alarm. Print the sensitivity, specificity
and positive predictive value of the alarm against the acute infarctions. Store whether the alarm
fires on record 13913 as case_alarm.
```

**Expected result.** st_table holds close to 4,381 rows for the records of folds 9 and 10. The alarm fires a few hundred times, finds at least 30 percent of the acute infarctions and also fires on record 13913 (case_alarm).

### Application 3.2: The QT interval and a risk score for QTc prolongation

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-05/NB05_time_series_and_ecg_ai.ipynb#scrollTo=stop-3-2-prompt) · [Topic 7 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-05/lecture.html#topic-7)

#### Prompt 3.2: QTc and the risk score for four inpatients

```text
Write an application in Python that runs in a single code cell.
1. Download the table of the four inpatients of the virtual clinic from this address:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/ward.csv
The table has the columns patient_id, age, sex (F or M), main_diagnosis (none, CCS, ACS, HFrEF or
HFpEF), loop_diuretic (1 or 0), potassium (mmol/L), qt_drugs (number of drugs that prolong the QT)
and sepsis (1 or 0). The ECG of each patient is in a CSV file named after the patient in the folder
ecg next to the table; for example, the ECG of patient VC-0335 is at this address:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/ecg/VC-0335.csv
The file has 12 columns named I, II, III, aVR, aVL, aVF and V1-V6 and 5,000 rows of 10 seconds at
500 Hz; the values are in mV.
2. Find the R peaks of each ECG: Filter each lead in both directions with a second-order Butterworth
filter that passes the frequencies between 5 and 15 Hz. Take the derivative of the filtered signal,
square it and smooth it with a moving average of 75 samples. Divide the result of each lead by its
own 99th percentile and add the 12 leads. Take as R peaks the peaks of the sum that are higher than
0.3 times its 99th percentile and at least 125 samples apart. Compute the mean RR interval in
seconds. Build the median beat as the sample-by-sample median of the windows from 0.30 s before to
0.55 s after an R peak that lie inside the recording.
3. Find the QRS onset and the J point of the median beat. First compute the global slope: Filter
each lead in both directions with a second-order Butterworth filter that passes the frequencies
between 1 and 40 Hz, take its derivative, add the absolute values of the derivative over the leads
and smooth the sum with a moving average over 10 ms. The level is 8 percent of the largest global
slope between 120 ms before and 140 ms after the R peak. For the QRS onset, go backwards from the
point with the largest global slope between 120 ms before the R peak and the R peak, and stop at the
first point below the level (at 120 ms before the R peak at the latest). For the J point, go
forwards from the point with the largest global slope between the R peak and 80 ms after it, and
stop at the first point below the level (at 140 ms after the R peak at the latest).
4. Find the end of the T wave in lead V5 with the tangent method. The baseline is the mean of the
range that starts 60 ms and ends 20 ms before the QRS onset. The next R peak lies one mean RR
interval after the R peak. Take the point farthest from the baseline in the range that starts 80 ms
after the J point and ends at 70 percent of the way from the J point to the next R peak as the peak
of the T wave; if the range goes beyond the end of the median beat, it ends there. Extend the
tangent of the steepest descent within 200 ms after the peak (the steepest rise if the T wave is
negative) to the baseline; the point where the tangent crosses the baseline is the end of the T
wave. The QT is the time from the QRS onset to the end of the T wave.
5. Compute the QTc with the formula of Bazett (QT / √RR). Compute the risk score of Tisdale: age of
68 or more 1, female 1, loop diuretic 1, potassium of 3.5 mmol/L or less 2, QTc of 450 ms or more 2,
acute myocardial infarction (ACS) 2, one QT drug 3, two or more QT drugs 6, sepsis 3 and heart
failure (HFrEF or HFpEF) 3 points. 6 points or less is low, 7-10 points moderate and 11 points or
more high risk.
6. Build and print a table named ward_table with the patient_id values as row names and the columns
qtc, points and risk.
```

**Expected result.** ward_table holds the four patients. Their QTc values lie between 350 and 550 ms, and patient VC-0335 has at least 10 points.

### Application 3.3: A 24-hour Holter recording: Windows, AF burden and false alarms

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-05/NB05_time_series_and_ecg_ai.ipynb#scrollTo=stop-3-3-prompt) · [Topic 8 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-05/lecture.html#topic-8)

#### Prompt 3.3: Windows and AF burden in the Holter recording

```text
Write an application in Python that runs in a single code cell.
1. Download the 24-hour Holter recording of patient VC-0128 of the virtual clinic from this address:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/holter/VC-0128_beats.csv
The file has one row for every beat that the recorder detected: time_s gives the time since the
start of the recording (s), rr_s the time since the previous beat (s; empty in the first row), and
af whether the beat lies inside an episode of AF confirmed by the cardiologist (1 or 0). The
recording starts at 08:00. The start and end times of the AF episodes (start_s and end_s) are in the
rows with the value af in the column event of this file:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/holter/VC-0128_events.csv
2. Divide the recording into windows of 30 seconds. For each window, compute the coefficient of
variation of the RR intervals (standard deviation / mean). Count a window as truly AF when more than
half of its beats are AF. Count a window as of low quality when it has an RR interval shorter than
0.3 s or longer than 1.6 s.
3. Give an AF alarm in the windows whose coefficient of variation exceeds 0.10 and that are not of
low quality. Print the number of alarms, the false alarms and the missed AF windows, and count the
false alarms by hour of the day.
4. Store the total time of the windows with an alarm as a share of 24 hours as burden_est and the
total time of the AF episodes as a share of 24 hours as true_burden, both in percent, and print
them.
5. Plot the RR intervals over the 24 hours as dots, show the AF episodes as shaded areas and label
the horizontal axis with the hours of the day, starting at 08:00.
```

**Expected result.** The true AF burden (true_burden) is 15.4 percent, and the burden estimated from the windows (burden_est) lies between 10 and 20 percent.

## Weekly project: Rhythm and STEMI alarm

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-05/NB05_time_series_and_ecg_ai.ipynb#scrollTo=project)

```text
Write an application in Python that runs in a single code cell. Use PyTorch for deep learning.
1. Download the table of the records of the PTB-XL data set into the folder ptbxl from this address;
do not download it again if the file is there:
https://physionet.org/files/ptb-xl/1.0.3/ptbxl_database.csv
Read the table with the column ecg_id, which holds the record numbers, as the row names, and keep
only the records whose strat_fold is 1, 2, 9 or 10: 1 and 2 are the training set, 9 the validation
set and 10 the test set. The text in the column scp_codes is written as a dictionary that gives the
statements of the record and their likelihoods (for example {'NORM': 100.0, 'SR': 0.0}); turn these
texts into dictionaries. The table stores the sex as 0 (male) and 1 (female), and the ages of 90 or
more as 300; turn the ages of 300 into 90. Count a record as an acute infarction when its column
infarction_stadium1 or infarction_stadium2 is "Stadium I" or "Stadium I-II".
2. Download the files of these records at 100 Hz. The addresses of the record files are built by
adding the path in the column filename_lr and the extension .dat to the address of the folder that
holds the table; for example, the file of record 13913 is at this address:
https://physionet.org/files/ptb-xl/1.0.3/records100/13000/13913_lr.dat
Save the files under the same path in the folder ptbxl (for example
ptbxl/records100/13000/13913_lr.dat). Do not download again files that are already there, and
download several files at the same time to make it faster. For each of the 1,000 time points, every
file holds the values of the 12 leads (I, II, III, aVR, aVL, aVF, V1-V6) in this order, one after
the other, as signed 16-bit integers with little-endian byte order. The values divided by 1000 give
mV.
3. Build a STEMI alarm for the records of folds 9 and 10. Find the R peaks of every record: Filter
each lead in both directions (without phase shift) with a second-order Butterworth filter that
passes the frequencies between 5 and 15 Hz. Take the derivative of the filtered signal and multiply
it by 100, square it and smooth it with a moving average of 15 samples. Divide the result of each
lead by its own 99th percentile and add the leads; leave out a lead whose value never changes during
the recording (a flat lead). Take as R peaks the peaks of the sum that are higher than 0.3 times its
99th percentile and at least 25 samples apart. For every record, build the median beat (12 × 86) as
the sample-by-sample median of all windows from 30 samples before to 55 samples after an R peak that
lie inside the record.
4. Find the QRS onset and the J point of the median beat. First compute the global slope: Filter
each lead in both directions with a second-order Butterworth filter that passes the frequencies
between 1 and 40 Hz, take its derivative, add the absolute values of the derivative over the leads
and multiply by 100. The R peak is at sample 30 of the median beat. The level is 8 percent of the
largest global slope between samples 18 and 44. For the QRS onset, go backwards from the sample with
the largest global slope between samples 18 and 30 and stop at the first sample below the level (at
sample 18 at the latest). For the J point, go forwards from the sample with the largest global slope
between samples 30 and 38 and stop at the first sample below the level (at sample 44 at the latest).
5. Compute the ST deviation of each lead as the value at the J point minus the mean of the range
that starts 6 samples and ends 2 samples before the QRS onset. The cut-point of a lead is 0.2 mV in
V2 and V3 for men of 40 years or older, 0.25 mV for men under 40 and 0.15 mV for women; it is 0.1 mV
in the other leads. Give an alarm when at least two leads of the anterior (V1-V6), inferior (II,
III, aVF) or lateral (I, aVL) group reach their cut-points. For every record, keep the 12 ST
deviations at the J point, the QRS onset, the J point, the alarm and the groups in which the alarm
fires.
6. To compute the probability of AF, build a one-dimensional convolutional network. It has four
convolution layers with a stride of 2 along time: The first layer turns the 12 channels into 32
channels with kernels of 7 samples, the second into 64 channels with kernels of 5 samples, the third
again into 64 channels with kernels of 5 samples and the fourth into 128 channels with kernels of 3
samples. Each layer uses a padding of half the kernel length (rounded down) and is followed by batch
normalisation and ReLU. Then the mean of each of the 128 channels over time is taken, and a linear
layer with six outputs follows. As the input of the network, put the records into an array of size
record × 12 × 1000 and clip the values to the range −5 to 5 mV. For every record, prepare six labels
that show whether the statements SR, AFIB, STACH, SBRAD, SARRH and PVC are in the dictionary of the
record: The label is 1 when the statement is there and 0 when it is not.
7. Train the network on the training records for 15 epochs, in batches of 64 records that are
shuffled in every epoch. The loss is the binary cross entropy of each label; use the Adam method and
a learning rate that first rises and then falls, with a highest value of 0.003. After every epoch,
print the mean of the AUC values of the six labels on the validation records. Use the number 2026
wherever randomness is needed. Use the weights of the epoch with the highest mean AUC on the
validation records. Compute the AF probability of every record and choose the AF threshold with the
highest sum of sensitivity and specificity on fold 9.
8. Build a table named report with one row for every record of folds 9 and 10 and the numbers of the
records (ecg_id) as row names. The table has the columns split, sex, age, acute, the 12 ST columns
from I to V6, alarm, groups, af_prob and af. Print the sensitivity, specificity and positive
predictive value of the alarm against the acute infarctions.
9. Count the statements of the records with a false alarm and print the eight most frequent ones.
10. Compute the alarm again with all cut-points multiplied by 0.5, 0.75, 1, 1.25, 1.5 and 2; print a
table with the number of alarms, the sensitivity, the specificity and the positive predictive value
for each factor.
11. Print these three values again without the records that have the statement CLBBB, PACE or WPW.
12. Build an interactive screen under the cell. The screen has a drop-down list of the records with
an alarm, with record 13913 chosen first, a text area that shows the age, sex, alarm, alarm groups,
AF probability and statements of the chosen record, and a picture area that shows the median beat of
its 12 leads with the PR level and the J point. When another record is chosen, the text and the
picture are updated. Add the note "PTB-XL, CC BY 4.0" to the figures.
13. Store the groups in which the alarm fires on record 13913 as text named case_groups.
```

**Expected result.** The table report holds close to 4,381 rows, one for each record of folds 9 and 10 that can be read. The alarm fires on a few hundred records, on record 13913 in the anterior group, and the interactive screen appears below the cell.

## Fix prompt

If the code of a prompt stops with an error, or if the check cell prints *not yet*, send the text below to the AI tool. Replace the square brackets with the whole error message, or with the text of the check cell.

```text
The code you wrote did not give the expected result: [error message or text of the check cell].
Explain the cause of the problem in two sentences and write the whole code again, corrected.
```

---

*Prof. Dr. Utku Kose · Süleyman Demirel University · [utkukose.com](https://www.utkukose.com) · Content CC BY 4.0, code MIT.*
