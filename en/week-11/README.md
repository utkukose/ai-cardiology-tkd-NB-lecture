> **Türkçe:** Bu eğitim Türkçe yürütülmektedir. **[Bu haftanın Türkçe sayfasına geçiniz](../../tr/hafta-11/README.md)**

<div align="center">

# Week 11: Final project and end of the course

**Artificial Intelligence with Python: A Hands-on Training Program for Cardiologists**<br>
Turkish Society of Cardiology

*The virtual clinic, stage 11: The clinics of the participants*

[Course home](../../README.md) · [Syllabus](../../SYLLABUS.md) · [Setup](../../SETUP.md) · [Türkçe](../../tr/hafta-11/README.md)

</div>

To start the week directly, **[open the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-11/lecture.html)**. The materials, the order of the topics and the weekly project of the week are described below.

## About the week

This week is the workshop of the final projects. The first part of the week follows a final project from end to end with a worked project on the Cleveland data: After the exercise test, can a model of routine variables spare a coronary angiography safely, and does it do better than the reference of age, sex and chest pain type? The selection of a problem from one's own clinic, the audit of the data and the check of its size with the criteria of Riley and colleagues, the choice of the model against a reference, its training, optimisation and explanation by the contributions of the variables, bootstrap intervals, calibration, a rule-out threshold and the stages of the clinical evaluation are covered in this part. The mini project joins these steps into a reproducible pipeline whose report follows TRIPOD+AI. The second part of the week covers the presentations of the final projects, their evaluation by the jury and the participants, the certificate ceremony, and the career paths and resources in cardiology AI; a final project written by an AI tool is also reviewed with seven questions. Eight of the ten topics are applied at a stop of the Python notebook, step by step in Python or with a ready prompt for an artificial intelligence (AI) tool. In the weekly project the virtual clinic hands over to the clinics of the participants: Each participant presents the final project and writes a personal action plan for their own clinic.

The session lasts 4 hours. Separate time should be set aside to finish the final project.

## Materials

| Material | Link | What it is for |
|---|---|---|
| **Lecture page** | [Open the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-11/lecture.html) | The teaching of the ten topics of the week. The boxes in the topics lead to the parts of the interactive lab, and the stop boxes lead to the applications in the Python notebook. |
| **Formula guide** | [Open the formula guide](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-11/formulas.html) | Every formula of the lecture page in more detail: what it computes, how it is derived and its sources, with a calculator that solves it step by step with numbers. The button below each formula on the lecture page opens its section. |
| **Interactive lab** | [Open the interactive lab](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-11/lab.html) | Parts A to E, without code. The self-assessment, the reflection and the learning log are in the lab too. |
| **Python notebook** | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-11/NB11_final_project_workshop.ipynb)<br>[Download for Jupyter Notebook (zip)](https://github.com/utkukose/ai-cardiology-tkd-NB-lecture/raw/main/en/week-11/NB11_final_project_workshop.zip) | The eight applications of the three stops and the weekly project of the week are worked here. Each application has three parts: Python basics, Prompt and application, and Ready application. |
| **Prompts** | [PROMPTS.md](PROMPTS.md) | Every prompt of the Python notebook, with the fix prompt. On GitHub, each prompt has a copy button. |
| **PDF lecture notes** | [Week11_Lecture_Notes.pdf](Week11_Lecture_Notes.pdf) | The printable version of the lecture page. |
| **Final project** | [Final project page](../final-project/README.md) | The options, the rubric and the rules of submission of the final project. |

## Flow of the week

Each topic is read on the lecture page, and the part of the interactive lab that belongs to it, if there is one, is done. The applications of the topics are worked at stops in the Python notebook that bring several topics together: Each stop comes after the topics it gathers on the lecture page and holds their applications in order. Each application has three parts, and each part opens with a button of its own colour in the stop boxes of the lecture page. In <img src="../../assets/readme/button_basics_en.png" alt="1 · Python basics" height="32" align="absmiddle">, the Python of the application is learned with small examples. In <img src="../../assets/readme/button_prompt_en.png" alt="2 · Prompt and application" height="32" align="absmiddle">, an AI tool writes the code of the application from a prepared prompt. <img src="../../assets/readme/button_ready_en.png" alt="3 · Ready application" height="32" align="absmiddle"> gives the complete code of the application step by step. Each part starts with a cell that downloads and reads its own data, so every part can be run on its own. Topics 9 and 10 have no application in the Python notebook: The career paths and resources are worked on the lecture page, and the review of a final project written by an AI tool on the lecture page and in Part E of the interactive lab. The times below are for a participant who works through the week alone.

| Step | Lecture page | Interactive lab | Python notebook | Time |
|---|---|---|---|---|
| 1 | [Topic 1: Problem selection: A real question from your own clinic](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-11/lecture.html#topic-1) | [Part A](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-11/lab.html#part-a) |  | 20 minutes |
| 2 | [Topic 2: Data preparation and model selection](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-11/lecture.html#topic-2) | [Part B](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-11/lab.html#part-b) |  | 30 minutes |
| 3 | [Topic 3: Model training, optimisation and XAI integration](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-11/lecture.html#topic-3) | [Part C](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-11/lab.html#part-c) | **[Stop 1: The question, the data and the model: The first three steps of the worked final project](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-11/NB11_final_project_workshop.ipynb#scrollTo=stop-1)**<br>1.1 [The question and the data: A structured question and the Cleveland data](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-11/NB11_final_project_workshop.ipynb#scrollTo=stop-1-1): [Python basics](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-11/NB11_final_project_workshop.ipynb#scrollTo=stop-1-1-basics) · [Prompt and application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-11/NB11_final_project_workshop.ipynb#scrollTo=stop-1-1-prompt) · [Ready application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-11/NB11_final_project_workshop.ipynb#scrollTo=stop-1-1-app)<br>1.2 [Preparing the data and choosing the model: Audit, split, sample size and a reference](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-11/NB11_final_project_workshop.ipynb#scrollTo=stop-1-2): [Python basics](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-11/NB11_final_project_workshop.ipynb#scrollTo=stop-1-2-basics) · [Prompt and application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-11/NB11_final_project_workshop.ipynb#scrollTo=stop-1-2-prompt) · [Ready application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-11/NB11_final_project_workshop.ipynb#scrollTo=stop-1-2-app)<br>1.3 [Training, optimising and explaining the model: Setting, bootstrap and contributions](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-11/NB11_final_project_workshop.ipynb#scrollTo=stop-1-3): [Python basics](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-11/NB11_final_project_workshop.ipynb#scrollTo=stop-1-3-basics) · [Prompt and application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-11/NB11_final_project_workshop.ipynb#scrollTo=stop-1-3-prompt) · [Ready application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-11/NB11_final_project_workshop.ipynb#scrollTo=stop-1-3-app) | 1 hour 30 minutes |
| 4 | [Topic 4: Designing the evaluation of clinical validity](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-11/lecture.html#topic-4) | [Part D](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-11/lab.html#part-d) |  | 30 minutes |
| 5 | [Topic 5: Mini project: Personal or group final project: An end-to-end AI pipeline on a real cardiology problem](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-11/lecture.html#topic-5) |  | **[Stop 2: Clinical validity and a reproducible pipeline](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-11/NB11_final_project_workshop.ipynb#scrollTo=stop-2)**<br>2.1 [Evaluating the clinical validity: Calibration, a rule-out threshold and the size of an external validation](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-11/NB11_final_project_workshop.ipynb#scrollTo=stop-2-1): [Python basics](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-11/NB11_final_project_workshop.ipynb#scrollTo=stop-2-1-basics) · [Prompt and application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-11/NB11_final_project_workshop.ipynb#scrollTo=stop-2-1-prompt) · [Ready application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-11/NB11_final_project_workshop.ipynb#scrollTo=stop-2-1-app)<br>2.2 [Mini project: Personal or group final project: An end-to-end AI pipeline on a real cardiology problem](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-11/NB11_final_project_workshop.ipynb#scrollTo=stop-2-2): [Python basics](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-11/NB11_final_project_workshop.ipynb#scrollTo=stop-2-2-basics) · [Prompt and application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-11/NB11_final_project_workshop.ipynb#scrollTo=stop-2-2-prompt) · [Ready application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-11/NB11_final_project_workshop.ipynb#scrollTo=stop-2-2-app) | 1 hour 5 minutes |
| 6 | [Topic 6: Final project presentations (5–7 minutes per person)](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-11/lecture.html#topic-6) |  |  | 20 minutes |
| 7 | [Topic 7: Evaluation by the jury and the participants](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-11/lecture.html#topic-7) |  |  | 15 minutes |
| 8 | [Topic 8: Certificate ceremony](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-11/lecture.html#topic-8) |  | **[Stop 3: Presentation, evaluation and the certificate](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-11/NB11_final_project_workshop.ipynb#scrollTo=stop-3)**<br>3.1 [Presenting the final project: A figure on one page and seven slides](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-11/NB11_final_project_workshop.ipynb#scrollTo=stop-3-1): [Python basics](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-11/NB11_final_project_workshop.ipynb#scrollTo=stop-3-1-basics) · [Prompt and application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-11/NB11_final_project_workshop.ipynb#scrollTo=stop-3-1-prompt) · [Ready application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-11/NB11_final_project_workshop.ipynb#scrollTo=stop-3-1-app)<br>3.2 [The evaluation by the jury and the participants: Rubric scores and the agreement between raters](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-11/NB11_final_project_workshop.ipynb#scrollTo=stop-3-2): [Python basics](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-11/NB11_final_project_workshop.ipynb#scrollTo=stop-3-2-basics) · [Prompt and application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-11/NB11_final_project_workshop.ipynb#scrollTo=stop-3-2-prompt) · [Ready application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-11/NB11_final_project_workshop.ipynb#scrollTo=stop-3-2-app)<br>3.3 [The certificate: Computing the grades and the conditions](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-11/NB11_final_project_workshop.ipynb#scrollTo=stop-3-3): [Python basics](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-11/NB11_final_project_workshop.ipynb#scrollTo=stop-3-3-basics) · [Prompt and application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-11/NB11_final_project_workshop.ipynb#scrollTo=stop-3-3-prompt) · [Ready application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-11/NB11_final_project_workshop.ipynb#scrollTo=stop-3-3-app) | 55 minutes |
| 9 | [Topic 9: Career paths and resources in cardiology AI](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-11/lecture.html#topic-9) |  |  | 30 minutes |
| 10 | [Topic 10: Reviewing a final project written by an AI tool](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-11/lecture.html#topic-10) | [Part E](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-11/lab.html#part-e) |  | 45 minutes |
| 11 | Self-assessment, reflection and export of the learning log | [The tab *Check yourself*](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-11/lab.html#check) | | 20 minutes |
| | **Total without the weekly project** | | | **7 hours** |
| 12 | [Weekly project](#weekly-project-final-project-presentation-and-the-personal-action-plan-how-will-i-use-ai-in-my-clinical-practice) | [Part D](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-11/lab.html#part-d) | [Project in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-11/NB11_final_project_workshop.ipynb#scrollTo=project) · [Project prompt](PROMPTS.md#weekly-project-final-project-presentation-and-the-personal-action-plan-how-will-i-use-ai-in-my-clinical-practice) | with the final project |

## Data set of the week

The worked project of the week uses the Cleveland data of Weeks 1 and 2; the file is in the repository (about 18 kB). The lecture page presents the data in a data box; the name in the first column leads to this box. The final projects use the data of the options of the final project page.

| Data set | Type and size | Where it is used | File | License |
|---|---|---|---|---|
| [UCI Heart Disease, Cleveland](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-11/lecture.html#data-cleveland) | Public; 303 patients referred for coronary angiography, 14 columns | Topics 1-6 (Stops 1 and 2, Application 3.1) and the weekly project | [processed.cleveland.data](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/data.html?f=data/uci-heart-disease/processed.cleveland.data) | CC BY 4.0 |

<table>
<tr><td width="50%"><img src="screenshots/lab_part_a_canvas.png" alt="Interactive lab, Part A: the canvas of the final project, with the question of the worked project in its six parts, its checks and one block for the proposal." width="100%"></td><td width="50%"><img src="screenshots/notebook_one_page_figure.png" alt="Python notebook, Stop 3, Application 3.1: the worked project on one page, with the ROC curves, the bootstrap interval of the gain, the calibration and what the threshold does to the test patients. Data: UCI Heart Disease, Cleveland, CC BY 4.0." width="100%"></td></tr>
<tr><td>Interactive lab, Part A: the canvas of the final project, with the question of the worked project in its six parts, its checks and one block for the proposal.</td><td>Python notebook, Stop 3, Application 3.1: the worked project on one page, with the ROC curves, the bootstrap interval of the gain, the calibration and what the threshold does to the test patients. Data: UCI Heart Disease, Cleveland, CC BY 4.0.</td></tr>
<tr><td width="50%"><img src="screenshots/lab_part_c_bootstrap.png" alt="Interactive lab, Part C: the bootstrap by hand on the 76 test patients, with the histogram of the difference of the AUCs, its percentile interval and the share at or below zero. Data: UCI Heart Disease, Cleveland, CC BY 4.0." width="100%"></td><td width="50%"><img src="figures/w11_scene.png" alt="Lecture page, 3D scene: the 76 test patients placed by age, maximum heart rate and ST depression, with the patients below the rule-out threshold of 0.18. Data: UCI Heart Disease, Cleveland, CC BY 4.0." width="100%"></td></tr>
<tr><td>Interactive lab, Part C: the bootstrap by hand on the 76 test patients, with the histogram of the difference of the AUCs, its percentile interval and the share at or below zero. Data: UCI Heart Disease, Cleveland, CC BY 4.0.</td><td>Lecture page, 3D scene: the 76 test patients placed by age, maximum heart rate and ST depression, with the patients below the rule-out threshold of 0.18. Data: UCI Heart Disease, Cleveland, CC BY 4.0.</td></tr>
</table>

## Weekly project: Final project presentation and the personal action plan 'How will I use AI in my clinical practice?'

At stage 11 of the virtual clinic the clinic hands over to the clinics of the participants: Each final project is a new unit, built around a question from the clinic of a participant. In the project the worked final project runs end to end, the result of Patient 260, the case of the week, is read, the figure of the talk on one page is prepared and the personal action plan is written. Your own final project follows the same steps with your own question and data.

> **The case of the week.** Patient 260 of the Cleveland data is a woman of 44 years whose chest pain her physician classed as non-anginal. Her resting blood pressure is 118 mmHg and her cholesterol 242 mg/dL. In the exercise test her heart rate reaches 149 per minute, no angina appears and there is hardly any ST depression (0.3 mm). Like every patient of the data, she was referred for coronary angiography. After the exercise test, can a model of routine variables spare such a referral safely, and does it do better than what the physician knew before the test, the age, the sex and the chest pain type?

<p align="center"><img src="figures/w11_story.png" alt="The case of the week in the final talk" width="100%"></p>

*The 3D animation in the [weekly project of the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-11/lecture.html#weekly-project) follows the final talk of the worked project step by step.*

**What is to be done?** Finish your final project with one of the options of the [final project page](../final-project/README.md) and with the steps of the worked project of this week, and present it in the session in five to seven minutes. Then answer five questions in a report of one or two pages written with the [report template](../templates/Report_Template.docx): What is the question of your project in its six parts? What do the audit of your data and the criteria of Riley and colleagues say? What does your model add to the reference, and what are the intervals of your results? What does the model use, where may it fail, and what is the next stage of its clinical evaluation? What is your personal action plan: one use of AI that you will start in your clinic, its first step with a date, the data and the permission it needs, and the colleague who will check the result? Add the AI usage log of the week.

**What is to be submitted?** The slides of the talk before the session; the report, the Python notebook with the code and the outputs of the project and the AI usage log within one week after the session.

**Prompt and code.** The prompt of the project is in [PROMPTS.md](PROMPTS.md#weekly-project-final-project-presentation-and-the-personal-action-plan-how-will-i-use-ai-in-my-clinical-practice), and the complete code of the project is in a collapsed cell at the end of the Python notebook. [Open the project in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-11/NB11_final_project_workshop.ipynb#scrollTo=project).

**Submission.** The slides are sent before the session, and the other files within one week after the session, by e-mail to utkukose@sdu.edu.tr or utkukose@gmail.com. The e-mail also holds the learning log exported from the interactive lab. The final project makes up 40 percent of the assessment; the criteria are on the final project page and in the syllabus.

## Learning outcomes

By the end of the week, participants are expected to write a question from their own clinic with its population, input, output, decision, time and reference. They should be able to audit a data set before any model, to check its size with the criteria of Riley and colleagues, to choose a model against a reference that the clinic already uses on the training data, and to set its parameters by cross-validation. They should be able to report test results with bootstrap and Wilson intervals, to judge the calibration by its intercept and slope, to choose a rule-out threshold on the training patients, to explain what the model uses with its contributions, and to name the groups in which the model may fail and the next stage of its clinical evaluation. Finally, they should be able to build a reproducible pipeline, to write its report with TRIPOD+AI, to present its results in five to seven minutes with a figure on one page and seven slides, to evaluate a project with the rubric, to review a final project written by an AI tool with seven questions, and to write a small action plan for their own clinic that can be checked.

## Training flow of the session

The first two hours of the session are given to the development of the final project, the last two hours to the presentations, the evaluation and the closing.

| Time | Activity |
|---|---|
| 0:00-0:10 | The last stage of the virtual clinic is introduced briefly. The Python notebook is opened in Google Colab, and its setup cell is run. |
| 0:10-0:20 | Topic 1 presents the question of a final project and the Cleveland data. Part A of the interactive lab follows. |
| 0:20-0:35 | Topic 2 presents the audit of the data, the criteria of Riley and colleagues and the choice of a model against a reference. Part B of the interactive lab follows. |
| 0:35-1:20 | Topic 3 presents the training and the optimisation of the model, the bootstrap and the contributions. Part C of the interactive lab and the three applications of Stop 1 of the Python notebook follow. |
| 1:20-1:35 | Topic 4 presents calibration, the rule-out threshold and the stages of the clinical evaluation. Part D of the interactive lab follows. |
| 1:35-2:00 | Topic 5 presents the reproducible pipeline and reporting with TRIPOD+AI. The two applications of Stop 2 of the Python notebook follow. |
| 2:00-2:10 | A break is given. |
| 2:10-3:10 | Topic 6: the final projects are presented, each in five to seven minutes followed by three minutes of questions. Application 3.1 of the Python notebook is worked before the session to prepare the talks. |
| 3:10-3:25 | Topic 7: the jury and the participants evaluate the talks with the rubric. Application 3.2 of the Python notebook follows. |
| 3:25-3:35 | Topic 9 presents the career paths and resources in cardiology AI. |
| 3:35-3:45 | Topic 10 presents the review of a final project written by an AI tool and the paper of the week. Part E of the interactive lab follows. |
| 3:45-4:00 | The certificate ceremony follows the conditions of Topic 8, and Application 3.3 of the Python notebook is worked. The session closes with each participant stating the personal action plan in one sentence. |

## With your own data

The Python notebook closes with a section on moving to a final project with data of your own clinic. Such a project follows the steps of the worked project with two additions: The data never leave the institution, and every step follows the rules of the institution. Before a model is built, the data are audited: the missing values, repeated patients, the share of the outcome and the size of the data against the criteria of Riley and colleagues. The cell of the section runs this audit on a CSV file. Real patient data are processed only on the computer of the institution; they are never uploaded to Colab, to another cloud service or to an AI tool. [Open the section in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-11/NB11_final_project_workshop.ipynb#scrollTo=own-data).

## Optional research assignment

Search PubMed for one study, published in 2020 or later, that reported a cardiovascular prediction model and cites TRIPOD or TRIPOD+AI. Check it against five items of TRIPOD+AI: the source of the data, the size of the study, the handling of missing values, the measures of performance with their intervals and the calibration. Summarise in half a page what the study reports well and what is missing. The assignment is not graded and helps to write the report of the final project.

## After the course

The materials stay open after the course. Every week can be worked again by following its flow, and the course is updated in line with current developments in the field. See the [plan of the course](../../README.md#the-eleven-weeks).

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
