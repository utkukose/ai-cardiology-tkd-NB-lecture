# Prompts of Week 1

**Artificial Intelligence with Python: A Hands-on Training Program for Cardiologists**<br>
Turkish Society of Cardiology · First version: November 2026

[Week 1](README.md) · [Türkçe](../../tr/hafta-01/PROMPTLAR.md)

This file holds every prompt of the Python notebook of Week 1: the prompts of the parts *Prompt and application* of the applications, the prompt of the weekly project and the fix prompt. Each prompt asks an AI tool for a whole application, from the download of the data to the result. On GitHub, every prompt has a copy button in its upper right corner.

The prompts contain no patient data, and no patient data may be added to them. Real patient data are processed only on the computer of the institution; they never go into a prompt, into Google Colab or into an AI tool.

1. [Working with a prompt](#working-with-a-prompt)
2. [Stop 1: Mini project: The Kaggle Heart Disease data set](#stop-1-mini-project-the-kaggle-heart-disease-data-set)
   - [Application 1.1: The first lines of Python](#application-11-the-first-lines-of-python)
   - [Application 1.2: The patient registry of the virtual clinic](#application-12-the-patient-registry-of-the-virtual-clinic)
   - [Application 1.3: Mini project with the Cleveland data](#application-13-mini-project-with-the-cleveland-data)
3. [Stop 2: The ECG as data](#stop-2-the-ecg-as-data)
   - [Application 2.1: The ECG of patient VC-0317](#application-21-the-ecg-of-patient-vc-0317)
4. [Stop 3: Real records](#stop-3-real-records)
   - [Application 3.1: Record 100 of MIT-BIH](#application-31-record-100-of-mit-bih)
   - [Application 3.2: The 12 leads and the automatic measurement](#application-32-the-12-leads-and-the-automatic-measurement)
5. [Weekly project: The ECG laboratory](#weekly-project-the-ecg-laboratory)
6. [Fix prompt](#fix-prompt)

## Working with a prompt

| Step | What to do |
|---|---|
| 1. Copy | Copy the prompt and send it to an AI tool: Gemini in Google Colab, or ChatGPT, Claude, Copilot or Gemini in another tab of the browser. |
| 2. Paste and run | Paste the code of the AI tool into the empty cell below the prompt in the Python notebook and run it. The code downloads its data itself. |
| 3. Check | Run the check cell. It prints whether the result is right. |
| 4. Fix | If the code stops with an error or the check cell prints *not yet*, send the fix prompt. If the result is still not right, open and run the *Ready code* cell. |
| 5. Explain and record | Ask the AI tool to explain the code in plain words, and write the tool, the prompt and what was checked in your AI usage log. |

## Stop 1: Mini project: The Kaggle Heart Disease data set

### Application 1.1: The first lines of Python

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-01/NB01_python_and_ecg_basics.ipynb#scrollTo=stop-1-1-prompt) · [Topic 1 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-01/lecture.html#topic-1)

#### Prompt 1.1: Heart rates of two ECG strips

```text
Write an application in Python that runs in a single code cell.
1. The RR intervals of 13 consecutive beats of patient VC-0317, in milliseconds, are [686, 676, 694,
714, 712, 702, 684, 702, 722, 744, 732, 712, 708]. The RR intervals of 13 consecutive beats of
patient VC-0316 are [652, 802, 622, 732, 826, 910, 608, 938, 656, 450, 586, 448, 406].
2. Write a function that returns the heart rate of one RR interval in beats per minute: 60000
divided by the interval in milliseconds.
3. Write a second function that returns "bradycardia" below 60 bpm, "tachycardia" above 100 bpm and
"normal" otherwise.
4. For each patient, print the heart rate and the label of every beat, rounded to one decimal, and
the number of beats with each label.
5. For each patient, compute the mean heart rate as 60000 divided by the mean RR interval and print
it with one decimal. Keep the value of VC-0317 under the name mean_hr_case and the number of
tachycardic beats of VC-0316 under the name tachycardia_af.
6. Patient VC-0317 is 149 cm tall and weighs 70.7 kg. Compute her body mass index (weight in kg
divided by the square of the height in m) and her body surface area with the formula of Mosteller,
the square root of height in cm times weight in kg divided by 3600. Print both with two decimals and
keep the body surface area under the name bsa.
```

**Expected result.** mean_hr_case is 84.9 bpm, tachycardia_af is 4 and bsa is 1.71 m².

### Application 1.2: The patient registry of the virtual clinic

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-01/NB01_python_and_ecg_basics.ipynb#scrollTo=stop-1-2-prompt) · [Topic 2 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-01/lecture.html#topic-2)

#### Prompt 1.2: The registry of the virtual clinic by diagnosis

```text
Write an application in Python that runs in a single code cell.
1. Download the patient registry of a virtual cardiology clinic into the folder virtual-clinic as
registry.csv; do not download it again if the file is there. The file is at this address:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/registry.csv
Each row is a synthetic patient. The columns used here are main_diagnosis (none, CCS, ACS, HFpEF,
HFrEF), lvef (left ventricular ejection fraction in percent) and ntprobnp (NT-proBNP in pg/mL).
2. Print the number of patients and the number of missing values in every column that has missing
values.
3. Make a table named summary with one row per main diagnosis, the rows named after the diagnosis,
and the columns n (number of patients), lvef_mean (mean LVEF, one decimal), lvef_median and
ntprobnp_median. Print it.
4. Add a column lvef_group to the registry: "reduced" below 40 percent, "mildly reduced" from 40 to
49 percent and "preserved" at 50 percent or more. Print how many patients are in each group.
5. Draw a figure with two panels: on the left a histogram of the LVEF of all patients with 20 bins,
on the right box plots of the LVEF for each main diagnosis. Label the axes with their units.
```

**Expected result.** The row HFrEF of the table summary has n = 47 and lvef_mean = 30.0.

### Application 1.3: Mini project with the Cleveland data

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-01/NB01_python_and_ecg_basics.ipynb#scrollTo=stop-1-3-prompt) · [Topic 3 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-01/lecture.html#topic-3)

#### Prompt 1.3: The Cleveland data in one application

```text
Write an application in Python that runs in a single code cell.
1. Download the Cleveland file of the UCI Heart Disease data set into the folder uci-heart-disease;
do not download it again if the file is there. The file is at this address:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/uci-heart-disease/processed.cleveland.data
The file has no header line; its 14 columns are, in order, age, sex, cp, trestbps, chol, fbs,
restecg, thalach, exang, oldpeak, slope, ca, thal and num, and missing values are written as a
question mark (?).
2. Print the number of patients and the number of missing values in every column that has missing
values.
3. The disease column (disease) is 1 when num is above 0 and 0 otherwise. Keep the number of
patients with disease under the name disease_count.
4. Print the mean of age, trestbps, chol, thalach and oldpeak for the patients without and with
disease, with one decimal.
5. Make a cross table of the column cp, which gives the type of chest pain (1 typical angina, 2
atypical angina, 3 non-anginal pain, 4 asymptomatic), and the column disease, with the counts and
the share of disease in each row in percent. Keep the share of disease among the asymptomatic
patients, in percent, under the name asymptomatic_share.
6. Draw a figure with two panels: on the left the histograms of age for the two groups in the same
panel, on the right box plots of thalach for the two groups. Label the axes with their units.
```

**Expected result.** disease_count is 139, and asymptomatic_share is 72.9 percent.

## Stop 2: The ECG as data

### Application 2.1: The ECG of patient VC-0317

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-01/NB01_python_and_ecg_basics.ipynb#scrollTo=stop-2-1-prompt) · [Topic 4 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-01/lecture.html#topic-4)

#### Prompt 2.1: The ECG of VC-0317 as data

```text
Write an application in Python that runs in a single code cell.
1. Download the 12-lead ECG of patient VC-0317 into the folder virtual-clinic/ecg as VC-0317.csv; do
not download it again if the file is there. The file is at this address:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/ecg/VC-0317.csv
The file has one column per lead (I, II, III, aVR, aVL, aVF, V1 to V6) in millivolts and one row per
sample, recorded at 500 samples per second for 10 seconds. Also download the patient registry into
the folder virtual-clinic as registry.csv, unless the file is already there. The file is at this
address:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/registry.csv
Its column ecg_qt holds the reference QT interval of every patient in ms (column patient_id).
2. Build the time axis in seconds and draw the 10 seconds of lead II on the grid of ECG paper: small
boxes of 0.04 s and 0.1 mV, large boxes of 0.2 s and 0.5 mV, with 0.2 s and 0.5 mV equally long.
3. Find the R peaks of lead II as the peaks that are at least 0.5 mV high and at least 0.3 s apart.
Mark them on the plot, and print the number of peaks, the RR intervals in ms and the mean heart rate
(60 divided by the mean RR interval in seconds). Keep the heart rate under the name hr.
4. Check Einthoven's law on every sample: print the largest absolute value of II − (I + III) and
keep it under the name einthoven_max.
5. Correct the reference QT of VC-0317 with the mean RR interval in seconds, with Bazett's formula
QT / RR^(1/2) and Fridericia's formula QT / RR^(1/3). Keep the results under the names qtc_bazett
and qtc_fridericia and print them with one decimal.
```

**Expected result.** hr is 84.9 bpm, einthoven_max is at most 0.001 mV, qtc_bazett is 465.1 ms and qtc_fridericia is 439.0 ms.

## Stop 3: Real records

### Application 3.1: Record 100 of MIT-BIH

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-01/NB01_python_and_ecg_basics.ipynb#scrollTo=stop-3-1-prompt) · [Topic 6 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-01/lecture.html#topic-6)

#### Prompt 3.1: Beat detection and heart rate variability on MIT-BIH record 100

```text
Write an application in Python that runs in a single code cell.
1. Download the files 100.hea, 100.dat and 100.atr of record 100 of the MIT-BIH Arrhythmia Database
into the folder physionet/mitdb, skipping files that already exist. The address of a file is built
by adding its name to the end of this address:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/physionet/mitdb/
The record is in the WFDB format, and the beat labels of the cardiologists are in the file .atr. The
first signal, MLII, is used; the sampling rate is written in the header file.
2. Print how many labels of each symbol the record holds, and draw the first 10 seconds of MLII on
the grid of ECG paper with every label written above its beat.
3. Find the R peaks of MLII with the default steps of the NeuroKit2 library for cleaning an ECG and
finding R peaks. Compare the peaks found with the labels whose symbol is one of the beat symbols N L
R B A a J S V r F e j n E / f Q ?: a labelled beat counts as found when a detection lies within
150 ms, and a detection counts as false when no labelled beat lies within 150 ms. Print TP, FN and
FP and keep the sensitivity and the positive predictive value in percent under the names se_pct and
ppv_pct.
4. Take the intervals between consecutive beats of the first 300 seconds whose two beats are both
labelled N, in ms. Compute SDNN (standard deviation with N − 1) and RMSSD, keep them under the names
sdnn_ms and rmssd_ms and print them with one decimal. Draw the tachogram and the Poincaré plot of
these intervals.
```

**Expected result.** se_pct and ppv_pct are above 99.5 percent, sdnn_ms is 25.4 ms and rmssd_ms is 26.0 ms.

### Application 3.2: The 12 leads and the automatic measurement

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-01/NB01_python_and_ecg_basics.ipynb#scrollTo=stop-3-2-prompt) · [Topic 7 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-01/lecture.html#topic-7)

#### Prompt 3.2: The 12 leads and the automatic intervals

```text
Write an application in Python that runs in a single code cell.
1. Download the files s0010_re.hea, s0010_re.dat and s0010_re.xyz of patient 1 of the PTB Diagnostic
ECG Database into the folder physionet/ptbdb/patient001, skipping files that already exist. The
address of a file is built by adding its name to the end of this address:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/physionet/ptbdb/patient001/
The record is in the WFDB format; its first 12 signals are the standard leads with the names i, ii,
iii, avr, avl, avf and v1 to v6, recorded at 1000 samples per second.
2. Draw the first 10 seconds in the standard layout on the grid of ECG paper: small boxes of 0.04 s
and 0.1 mV, large boxes of 0.2 s and 0.5 mV, with 0.2 s and 0.5 mV equally long. The layout has
three rows of four columns (I, aVR, V1, V4 / II, aVL, V2, V5 / III, aVF, V3, V6), each column 2.5
seconds, and a rhythm strip of lead II below them. Print the largest absolute value of
II − (I + III).
3. Download the ECG of patient VC-0317 into the folder virtual-clinic/ecg as VC-0317.csv and the
registry into the folder virtual-clinic as registry.csv, unless the files are already there. The
files are at these addresses:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/ecg/VC-0317.csv
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/registry.csv
The ECG has one column per lead in mV at 500 samples per second. The registry (column patient_id)
has ecg_hr in bpm and the reference values ecg_pr, ecg_qrs and ecg_qt in ms.
4. Measure lead II of VC-0317 with the NeuroKit2 library. Clean the signal with the default method
of the library, then find the R peaks and the onsets and offsets of the waves on the cleaned signal.
For the waves, use the method of the library that is based on the wavelet transform (DWT). For every
beat, PR is the time from the onset of the P wave to the onset of the R wave, QRS the time from the
onset to the offset of the R wave, and QT the time from the onset of the R wave to the offset of the
T wave. Take the median over the beats, leaving out missing values, and convert it to ms. Keep the
results under the names pr_auto, qrs_auto and qt_auto.
5. Correct the automatic QT with the mean RR interval in seconds and the reference QT with
RR = 60 / ecg_hr, using Bazett's formula QT / RR^(1/2) and Fridericia's formula QT / RR^(1/3). Print
a table of PR, QRS, QT, QTc Bazett and QTc Fridericia with the automatic and the reference values
side by side.
```

**Expected result.** pr_auto, qrs_auto and qt_auto are about 178, 108 and 408 ms.

## Weekly project: The ECG laboratory

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-01/NB01_python_and_ecg_basics.ipynb#scrollTo=project)

```text
Write an application in Python that runs in a single code cell.
1. Download the patient registry of a virtual cardiology clinic into the folder virtual-clinic as
registry.csv; do not download it again if the file is there. The file is at this address:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/registry.csv
The registry (column patient_id) holds the sex (sex: F or M), the age (age), ecg_hr in bpm and the
reference values ecg_pr, ecg_qrs and ecg_qt in ms; ecg_pr is empty in atrial fibrillation.
2. Download the ECGs of the 24 patients from VC-0301 to VC-0324 into the folder virtual-clinic/ecg,
skipping files that already exist. The address of an ECG file is built with the number of the
patient; for example, the ECG of patient VC-0301 is at this address:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/ecg/VC-0301.csv
Each ECG has one column per lead (I, II, III, aVR, aVL, aVF, V1 to V6) in mV, recorded at 500
samples per second for 10 seconds.
3. Write a function that measures one lead with the NeuroKit2 library. Clean the signal with the
default method of the library, then find the R peaks and the onsets and offsets of the waves on the
cleaned signal. For the waves, use the method of the library that is based on the wavelet transform
(DWT). The function returns the mean heart rate, the mean RR interval in seconds, the coefficient of
variation of the RR intervals and the medians of PR, QRS and QT in ms, leaving out missing values.
For every beat, PR is the time from the onset of the P wave to the onset of the R wave, QRS the time
from the onset to the offset of the R wave, and QT the time from the onset of the R wave to the
offset of the T wave.
4. With the values measured on lead II, make a table named report with one row per patient, the rows
named after the number of the patient: sex and age; heart rate; rhythm "regular" when the
coefficient of variation is at most 0.10, "irregular" otherwise; PR (not reported in an irregular
rhythm), QRS, QT, QTc Bazett and QTc Fridericia; the reference values and the reference QTc
Fridericia computed with RR = 60 / ecg_hr; and the flags PR > 200 ms, QRS ≥ 120 ms and QTc
Fridericia ≥ 460 ms in women and ≥ 450 ms in men, for the automatic and the reference values. Add a
note that says that the ECG has to be measured by hand when QRS or QT could not be measured, and
that PR is not reported when the rhythm is irregular.
5. For the patients with a regular rhythm and a complete measurement, compute the systematic error
(bias) and the 95 percent limits of agreement (bias ± 1.96 times the standard deviation of the
differences) of PR, QRS and QT against the reference, draw the three Bland-Altman plots, and print
the patients whose automatic flags differ from the reference flags.
6. Make a small interactive interface: a selection list holds the 24 patients and starts with
VC-0317; below it, the report of the selected patient is shown as text and its 12 leads in the
standard layout on the grid of ECG paper.
```

**Expected result.** The table report has one row for each of the 24 patients of the day list, among them VC-0317, and the screen of the laboratory appears below the cell.

## Fix prompt

If the code of a prompt stops with an error, or if the check cell prints *not yet*, send the text below to the AI tool. Replace the square brackets with the whole error message, or with the text of the check cell.

```text
The code you wrote did not give the expected result: [error message or text of the check cell].
Explain the cause of the problem in two sentences and write the whole code again, corrected.
```

---

*Prof. Dr. Utku Kose · Süleyman Demirel University · [utkukose.com](https://www.utkukose.com) · Content CC BY 4.0, code MIT.*
