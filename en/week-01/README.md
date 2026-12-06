> **Türkçe:** Bu eğitim Türkçe yürütülmektedir. **[Bu haftanın Türkçe sayfasına geçiniz](../../tr/hafta-01/README.md)**

<div align="center">

# Week 1: Python and cardiology data basics

**Artificial Intelligence with Python: A Hands-on Training Program for Cardiologists**<br>
Turkish Society of Cardiology

*The virtual clinic, stage 1: Patient registry and ECG laboratory*

[Course home](../../README.md) · [Syllabus](../../SYLLABUS.md) · [Setup](../../SETUP.md) · [Türkçe](../../tr/hafta-01/README.md)

</div>

To start the week directly, **[open the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-01/lecture.html)**. The materials, the order of the topics and the weekly project of the week are described below.

## About the week

This week starts from the first lines of Python and ends with a program that measures an electrocardiogram (ECG) automatically. The first topics work with tables: the patient registry of the virtual cardiology clinic, with 500 synthetic patients, and the Cleveland data of the UCI Heart Disease collection. The later topics treat the ECG as data: They read the synthetic ECGs of the virtual clinic and then real recordings of PhysioNet, find the R peaks, compute the heart rate variability, draw the 12 leads and measure the intervals with NeuroKit2. Each topic is applied at a stop of the Python notebook, step by step in Python or with a ready prompt for an artificial intelligence (AI) tool. In the weekly project, the patient registry and the ECG laboratory of the virtual clinic open.

The session lasts 4 hours. About 3 hours should be set aside for the weekly project.

## Materials

| Material | Link | What it is for |
|---|---|---|
| **Lecture page** | [Open the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-01/lecture.html) | The teaching of the eight topics of the week. The boxes in the topics lead to the parts of the interactive lab, and the stop boxes lead to the applications in the Python notebook. |
| **Formula guide** | [Open the formula guide](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-01/formulas.html) | Every formula of the lecture page in more detail: what it computes, how it is derived and its sources, with a calculator that solves it step by step with numbers. The button below each formula on the lecture page opens its section. |
| **Interactive lab** | [Open the interactive lab](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-01/lab.html) | Parts A to E, without code. The self-assessment, the reflection and the learning log are in the lab too. |
| **Python notebook** | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-01/NB01_python_and_ecg_basics.ipynb)<br>[Download for Jupyter Notebook (zip)](https://github.com/utkukose/ai-cardiology-tkd-NB-lecture/raw/main/en/week-01/NB01_python_and_ecg_basics.zip) | The six applications of the three stops and the weekly project of the week are worked here. Each application has three parts: Python basics, Prompt and application, and Ready application. The Python notebook runs in Google Colab with nothing to install, or on your own computer as described on the [setup page](../../SETUP.md). |
| **Prompts** | [PROMPTS.md](PROMPTS.md) | Every prompt of the Python notebook, with the fix prompt. On GitHub, each prompt has a copy button. |
| **PDF lecture notes** | [Week01_Lecture_Notes.pdf](Week01_Lecture_Notes.pdf) | The printable version of the lecture page. |

## Flow of the week

Each topic is read on the lecture page, and the part of the interactive lab that belongs to it, if there is one, is done. The applications of the topics are worked at stops in the Python notebook that bring several topics together: Each stop comes after the topics it gathers on the lecture page and holds their applications in order. Each application has three parts, and each part opens with a button of its own colour in the stop boxes of the lecture page. In <img src="../../assets/readme/button_basics_en.png" alt="1 · Python basics" height="32" align="absmiddle">, the Python of the application is learned with small examples. In <img src="../../assets/readme/button_prompt_en.png" alt="2 · Prompt and application" height="32" align="absmiddle">, an AI tool writes the code of the application from a prepared prompt. <img src="../../assets/readme/button_ready_en.png" alt="3 · Ready application" height="32" align="absmiddle"> gives the complete code of the application step by step. Each part starts with a cell that downloads and reads its own data, so every part can be run on its own. The times below are for a participant who works through the week alone.

| Step | Lecture page | Interactive lab | Python notebook | Time |
|---|---|---|---|---|
| 1 | [Topic 1: Anaconda, Jupyter Notebook and the first lines of Python](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-01/lecture.html#topic-1) |  |  | 15 minutes |
| 2 | [Topic 2: Patient tables with pandas and a first cardiological plot with Matplotlib](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-01/lecture.html#topic-2) |  |  | 15 minutes |
| 3 | [Topic 3: Mini project: Loading the Kaggle Heart Disease data set, statistical summary and visualisation](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-01/lecture.html#topic-3) |  | **[Stop 1: Mini project: The Kaggle Heart Disease data set](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-01/NB01_python_and_ecg_basics.ipynb#scrollTo=stop-1)**<br>1.1 [The first lines of Python](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-01/NB01_python_and_ecg_basics.ipynb#scrollTo=stop-1-1): [Python basics](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-01/NB01_python_and_ecg_basics.ipynb#scrollTo=stop-1-1-basics) · [Prompt and application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-01/NB01_python_and_ecg_basics.ipynb#scrollTo=stop-1-1-prompt) · [Ready application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-01/NB01_python_and_ecg_basics.ipynb#scrollTo=stop-1-1-app)<br>1.2 [The patient registry of the virtual clinic](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-01/NB01_python_and_ecg_basics.ipynb#scrollTo=stop-1-2): [Python basics](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-01/NB01_python_and_ecg_basics.ipynb#scrollTo=stop-1-2-basics) · [Prompt and application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-01/NB01_python_and_ecg_basics.ipynb#scrollTo=stop-1-2-prompt) · [Ready application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-01/NB01_python_and_ecg_basics.ipynb#scrollTo=stop-1-2-app)<br>1.3 [Mini project with the Cleveland data](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-01/NB01_python_and_ecg_basics.ipynb#scrollTo=stop-1-3): [Python basics](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-01/NB01_python_and_ecg_basics.ipynb#scrollTo=stop-1-3-basics) · [Prompt and application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-01/NB01_python_and_ecg_basics.ipynb#scrollTo=stop-1-3-prompt) · [Ready application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-01/NB01_python_and_ecg_basics.ipynb#scrollTo=stop-1-3-app) | 1 hour 20 minutes |
| 4 | [Topic 4: The ECG as data](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-01/lecture.html#topic-4) | [Part A](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-01/lab.html#part-a) · [Part B](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-01/lab.html#part-b) · [Part C](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-01/lab.html#part-c) | **[Stop 2: The ECG as data](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-01/NB01_python_and_ecg_basics.ipynb#scrollTo=stop-2)**<br>2.1 [The ECG of patient VC-0317](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-01/NB01_python_and_ecg_basics.ipynb#scrollTo=stop-2-1): [Python basics](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-01/NB01_python_and_ecg_basics.ipynb#scrollTo=stop-2-1-basics) · [Prompt and application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-01/NB01_python_and_ecg_basics.ipynb#scrollTo=stop-2-1-prompt) · [Ready application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-01/NB01_python_and_ecg_basics.ipynb#scrollTo=stop-2-1-app) | 1 hour 10 minutes |
| 5 | [Topic 5: PhysioNet, MIT-BIH and the wfdb library](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-01/lecture.html#topic-5) |  |  | 15 minutes |
| 6 | [Topic 6: R-peak detection and heart rate variability](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-01/lecture.html#topic-6) | [Part D](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-01/lab.html#part-d) |  | 20 minutes |
| 7 | [Topic 7: Visualising the 12 leads and the automatic measurement of the intervals](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-01/lecture.html#topic-7) |  |  | 15 minutes |
| 8 | [Topic 8: Working with an AI tool: Checking the code](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-01/lecture.html#topic-8) | [Part E](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-01/lab.html#part-e) | **[Stop 3: Real records](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-01/NB01_python_and_ecg_basics.ipynb#scrollTo=stop-3)**<br>3.1 [Record 100 of MIT-BIH](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-01/NB01_python_and_ecg_basics.ipynb#scrollTo=stop-3-1): [Python basics](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-01/NB01_python_and_ecg_basics.ipynb#scrollTo=stop-3-1-basics) · [Prompt and application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-01/NB01_python_and_ecg_basics.ipynb#scrollTo=stop-3-1-prompt) · [Ready application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-01/NB01_python_and_ecg_basics.ipynb#scrollTo=stop-3-1-app)<br>3.2 [The 12 leads and the automatic measurement](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-01/NB01_python_and_ecg_basics.ipynb#scrollTo=stop-3-2): [Python basics](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-01/NB01_python_and_ecg_basics.ipynb#scrollTo=stop-3-2-basics) · [Prompt and application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-01/NB01_python_and_ecg_basics.ipynb#scrollTo=stop-3-2-prompt) · [Ready application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-01/NB01_python_and_ecg_basics.ipynb#scrollTo=stop-3-2-app) | 1 hour 5 minutes |
| 9 | Self-assessment, reflection and the export of the learning log | [Tab *Check yourself*](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-01/lab.html#check) | | 20 minutes |
| | **Total without the weekly project** | | | **5 hours 15 minutes** |
| 10 | [Weekly project](#weekly-project-the-ecg-laboratory) | | [Project in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-01/NB01_python_and_ecg_basics.ipynb#scrollTo=project) · [Project prompt](PROMPTS.md#weekly-project-the-ecg-laboratory) | about 3 hours |

## Data sets of the week

The week uses five data sets. The lecture page presents each of them, with tables that show its contents, in a data box at the place where it is first used; the names in the first column lead to these boxes.

| Data set | Type and size | Where it is used | Files | License |
|---|---|---|---|---|
| [The patient registry of the virtual clinic](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-01/lecture.html#data-registry) | Synthetic; 500 patients, 33 columns | Topic 2 (Application 1.2); reference values in Topics 4 and 7 (Applications 2.1 and 3.2) and in the weekly project | [data/virtual-clinic/registry.csv](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/data.html?f=data/virtual-clinic/registry.csv) | CC BY 4.0 |
| [The Cleveland data of the UCI Heart Disease collection](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-01/lecture.html#data-cleveland) | Real patients; 303 patients, 14 columns | Topic 3 (Application 1.3) | [data/uci-heart-disease/processed.cleveland.data](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/data.html?f=data/uci-heart-disease/processed.cleveland.data) | CC BY 4.0 |
| [The ECG files of the virtual clinic](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-01/lecture.html#data-ecg) | Synthetic; 24 patients, 12 leads, 500 Hz, 10 s | Topic 4 (Application 2.1), Topic 7 (Application 3.2) and the weekly project | [data/virtual-clinic/ecg](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/data.html?f=data/virtual-clinic/ecg) | CC BY 4.0 |
| [Record 100 of the MIT-BIH Arrhythmia Database](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-01/lecture.html#data-mitdb100) | Real patient; 2 channels, 360 Hz, 30 min, beat labels | Topics 5 and 6 (Application 3.1) | [data/physionet/mitdb](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/data.html?f=data/physionet/mitdb) | ODC-By 1.0 |
| [Record s0010_re of the PTB Diagnostic ECG Database](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-01/lecture.html#data-ptb) | Real patient; 15 signals, 1,000 Hz, 38.4 s | Topic 7 (Application 3.2) | [data/physionet/ptbdb/patient001](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/data.html?f=data/physionet/ptbdb/patient001) | ODC-By 1.0 |

<table>
<tr><td width="50%"><img src="screenshots/lab_part_b_heart_vector.png" alt="Interactive lab, Part B: The heart vector of patient VC-0317 stands inside a 3D torso, and the bars show its projections on the twelve leads. The calculation of lead V1 is followed step by step." width="100%"></td><td width="50%"><img src="screenshots/notebook_12lead_ecg.png" alt="Python notebook, Stop 3, Application 3.2, Python basics: The 12-lead ECG of patient VC-0317 is drawn in the standard layout on the grid of ECG paper." width="100%"></td></tr>
<tr><td>Interactive lab, Part B: The heart vector of patient VC-0317 stands inside a 3D torso, and the bars show its projections on the twelve leads. The calculation of lead V1 is followed step by step.</td><td>Python notebook, Stop 3, Application 3.2, Python basics: The 12-lead ECG of patient VC-0317 is drawn in the standard layout on the grid of ECG paper.</td></tr>
<tr><td width="50%"><img src="screenshots/lab_part_c_calipers.png" alt="Interactive lab, Part C: Two lines of the digital calipers measure an interval on lead II of VC-0317, and the steps below compute the heart rate and both QTc values." width="100%"></td><td width="50%"><img src="figures/w01_scene.png" alt="Lecture page, 3D scene of the weekly project: One beat of VC-0317 as a vector. The heart vector sweeps through the beat while the chosen lead is drawn beside it." width="100%"></td></tr>
<tr><td>Interactive lab, Part C: Two lines of the digital calipers measure an interval on lead II of VC-0317, and the steps below compute the heart rate and both QTc values.</td><td>Lecture page, 3D scene of the weekly project: One beat of VC-0317 as a vector. The heart vector sweeps through the beat while the chosen lead is drawn beside it.</td></tr>
</table>

## Weekly project: The ECG laboratory

At stage 1 of the virtual clinic, the patient registry and the ECG laboratory open. On the list of the laboratory for the day are the 24 consecutive patients VC-0301 to VC-0324, and every ECG needs a report with its heart rate, PR, QRS and QT. The project builds this laboratory as one application that brings the topics of the week together: The ECG files are read with pandas, NeuroKit2 finds the R peaks and measures the intervals, the QT is corrected for the heart rate, and the Bland-Altman analysis compares the automatic values with the reference values of the registry. The screen of the laboratory is a small interface in the Python notebook: A patient is chosen from a list, and the screen shows the report and the 12 leads.

> **The case of the week.** VC-0317, a 67-year-old woman, comes to the outpatient clinic with palpitations that began after a change in her medication. The automatic report of her ECG reads a QT of 391 ms at 85 bpm and a QTc of 465 ms, marked as prolonged. Is the QTc prolonged?

<p align="center"><img src="figures/w01_story.png" alt="The case of the week in the ECG laboratory" width="100%"></p>

*The 3D animation in the [weekly project of the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-01/lecture.html#weekly-project) follows the case step by step.*

**What is to be done?** Build the application of the ECG laboratory with the project prompt of the Python notebook, or step by step with the code of the stops, and run it. Then answer four questions in a report of one or two pages written with the [report template](../templates/Report_Template.docx): What are the bias and the limits of agreement of PR, QRS and QT against the reference? For which patients do the flags of the automatic values differ from those of the reference, and why? Is the QTc of VC-0317 prolonged? Which ECGs could the program not measure, and how should the laboratory report them? Add the AI usage log of the week.

**What is to be submitted?** The Python notebook with the code and the outputs of the project, the report and the AI usage log are submitted.

**Prompt and code.** The prompt of the project is in [PROMPTS.md](PROMPTS.md#weekly-project-the-ecg-laboratory), and the complete code of the project is in a collapsed cell at the end of the Python notebook. [Open the project in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-01/NB01_python_and_ecg_basics.ipynb#scrollTo=project).

**Submission.** The weekly project is sent by e-mail to utkukose@sdu.edu.tr or utkukose@gmail.com before the session of Week 2. The e-mail holds the files named under "What is to be submitted?" and the learning log exported from the interactive lab. The weekly projects make up 40 percent of the assessment; the criteria are in the syllabus.

## Learning outcomes

By the end of the week, participants are expected to open a Python notebook in Google Colab or in Jupyter Notebook and to write and explain the first lines of Python: variables, lists, loops, conditions and functions. They should be able to read a patient table with pandas, to select, count, group and summarise its columns and to draw a histogram and box plots with Matplotlib, as in the mini project with the Cleveland data. They should be able to treat an ECG as a table of numbers, to explain sampling, the heart vector, the leads, Einthoven's law and the intervals PR, QRS and QT, and to correct the QT with the formulas of Bazett and Fridericia. They should be able to read a PhysioNet record with the wfdb library, to find the R peaks with NeuroKit2 and judge them by sensitivity and positive predictive value, and to compute SDNN and RMSSD from the NN intervals. Finally, they should be able to draw the 12 leads in the standard layout, to measure the intervals automatically, to compare them with a reference by the Bland-Altman analysis and to check code written by an AI tool with the code safety checklist.

## Training flow of the session

The four hours of the session follow the plan below, in the order of the topics.

| Time | Activity |
|---|---|
| 0:00-0:10 | The course and the virtual clinic are introduced briefly. The Python notebook is opened in Google Colab, and its setup cell is run. |
| 0:10-1:00 | Topic 1 presents Anaconda, Jupyter Notebook, the use of an AI tool and the first lines of Python. |
| 1:00-1:25 | Topic 2 presents the patient registry of the virtual clinic, patient tables with pandas and a first plot with Matplotlib. |
| 1:25-2:00 | Topic 3 is the mini project with the Cleveland data of the UCI Heart Disease collection. The three applications of Stop 1 of the Python notebook follow. |
| 2:00-2:10 | A break is given. |
| 2:10-2:50 | Topic 4 presents the ECG as data: sampling, the heart vector, the intervals and the correction of the QT. Parts A, B and C of the interactive lab and Stop 2 follow. |
| 2:50-3:00 | Topic 5 presents PhysioNet, the MIT-BIH database and the wfdb library. |
| 3:00-3:15 | Topic 6 presents R-peak detection with NeuroKit2 and the heart rate variability. Part D of the interactive lab follows. |
| 3:15-3:25 | Topic 7 presents the 12 leads in the standard layout and the automatic measurement of the intervals. |
| 3:25-3:35 | Topic 8 presents the code safety checklist for code written by an AI tool. Part E of the interactive lab follows. |
| 3:35-3:50 | The two applications of Stop 3 of the Python notebook are worked. |
| 3:50-4:00 | The weekly project, the ECG laboratory, is introduced. |

## With your own data

The Python notebook closes with a section on running the applications of the week on ECGs of your own institution: the export of the raw signals from the electrocardiograph, the sampling frequency and the unit of the values, and the reading of the file. Real patient data are processed only on the computer of the institution; they are never uploaded to Colab, to another cloud service or to an AI tool. [Open the section in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-01/NB01_python_and_ecg_basics.ipynb#scrollTo=own-data).

## Optional research assignment

Search PubMed for one study, published in 2023 or later, that tested an AI model for the 12-lead ECG on data from a hospital other than the one where the model was developed. Summarise it in half a page: the population, the reference standard, the measure of performance and one limitation. The three questions of [the paper of the week](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-01/lecture.html#the-paper-of-the-week) can guide the summary. The assignment is not graded.

## Next week

**[Week 2: Machine learning fundamentals](../../en/week-02/README.md)**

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
