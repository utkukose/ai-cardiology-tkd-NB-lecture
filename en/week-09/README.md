> **Türkçe:** Bu eğitim Türkçe yürütülmektedir. **[Bu haftanın Türkçe sayfasına geçiniz](../../tr/hafta-09/README.md)**

<div align="center">

# Week 9: Model reliability and explainable artificial intelligence (XAI)

**Artificial Intelligence with Python: A Hands-on Training Program for Cardiologists**<br>
Turkish Society of Cardiology

*The virtual clinic, stage 9: Quality and safety committee*

[Course home](../../README.md) · [Syllabus](../../SYLLABUS.md) · [Setup](../../SETUP.md) · [Türkçe](../../tr/hafta-09/README.md)

</div>

To start the week directly, **[open the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-09/lecture.html)**. The materials, the order of the topics and the weekly project of the week are described below.

## About the week

This week asks why a model gives its predictions and whether they can be relied on. The first part opens the black box: why clinicians distrust a model whose reasons cannot be seen, Shapley values (SHAP), which share a prediction among the features, LIME with its local explanations, and Grad-CAM, which shows where a convolutional network looks in an echocardiogram. In the mini project, the Shapley values of a model of coronary artery disease in the registry of the virtual clinic show which of LDL, age and the ejection fraction influences the model most. The second part of the week covers the pitfalls of a distribution shift (data drift) between two hospitals and the monitoring of observed against expected events, the calibration of a model and a confidence score, the detection of bias by sex, age and ethnicity, and the legal and ethical framework of the GDPR and the KVKK; explanation code written by an AI tool is also reviewed with seven questions. Each topic is applied at a stop of the Python notebook, step by step in Python or with a ready prompt for an artificial intelligence (AI) tool. In the weekly project, the quality and safety committee of the virtual clinic examines where an echocardiography network looks, against the outlines of an expert and against randomised networks.

The session lasts 4 hours. About 3 hours should be set aside for the weekly project.

## Materials

| Material | Link | What it is for |
|---|---|---|
| **Lecture page** | [Open the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-09/lecture.html) | The teaching of the ten topics of the week. The boxes in the topics lead to the parts of the interactive lab, and the stop boxes lead to the applications in the Python notebook. |
| **Interactive lab** | [Open the interactive lab](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-09/lab.html) | Parts A to E, without code. The self-assessment, the reflection and the learning log are in the lab too. |
| **Python notebook** | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-09/NB09_reliability_and_explainable_ai.ipynb)<br>[Download for Jupyter Notebook (zip)](https://github.com/utkukose/ai-cardiology-tkd-NB-lecture/raw/main/en/week-09/NB09_reliability_and_explainable_ai.zip) | The eight applications of the three stops and the weekly project of the week are worked here. Each application has three parts: Python basics, Prompt and application, and Ready application. |
| **Prompts** | [PROMPTS.md](PROMPTS.md) | Every prompt of the Python notebook, with the fix prompt. On GitHub, each prompt has a copy button. |
| **PDF lecture notes** | [Week09_Lecture_Notes.pdf](Week09_Lecture_Notes.pdf) | The printable version of the lecture page. |

## Flow of the week

Each topic is read on the lecture page, and the part of the interactive lab that belongs to it, if there is one, is done. The applications of the topics are worked at stops in the Python notebook that bring several topics together: Each stop comes after the topics it gathers on the lecture page and holds their applications in order. Each application has three parts, and each part opens with a button of its own colour in the stop boxes of the lecture page. In <img src="../../assets/readme/button_basics_en.png" alt="1 · Python basics" height="32" align="absmiddle">, the Python of the application is learned with small examples. In <img src="../../assets/readme/button_prompt_en.png" alt="2 · Prompt and application" height="32" align="absmiddle">, an AI tool writes the code of the application from a prepared prompt. <img src="../../assets/readme/button_ready_en.png" alt="3 · Ready application" height="32" align="absmiddle"> gives the complete code of the application step by step. Each part starts with a cell that downloads and reads its own data, so every part can be run on its own. Topics 9 and 10 have no application in the Python notebook; the legal and ethical framework and the review of explanation code written by an AI tool are worked on the lecture page and in Part E of the interactive lab. The times below are for a participant who works through the week alone.

| Step | Lecture page | Interactive lab | Python notebook | Time |
|---|---|---|---|---|
| 1 | [Topic 1: The black box problem: Why do clinicians not trust it?](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-09/lecture.html#topic-1) |  |  | 20 minutes |
| 2 | [Topic 2: SHAP values: Which feature contributed how much?](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-09/lecture.html#topic-2) | [Part A](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-09/lab.html#part-a) |  | 30 minutes |
| 3 | [Topic 3: LIME: Local explanations](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-09/lecture.html#topic-3) | [Part B](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-09/lab.html#part-b) | **[Stop 1: Explaining the black box: SHAP and LIME](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-09/NB09_reliability_and_explainable_ai.ipynb#scrollTo=stop-1)**<br>1.1 [Two models for coronary artery disease: One that can be read and a black box](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-09/NB09_reliability_and_explainable_ai.ipynb#scrollTo=stop-1-1): [Python basics](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-09/NB09_reliability_and_explainable_ai.ipynb#scrollTo=stop-1-1-basics) · [Prompt and application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-09/NB09_reliability_and_explainable_ai.ipynb#scrollTo=stop-1-1-prompt) · [Ready application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-09/NB09_reliability_and_explainable_ai.ipynb#scrollTo=stop-1-1-app)<br>1.2 [The Shapley values of one patient, and from one patient to all patients](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-09/NB09_reliability_and_explainable_ai.ipynb#scrollTo=stop-1-2): [Python basics](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-09/NB09_reliability_and_explainable_ai.ipynb#scrollTo=stop-1-2-basics) · [Prompt and application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-09/NB09_reliability_and_explainable_ai.ipynb#scrollTo=stop-1-2-prompt) · [Ready application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-09/NB09_reliability_and_explainable_ai.ipynb#scrollTo=stop-1-2-app)<br>1.3 [LIME for patient 172 and the stability of LIME](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-09/NB09_reliability_and_explainable_ai.ipynb#scrollTo=stop-1-3): [Python basics](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-09/NB09_reliability_and_explainable_ai.ipynb#scrollTo=stop-1-3-basics) · [Prompt and application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-09/NB09_reliability_and_explainable_ai.ipynb#scrollTo=stop-1-3-prompt) · [Ready application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-09/NB09_reliability_and_explainable_ai.ipynb#scrollTo=stop-1-3-app) | 1 hour 15 minutes |
| 4 | [Topic 4: Grad-CAM: Seeing where the CNN looks](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-09/lecture.html#topic-4) | [Part C](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-09/lab.html#part-c) |  | 30 minutes |
| 5 | [Topic 5: Mini project: SHAP in a CAD prediction model: Which clinical factor (LDL, age, EF?) influences the model most?](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-09/lecture.html#topic-5) |  | **[Stop 2: Explanations for images and tables: Grad-CAM and SHAP](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-09/NB09_reliability_and_explainable_ai.ipynb#scrollTo=stop-2)**<br>2.1 [Where does the echocardiography network look? Grad-CAM](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-09/NB09_reliability_and_explainable_ai.ipynb#scrollTo=stop-2-1): [Python basics](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-09/NB09_reliability_and_explainable_ai.ipynb#scrollTo=stop-2-1-basics) · [Prompt and application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-09/NB09_reliability_and_explainable_ai.ipynb#scrollTo=stop-2-1-prompt) · [Ready application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-09/NB09_reliability_and_explainable_ai.ipynb#scrollTo=stop-2-1-app)<br>2.2 [Mini project: SHAP in a CAD prediction model: Which clinical factor (LDL, age, EF?) influences the model most?](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-09/NB09_reliability_and_explainable_ai.ipynb#scrollTo=stop-2-2): [Python basics](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-09/NB09_reliability_and_explainable_ai.ipynb#scrollTo=stop-2-2-basics) · [Prompt and application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-09/NB09_reliability_and_explainable_ai.ipynb#scrollTo=stop-2-2-prompt) · [Ready application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-09/NB09_reliability_and_explainable_ai.ipynb#scrollTo=stop-2-2-app) | 1 hour 5 minutes |
| 6 | [Topic 6: Distribution shift (data drift): Pitfalls](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-09/lecture.html#topic-6) |  |  | 25 minutes |
| 7 | [Topic 7: Model calibration and confidence score](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-09/lecture.html#topic-7) |  |  | 20 minutes |
| 8 | [Topic 8: Bias detection: Sex, age, ethnicity](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-09/lecture.html#topic-8) | [Part D](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-09/lab.html#part-d) | **[Stop 3: Reliability: Drift, calibration and subgroups](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-09/NB09_reliability_and_explainable_ai.ipynb#scrollTo=stop-3)**<br>3.1 [The distribution shift between two hospitals and observed minus expected events](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-09/NB09_reliability_and_explainable_ai.ipynb#scrollTo=stop-3-1): [Python basics](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-09/NB09_reliability_and_explainable_ai.ipynb#scrollTo=stop-3-1-basics) · [Prompt and application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-09/NB09_reliability_and_explainable_ai.ipynb#scrollTo=stop-3-1-prompt) · [Ready application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-09/NB09_reliability_and_explainable_ai.ipynb#scrollTo=stop-3-1-app)<br>3.2 [Calibration and the confidence score: When should a model decide alone?](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-09/NB09_reliability_and_explainable_ai.ipynb#scrollTo=stop-3-2): [Python basics](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-09/NB09_reliability_and_explainable_ai.ipynb#scrollTo=stop-3-2-basics) · [Prompt and application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-09/NB09_reliability_and_explainable_ai.ipynb#scrollTo=stop-3-2-prompt) · [Ready application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-09/NB09_reliability_and_explainable_ai.ipynb#scrollTo=stop-3-2-app)<br>3.3 [Performance in subgroups: Sex and age](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-09/NB09_reliability_and_explainable_ai.ipynb#scrollTo=stop-3-3): [Python basics](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-09/NB09_reliability_and_explainable_ai.ipynb#scrollTo=stop-3-3-basics) · [Prompt and application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-09/NB09_reliability_and_explainable_ai.ipynb#scrollTo=stop-3-3-prompt) · [Ready application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-09/NB09_reliability_and_explainable_ai.ipynb#scrollTo=stop-3-3-app) | 1 hour 25 minutes |
| 9 | [Topic 9: Legal and ethical framework (GDPR, KVKK)](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-09/lecture.html#topic-9) |  |  | 25 minutes |
| 10 | [Topic 10: Reviewing explanation code written by an AI tool](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-09/lecture.html#topic-10) | [Part E](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-09/lab.html#part-e) |  | 25 minutes |
| 11 | Self-assessment, reflection and export of the learning log | [The tab *Check yourself*](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-09/lab.html#check) | | 20 minutes |
| | **Total without the weekly project** | | | **7 hours** |
| 12 | [Weekly project](#weekly-project-visualising-with-grad-cam-where-an-echocardiography-model-looks-compared-with-the-reading-of-an-expert) | | [Project in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-09/NB09_reliability_and_explainable_ai.ipynb#scrollTo=project) · [Project prompt](PROMPTS.md#weekly-project-visualising-with-grad-cam-where-an-echocardiography-model-looks-compared-with-the-reading-of-an-expert) | about 3 hours |

## Data sets of the week

The week uses four data sets. The lecture page presents each of them in a data box; the names in the first column lead to these boxes. The images of CAMUS are not stored in the repository: The Python notebook downloads them from the database of the Human Heart Project with the file list of the course (about 227 MB). All other files are in the repository.

| Data set | Type and size | Where it is used | Files | License |
|---|---|---|---|---|
| [The Cleveland data of the UCI Heart Disease collection](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-09/lecture.html#data-cleveland) | Public; 303 patients referred for coronary angiography, 14 variables | Topics 1-3 (Stop 1) | [processed.cleveland.data](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/data.html?f=data/uci-heart-disease/processed.cleveland.data) | CC BY 4.0 |
| [CAMUS](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-09/lecture.html#data-camus) | Public; the apical 2CH and 4CH views of 300 patients with expert outlines and the EF | Topic 4 (Application 2.1) and the weekly project | [camus_files.csv](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/data.html?f=data/camus/camus_files.csv) (file list) | CC BY-NC-SA 4.0 |
| [The registry of the virtual clinic](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-09/lecture.html#data-registry) | Synthetic; the registry of 2,000 patients of Week 2 with nine clinical factors and CAD | Topics 5 and 7 (Applications 2.2 and 3.2) | [registry_2000.csv](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/data.html?f=data/virtual-clinic/registry_2000.csv) | CC BY 4.0 |
| [The chest pain unit of the virtual clinic](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-09/lecture.html#data-chest-pain) | Synthetic; 4,000 presentations at hospital A and 1,000 at hospital B | Topics 6 and 8 (Applications 3.1 and 3.3) | [presentations_A.csv](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/data.html?f=data/virtual-clinic/chest-pain/presentations_A.csv) · [presentations_B.csv](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/data.html?f=data/virtual-clinic/chest-pain/presentations_B.csv) | CC BY 4.0 |

<table>
<tr><td width="50%"><img src="screenshots/lab_part_a_shapley.png" alt="Interactive lab, Part A: the Shapley values of three variables of patient 172 from the six orders in which they can join, with the check that they add up to the prediction." width="100%"></td><td width="50%"><img src="screenshots/notebook_gradcam.png" alt="Python notebook, Stop 2, Application 2.1: the Grad-CAM map of the test view that the network flags with the highest probability, over the end-diastolic and end-systolic frames with the expert outline. Images: CAMUS, CC BY-NC-SA 4.0." width="100%"></td></tr>
<tr><td>Interactive lab, Part A: the Shapley values of three variables of patient 172 from the six orders in which they can join, with the check that they add up to the prediction.</td><td>Python notebook, Stop 2, Application 2.1: the Grad-CAM map of the test view that the network flags with the highest probability, over the end-diastolic and end-systolic frames with the expert outline. Images: CAMUS, CC BY-NC-SA 4.0.</td></tr>
<tr><td width="50%"><img src="screenshots/lab_part_d_monitoring.png" alt="Interactive lab, Part D: the subgroups of the test presentations of hospital A at a threshold for discharge, and observed minus expected events at hospital B in the order of arrival, with an update of the intercept." width="100%"></td><td width="50%"><img src="figures/w09_scene.png" alt="Lecture page, 3D scene: the eight coalitions of the chest pain type, exercise angina and sex of patient 172 as the corners of a cube. Every path from the empty corner to the full one is an order in which the variables join." width="100%"></td></tr>
<tr><td>Interactive lab, Part D: the subgroups of the test presentations of hospital A at a threshold for discharge, and observed minus expected events at hospital B in the order of arrival, with an update of the intercept.</td><td>Lecture page, 3D scene: the eight coalitions of the chest pain type, exercise angina and sex of patient 172 as the corners of a cube. Every path from the empty corner to the full one is an order in which the variables join.</td></tr>
</table>

## Weekly project: Visualising with Grad-CAM where an echocardiography model looks, compared with the reading of an expert

At stage 9 of the virtual clinic a quality and safety committee is set up: The committee examines how accurate a model is and on what it bases its decisions before the model reaches the patients. In the project the committee examines the echocardiography network of Topic 4. The accuracy of the network is measured per view and per patient with intervals, the Grad-CAM maps of the 100 test views are compared with the outlines drawn by the experts, the maps are computed again after the weights of the network have been replaced at random, and the two views of the case of the week are read one by one.

> **The case of the week.** patient0051 of the test set of CAMUS is a man of 51 years. His ejection fraction, measured with the biplane method, is 29 percent; the quality of both apical views is marked as good. The network predicts an ejection fraction below 45 percent in both views. Compared with the outline drawn by the expert, is the place the network looks at when it makes this decision enough for the committee to trust the decision?

<p align="center"><img src="figures/w09_story.png" alt="The case of the week in the quality and safety committee" width="100%"></p>

*The 3D animation in the [weekly project of the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-09/lecture.html#weekly-project) follows the case step by step.*

**What is to be done?** Build and run the application of the committee step by step with the project prompt of the Python notebook or with the code of Application 2.1. Then answer five questions in a report of one or two pages written with the [report template](../templates/Report_Template.docx): What is the test AUC of the network per view and per patient, with intervals? How much of the weight of the maps falls inside the expert outline, and how does this share change with a low and a normal EF, with right and wrong predictions and with the three grades of image quality? How much do the maps of copies with random weights in the last block or in every layer resemble those of the trained network? Where does the map look in the two views of patient0051? How would you explain to the committee in half a page what these maps can support and what they cannot? Add the AI usage log of the week.

**What is to be submitted?** The Python notebook with the code and the outputs of the project, the report and the AI usage log are submitted.

**Prompt and code.** The prompt of the project is in [PROMPTS.md](PROMPTS.md#weekly-project-visualising-with-grad-cam-where-an-echocardiography-model-looks-compared-with-the-reading-of-an-expert), and the complete code of the project is in a collapsed cell at the end of the Python notebook. [Open the project in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-09/NB09_reliability_and_explainable_ai.ipynb#scrollTo=project).

**Submission.** The weekly project is sent by e-mail to utkukose@sdu.edu.tr or utkukose@gmail.com before the session of Week 10. The e-mail holds the files named under "What is to be submitted?" and the learning log exported from the interactive lab. The weekly projects make up 40 percent of the assessment; the criteria are in the syllabus.

## Learning outcomes

By the end of the week, participants are expected to explain the difference between an interpretable model and an explanation after the fact, and between a local and a global explanation. They should be able to compute Shapley values from the coalitions one by one, to show how the background and dummy columns change an explanation, and to use the closed form of the logistic regression. They should be able to run LIME with its number of neighbours, its kernel width and its spread over seed values, to compute the Grad-CAM map of a convolutional network and compare it with the expert outline, and to put the map through a sanity check with randomised networks. They should be able to compare the inputs of two hospitals with a domain classifier, to monitor observed minus expected events with a band, to use calibration and the confidence score in selective prediction, and to report the performance of a model in subgroups with Wilson intervals. Finally, they should be able to describe where a model stands under the KVKK, the GDPR, the MDR and the EU AI Act, and to review explanation code written by an AI tool with seven questions.

## Training flow of the session

The four hours of the session follow the plan below, in the order of the topics.

| Time | Activity |
|---|---|
| 0:00-0:10 | The stage of the virtual clinic is introduced briefly. The Python notebook is opened in Google Colab, and its setup cell is run. |
| 0:10-0:20 | Topic 1 presents the black box problem, interpretable models and explanations after the fact. |
| 0:20-0:35 | Topic 2 presents Shapley values, coalitions, the background and the closed form of the logistic regression. Part A of the interactive lab follows. |
| 0:35-1:15 | Topic 3 presents LIME, the kernel width and stability. Part B of the interactive lab and the three applications of Stop 1 of the Python notebook follow. |
| 1:15-1:30 | Topic 4 presents Grad-CAM and sanity checks by randomisation. Part C of the interactive lab follows. |
| 1:30-1:40 | A break is given. |
| 1:40-2:15 | Topic 5 presents the mini project, which compares the Shapley values of LDL, age and the EF in a model of CAD in the registry. The two applications of Stop 2 of the Python notebook follow. |
| 2:15-2:30 | Topic 6 presents distribution shift, the domain classifier and monitoring with observed minus expected events. |
| 2:30-2:40 | Topic 7 presents calibration, the confidence score and selective prediction. |
| 2:40-3:25 | Topic 8 presents performance in subgroups, notions of fairness and fairness through unawareness. Part D of the interactive lab and the three applications of Stop 3 of the Python notebook follow. |
| 3:25-3:40 | Topic 9 presents the frame of the KVKK, the GDPR, the MDR and the EU AI Act. |
| 3:40-3:55 | Topic 10 presents the review of explanation code written by an AI tool and the paper of the week. Part E of the interactive lab follows. |
| 3:55-4:00 | The weekly project, Grad-CAM maps compared with the outlines of the experts, is introduced. |

## With your own data

The Python notebook closes with a section on examining a model in your own institution with the methods of the week: exporting the end-diastolic and end-systolic frames of the apical views from the imaging system, drawing the measurements of the experts without seeing the prediction of the model, a de-identification that covers both the DICOM headers and the text written onto the image, and joining sex and age with the same key for the analyses of subgroups. Real patient data are processed only on the computer of the institution; they are never uploaded to Colab, to another cloud service or to an AI tool. [Open the section in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-09/NB09_reliability_and_explainable_ai.ipynb#scrollTo=own-data).

## Optional research assignment

Search PubMed for one study, published in 2020 or later, that explained an AI model in cardiology with SHAP, LIME, Grad-CAM or a similar method. Summarise it in half a page: the model and the data, the method of explanation with its background or settings, whether a sanity check or a comparison with experts was made, whether the results were reported by sex and age, and what the authors concluded from the explanation. The three questions of [the paper of the week](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-09/lecture.html#the-paper-of-the-week) can guide the summary. The assignment is not graded.

## Next week

**[Week 10: Clinical decision support systems (CDSS)](../../en/week-10/README.md)**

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
