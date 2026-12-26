> **Türkçe:** Bu eğitim Türkçe yürütülmektedir. **[Bu haftanın Türkçe sayfasına geçiniz](../../tr/hafta-05/README.md)**

<div align="center">

# Week 5: Time series analysis and ECG artificial intelligence

**Artificial Intelligence with Python: A Hands-on Training Program for Cardiologists**<br>
Turkish Society of Cardiology

*The virtual clinic, stage 5: Rhythm and STEMI alarm*

[Course home](../../README.md) · [Syllabus](../../SYLLABUS.md) · [Setup](../../SETUP.md) · [Türkçe](../../tr/hafta-05/README.md)

</div>

To start the week directly, **[open the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-05/lecture.html)**. The materials, the order of the topics and the weekly project of the week are described below.

## About the week

This week models the electrocardiogram (ECG) as a time series. On the 12-lead ECGs of the public PTB-XL data set, atrial fibrillation (AF) is detected first with a rule from the RR intervals, then with a one-dimensional convolutional network (1D CNN) that learns six labels of rhythm at once. A GRU and an LSTM read the RR intervals as a sequence, the threshold of each label of the network is chosen on the validation fold, and the mini project detects the nine classes of the PhysioNet 2020 Challenge with multi-label classification. In the second part of the week, the ST segment and the QT interval are measured on the median beat, the criteria of ST elevation of the universal definition are applied as a STEMI alarm, and a risk score for QTc prolongation is computed for four inpatients of the virtual clinic. A synthetic 24-hour Holter recording is read in windows and judged by its AF burden and its false alarms. Each topic is applied at a stop of the Python notebook, step by step in Python or with a ready prompt for an artificial intelligence (AI) tool. In the weekly project, the ECG room of the virtual clinic reads rhythms and gives a STEMI alarm.

The session lasts 4 hours. About 3 hours should be set aside for the weekly project.

## Materials

| Material | Link | What it is for |
|---|---|---|
| **Lecture page** | [Open the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-05/lecture.html) | The teaching of the ten topics of the week. The boxes in the topics lead to the parts of the interactive lab, and the stop boxes lead to the applications in the Python notebook. |
| **Formula guide** | [Open the formula guide](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-05/formulas.html) | Every formula of the lecture page in more detail: what it computes, how it is derived and its sources, with a calculator that solves it step by step with numbers. The button below each formula on the lecture page opens its section. |
| **Interactive lab** | [Open the interactive lab](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-05/lab.html) | Parts A to E, without code. The self-assessment, the reflection and the learning log are in the lab too. |
| **Python notebook** | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-05/NB05_time_series_and_ecg_ai.ipynb)<br>[Download for Jupyter Notebook (zip)](https://github.com/utkukose/ai-cardiology-tkd-NB-lecture/raw/main/en/week-05/NB05_time_series_and_ecg_ai.zip) | The eight applications of the three stops and the weekly project of the week are worked here. Each application has three parts: Python basics, Prompt and application, and Ready application. The Python notebook runs in Google Colab with nothing to install, or on your own computer as described on the [setup page](../../SETUP.md). |
| **Prompts** | [PROMPTS.md](PROMPTS.md) | Every prompt of the Python notebook, with the fix prompt. On GitHub, each prompt has a copy button. |
| **PDF lecture notes** | [Week05_Lecture_Notes.pdf](Week05_Lecture_Notes.pdf) | The printable version of the lecture page. |

## Flow of the week

Each topic is read on the lecture page, and the part of the interactive lab that belongs to it, if there is one, is done. The applications of the topics are worked at stops in the Python notebook that bring several topics together: Each stop comes after the topics it gathers on the lecture page and holds their applications in order. Each application has three parts, and each part opens with a button of its own colour in the stop boxes of the lecture page. In <img src="../../assets/readme/button_basics_en.png" alt="1 · Python basics" height="32" align="absmiddle">, the Python of the application is learned with small examples. In <img src="../../assets/readme/button_prompt_en.png" alt="2 · Prompt and application" height="32" align="absmiddle">, an AI tool writes the code of the application from a prepared prompt. <img src="../../assets/readme/button_ready_en.png" alt="3 · Ready application" height="32" align="absmiddle"> gives the complete code of the application step by step. Each part starts with a cell that downloads and reads its own data, so every part can be run on its own. The times below are for a participant who works through the week alone.

| Step | Lecture page | Interactive lab | Python notebook | Time |
|---|---|---|---|---|
| 1 | [Topic 1: Modeling the ECG as a time series](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-05/lecture.html#topic-1) |  |  | 20 minutes |
| 2 | [Topic 2: Arrhythmia detection with a 1D CNN (AF, VT, SVT)](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-05/lecture.html#topic-2) | [Part A](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-05/lab.html#part-a) · [Part B](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-05/lab.html#part-b) |  | 35 minutes |
| 3 | [Topic 3: Capturing temporal dependencies with an LSTM](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-05/lecture.html#topic-3) | [End of Part A](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-05/lab.html#a-rnn-box) | **[Stop 1: Rhythm on PTB-XL: A rule, a 1D CNN and an LSTM](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-05/NB05_time_series_and_ecg_ai.ipynb#scrollTo=stop-1)**<br>1.1 [The 12-lead ECGs of PTB-XL](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-05/NB05_time_series_and_ecg_ai.ipynb#scrollTo=stop-1-1): [Python basics](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-05/NB05_time_series_and_ecg_ai.ipynb#scrollTo=stop-1-1-basics) · [Prompt and application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-05/NB05_time_series_and_ecg_ai.ipynb#scrollTo=stop-1-1-prompt) · [Ready application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-05/NB05_time_series_and_ecg_ai.ipynb#scrollTo=stop-1-1-app)<br>1.2 [The RR rule and a one-dimensional convolutional network for six labels](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-05/NB05_time_series_and_ecg_ai.ipynb#scrollTo=stop-1-2): [Python basics](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-05/NB05_time_series_and_ecg_ai.ipynb#scrollTo=stop-1-2-basics) · [Prompt and application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-05/NB05_time_series_and_ecg_ai.ipynb#scrollTo=stop-1-2-prompt) · [Ready application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-05/NB05_time_series_and_ecg_ai.ipynb#scrollTo=stop-1-2-app)<br>1.3 [GRU and LSTM on the RR intervals](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-05/NB05_time_series_and_ecg_ai.ipynb#scrollTo=stop-1-3): [Python basics](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-05/NB05_time_series_and_ecg_ai.ipynb#scrollTo=stop-1-3-basics) · [Prompt and application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-05/NB05_time_series_and_ecg_ai.ipynb#scrollTo=stop-1-3-prompt) · [Ready application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-05/NB05_time_series_and_ecg_ai.ipynb#scrollTo=stop-1-3-app) | 1 hour 25 minutes |
| 4 | [Topic 4: Multi-label classification](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-05/lecture.html#topic-4) | [Part C](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-05/lab.html#part-c) |  | 25 minutes |
| 5 | [Topic 5: Mini project: PhysioNet 2020 Challenge: Detection of nine rhythm disorders from the 12-lead ECG](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-05/lecture.html#topic-5) |  | **[Stop 2: Multi-label classification and nine rhythm classes](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-05/NB05_time_series_and_ecg_ai.ipynb#scrollTo=stop-2)**<br>2.1 [Label by label, AUC and thresholds](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-05/NB05_time_series_and_ecg_ai.ipynb#scrollTo=stop-2-1): [Python basics](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-05/NB05_time_series_and_ecg_ai.ipynb#scrollTo=stop-2-1-basics) · [Prompt and application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-05/NB05_time_series_and_ecg_ai.ipynb#scrollTo=stop-2-1-prompt) · [Ready application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-05/NB05_time_series_and_ecg_ai.ipynb#scrollTo=stop-2-1-app)<br>2.2 [Mini project: The nine classes of the PhysioNet 2020 Challenge](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-05/NB05_time_series_and_ecg_ai.ipynb#scrollTo=stop-2-2): [Python basics](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-05/NB05_time_series_and_ecg_ai.ipynb#scrollTo=stop-2-2-basics) · [Prompt and application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-05/NB05_time_series_and_ecg_ai.ipynb#scrollTo=stop-2-2-prompt) · [Ready application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-05/NB05_time_series_and_ecg_ai.ipynb#scrollTo=stop-2-2-app) | 1 hour |
| 6 | [Topic 6: Automatic detection of ST elevation and depression (AMI)](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-05/lecture.html#topic-6) | [Part D](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-05/lab.html#part-d) |  | 30 minutes |
| 7 | [Topic 7: A risk algorithm for QTc prolongation](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-05/lecture.html#topic-7) |  |  | 20 minutes |
| 8 | [Topic 8: Holter analysis: Long-term AI monitoring](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-05/lecture.html#topic-8) |  | **[Stop 3: Clinical measurements and alarms: ST, QTc and Holter](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-05/NB05_time_series_and_ecg_ai.ipynb#scrollTo=stop-3)**<br>3.1 [The median beat, the J point and the STEMI alarm](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-05/NB05_time_series_and_ecg_ai.ipynb#scrollTo=stop-3-1): [Python basics](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-05/NB05_time_series_and_ecg_ai.ipynb#scrollTo=stop-3-1-basics) · [Prompt and application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-05/NB05_time_series_and_ecg_ai.ipynb#scrollTo=stop-3-1-prompt) · [Ready application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-05/NB05_time_series_and_ecg_ai.ipynb#scrollTo=stop-3-1-app)<br>3.2 [The QT interval and a risk score for QTc prolongation](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-05/NB05_time_series_and_ecg_ai.ipynb#scrollTo=stop-3-2): [Python basics](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-05/NB05_time_series_and_ecg_ai.ipynb#scrollTo=stop-3-2-basics) · [Prompt and application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-05/NB05_time_series_and_ecg_ai.ipynb#scrollTo=stop-3-2-prompt) · [Ready application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-05/NB05_time_series_and_ecg_ai.ipynb#scrollTo=stop-3-2-app)<br>3.3 [A 24-hour Holter recording: Windows, AF burden and false alarms](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-05/NB05_time_series_and_ecg_ai.ipynb#scrollTo=stop-3-3): [Python basics](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-05/NB05_time_series_and_ecg_ai.ipynb#scrollTo=stop-3-3-basics) · [Prompt and application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-05/NB05_time_series_and_ecg_ai.ipynb#scrollTo=stop-3-3-prompt) · [Ready application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-05/NB05_time_series_and_ecg_ai.ipynb#scrollTo=stop-3-3-app) | 1 hour 25 minutes |
| 9 | [Topic 9: An overview of FDA- and CE-approved ECG AI products](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-05/lecture.html#topic-9) |  |  | 15 minutes |
| 10 | [Topic 10: Reviewing a pipeline written by an AI tool](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-05/lecture.html#topic-10) | [Part E](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-05/lab.html#part-e) |  | 25 minutes |
| 11 | Self-assessment, reflection and export of the learning log | [The tab *Check yourself*](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-05/lab.html#check) | | 20 minutes |
| | **Total without the weekly project** | | | **7 hours** |
| 12 | [Weekly project](#weekly-project-rhythm-and-stemi-alarm) | | [Project in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-05/NB05_time_series_and_ecg_ai.ipynb#scrollTo=project) · [Project prompt](PROMPTS.md#weekly-project-rhythm-and-stemi-alarm) | about 3 hours |

## Data sets of the week

The week uses three data sets. The lecture page presents each of them, with tables that show its contents, in a data box at the place where it is first used; the names in the first column lead to these boxes. The files of PTB-XL are not kept in the repository: The Python notebook downloads them from PhysioNet. The files of the two data sets of the virtual clinic are in the repository.

| Data set | Type and size | Where it is used | Files | License |
|---|---|---|---|---|
| [PTB-XL](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-05/lecture.html#data-ptbxl) | Real patients; 8,737 of the 21,799 records of 18,869 patients, from folds 1, 2, 9 and 10; 10-second 12-lead ECGs at 100 Hz | Topics 1-7 (Stops 1 and 2, Applications 3.1 and 3.2) and the weekly project | [Its page on PhysioNet](https://physionet.org/content/ptb-xl/1.0.3/) | CC BY 4.0 |
| [Four inpatients of the virtual clinic](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-05/lecture.html#data-ward) | Synthetic; four patients with their 10-second 12-lead ECGs at 500 Hz | Topic 7 (Application 3.2) | [data/virtual-clinic/ward.csv](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/data.html?f=data/virtual-clinic/ward.csv) and [four files of the ecg folder](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/data.html?f=data/virtual-clinic/ecg) | CC BY 4.0 |
| [The Holter recording of patient VC-0128](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-05/lecture.html#data-holter) | Synthetic; 104,314 beats of a 24-hour recording, its events and four strips of lead II | Topic 8 (Application 3.3) | [data/virtual-clinic/holter/](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/data.html?f=data/virtual-clinic/holter) | CC BY 4.0 |

<table>
<tr><td width="50%"><img src="screenshots/lab_part_a_rr_rule.png" alt="Interactive lab, Part A: The histogram shows the coefficient of variation of the RR intervals of the 2,198 records of the test fold of PTB-XL, AF in red and the others in blue. The panel gives the alarms, the sensitivity, the specificity and the positive predictive value at the chosen threshold." width="100%"></td><td width="50%"><img src="screenshots/notebook_holter_rr.png" alt="Python notebook, Stop 3, Application 3.3, Ready application: the RR intervals of the 24-hour Holter recording of patient VC-0128. The orange areas mark the episodes of AF, the grey areas the electrode noise." width="100%"></td></tr>
<tr><td>Interactive lab, Part A: The histogram shows the coefficient of variation of the RR intervals of the 2,198 records of the test fold of PTB-XL, AF in red and the others in blue. The panel gives the alarms, the sensitivity, the specificity and the positive predictive value at the chosen threshold.</td><td>Python notebook, Stop 3, Application 3.3, Ready application: the RR intervals of the 24-hour Holter recording of patient VC-0128. The orange areas mark the episodes of AF, the grey areas the electrode noise.</td></tr>
<tr><td width="50%"><img src="screenshots/lab_part_d_st.png" alt="Interactive lab, Part D: the median beats of the twelve leads of record 13913 with the PR level and the J point. The panel gives the ST deviation of each lead, the leads that reach their cut-points and the anterior and lateral groups in which the alarm fires." width="100%"></td><td width="50%"><img src="figures/w05_scene.png" alt="Lecture page, 3D scene: the ST injury vector of an anterior infarction and its projections on the twelve leads. The leads that reach their cut-points are red, and those with a depression of 0.5 mm or more are blue." width="100%"></td></tr>
<tr><td>Interactive lab, Part D: the median beats of the twelve leads of record 13913 with the PR level and the J point. The panel gives the ST deviation of each lead, the leads that reach their cut-points and the anterior and lateral groups in which the alarm fires.</td><td>Lecture page, 3D scene: the ST injury vector of an anterior infarction and its projections on the twelve leads. The leads that reach their cut-points are red, and those with a depression of 0.5 mm or more are blue.</td></tr>
</table>

## Weekly project: Rhythm and STEMI alarm

At stage 5 of the virtual clinic, the ECG room reads rhythms and gives a STEMI alarm. The project builds the room as one application that brings together the topics of the week. The convolutional network of Topic 2 reads the rhythm of the 4,381 records of folds 9 and 10 of PTB-XL, a threshold chosen on fold 9 turns the probability of AF into a decision, and the STEMI alarm measures the ST deviation at the J point of the median beat of each record and applies the criteria of the universal definition. The alarm is compared with the acute infarctions, the records whose stage of infarction is Stadium I or Stadium I-II. The screen of the room is a small interface in the Python notebook: A record is chosen from a list, and the screen shows the median beat of the 12 leads, the ST deviations, the decision of the alarm and the probability of AF of the network.

> **The case of the week.** Record 13913 of the test fold of PTB-XL belongs to a man of 68 years. The cardiologists who read it described a sinus tachycardia, a first-degree atrioventricular block and Q waves in V2 and V3; the ST segments are elevated in I, II, aVL and V2 to V6 and depressed in III. The findings are consistent with a recent anterior and lateral myocardial infarction. Which rhythm should the program report, should it give a STEMI alarm, and how often is such an alarm right on the other records of the same folds?

<p align="center"><img src="figures/w05_story.png" alt="The case of the week in the chest pain unit" width="100%"></p>

*The 3D animation in the [weekly project of the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-05/lecture.html#weekly-project) follows the case step by step.*

**What is to be done?** Build the application of the ECG room with the project prompt of the Python notebook, or step by step with the code of Applications 1.2, 2.1 and 3.1, and run it. Then answer four questions in a report of one or two pages written with the [report template](../templates/Report_Template.docx): What are the sensitivity, specificity and positive predictive value of the alarm against the acute infarctions? Which statements do the false alarms come from, and what do the median beats of the missed infarctions show? How do larger or smaller cut-points change the sensitivity and the positive predictive value, and which point would you choose for a chest pain unit? How does leaving out the records in which the criteria do not apply change the result, and what should be reported for record 13913? Add the AI usage log of the week.

**What is to be submitted?** The Python notebook with the code and the outputs of the project, the report and the AI usage log are submitted. Figures with ECGs of PTB-XL carry the credit "PTB-XL, CC BY 4.0".

**Prompt and code.** The prompt of the project is in [PROMPTS.md](PROMPTS.md#weekly-project-rhythm-and-stemi-alarm), and the complete code of the project is in a collapsed cell at the end of the Python notebook. [Open the project in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-05/NB05_time_series_and_ecg_ai.ipynb#scrollTo=project).

**Submission.** The weekly project is sent by e-mail to utkukose@sdu.edu.tr or utkukose@gmail.com before the session of Week 6. The e-mail holds the files named under "What is to be submitted?" and the learning log exported from the interactive lab. The weekly projects make up 40 percent of the assessment; the criteria are in the syllabus.

## Learning outcomes

By the end of the week, participants are expected to model an ECG as a time series, to explain its sampling frequency and its labels, and to keep the records of one patient in one set. They should be able to detect AF with a rule from the RR intervals, to explain one-dimensional convolution and its receptive field, and to tell AF, VT and SVT apart by the regularity of the RR intervals, the width of the QRS complex and the P waves. They should be able to explain how the gates of an LSTM and a GRU capture temporal dependencies, and to judge a multi-label network label by label, with thresholds chosen on a validation set, as in the nine classes of the PhysioNet 2020 Challenge. They should be able to measure the ST segment on a median beat, to apply the criteria of ST elevation of the universal definition as an alarm and to judge its false alarms, to compute a risk score for QTc prolongation and to read a 24-hour recording in windows. Finally, they should be able to name what the approval of an ECG product covers and to review a pipeline written by an AI tool.

## Training flow of the session

The four hours of the session follow the plan below, in the order of the topics.

| Time | Activity |
|---|---|
| 0:00-0:10 | The stage of the virtual clinic is introduced briefly. The Python notebook is opened in Google Colab, and its setup cell is run. |
| 0:10-0:20 | Topic 1 presents the ECG as a time series, the sampling frequency and the folds of PTB-XL. |
| 0:20-0:45 | Topic 2 presents the rule for AF from the RR intervals, one-dimensional convolution and the features that tell AF, VT and SVT apart. Parts A and B of the interactive lab follow. |
| 0:45-1:25 | Topic 3 presents how the gates of an LSTM and a GRU capture temporal dependencies. The three applications of Stop 1 of the Python notebook follow. |
| 1:25-1:40 | Topic 4 presents multi-label classification and the choice of the threshold of each label on the validation fold. Part C of the interactive lab follows. |
| 1:40-2:00 | Topic 5 presents the mini project on the nine classes of the PhysioNet 2020 Challenge. The two applications of Stop 2 of the Python notebook follow. |
| 2:00-2:10 | A break is given. |
| 2:10-2:30 | Topic 6 presents the median beat, the J point and the ST criteria of the universal definition, with the 3D scene of the ST injury vector. Part D of the interactive lab follows. |
| 2:30-2:45 | Topic 7 presents the measurement of the QT interval, the corrections of Bazett and Fridericia and a risk score for QTc prolongation. |
| 2:45-3:20 | Topic 8 presents the reading of a 24-hour Holter recording in windows, the AF burden and the false alarms. The three applications of Stop 3 of the Python notebook follow. |
| 3:20-3:30 | Topic 9 gives an overview of FDA- and CE-approved ECG AI products. |
| 3:30-3:50 | Topic 10 presents the review of a pipeline written by an AI tool and the paper of the week. Part E of the interactive lab follows. |
| 3:50-4:00 | The weekly project, the rhythm and STEMI alarm of the ECG room, is introduced. |

## With your own data

The Python notebook closes with a section on running the methods of the week on ECGs of your own institution: the export of the ECGs from an ECG management system to a CSV file, the sampling frequency, the unit of the values, the order of the leads and the resampling of a record to 100 Hz. Real patient data are processed only on the computer of the institution; they are never uploaded to Colab, to another cloud service or to an AI tool. [Open the section in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-05/NB05_time_series_and_ecg_ai.ipynb#scrollTo=own-data).

## Optional research assignment

Search PubMed for one study, published in 2020 or later, that detected atrial fibrillation or an acute myocardial infarction automatically on ECGs and compared the algorithm with cardiologists. Summarise it in half a page: the patients, the hospitals and the devices, the reference and how many readers gave it, the sensitivity, the specificity and the positive predictive value, the prevalence in the test set, and whether the test came from another hospital. The three questions of [the paper of the week](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-05/lecture.html#the-paper-of-the-week) can guide the summary. The assignment is not graded.

## Next week

**[Week 6: NLP and clinical text mining](../../en/week-06/README.md)**

---

<div align="center">

**Prof. Dr. Utku Kose**

Full Professor, Department of Computer Engineering, Süleyman Demirel University, Isparta, Türkiye<br>
Founding Director, Artificial Intelligence Application and Research Center (AIARC / YAZEM), Süleyman Demirel University<br>
Head of the Computer Science Division, Department of Computer Engineering, Süleyman Demirel University<br>
Additional affiliations: University of North Dakota (USA), Universidad Panamericana (Mexico City, Mexico), Vel Tech University (Chennai, India)<br>
IEEE Senior Member, ACM Professional Member

[ORCID 0000-0002-9652-6415](https://orcid.org/0000-0002-9652-6415) | [utkukose.com](https://www.utkukose.com) | [github.com/utkukose](https://github.com/utkukose)

[utkukose@sdu.edu.tr](mailto:utkukose@sdu.edu.tr) | [utku.kose@und.edu](mailto:utku.kose@und.edu) | [ukose@up.edu.mx](mailto:ukose@up.edu.mx) | [utkukose@gmail.com](mailto:utkukose@gmail.com)

*First version: November 2026. Content CC BY 4.0, code MIT.*

</div>
