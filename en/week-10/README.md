> **Türkçe:** Bu eğitim Türkçe yürütülmektedir. **[Bu haftanın Türkçe sayfasına geçiniz](../../tr/hafta-10/README.md)**

<div align="center">

# Week 10: Clinical decision support systems (CDSS)

**Artificial Intelligence with Python: A Hands-on Training Program for Cardiologists**<br>
Turkish Society of Cardiology

*The virtual clinic, stage 10: Decision support at the bedside*

[Course home](../../README.md) · [Syllabus](../../SYLLABUS.md) · [Setup](../../SETUP.md) · [Türkçe](../../tr/hafta-10/README.md)

</div>

To start the week directly, **[open the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-10/lecture.html)**. The materials, the order of the topics and the weekly project of the week are described below.

## About the week

This week the AF model of the course reaches the bedside. A clinical decision support system (CDSS) is more than a model: It has users, a place in the workflow, an interface, a report that other systems can read, versions and a physician who decides. The first part of the week covers what a CDSS is and how it fits into the clinical workflow, a model that predicts AF minute by minute from the RR intervals of the Holter recordings of the MIT-BIH Atrial Fibrillation Database, a web interface developed with Streamlit, the report written as HL7 FHIR resources, and a real-time prediction API that puts the model behind an address. In the mini project an ECG is uploaded, the model predicts, SHAP shows the explanation of an alarm minute next to its ECG strip, and a report is produced. The second part of the week covers the versioning and the updating of the model, version 1.1 with the sample entropy, human oversight in clinical AI and automation bias, the FDA De Novo and CE MDR processes, and patient consent and data privacy under the KVKK; a prototype written by an AI tool is also reviewed with seven questions. Eight of the ten topics are applied at a stop of the Python notebook, step by step in Python or with a ready prompt for an artificial intelligence (AI) tool. In the weekly project the telemetry ward of the virtual clinic runs a user test session, and the prototype is improved with its feedback.

The session lasts 4 hours. About 3 hours should be set aside for the weekly project.

## Materials

| Material | Link | What it is for |
|---|---|---|
| **Lecture page** | [Open the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-10/lecture.html) | The teaching of the ten topics of the week. The boxes at the end of a topic lead to its part of the interactive lab and to its stop in the Python notebook. |
| **Interactive lab** | [Open the interactive lab](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-10/lab.html) | Parts A to E, without code. The self-assessment, the reflection and the learning log are in the lab too. |
| **Python notebook** | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-10/NB10_clinical_decision_support.ipynb)<br>[Download for Jupyter Notebook (zip)](https://github.com/utkukose/ai-cardiology-tkd-NB-lecture/raw/main/en/week-10/NB10_clinical_decision_support.zip) | The eight stops and the weekly project of the week are worked here. Each stop has three parts: Python basics, Prompt and application, and Ready application. |
| **Prompts** | [PROMPTS.md](PROMPTS.md) | Every prompt of the Python notebook, with the fix prompt. On GitHub, each prompt has a copy button. |
| **PDF lecture notes** | [Week10_Lecture_Notes.pdf](Week10_Lecture_Notes.pdf) | The printable version of the lecture page. |

## Flow of the week

Each topic is read on the lecture page. Then the part of the interactive lab that belongs to it is done, and the topic is applied at its stop in the Python notebook. Each stop has three parts. In **Python basics**, the Python of the stop is learned with small examples. In **Prompt and application**, an AI tool writes the code of the application from a prepared prompt. **Ready application** gives the complete code of the application step by step. Each part starts with a cell that downloads and reads its own data, so every part can be run on its own. Topic 9 is applied at Stop 8. Topics 8 and 10 have no stop: The FDA De Novo and CE MDR processes are worked on the lecture page, and the review of a prototype written by an AI tool on the lecture page and in Part E of the interactive lab. Part D of the interactive lab belongs to the weekly project. The times below are for a participant who works through the week alone.

| Step | Lecture page | Interactive lab | Python notebook | Time |
|---|---|---|---|---|
| 1 | [Topic 1: What is a CDSS? Integration into the clinical workflow](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-10/lecture.html#topic-1) | [Part A](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-10/lab.html#part-a) | **[Stop 1: The AF model of the prototype: AF minute by minute from RR intervals](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-10/NB10_clinical_decision_support.ipynb#scrollTo=stop-1)**<br>[Python basics](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-10/NB10_clinical_decision_support.ipynb#scrollTo=stop-1-basics) · [Prompt and application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-10/NB10_clinical_decision_support.ipynb#scrollTo=stop-1-prompt) · [Ready application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-10/NB10_clinical_decision_support.ipynb#scrollTo=stop-1-app) | 45 minutes |
| 2 | [Topic 2: Developing a web interface with Streamlit](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-10/lecture.html#topic-2) |  | **[Stop 2: The model file, its fingerprint and a web interface with Streamlit](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-10/NB10_clinical_decision_support.ipynb#scrollTo=stop-2)**<br>[Python basics](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-10/NB10_clinical_decision_support.ipynb#scrollTo=stop-2-basics) · [Prompt and application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-10/NB10_clinical_decision_support.ipynb#scrollTo=stop-2-prompt) · [Ready application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-10/NB10_clinical_decision_support.ipynb#scrollTo=stop-2-app) | 45 minutes |
| 3 | [Topic 3: Introduction to the HL7 FHIR standard (conceptual)](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-10/lecture.html#topic-3) | [Part B](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-10/lab.html#part-b) | **[Stop 3: The report as HL7 FHIR resources](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-10/NB10_clinical_decision_support.ipynb#scrollTo=stop-3)**<br>[Python basics](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-10/NB10_clinical_decision_support.ipynb#scrollTo=stop-3-basics) · [Prompt and application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-10/NB10_clinical_decision_support.ipynb#scrollTo=stop-3-prompt) · [Ready application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-10/NB10_clinical_decision_support.ipynb#scrollTo=stop-3-app) | 40 minutes |
| 4 | [Topic 4: Real-time prediction API (Flask/FastAPI)](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-10/lecture.html#topic-4) |  | **[Stop 4: A real-time prediction service](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-10/NB10_clinical_decision_support.ipynb#scrollTo=stop-4)**<br>[Python basics](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-10/NB10_clinical_decision_support.ipynb#scrollTo=stop-4-basics) · [Prompt and application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-10/NB10_clinical_decision_support.ipynb#scrollTo=stop-4-prompt) · [Ready application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-10/NB10_clinical_decision_support.ipynb#scrollTo=stop-4-app) | 35 minutes |
| 5 | [Topic 5: Mini project: AF detection CDSS: Upload an ECG → the model predicts → SHAP shows the explanation → a report is produced](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-10/lecture.html#topic-5) |  | **[Stop 5: Mini project: AF detection CDSS: Upload an ECG → the model predicts → SHAP shows the explanation → a report is produced](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-10/NB10_clinical_decision_support.ipynb#scrollTo=stop-5)**<br>[Python basics](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-10/NB10_clinical_decision_support.ipynb#scrollTo=stop-5-basics) · [Prompt and application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-10/NB10_clinical_decision_support.ipynb#scrollTo=stop-5-prompt) · [Ready application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-10/NB10_clinical_decision_support.ipynb#scrollTo=stop-5-app) | 50 minutes |
| 6 | [Topic 6: Model versioning and update strategy](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-10/lecture.html#topic-6) |  | **[Stop 6: Versions: The sample entropy and version 1.1](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-10/NB10_clinical_decision_support.ipynb#scrollTo=stop-6)**<br>[Python basics](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-10/NB10_clinical_decision_support.ipynb#scrollTo=stop-6-basics) · [Prompt and application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-10/NB10_clinical_decision_support.ipynb#scrollTo=stop-6-prompt) · [Ready application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-10/NB10_clinical_decision_support.ipynb#scrollTo=stop-6-app) | 50 minutes |
| 7 | [Topic 7: Human oversight in clinical AI (human-in-the-loop)](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-10/lecture.html#topic-7) | [Part C](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-10/lab.html#part-c) | **[Stop 7: The physician decides: Alarm episodes, automation bias and the decision log](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-10/NB10_clinical_decision_support.ipynb#scrollTo=stop-7)**<br>[Python basics](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-10/NB10_clinical_decision_support.ipynb#scrollTo=stop-7-basics) · [Prompt and application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-10/NB10_clinical_decision_support.ipynb#scrollTo=stop-7-prompt) · [Ready application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-10/NB10_clinical_decision_support.ipynb#scrollTo=stop-7-app) | 40 minutes |
| 8 | [Topic 8: Introduction to the FDA De Novo and CE MDR processes](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-10/lecture.html#topic-8) |  |  | 20 minutes |
| 9 | [Topic 9: Patient consent and data privacy (KVKK)](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-10/lecture.html#topic-9) |  | **[Stop 8: Pseudonyms, data minimisation and the access log](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-10/NB10_clinical_decision_support.ipynb#scrollTo=stop-8)**<br>[Python basics](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-10/NB10_clinical_decision_support.ipynb#scrollTo=stop-8-basics) · [Prompt and application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-10/NB10_clinical_decision_support.ipynb#scrollTo=stop-8-prompt) · [Ready application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-10/NB10_clinical_decision_support.ipynb#scrollTo=stop-8-app) | 40 minutes |
| 10 | [Topic 10: Reviewing a prototype written by an AI tool](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-10/lecture.html#topic-10) | [Part E](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-10/lab.html#part-e) |  | 35 minutes |
| 11 | Self-assessment, reflection and export of the learning log | [The tab *Check yourself*](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-10/lab.html#check) | | 20 minutes |
| | **Total without the weekly project** | | | **7 hours** |
| 12 | [Weekly project](#weekly-project-user-test-session-improving-the-cdss-prototype-with-feedback) | [Part D](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-10/lab.html#part-d) | [Project in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-10/NB10_clinical_decision_support.ipynb#scrollTo=project) · [Project prompt](PROMPTS.md#weekly-project-user-test-session-improving-the-cdss-prototype-with-feedback) | about 3 hours |

## Data sets of the week

The week uses two data sets. The lecture page presents each of them in a data box; the names in the first column lead to these boxes. The records of the AFDB are not stored in the repository: The Python notebook downloads the annotation files of the 25 records from PhysioNet (about 2.5 MB), and Stops 5 and 7 add the signal file of one record (27.6 MB). The files of the telemetry ward are in the repository (about 13 MB).

| Data set | Type and size | Where it is used | Files | License |
|---|---|---|---|---|
| [MIT-BIH Atrial Fibrillation Database (AFDB)](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-10/lecture.html#data-afdb) | Public; Holter recordings of about 10 hours of 25 people, two ECG signals at 250 samples per second and the rhythm annotation of experts | Topics 1-7 and 9 (Stops 1-8) | [Its page on PhysioNet](https://physionet.org/content/afdb/1.0.0/) | ODC-By 1.0 |
| [The telemetry ward of the virtual clinic](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-10/lecture.html#data-project) | Synthetic; the 24-hour beat files of four patients, the times of their rhythms and a single-lead ECG of one hour of VC-0128 | Weekly project | [ward.csv](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/data.html?f=data/virtual-clinic/telemetry/ward.csv) · [events.csv](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/data.html?f=data/virtual-clinic/telemetry/events.csv) · [VC-0128_ecg_1300.csv](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/data.html?f=data/virtual-clinic/telemetry/VC-0128_ecg_1300.csv) | CC BY 4.0 |

<table>
<tr><td width="50%"><img src="screenshots/lab_part_a_bedside.png" alt="Interactive lab, Part A: the bedside screen of the prototype for a validation record of the AFDB, with the probability of AF minute by minute, the alarm episodes, the ECG strip of an alarm minute, its RR intervals and the contributions of the four numbers. Data: MIT-BIH AFDB, PhysioNet, ODC-By 1.0." width="100%"></td><td width="50%"><img src="screenshots/notebook_shap_explanation.png" alt="Python notebook, Stop 5: the false alarm minute of the uploaded hour of record 08219, with its ECG strip, its RR intervals and the contributions of the four numbers to the log-odds. Data: MIT-BIH AFDB, PhysioNet, ODC-By 1.0." width="100%"></td></tr>
<tr><td>Interactive lab, Part A: the bedside screen of the prototype for a validation record of the AFDB, with the probability of AF minute by minute, the alarm episodes, the ECG strip of an alarm minute, its RR intervals and the contributions of the four numbers. Data: MIT-BIH AFDB, PhysioNet, ODC-By 1.0.</td><td>Python notebook, Stop 5: the false alarm minute of the uploaded hour of record 08219, with its ECG strip, its RR intervals and the contributions of the four numbers to the log-odds. Data: MIT-BIH AFDB, PhysioNet, ODC-By 1.0.</td></tr>
<tr><td width="50%"><img src="screenshots/lab_part_d_user_test.png" alt="Interactive lab, Part D: the user test of the telemetry ward, with alarm minutes that come with their ECG strip, their RR intervals and their explanation, a confirmation or rejection with a reason, and the decision log. Synthetic data of the virtual clinic." width="100%"></td><td width="50%"><img src="figures/w10_scene.png" alt="Lecture page, 3D scene: the return map of ten minutes of RR intervals with premature atrial beats from record 08219 of the AFDB; the premature beats form separate clouds. Steady sinus rhythm gathers on the diagonal, and AF fills a large cloud." width="100%"></td></tr>
<tr><td>Interactive lab, Part D: the user test of the telemetry ward, with alarm minutes that come with their ECG strip, their RR intervals and their explanation, a confirmation or rejection with a reason, and the decision log. Synthetic data of the virtual clinic.</td><td>Lecture page, 3D scene: the return map of ten minutes of RR intervals with premature atrial beats from record 08219 of the AFDB; the premature beats form separate clouds. Steady sinus rhythm gathers on the diagonal, and AF fills a large cloud.</td></tr>
</table>

## Weekly project: User test session: Improving the CDSS prototype with feedback

At stage 10 of the virtual clinic the AF model reaches the bedside: The telemetry ward uses a prototype that reads the recordings of four patients minute by minute, shows the AF burden and the alarm episodes with their ECG strips, and writes a report that stays preliminary until a cardiologist decides. Before the prototype is used, the ward runs a user test session: Its cardiologist does real tasks with the prototype, every decision is written into the decision log with its reason, and the prototype is improved with this feedback.

> **The case of the week.** VC-0128 is a woman of 76 years who was admitted to the cardiology ward with palpitations and is on telemetry for 24 hours. Her ECG on admission showed sinus rhythm. At 13:20 the monitor of the ward records an irregular, fast rhythm, which lasts 165 minutes; a short episode follows at 21:40 and a third at 02:10. The prototype reports an AF burden and alarm episodes. What should the cardiologist on duty do with this message: Is it AF, who sees it and when, what enters the record with which version, and who answers for the decision? The same prototype raises alarms for the three other patients of the ward, and not all of them are AF.

<p align="center"><img src="figures/w10_story.png" alt="The case of the week on the telemetry ward" width="100%"></p>

*The 3D animation in the [weekly project of the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-10/lecture.html#weekly-project) follows the case step by step.*

**What is to be done?** Build and run the application step by step with the project prompt in the Python notebook or with the code of the stops. Then answer five questions in a report of one or two pages written with the [report template](../templates/Report_Template.docx): Which three tasks did you write for the cardiologist of the ward? How many alarm episodes does the physician review in 24 hours with versions 1.0 and 1.1, and what causes the false alarms? What does the prototype find in the uploaded hour and in the 24 hours of VC-0128, and with which status and which version does the report enter the record? Which improvement did you choose from the feedback, and what does it change on the validation records, on the ward and, once, on the test records? What does the change log state as gain and as cost, which version would you recommend for the ward, and what must the physician still check? Add the AI usage log of the week.

**What is to be submitted?** The Python notebook with the code and the outputs of the project, the report and the AI usage log are submitted.

**Prompt and code.** The prompt of the project is in [PROMPTS.md](PROMPTS.md#weekly-project-user-test-session-improving-the-cdss-prototype-with-feedback), and the complete code of the project is in a collapsed cell at the end of the Python notebook. [Open the project in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-10/NB10_clinical_decision_support.ipynb#scrollTo=project).

**Submission.** The weekly project is sent by e-mail to utkukose@sdu.edu.tr or utkukose@gmail.com before the session of Week 11. The e-mail holds the files named under "What is to be submitted?" and the learning log exported from the interactive lab. The weekly projects make up 40 percent of the assessment; the criteria are in the syllabus.

## Learning outcomes

By the end of the week, participants are expected to describe a clinical decision support system by its users, its place in the workflow, its alarms and the decision that follows them. They should be able to compute the heart rate, the coefficient of variation, the RMSSD, the pNN50 and the sample entropy of a minute of RR intervals, to fit an AF model on data split by record and choose its threshold on the validation records, and to turn its probabilities into alarm episodes and an AF burden. They should be able to keep the model in a file with its fingerprint, to develop a web interface with Streamlit, to write the report as HL7 FHIR resources, to put the model behind a real-time prediction service, and to build the chain from an uploaded ECG to the SHAP explanation of an alarm minute and the report. Finally, they should be able to manage versions with a change log and a model card, to explain a design that keeps the physician at the centre of the decision and the risk of automation bias, to outline the FDA De Novo and CE MDR processes, to apply the principles of the KVKK with pseudonyms and data minimisation, and to review a prototype written by an AI tool with seven questions.

## Training flow of the session

The four hours of the session follow the plan below, in the order of the topics.

| Time | Activity |
|---|---|
| 0:00-0:10 | The stage of the virtual clinic is introduced briefly. The Python notebook is opened in Google Colab, and its setup cell is run. |
| 0:10-0:35 | Topic 1 presents what a CDSS is, its place in the clinical workflow and the AF model of the prototype. Part A of the interactive lab and Stop 1 follow. |
| 0:35-0:55 | Topic 2 presents the model file, its fingerprint and the web interface developed with Streamlit. Stop 2 follows. |
| 0:55-1:15 | Topic 3 presents the resources of HL7 FHIR and the status of a report. Part B of the interactive lab and Stop 3 follow. |
| 1:15-1:30 | Topic 4 presents the real-time prediction service, Flask and FastAPI. Stop 4 follows. |
| 1:30-1:40 | A break is given. |
| 1:40-2:05 | Topic 5 presents the mini project, from the upload of an ECG to the SHAP explanation and the report. Stop 5 follows. |
| 2:05-2:30 | Topic 6 presents versioning, the update strategy, the sample entropy and version 1.1. Stop 6 follows. |
| 2:30-2:55 | Topic 7 presents human oversight, automation bias and the decision log. Part C of the interactive lab and Stop 7 follow. |
| 2:55-3:10 | Topic 8 presents the FDA De Novo and CE MDR processes. |
| 3:10-3:35 | Topic 9 presents patient consent, the KVKK and pseudonyms. Stop 8 follows. |
| 3:35-3:50 | Topic 10 presents the review of a prototype written by an AI tool and the paper of the week. Part E of the interactive lab follows. |
| 3:50-4:00 | The weekly project, the user test session on the telemetry ward, is introduced with Part D of the interactive lab. |

## With your own data

The Python notebook closes with a section on using the methods of the week in your own unit. A decision support system starts with the decision, not with the model: Who receives the output, at what moment and on which screen, what that person can do next and how many alarms that person sees on an ordinary day are written down first. Most central stations can export the beat times or the RR intervals; such a file, de-identified under the information security rules of the institution, gives the result of the model file of Stop 6 with the cell of the section. Real patient data are processed only on the computer of the institution; they are never uploaded to Colab, to another cloud service or to an AI tool. [Open the section in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-10/NB10_clinical_decision_support.ipynb#scrollTo=own-data).

## Optional research assignment

Search PubMed for one study, published in 2018 or later, that put an AI model for a cardiovascular question into clinical use and reported how clinicians used it; the output of the model may be an alert, a report, a dashboard or an app. Summarise it in half a page: the model and its performance before the study, the place of its output in the workflow, the users and their training, how often the advice was followed or overridden, and the outcomes, both for the patients and for the work of the clinicians. The three questions of [the paper of the week](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-10/lecture.html#the-paper-of-the-week) can guide the summary. The assignment is not graded.

## Next week

**[Week 11: Final project and graduation](../../en/week-11/README.md)**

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
