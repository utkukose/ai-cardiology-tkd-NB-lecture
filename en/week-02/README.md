> **Türkçe:** Bu eğitim Türkçe yürütülmektedir. **[Bu haftanın Türkçe sayfasına geçiniz](../../tr/hafta-02/README.md)**

<div align="center">

# Week 2: Machine learning fundamentals

**Artificial Intelligence with Python: A Hands-on Training Program for Cardiologists**<br>
Turkish Society of Cardiology

*The virtual clinic, stage 2: The risk outpatient clinic*

[Course home](../../README.md) · [Syllabus](../../SYLLABUS.md) · [Setup](../../SETUP.md) · [Türkçe](../../tr/hafta-02/README.md)

</div>

To start the week directly, **[open the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-02/lecture.html)**. The materials, the order of the topics and the weekly project of the week are described below.

## About the week

This week builds the first models of machine learning. The first part works with classification and regression on the Cleveland data and on the registry of the virtual clinic, which grows to 2,000 patients: the modelling pipeline of scikit-learn, logistic regression for the risk of coronary artery disease (CAD), the confusion matrix, the ROC curve and cross-validation, a decision tree and a random forest, and a mini project on the Cleveland data. The second part looks for subgroups of the patients with heart failure with k-means, draws them on t-SNE and UMAP maps, follows them over time with Kaplan-Meier curves and deals with a rare outcome with class weights and SMOTE. Each topic is applied at a stop of the Python notebook, step by step in Python or with a ready prompt for an artificial intelligence (AI) tool. In the weekly project, the risk outpatient clinic of the virtual clinic opens.

The session lasts 4 hours. About 3 hours should be set aside for the weekly project.

## Materials

| Material | Link | What it is for |
|---|---|---|
| **Lecture page** | [Open the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-02/lecture.html) | The teaching of the ten topics of the week. The boxes in the topics lead to the parts of the interactive lab, and the stop boxes lead to the applications in the Python notebook. |
| **Formula guide** | [Open the formula guide](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-02/formulas.html) | Every formula of the lecture page in more detail: what it computes, how it is derived and its sources, with a calculator that solves it step by step with numbers. The button below each formula on the lecture page opens its section. |
| **Interactive lab** | [Open the interactive lab](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-02/lab.html) | Parts A to E, without code. The self-assessment, the reflection and the learning log are in the lab too. |
| **Python notebook** | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-02/NB02_machine_learning_fundamentals.ipynb)<br>[Download for Jupyter Notebook (zip)](https://github.com/utkukose/ai-cardiology-tkd-NB-lecture/raw/main/en/week-02/NB02_machine_learning_fundamentals.zip) | The eight applications of the three stops and the weekly project of the week are worked here. Each application has three parts: Python basics, Prompt and application, and Ready application. The Python notebook runs in Google Colab with nothing to install, or on your own computer as described on the [setup page](../../SETUP.md). |
| **Prompts** | [PROMPTS.md](PROMPTS.md) | Every prompt of the Python notebook, with the fix prompt. On GitHub, each prompt has a copy button. |
| **PDF lecture notes** | [Week02_Lecture_Notes.pdf](Week02_Lecture_Notes.pdf) | The printable version of the lecture page. |

## Flow of the week

Each topic is read on the lecture page, and the part of the interactive lab that belongs to it, if there is one, is done. The applications of the topics are worked at stops in the Python notebook that bring several topics together: Each stop comes after the topics it gathers on the lecture page and holds their applications in order. Each application has three parts, and each part opens with a button of its own colour in the stop boxes of the lecture page. In <img src="../../assets/readme/button_basics_en.png" alt="1 · Python basics" height="32" align="absmiddle">, the Python of the application is learned with small examples. In <img src="../../assets/readme/button_prompt_en.png" alt="2 · Prompt and application" height="32" align="absmiddle">, an AI tool writes the code of the application from a prepared prompt. <img src="../../assets/readme/button_ready_en.png" alt="3 · Ready application" height="32" align="absmiddle"> gives the complete code of the application step by step. Each part starts with a cell that downloads and reads its own data, so every part can be run on its own. The times below are for a participant who works through the week alone.

| Step | Lecture page | Interactive lab | Python notebook | Time |
|---|---|---|---|---|
| 1 | [Topic 1: The modelling pipeline with scikit-learn](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-02/lecture.html#topic-1) |  |  | 15 minutes |
| 2 | [Topic 2: Logistic regression: Predicting the risk of CAD](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-02/lecture.html#topic-2) | [Part A](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-02/lab.html#part-a) |  | 15 minutes |
| 3 | [Topic 3: Cross-validation, ROC-AUC; interpreting sensitivity and specificity](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-02/lecture.html#topic-3) | [Part B](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-02/lab.html#part-b) |  | 20 minutes |
| 4 | [Topic 4: Mini project: A CAD prediction model with the Cleveland Heart Disease data set, ROC curve and AUC analysis](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-02/lecture.html#topic-4) |  | **[Stop 1: Mini project: A CAD prediction model, ROC curve and AUC](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-02/NB02_machine_learning_fundamentals.ipynb#scrollTo=stop-1)**<br>1.1 [The Cleveland data ready for a model](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-02/NB02_machine_learning_fundamentals.ipynb#scrollTo=stop-1-1): [Python basics](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-02/NB02_machine_learning_fundamentals.ipynb#scrollTo=stop-1-1-basics) · [Prompt and application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-02/NB02_machine_learning_fundamentals.ipynb#scrollTo=stop-1-1-prompt) · [Ready application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-02/NB02_machine_learning_fundamentals.ipynb#scrollTo=stop-1-1-app)<br>1.2 [The CAD model of the registry](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-02/NB02_machine_learning_fundamentals.ipynb#scrollTo=stop-1-2): [Python basics](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-02/NB02_machine_learning_fundamentals.ipynb#scrollTo=stop-1-2-basics) · [Prompt and application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-02/NB02_machine_learning_fundamentals.ipynb#scrollTo=stop-1-2-prompt) · [Ready application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-02/NB02_machine_learning_fundamentals.ipynb#scrollTo=stop-1-2-app)<br>1.3 [Measuring the CAD model](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-02/NB02_machine_learning_fundamentals.ipynb#scrollTo=stop-1-3): [Python basics](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-02/NB02_machine_learning_fundamentals.ipynb#scrollTo=stop-1-3-basics) · [Prompt and application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-02/NB02_machine_learning_fundamentals.ipynb#scrollTo=stop-1-3-prompt) · [Ready application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-02/NB02_machine_learning_fundamentals.ipynb#scrollTo=stop-1-3-app)<br>1.4 [Mini project: The CAD model of the Cleveland data](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-02/NB02_machine_learning_fundamentals.ipynb#scrollTo=stop-1-4): [Python basics](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-02/NB02_machine_learning_fundamentals.ipynb#scrollTo=stop-1-4-basics) · [Prompt and application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-02/NB02_machine_learning_fundamentals.ipynb#scrollTo=stop-1-4-prompt) · [Ready application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-02/NB02_machine_learning_fundamentals.ipynb#scrollTo=stop-1-4-app) | 1 hour 30 minutes |
| 5 | [Topic 5: Comparing a decision tree and a random forest](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-02/lecture.html#topic-5) |  |  | 15 minutes |
| 6 | [Topic 6: Dealing with imbalanced data (SMOTE)](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-02/lecture.html#topic-6) |  | **[Stop 2: Testing a model honestly](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-02/NB02_machine_learning_fundamentals.ipynb#scrollTo=stop-2)**<br>2.1 [A decision tree and a random forest](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-02/NB02_machine_learning_fundamentals.ipynb#scrollTo=stop-2-1): [Python basics](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-02/NB02_machine_learning_fundamentals.ipynb#scrollTo=stop-2-1-basics) · [Prompt and application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-02/NB02_machine_learning_fundamentals.ipynb#scrollTo=stop-2-1-prompt) · [Ready application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-02/NB02_machine_learning_fundamentals.ipynb#scrollTo=stop-2-1-app)<br>2.2 [A rare outcome: The event within 12 months](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-02/NB02_machine_learning_fundamentals.ipynb#scrollTo=stop-2-2): [Python basics](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-02/NB02_machine_learning_fundamentals.ipynb#scrollTo=stop-2-2-basics) · [Prompt and application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-02/NB02_machine_learning_fundamentals.ipynb#scrollTo=stop-2-2-prompt) · [Ready application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-02/NB02_machine_learning_fundamentals.ipynb#scrollTo=stop-2-2-app) | 45 minutes |
| 7 | [Topic 7: Finding subgroups of patients with k-means](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-02/lecture.html#topic-7) | [Part C](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-02/lab.html#part-c) |  | 20 minutes |
| 8 | [Topic 8: UMAP / t-SNE visualisation](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-02/lecture.html#topic-8) |  |  | 10 minutes |
| 9 | [Topic 9: Survival analysis: The Kaplan-Meier curve](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-02/lecture.html#topic-9) | [Part D](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-02/lab.html#part-d) |  | 15 minutes |
| 10 | [Topic 10: Working with an AI tool: Reviewing a model](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-02/lecture.html#topic-10) | [Part E](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-02/lab.html#part-e) | **[Stop 3: Subgroups and survival](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-02/NB02_machine_learning_fundamentals.ipynb#scrollTo=stop-3)**<br>3.1 [Subgroups of heart failure and their maps](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-02/NB02_machine_learning_fundamentals.ipynb#scrollTo=stop-3-1): [Python basics](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-02/NB02_machine_learning_fundamentals.ipynb#scrollTo=stop-3-1-basics) · [Prompt and application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-02/NB02_machine_learning_fundamentals.ipynb#scrollTo=stop-3-1-prompt) · [Ready application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-02/NB02_machine_learning_fundamentals.ipynb#scrollTo=stop-3-1-app)<br>3.2 [Kaplan-Meier curves of heart failure](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-02/NB02_machine_learning_fundamentals.ipynb#scrollTo=stop-3-2): [Python basics](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-02/NB02_machine_learning_fundamentals.ipynb#scrollTo=stop-3-2-basics) · [Prompt and application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-02/NB02_machine_learning_fundamentals.ipynb#scrollTo=stop-3-2-prompt) · [Ready application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-02/NB02_machine_learning_fundamentals.ipynb#scrollTo=stop-3-2-app) | 55 minutes |
| 11 | Self-assessment, reflection and the export of the learning log | [Tab *Check yourself*](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-02/lab.html#check) | | 20 minutes |
| | **Total without the weekly project** | | | **5 hours 20 minutes** |
| 12 | [Weekly project](#weekly-project-the-risk-outpatient-clinic) | | [Project in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-02/NB02_machine_learning_fundamentals.ipynb#scrollTo=project) · [Project prompt](PROMPTS.md#weekly-project-the-risk-outpatient-clinic) | about 3 hours |

## Data sets of the week

The week uses four data sets. The lecture page presents each of them, with tables that show its contents, in a data box at the place where it is first used; the names in the first column lead to these boxes.

| Data set | Type and size | Where it is used | Files | License |
|---|---|---|---|---|
| [The Cleveland data of the UCI Heart Disease collection](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-02/lecture.html#data-cleveland) | Real patients; 303 patients, 14 columns | Topic 1 (Application 1.1), the mini project of Topic 4 (Application 1.4) and the comparison of Topic 5 (Application 2.1) | [data/uci-heart-disease/processed.cleveland.data](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/data.html?f=data/uci-heart-disease/processed.cleveland.data) | CC BY 4.0 |
| [The registry of 2,000 patients of the virtual clinic](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-02/lecture.html#data-registry2000) | Synthetic; 2,000 patients, 39 columns | Topics 2, 3 and 5 to 9 (Applications 1.2, 1.3, 2.1, 2.2, 3.1 and 3.2) and the weekly project; Topics 7 to 9 use its 407 patients with heart failure | [data/virtual-clinic/registry_2000.csv](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/data.html?f=data/virtual-clinic/registry_2000.csv) | CC BY 4.0 |
| [The follow-up of the registry](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-02/lecture.html#data-followup) | Synthetic; 2,000 patients, 4 columns | Topics 6 and 9 (Applications 2.2 and 3.2) and the weekly project | [data/virtual-clinic/followup.csv](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/data.html?f=data/virtual-clinic/followup.csv) | CC BY 4.0 |
| [The phenogroups of the patients with heart failure](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-02/lecture.html#data-project) | Synthetic; 407 patients, 2 columns | The weekly project | [data/virtual-clinic/phenogroups.csv](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/data.html?f=data/virtual-clinic/phenogroups.csv) | CC BY 4.0 |

<table>
<tr><td width="50%"><img src="screenshots/lab_part_b_threshold.png" alt="Interactive lab, Part B: The 600 test patients of the model of the registry lie on two strips by their probability of CAD. The threshold of the largest Youden index sets the confusion matrix and the point on the ROC curve." width="100%"></td><td width="50%"><img src="screenshots/notebook_kaplan_meier.png" alt="Python notebook, Stop 3, Application 3.2, Python basics: The Kaplan-Meier curves of the patients with HFrEF and HFpEF of the registry, drawn with lifelines and their confidence bands." width="100%"></td></tr>
<tr><td>Interactive lab, Part B: The 600 test patients of the model of the registry lie on two strips by their probability of CAD. The threshold of the largest Youden index sets the confusion matrix and the point on the ROC curve.</td><td>Python notebook, Stop 3, Application 3.2, Python basics: The Kaplan-Meier curves of the patients with HFrEF and HFpEF of the registry, drawn with lifelines and their confidence bands.</td></tr>
<tr><td width="50%"><img src="screenshots/lab_part_c_kmeans_3d.png" alt="Interactive lab, Part C: k-means runs step by step on the 407 patients with heart failure in a 3D space of three standardised variables, with the WCSS, the silhouette and the agreement with the hidden phenogroups." width="100%"></td><td width="50%"><img src="figures/w02_scene.png" alt="Lecture page, 3D scene: The case of the week, VC-0303, among the patients with heart failure, after k-means has found three clusters in the space of LVEF, E/e' and TAPSE." width="100%"></td></tr>
<tr><td>Interactive lab, Part C: k-means runs step by step on the 407 patients with heart failure in a 3D space of three standardised variables, with the WCSS, the silhouette and the agreement with the hidden phenogroups.</td><td>Lecture page, 3D scene: The case of the week, VC-0303, among the patients with heart failure, after k-means has found three clusters in the space of LVEF, E/e' and TAPSE.</td></tr>
</table>

## Weekly project: The risk outpatient clinic

At stage 2 of the virtual clinic, the risk outpatient clinic opens. Its registry has grown to 2,000 patients with echocardiographic details and up to five years of follow-up, and the heart failure service asks whether its 407 patients with heart failure form subgroups with a different course, beyond the categories of the ejection fraction. The project builds the answer as one application that brings the topics of the second part together: The nine variables are standardised and clustered with k-means, the clusters receive names from their means, Kaplan-Meier curves and log-rank tests compare their prognosis with that of HFrEF and HFpEF, and the clusters are compared with the phenogroups that the course hid in the registry. The screen of the heart failure service is a small interface in the Python notebook: A patient is chosen from a list, and the screen shows the values of the patient, the cluster and the Kaplan-Meier curves of the clusters, with the cluster of the patient highlighted.

> **The case of the week.** VC-0303, a woman of 79 years with HFpEF, comes to the heart failure service. Her LVEF is 60 percent, her eGFR 52 mL/min/1.73 m², her NT-proBNP 3,515 pg/mL and her left atrial volume index 45 mL/m². Of all patients with HFpEF, 78.8 percent are free of death and of hospitalisation for heart failure at 24 months. Is this the prognosis that applies to her?

<p align="center"><img src="figures/w02_story.png" alt="The case of the week in the heart failure unit" width="100%"></p>

*The 3D animation in the [weekly project of the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-02/lecture.html#weekly-project) follows the case step by step.*

**What is to be done?** Build the application of the heart failure service with the project prompt of the Python notebook, or step by step with the code of the stops, and run it. Then answer four questions in a report of one or two pages written with the [report template](../templates/Report_Template.docx): How many clusters did you choose, and on what grounds? How would you describe each cluster in clinical terms? How do the Kaplan-Meier curves of the clusters compare with those of HFrEF and HFpEF, and what do the log-rank tests show? How well do the clusters agree with the hidden phenogroups, and which prognosis applies to VC-0303? Add the AI usage log of the week.

**What is to be submitted?** The Python notebook with the code and the outputs of the project, the report and the AI usage log are submitted.

**Prompt and code.** The prompt of the project is in [PROMPTS.md](PROMPTS.md#weekly-project-the-risk-outpatient-clinic), and the complete code of the project is in a collapsed cell at the end of the Python notebook. [Open the project in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-02/NB02_machine_learning_fundamentals.ipynb#scrollTo=project).

**Submission.** The weekly project is sent by e-mail to utkukose@sdu.edu.tr or utkukose@gmail.com before the session of Week 3. The e-mail holds the files named under "What is to be submitted?" and the learning log exported from the interactive lab. The weekly projects make up 40 percent of the assessment; the criteria are in the syllabus.

## Learning outcomes

By the end of the week, participants are expected to explain supervised and unsupervised learning, the training and the test set and overfitting, and to prepare a patient table for a model: missing values, dummy variables, standardisation and the pipeline of scikit-learn. They should be able to fit a linear and a logistic regression, to read coefficients as odds ratios, and to judge a model with the confusion matrix, sensitivity, specificity, the predictive values, the ROC curve with its AUC and cross-validation, while avoiding data leakage. They should be able to compare a decision tree and a random forest with logistic regression on the same patients and to build the CAD model of the Cleveland data as a whole. They should be able to find subgroups of patients with k-means, to choose their number with the silhouette and clinical sense, and to draw them on PCA, t-SNE and UMAP maps. Finally, they should be able to estimate Kaplan-Meier curves with censored patients, to compare them with the log-rank test, to handle a rare outcome with class weights and SMOTE while watching the calibration, and to review a model built by an AI tool with four questions.

## Training flow of the session

The four hours of the session follow the plan below, in the order of the topics.

| Time | Activity |
|---|---|
| 0:00-0:10 | The topics and the data sets of the week are introduced briefly. The Python notebook is opened in Google Colab, and its setup cell is run. |
| 0:10-0:30 | Topic 1 presents machine learning, regression and the modelling pipeline of scikit-learn. |
| 0:30-0:50 | Topic 2 presents logistic regression for the risk of CAD. Part A of the interactive lab follows. |
| 0:50-1:15 | Topic 3 presents the confusion matrix, the ROC curve, the interpretation of sensitivity and specificity and cross-validation. Part B of the interactive lab follows. |
| 1:15-1:45 | Topic 4 is the mini project with the Cleveland data: a CAD prediction model with its ROC curve and AUC. The four applications of Stop 1 of the Python notebook follow. |
| 1:45-2:00 | Topic 5 compares a decision tree and a random forest. |
| 2:00-2:10 | A break is given. |
| 2:10-2:40 | Topic 6 presents imbalanced data, class weights and SMOTE. The two applications of Stop 2 of the Python notebook follow. |
| 2:40-3:00 | Topics 7 and 8 present k-means, the silhouette and the maps of PCA, t-SNE and UMAP. Part C of the interactive lab follows. |
| 3:00-3:15 | Topic 9 presents censoring, the Kaplan-Meier curve and the log-rank test. Part D of the interactive lab follows. |
| 3:15-3:25 | Topic 10 presents the review of a model built by an AI tool. Part E of the interactive lab follows. |
| 3:25-3:50 | The two applications of Stop 3 of the Python notebook are worked. |
| 3:50-4:00 | The weekly project, the risk outpatient clinic, is introduced. |

## With your own data

The Python notebook closes with a section on running the applications of the week on the data of your own institution: a registry of risk factors with the result of angiography, a table of echocardiographic measurements or the follow-up of a cohort with dates of events and of last contacts. Real patient data are processed only on the computer of the institution; they are never uploaded to Colab, to another cloud service or to an AI tool. [Open the section in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-02/NB02_machine_learning_fundamentals.ipynb#scrollTo=own-data).

## Optional research assignment

Search PubMed for one study, published in 2023 or later, that found subgroups of patients with heart failure by unsupervised clustering and compared their outcomes. Summarise it in half a page: the population, the variables of the clustering, the method and the number of clusters, the outcomes and one limitation. The three questions of [the paper of the week](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-02/lecture.html#the-paper-of-the-week) can guide the summary. The assignment is not graded.

## Next week

**[Week 3: Deep learning and CNN fundamentals](../../en/week-03/README.md)**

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
