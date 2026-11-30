> **Türkçe:** Bu eğitim Türkçe yürütülmektedir. **[Bu haftanın Türkçe sayfasına geçiniz](../../tr/hafta-08/README.md)**

<div align="center">

# Week 8: Multimodal artificial intelligence and data fusion

**Artificial Intelligence with Python: A Hands-on Training Program for Cardiologists**<br>
Turkish Society of Cardiology

*The virtual clinic, stage 8: The heart team*

[Course home](../../README.md) · [Syllabus](../../SYLLABUS.md) · [Setup](../../SETUP.md) · [Türkçe](../../tr/hafta-08/README.md)

</div>

To start the week directly, **[open the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-08/lecture.html)**. The materials, the order of the topics and the weekly project of the week are described below.

## About the week

This week is about bringing together, in one decision, the modalities that the earlier weeks treated one at a time. The topics start with a comparison of early, late and hybrid fusion. The clinical table, troponin, the echocardiogram, the median beat of the ECG and the triage note are turned into numbers each in its own way, the modalities are treated as tokens in an attention-based network, and the clinical reality of missing modalities is examined. In the mini project, a model of heart failure risk is built from the ECG signal, the echocardiogram and the laboratory values of the patients in the registry of the virtual clinic. The second part of the week covers the design of an AI model as an alternative to SCORE2 and Framingham, the HEART score and an early warning model at arrival for suspected acute coronary syndrome (ACS), the fusion of biomarkers, clinical variables and imaging, and the importance of calibration and confidence intervals; a fusion pipeline written by an AI tool is also reviewed with seven questions. Each topic is applied at a stop of the Python notebook, step by step in Python or with a ready prompt for an artificial intelligence (AI) tool. In the weekly project, the chest pain unit of the virtual clinic becomes a heart team, and a real-time triage scenario decides the presentations at arrival and after one hour.

The session lasts 4 hours. About 3 hours should be set aside for the weekly project.

## Materials

| Material | Link | What it is for |
|---|---|---|
| **Lecture page** | [Open the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-08/lecture.html) | The teaching of the ten topics of the week. The boxes at the end of a topic lead to its part of the interactive lab and to its stop in the Python notebook. |
| **Interactive lab** | [Open the interactive lab](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-08/lab.html) | Parts A to E, without code. The self-assessment, the reflection and the learning log are in the lab too. |
| **Python notebook** | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-08/NB08_multimodal_ai_and_data_fusion.ipynb)<br>[Download for Jupyter Notebook (zip)](https://github.com/utkukose/ai-cardiology-tkd-NB-lecture/raw/main/en/week-08/NB08_multimodal_ai_and_data_fusion.zip) | The eight stops and the weekly project of the week are worked here. Each stop has three parts: Python basics, Prompt and application, and Ready application. |
| **Prompts** | [PROMPTS.md](PROMPTS.md) | Every prompt of the Python notebook, with the fix prompt. On GitHub, each prompt has a copy button. |
| **PDF lecture notes** | [Week08_Lecture_Notes.pdf](Week08_Lecture_Notes.pdf) | The printable version of the lecture page. |

## Flow of the week

Each topic is read on the lecture page. Then the part of the interactive lab that belongs to it is done, and the topic is applied at its stop in the Python notebook. Each stop has three parts. In **Python basics**, the Python of the stop is learned with small examples. In **Prompt and application**, an AI tool writes the code of the application from a prepared prompt. **Ready application** gives the complete code of the application step by step. Each part starts with a cell that downloads and reads its own data, so every part can be run on its own. Topic 6 has no stop; the design of an alternative to SCORE2 and Framingham is worked with the table and the examples of the lecture page. The times below are for a participant who works through the week alone.

| Step | Lecture page | Interactive lab | Python notebook | Time |
|---|---|---|---|---|
| 1 | [Topic 1: Early fusion vs late fusion vs hybrid fusion](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-08/lecture.html#topic-1) | [Part A](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-08/lab.html#part-a) | **[Stop 1: The chest pain unit and early and late fusion of three modalities](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-08/NB08_multimodal_ai_and_data_fusion.ipynb#scrollTo=stop-1)**<br>[Python basics](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-08/NB08_multimodal_ai_and_data_fusion.ipynb#scrollTo=stop-1-basics) · [Prompt and application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-08/NB08_multimodal_ai_and_data_fusion.ipynb#scrollTo=stop-1-prompt) · [Ready application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-08/NB08_multimodal_ai_and_data_fusion.ipynb#scrollTo=stop-1-app) | 45 minutes |
| 2 | [Topic 2: Combining different data types in one model](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-08/lecture.html#topic-2) |  | **[Stop 2: Five kinds of data, five models: Tables, numbers, text and the ECG signal](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-08/NB08_multimodal_ai_and_data_fusion.ipynb#scrollTo=stop-2)**<br>[Python basics](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-08/NB08_multimodal_ai_and_data_fusion.ipynb#scrollTo=stop-2-basics) · [Prompt and application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-08/NB08_multimodal_ai_and_data_fusion.ipynb#scrollTo=stop-2-prompt) · [Ready application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-08/NB08_multimodal_ai_and_data_fusion.ipynb#scrollTo=stop-2-app) | 45 minutes |
| 3 | [Topic 3: Attention-based fusion mechanisms](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-08/lecture.html#topic-3) | [Part B](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-08/lab.html#part-b) | **[Stop 3: Attention-based fusion: Modalities as tokens](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-08/NB08_multimodal_ai_and_data_fusion.ipynb#scrollTo=stop-3)**<br>[Python basics](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-08/NB08_multimodal_ai_and_data_fusion.ipynb#scrollTo=stop-3-basics) · [Prompt and application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-08/NB08_multimodal_ai_and_data_fusion.ipynb#scrollTo=stop-3-prompt) · [Ready application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-08/NB08_multimodal_ai_and_data_fusion.ipynb#scrollTo=stop-3-app) | 45 minutes |
| 4 | [Topic 4: Handling missing data: Clinical reality](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-08/lecture.html#topic-4) |  | **[Stop 4: Missing modalities: The second troponin and the bedside echocardiogram](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-08/NB08_multimodal_ai_and_data_fusion.ipynb#scrollTo=stop-4)**<br>[Python basics](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-08/NB08_multimodal_ai_and_data_fusion.ipynb#scrollTo=stop-4-basics) · [Prompt and application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-08/NB08_multimodal_ai_and_data_fusion.ipynb#scrollTo=stop-4-prompt) · [Ready application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-08/NB08_multimodal_ai_and_data_fusion.ipynb#scrollTo=stop-4-app) | 40 minutes |
| 5 | [Topic 5: Mini project: Heart failure risk classification with a fusion model of the ECG signal, echocardiography and laboratory values](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-08/lecture.html#topic-5) |  | **[Stop 5: Mini project: Heart failure risk from the ECG signal, the echocardiogram and the laboratory](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-08/NB08_multimodal_ai_and_data_fusion.ipynb#scrollTo=stop-5)**<br>[Python basics](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-08/NB08_multimodal_ai_and_data_fusion.ipynb#scrollTo=stop-5-basics) · [Prompt and application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-08/NB08_multimodal_ai_and_data_fusion.ipynb#scrollTo=stop-5-prompt) · [Ready application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-08/NB08_multimodal_ai_and_data_fusion.ipynb#scrollTo=stop-5-app) | 50 minutes |
| 6 | [Topic 6: Designing an AI model as an alternative to SCORE2 and Framingham](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-08/lecture.html#topic-6) |  |  | 20 minutes |
| 7 | [Topic 7: An early warning model for suspected ACS](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-08/lecture.html#topic-7) | [Part D](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-08/lab.html#part-d) | **[Stop 6: The HEART score and the early warning model at arrival](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-08/NB08_multimodal_ai_and_data_fusion.ipynb#scrollTo=stop-6)**<br>[Python basics](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-08/NB08_multimodal_ai_and_data_fusion.ipynb#scrollTo=stop-6-basics) · [Prompt and application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-08/NB08_multimodal_ai_and_data_fusion.ipynb#scrollTo=stop-6-prompt) · [Ready application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-08/NB08_multimodal_ai_and_data_fusion.ipynb#scrollTo=stop-6-app) | 45 minutes |
| 8 | [Topic 8: Fusion of biomarkers, clinical variables and imaging](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-08/lecture.html#topic-8) |  | **[Stop 7: Biomarker, clinical table and imaging: Fusion against the HEART score](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-08/NB08_multimodal_ai_and_data_fusion.ipynb#scrollTo=stop-7)**<br>[Python basics](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-08/NB08_multimodal_ai_and_data_fusion.ipynb#scrollTo=stop-7-basics) · [Prompt and application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-08/NB08_multimodal_ai_and_data_fusion.ipynb#scrollTo=stop-7-prompt) · [Ready application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-08/NB08_multimodal_ai_and_data_fusion.ipynb#scrollTo=stop-7-app) | 45 minutes |
| 9 | [Topic 9: The importance of calibration and confidence intervals](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-08/lecture.html#topic-9) | [Part C](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-08/lab.html#part-c) | **[Stop 8: Calibration, intervals and another hospital](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-08/NB08_multimodal_ai_and_data_fusion.ipynb#scrollTo=stop-8)**<br>[Python basics](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-08/NB08_multimodal_ai_and_data_fusion.ipynb#scrollTo=stop-8-basics) · [Prompt and application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-08/NB08_multimodal_ai_and_data_fusion.ipynb#scrollTo=stop-8-prompt) · [Ready application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-08/NB08_multimodal_ai_and_data_fusion.ipynb#scrollTo=stop-8-app) | 45 minutes |
| 10 | [Topic 10: Reviewing a fusion pipeline written by an AI tool](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-08/lecture.html#topic-10) | [Part E](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-08/lab.html#part-e) |  | 20 minutes |
| 11 | Self-assessment, reflection and export of the learning log | [The tab *Check yourself*](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-08/lab.html#check) | | 20 minutes |
| | **Total without the weekly project** | | | **7 hours** |
| 12 | [Weekly project](#weekly-project-real-time-mace-prediction-a-triage-scenario-simulation) | | [Project in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-08/NB08_multimodal_ai_and_data_fusion.ipynb#scrollTo=project) · [Project prompt](PROMPTS.md#weekly-project-real-time-mace-prediction-a-triage-scenario-simulation) | about 3 hours |

## Data sets of the week

The week uses the chest pain unit of the virtual clinic and the registry of Week 2 with its follow-up and resting ECGs. The lecture page presents the chest pain unit in Topic 1 and the registry in Topic 5, each in a data box; the names in the first column lead to these boxes. All files are in the repository; the Python notebook downloads them from there (about 12 MB).

| Data set | Type and size | Where it is used | Files | License |
|---|---|---|---|---|
| [The chest pain unit of the virtual clinic](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-08/lecture.html#data-chest-pain) | Synthetic; 4,000 presentations at hospital A and 1,000 at hospital B: the clinical table, the triage note, the 12-lead median beat of the ECG at arrival, two troponins and a bedside echocardiogram | Topics 1-4 and 7-9 (Stops 1-4 and 6-8) and the weekly project | [data/virtual-clinic/chest-pain/](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/data.html?f=data/virtual-clinic/chest-pain) | CC BY 4.0 |
| [The registry, its follow-up and the resting ECGs](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-08/lecture.html#data-registry) | Synthetic; the registry of 2,000 patients of Week 2, the length of follow-up and the events, and the 12-lead median beat of the resting ECG of every patient | Topic 5 (Stop 5) | [registry_2000.csv](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/data.html?f=data/virtual-clinic/registry_2000.csv) · [followup.csv](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/data.html?f=data/virtual-clinic/followup.csv) · ecg_beats_2000.npz | CC BY 4.0 |

<table>
<tr><td width="50%"><img src="screenshots/lab_part_a_late_fusion.png" alt="Interactive lab, Part A: the five modality probabilities of a test presentation, combined by hand. The table gives the probability, the logit and the weight in stacking of every modality, and the panel gives the mean of the logits and stacking." width="100%"></td><td width="50%"><img src="screenshots/notebook_calibration.png" alt="Python notebook, Stop 8: the reliability curves of early fusion, late fusion by the mean of the logits and stacking in the 800 test presentations of hospital A." width="100%"></td></tr>
<tr><td>Interactive lab, Part A: the five modality probabilities of a test presentation, combined by hand. The table gives the probability, the logit and the weight in stacking of every modality, and the panel gives the mean of the logits and stacking.</td><td>Python notebook, Stop 8: the reliability curves of early fusion, late fusion by the mean of the logits and stacking in the 800 test presentations of hospital A.</td></tr>
<tr><td width="50%"><img src="screenshots/lab_part_d_discharge.png" alt="Interactive lab, Part D: the test presentations ordered by their predicted risk, with a threshold for discharge to move. The panel gives the presentations sent home, the MACE among them, the sensitivity and the net benefit next to HEART 0 to 3." width="100%"></td><td width="50%"><img src="figures/w08_scene.png" alt="Lecture page, 3D scene: the 800 test presentations of hospital A placed by the logits of the clinical table, troponin and the ECG network. The plane separates the presentations that late fusion counts as high risk at the chosen threshold." width="100%"></td></tr>
<tr><td>Interactive lab, Part D: the test presentations ordered by their predicted risk, with a threshold for discharge to move. The panel gives the presentations sent home, the MACE among them, the sensitivity and the net benefit next to HEART 0 to 3.</td><td>Lecture page, 3D scene: the 800 test presentations of hospital A placed by the logits of the clinical table, troponin and the ECG network. The plane separates the presentations that late fusion counts as high risk at the chosen threshold.</td></tr>
</table>

## Weekly project: Real-time MACE prediction: A triage scenario simulation

At stage 8 of the virtual clinic the chest pain unit becomes a heart team: It brings together the tables, signals, notes and imaging findings of the earlier stages for the same patient and makes a decision for every presentation. The project builds the team as one application that brings together the topics of the week. The presentations of the test set of hospital A are taken in the order of arrival. At arrival only the clinical table, the triage note, the ECG and the first troponin are known; after one hour the second troponin and, for some patients, a bedside echocardiogram are added. The model at arrival and the model after one hour give every presentation a risk, and thresholds chosen on the validation set turn these risks into four decisions: home at arrival, home after one hour, observation and admission. The share of MACE among the presentations sent home is compared with HEART 0-3 with Wilson intervals, the decision to admit is judged by net benefit, and the same scenario is repeated at hospital B after the intercepts of the models have been updated.

> **The case of the week.** Presentation CP-3304 of the test set of the chest pain unit belongs to a woman of 58 years who smokes and has a family history of coronary artery disease. She presents 2 hours after the start of a pressing chest pain with sweating. The ECG at arrival is read as normal. High-sensitivity troponin T is 58.2 ng/L at arrival and 82.1 ng/L after one hour; the upper reference limit of the assay is 14 ng/L. The bedside echocardiogram shows an ejection fraction of 62 percent and a regional wall motion abnormality. The HEART score is 5. What decision should be made for this patient at arrival and after one hour?

<p align="center"><img src="figures/w08_story.png" alt="The case of the week in the chest pain unit" width="100%"></p>

*The 3D animation in the [weekly project of the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-08/lecture.html#weekly-project) follows the case step by step.*

**What is to be done?** Build and run the application of the heart team step by step with the project prompt of the Python notebook or with the code of Stops 6, 7 and 8. Then answer five questions in a report of one or two pages written with the [report template](../templates/Report_Template.docx): What are the test AUCs of the model at arrival and of the model after one hour, with their intervals? On which set and by which principle were the thresholds chosen, and how many events are missed among the presentations sent home at arrival? How does the share of MACE among the presentations sent home compare with HEART 0-3, with Wilson intervals, and does the model bring a net benefit for the decision to admit? How do the same thresholds behave at hospital B after the update of the intercepts? What does the model say for patient CP-3304 at arrival and after one hour, and how would you explain to a heart team in half a page what such a tool can and cannot do in a chest pain unit? Add the AI usage log of the week.

**What is to be submitted?** The Python notebook with the code and the outputs of the project, the report and the AI usage log are submitted.

**Prompt and code.** The prompt of the project is in [PROMPTS.md](PROMPTS.md#weekly-project-real-time-mace-prediction-a-triage-scenario-simulation), and the complete code of the project is in a collapsed cell at the end of the Python notebook. [Open the project in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-08/NB08_multimodal_ai_and_data_fusion.ipynb#scrollTo=project).

**Submission.** The weekly project is sent by e-mail to utkukose@sdu.edu.tr or utkukose@gmail.com before the session of Week 9. The e-mail holds the files named under "What is to be submitted?" and the learning log exported from the interactive lab. The weekly projects make up 40 percent of the assessment; the criteria are in the syllabus.

## Learning outcomes

By the end of the week, participants are expected to explain early, late and hybrid fusion with their formulas and to show why the mean of the logits and stacking give different probabilities from the same modalities. They should be able to turn a clinical table, troponin, the median beat of an ECG and a triage note into the numbers of a model, and to compute masked attention, which treats the modalities as tokens. They should be able to recognise how missing modalities relate to risk, to explain the bias of complete-case analysis and to work with missingness indicators, masks and modality dropout. They should be able to compare a fusion model with the HEART score and with the best single modality in the same bootstrap samples, to judge calibration by the intercept, the slope, the Brier score and the reliability curve, to compute a Wilson interval and to recalibrate a model at another hospital. Finally, they should be able to choose a threshold for discharge on the validation set, to judge the decision to admit by net benefit and to review a fusion pipeline written by an AI tool with seven questions.

## Training flow of the session

The four hours of the session follow the plan below, in the order of the topics.

| Time | Activity |
|---|---|
| 0:00-0:10 | The stage of the virtual clinic is introduced briefly. The Python notebook is opened in Google Colab, and its setup cell is run. |
| 0:10-0:35 | Topic 1 presents the chest pain unit, the modalities and early, late and hybrid fusion. Part A of the interactive lab and Stop 1 follow. |
| 0:35-0:55 | Topic 2 presents how the clinical table, troponin, the median beat of the ECG and the triage note are turned into numbers. Stop 2 follows. |
| 0:55-1:20 | Topic 3 presents masked attention, modality dropout and the attention-based fusion network. Part B of the interactive lab and Stop 3 follow. |
| 1:20-1:40 | Topic 4 presents how missing modalities relate to risk, complete-case analysis, missingness indicators and masks. Stop 4 follows. |
| 1:40-1:50 | A break is given. |
| 1:50-2:15 | Topic 5 presents the mini project, which predicts the risk of heart failure from the ECG signal, the echocardiogram and the laboratory values. Stop 5 follows. |
| 2:15-2:25 | Topic 6 presents the design of an AI model as an alternative to SCORE2 and Framingham. |
| 2:25-2:55 | Topic 7 presents the HEART score, the early warning model at arrival, the threshold for discharge and net benefit. Part D of the interactive lab and Stop 6 follow. |
| 2:55-3:20 | Topic 8 presents the kinetics of troponin and the fusion of biomarkers, clinical variables and imaging against the HEART score. Stop 7 follows. |
| 3:20-3:45 | Topic 9 presents calibration, intervals and recalibration at another hospital. Part C of the interactive lab and Stop 8 follow. |
| 3:45-3:55 | Topic 10 presents the review of a fusion pipeline written by an AI tool and the paper of the week. Part E of the interactive lab follows. |
| 3:55-4:00 | The weekly project, real-time MACE prediction and a triage scenario, is introduced. |

## With your own data

The Python notebook closes with a section on running the methods of the week on the data of your own chest pain unit: linking the parts of a presentation in the hospital information system, the emergency department, the ECG, laboratory and imaging systems to the same presentation, checking the time of every value against the time of the decision, defining the outcome at 30 days, and a de-identification that covers both the tables and the notes. Real patient data are processed only on the computer of the institution; they are never uploaded to Colab, to another cloud service or to an AI tool. [Open the section in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-08/NB08_multimodal_ai_and_data_fusion.ipynb#scrollTo=own-data).

## Optional research assignment

Search PubMed for one study, published in 2020 or later, that combined at least two modalities in cardiology (for example the ECG with clinical variables, imaging with biomarkers, or notes with tables). Summarise it in half a page: the modalities and the kind of fusion, how missing modalities were handled, the comparison with the best single modality or an established clinical score in the same patients, whether calibration was reported, and whether it was tested in another centre. The three questions of [the paper of the week](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-08/lecture.html#the-paper-of-the-week) can guide the summary. The assignment is not graded.

## Next week

**[Week 9: Model reliability and explainable artificial intelligence (XAI)](../../en/week-09/README.md)**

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
