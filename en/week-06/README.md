> **Türkçe:** Bu eğitim Türkçe yürütülmektedir. **[Bu haftanın Türkçe sayfasına geçiniz](../../tr/hafta-06/README.md)**

<div align="center">

# Week 6: NLP and clinical text mining

**Artificial Intelligence with Python: A Hands-on Training Program for Cardiologists**<br>
Turkish Society of Cardiology

*The virtual clinic, stage 6: The report archive*

[Course home](../../README.md) · [Syllabus](../../SYLLABUS.md) · [Setup](../../SETUP.md) · [Türkçe](../../tr/hafta-06/README.md)

</div>

To start the week directly, **[open the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-06/lecture.html)**. The materials, the order of the topics and the weekly project of the week are described below.

## About the week

This week turns the clinical texts of the virtual clinic, its discharge summaries and coronary angiography reports, into data that a program can count and learn from. In 3,600 synthetic summaries of two hospitals, six chronic diagnoses are found first with keywords, then with an assertion rule that separates negation, family history and uncertainty, and finally by adding drugs and laboratory values. The summaries are turned into TF-IDF vectors and word vectors, BioBERT and a small Turkish BERT model are loaded from the Hugging Face Hub, and the Turkish model is fine-tuned for named entity recognition of diagnoses, drugs and procedures. In the mini project, an NER pipeline extracts STEMI, AF and heart failure from the summaries. In the second part of the week, coronary angiography reports are turned into tables and conclusions as a registry would read them, a summary written by an AI tool is checked against its source, and the archive is screened with the criteria of a clinical trial. A clinical assistant built on large language models is discussed as a concept. Each topic is applied at a stop of the Python notebook, step by step in Python or with a ready prompt for an artificial intelligence (AI) tool. In the weekly project, the report archive of the virtual clinic opens, and the degree of stenosis and the affected vessel are read from the angiography reports.

The session lasts 4 hours. About 3 hours should be set aside for the weekly project.

## Materials

| Material | Link | What it is for |
|---|---|---|
| **Lecture page** | [Open the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-06/lecture.html) | The teaching of the ten topics of the week. The boxes in the topics lead to the parts of the interactive lab, and the stop boxes lead to the applications in the Python notebook. |
| **Interactive lab** | [Open the interactive lab](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-06/lab.html) | Parts A to E, without code. The self-assessment, the reflection and the learning log are in the lab too. |
| **Python notebook** | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-06/NB06_clinical_text_mining.ipynb)<br>[Download for Jupyter Notebook (zip)](https://github.com/utkukose/ai-cardiology-tkd-NB-lecture/raw/main/en/week-06/NB06_clinical_text_mining.zip) | The eight applications of the three stops and the weekly project of the week are worked here. Each application has three parts: Python basics, Prompt and application, and Ready application. The Python notebook runs in Google Colab with nothing to install, or on your own computer as described on the [setup page](../../SETUP.md). |
| **Prompts** | [PROMPTS.md](PROMPTS.md) | Every prompt of the Python notebook, with the fix prompt. On GitHub, each prompt has a copy button. |
| **PDF lecture notes** | [Week06_Lecture_Notes.pdf](Week06_Lecture_Notes.pdf) | The printable version of the lecture page. |

## Flow of the week

Each topic is read on the lecture page, and the part of the interactive lab that belongs to it, if there is one, is done. The applications of the topics are worked at stops in the Python notebook that bring several topics together: Each stop comes after the topics it gathers on the lecture page and holds their applications in order. Each application has three parts, and each part opens with a button of its own colour in the stop boxes of the lecture page. In <img src="../../assets/readme/button_basics_en.png" alt="1 · Python basics" height="32" align="absmiddle">, the Python of the application is learned with small examples. In <img src="../../assets/readme/button_prompt_en.png" alt="2 · Prompt and application" height="32" align="absmiddle">, an AI tool writes the code of the application from a prepared prompt. <img src="../../assets/readme/button_ready_en.png" alt="3 · Ready application" height="32" align="absmiddle"> gives the complete code of the application step by step. Each part starts with a cell that downloads and reads its own data, so every part can be run on its own. The times below are for a participant who works through the week alone.

| Step | Lecture page | Interactive lab | Python notebook | Time |
|---|---|---|---|---|
| 1 | [Topic 1: Tokenization and lemmatization](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-06/lecture.html#topic-1) | [Part A](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-06/lab.html#part-a) · [Part B](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-06/lab.html#part-b) |  | 35 minutes |
| 2 | [Topic 2: The concepts of TF-IDF and word embedding](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-06/lecture.html#topic-2) | [Part C](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-06/lab.html#part-c) |  | 30 minutes |
| 3 | [Topic 3: BERT / BioBERT: Loading from the Hugging Face Hub](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-06/lecture.html#topic-3) |  | **[Stop 1: From words to language models](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-06/NB06_clinical_text_mining.ipynb#scrollTo=stop-1)**<br>1.1 [The words of the discharge summaries and a rule for six diagnoses](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-06/NB06_clinical_text_mining.ipynb#scrollTo=stop-1-1): [Python basics](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-06/NB06_clinical_text_mining.ipynb#scrollTo=stop-1-1-basics) · [Prompt and application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-06/NB06_clinical_text_mining.ipynb#scrollTo=stop-1-1-prompt) · [Ready application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-06/NB06_clinical_text_mining.ipynb#scrollTo=stop-1-1-app)<br>1.2 [TF-IDF, logistic regression and word vectors](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-06/NB06_clinical_text_mining.ipynb#scrollTo=stop-1-2): [Python basics](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-06/NB06_clinical_text_mining.ipynb#scrollTo=stop-1-2-basics) · [Prompt and application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-06/NB06_clinical_text_mining.ipynb#scrollTo=stop-1-2-prompt) · [Ready application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-06/NB06_clinical_text_mining.ipynb#scrollTo=stop-1-2-app)<br>1.3 [BERT and BioBERT from the Hugging Face Hub](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-06/NB06_clinical_text_mining.ipynb#scrollTo=stop-1-3): [Python basics](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-06/NB06_clinical_text_mining.ipynb#scrollTo=stop-1-3-basics) · [Prompt and application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-06/NB06_clinical_text_mining.ipynb#scrollTo=stop-1-3-prompt) · [Ready application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-06/NB06_clinical_text_mining.ipynb#scrollTo=stop-1-3-app) | 1 hour 20 minutes |
| 4 | [Topic 4: Turkish medical language models (BERTurk)](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-06/lecture.html#topic-4) |  |  | 20 minutes |
| 5 | [Topic 5: Named Entity Recognition (NER): Drug, diagnosis, procedure](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-06/lecture.html#topic-5) |  |  | 25 minutes |
| 6 | [Topic 6: Mini project: Automatic extraction of diagnoses (STEMI, AF, HF) from synthetic Turkish discharge summaries: An NER pipeline](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-06/lecture.html#topic-6) |  | **[Stop 2: A Turkish language model, NER and the extraction of diagnoses](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-06/NB06_clinical_text_mining.ipynb#scrollTo=stop-2)**<br>2.1 [A Turkish language model: Tokens and the masked language model](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-06/NB06_clinical_text_mining.ipynb#scrollTo=stop-2-1): [Python basics](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-06/NB06_clinical_text_mining.ipynb#scrollTo=stop-2-1-basics) · [Prompt and application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-06/NB06_clinical_text_mining.ipynb#scrollTo=stop-2-1-prompt) · [Ready application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-06/NB06_clinical_text_mining.ipynb#scrollTo=stop-2-1-app)<br>2.2 [Fine-tuning for entities: Diagnosis, drug and procedure](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-06/NB06_clinical_text_mining.ipynb#scrollTo=stop-2-2): [Python basics](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-06/NB06_clinical_text_mining.ipynb#scrollTo=stop-2-2-basics) · [Prompt and application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-06/NB06_clinical_text_mining.ipynb#scrollTo=stop-2-2-prompt) · [Ready application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-06/NB06_clinical_text_mining.ipynb#scrollTo=stop-2-2-app)<br>2.3 [Mini project: STEMI, AF and heart failure with an NER pipeline](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-06/NB06_clinical_text_mining.ipynb#scrollTo=stop-2-3): [Python basics](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-06/NB06_clinical_text_mining.ipynb#scrollTo=stop-2-3-basics) · [Prompt and application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-06/NB06_clinical_text_mining.ipynb#scrollTo=stop-2-3-prompt) · [Ready application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-06/NB06_clinical_text_mining.ipynb#scrollTo=stop-2-3-app) | 1 hour 15 minutes |
| 7 | [Topic 7: Automatic summarisation of radiology reports](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-06/lecture.html#topic-7) | [Part D](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-06/lab.html#part-d) |  | 30 minutes |
| 8 | [Topic 8: Clinical trial eligibility detection](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-06/lecture.html#topic-8) |  | **[Stop 3: Summarising reports and screening for trials](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-06/NB06_clinical_text_mining.ipynb#scrollTo=stop-3)**<br>3.1 [Summarising angiography reports: Vessel, stenosis and conclusion](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-06/NB06_clinical_text_mining.ipynb#scrollTo=stop-3-1): [Python basics](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-06/NB06_clinical_text_mining.ipynb#scrollTo=stop-3-1-basics) · [Prompt and application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-06/NB06_clinical_text_mining.ipynb#scrollTo=stop-3-1-prompt) · [Ready application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-06/NB06_clinical_text_mining.ipynb#scrollTo=stop-3-1-app)<br>3.2 [Screening the archive for a course trial](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-06/NB06_clinical_text_mining.ipynb#scrollTo=stop-3-2): [Python basics](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-06/NB06_clinical_text_mining.ipynb#scrollTo=stop-3-2-basics) · [Prompt and application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-06/NB06_clinical_text_mining.ipynb#scrollTo=stop-3-2-prompt) · [Ready application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-06/NB06_clinical_text_mining.ipynb#scrollTo=stop-3-2-app) | 50 minutes |
| 9 | [Topic 9: Clinical assistant with large language models (LLM) (concept)](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-06/lecture.html#topic-9) |  |  | 25 minutes |
| 10 | [Topic 10: Reviewing a text pipeline written by an AI tool](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-06/lecture.html#topic-10) | [Part E](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-06/lab.html#part-e) |  | 30 minutes |
| 11 | Self-assessment, reflection and export of the learning log | [The tab *Check yourself*](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-06/lab.html#check) | | 20 minutes |
| | **Total without the weekly project** | | | **7 hours** |
| 12 | [Weekly project](#weekly-project-stenosis-and-vessel-in-angiography-reports) | | [Project in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-06/NB06_clinical_text_mining.ipynb#scrollTo=project) · [Project prompt](PROMPTS.md#weekly-project-stenosis-and-vessel-in-angiography-reports) | about 3 hours |

## Data sets of the week

The week uses the report archive of the virtual clinic. The lecture page presents the discharge summaries of the archive in Topic 1 and its angiography reports in Topic 7, each in a data box with tables that show its contents and with example reports; the names in the first column lead to these boxes. The files of the archive are in the repository. The two language models of Application 1.3 and Stop 2, BioBERT (about 436 MB) and the small Turkish BERT model (about 19 MB), are downloaded from the Hugging Face Hub.

| Data set | Type and size | Where it is used | Files | License |
|---|---|---|---|---|
| [The discharge summaries of the report archive](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-06/lecture.html#data-archive) | Synthetic; the summaries of 3,600 patients (hospital A in Turkish and English, hospital B in Turkish), the values of the registry and the annotated entities | Topics 1-6 and 8 (Stops 1 and 2, Application 3.2) and the weekly project | [data/virtual-clinic/reports/](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/data.html?f=data/virtual-clinic/reports) | CC BY 4.0 |
| [The angiography reports of the report archive](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-06/lecture.html#data-angiography) | Synthetic; 2,311 coronary angiography reports, the stenoses of the four territories in the registry and the annotated entities | Topic 7 (Application 3.1) and the weekly project | [angiography_reports.csv](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/data.html?f=data/virtual-clinic/reports/angiography_reports.csv) | CC BY 4.0 |

<table>
<tr><td width="50%"><img src="screenshots/lab_part_a_assertion.png" alt="Interactive lab, Part A: the mentions of the six diagnoses marked in a sentence of hospital B. The panel shows the decision of the scope of the course and of a window of the chosen length for each mention, and the mentions in which the two rules disagree in the test sets of the two hospitals." width="100%"></td><td width="50%"><img src="screenshots/notebook_tfidf_weights.png" alt="Python notebook, Stop 1, Application 1.2: the heaviest terms of the logistic regression learned from the training summaries of hospital A for AF, hypertension (HT) and chronic kidney disease (CKD). Some of the terms belong not to the diagnosis but to the style of hospital A." width="100%"></td></tr>
<tr><td>Interactive lab, Part A: the mentions of the six diagnoses marked in a sentence of hospital B. The panel shows the decision of the scope of the course and of a window of the chosen length for each mention, and the mentions in which the two rules disagree in the test sets of the two hospitals.</td><td>Python notebook, Stop 1, Application 1.2: the heaviest terms of the logistic regression learned from the training summaries of hospital A for AF, hypertension (HT) and chronic kidney disease (CKD). Some of the terms belong not to the diagnosis but to the style of hospital A.</td></tr>
<tr><td width="50%"><img src="screenshots/lab_part_d_angiography.png" alt="Interactive lab, Part D: a synthetic coronary angiography report with its arteries, segments and stenoses, the sentences as the pipeline reads them and the four territories next to the registry." width="100%"></td><td width="50%"><img src="figures/w06_scene.png" alt="Lecture page, 3D scene: forty words of the synthetic report archive in three dimensions, placed by their word vectors. With the whole summary as context, the words gather by disease, and apixaban stands next to the other anticoagulants and the irregular rhythm." width="100%"></td></tr>
<tr><td>Interactive lab, Part D: a synthetic coronary angiography report with its arteries, segments and stenoses, the sentences as the pipeline reads them and the four territories next to the registry.</td><td>Lecture page, 3D scene: forty words of the synthetic report archive in three dimensions, placed by their word vectors. With the whole summary as context, the words gather by disease, and apixaban stands next to the other anticoagulants and the irregular rhythm.</td></tr>
</table>

## Weekly project: Stenosis and vessel in angiography reports

At stage 6 of the virtual clinic, the report archive opens: The coronary angiography reports of the clinic are turned into tables as a registry of coronary artery disease would read them. The project builds the archive as one application that brings together the topics of the week. The reports are turned into Turkish lower case and split into sentences, the pipeline of Topic 7 reads the largest stenosis of the four territories in the 394 test reports of hospital A and the 373 reports of hospital B, written in capitals and in a short style, and the result is compared with the registry territory by territory. Each angiography is also joined with the discharge summary of the same patient. The screen of the archive is a small interface in the Python notebook: A report is chosen from a list, and the screen shows the report with its arteries and stenoses marked, the table of the four territories and two conclusions.

> **The case of the week.** Patient VC-2914 of the test set is a man of 79 years with heart failure, an ejection fraction of 34 percent and atrial fibrillation. A coronary angiography was done to look for the cause of his heart failure with reduced ejection fraction. The report describes a stenosis of 95 percent in the proximal LAD and of 100 percent in the middle of the circumflex artery, and an "ileri derecede" (advanced) stenosis of the proximal RCA, and it recommends a consultation with cardiac surgery. How does a program read this report, and which territories and how many diseased vessels should the registry record for this patient?

<p align="center"><img src="figures/w06_story.png" alt="The case of the week in the catheter laboratory and the report archive" width="100%"></p>

*The 3D animation in the [weekly project of the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-06/lecture.html#weekly-project) follows the case step by step.*

**What is to be done?** Build and run the application of the report archive step by step with the project prompt of the Python notebook or with the code of Applications 1.1 and 3.1. Then answer four questions in a report of one or two pages written with the [report template](../templates/Report_Template.docx): How well does the pipeline read the category of stenosis of the four territories and the number of diseased vessels in the two hospitals? What are the sensitivity and positive predictive value for left main disease, and would you use the pipeline in a registry that separates surgery from stenting? Which sentences mislead the pipeline, and which changes would remove these errors? How many patients have significant stenosis but no coronary artery disease in their summary, and what should the registry record for patient VC-2914? Add the AI usage log of the week.

**What is to be submitted?** The Python notebook with the code and the outputs of the project, the report and the AI usage log are submitted.

**Prompt and code.** The prompt of the project is in [PROMPTS.md](PROMPTS.md#weekly-project-stenosis-and-vessel-in-angiography-reports), and the complete code of the project is in a collapsed cell at the end of the Python notebook. [Open the project in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-06/NB06_clinical_text_mining.ipynb#scrollTo=project).

**Submission.** The weekly project is sent by e-mail to utkukose@sdu.edu.tr or utkukose@gmail.com before the session of Week 7. The e-mail holds the files named under "What is to be submitted?" and the learning log exported from the interactive lab. The weekly projects make up 40 percent of the assessment; the criteria are in the syllabus.

## Learning outcomes

By the end of the week, participants are expected to split a clinical text into tokens in Turkish lower case, to name the traps of a keyword rule and to judge the assertion of a mention of a diagnosis for negation, family history and uncertainty. They should be able to measure a method with F1 and macro F1, to explain lemmatization and WordPiece tokenization, to compute TF-IDF weights and to describe how word vectors carry meaning. They should be able to load a pretrained model from the Hugging Face Hub and read its configuration and vocabulary, to compare BioBERT with a Turkish BERT model, and to explain the fine-tuning of a model for named entity recognition through BIO tags and exact match. They should be able to judge a pipeline that extracts STEMI, AF and heart failure from entities, to turn an angiography report into a table of territories and an extractive conclusion, to check a generative summary against its source and to screen the archive with the criteria of a clinical trial. Finally, they should be able to name the uses and limits of a clinical assistant built on large language models and to review a text pipeline written by an AI tool with six questions.

## Training flow of the session

The four hours of the session follow the plan below, in the order of the topics.

| Time | Activity |
|---|---|
| 0:00-0:10 | The stage of the virtual clinic is introduced briefly. The Python notebook is opened in Google Colab, and its setup cell is run. |
| 0:10-0:35 | Topic 1 presents the report archive, the Turkish lower case, the keyword rule, F1, the assertion of mentions, the evidence without a name, lemmatization and WordPiece. Parts A and B of the interactive lab follow. |
| 0:35-0:55 | Topic 2 presents TF-IDF weights, logistic regression and word vectors, with the 3D scene of forty words. Part C of the interactive lab follows. |
| 0:55-1:35 | Topic 3 presents the masked language model, fine-tuning, the Hugging Face Hub and BioBERT. The three applications of Stop 1 of the Python notebook follow. |
| 1:35-1:45 | Topic 4 presents Turkish BERT models, the relation of the Turkish lower case to the vocabulary and what the masked language model has learned. |
| 1:45-1:55 | A break is given. |
| 1:55-2:10 | Topic 5 presents named entities, BIO tags, exact match and fine-tuning. |
| 2:10-2:40 | Topic 6 presents the mini project that extracts STEMI, AF and heart failure from the summaries. The three applications of Stop 2 of the Python notebook follow. |
| 2:40-3:00 | Topic 7 presents how angiography reports are turned into a table of territories and an extractive conclusion, and how generative summaries are checked. Part D of the interactive lab follows. |
| 3:00-3:25 | Topic 8 presents the screening of the archive with the criteria of a clinical trial. The two applications of Stop 3 of the Python notebook follow. |
| 3:25-3:35 | Topic 9 discusses a clinical assistant built on large language models as a concept. |
| 3:35-3:55 | Topic 10 presents the review of a text pipeline written by an AI tool and the paper of the week. Part E of the interactive lab follows. |
| 3:55-4:00 | The weekly project, stenosis and vessel in angiography reports, is introduced. |

## With your own data

The Python notebook closes with a section on running the methods of the week on the reports of your own institution: the export of the reports to a CSV file with one row per report, a look at how each department writes, a reference built by two clinicians who read independently, and why free text is hard to de-identify. Real patient data are processed only on the computer of the institution; they are never uploaded to Colab, to another cloud service or to an AI tool. [Open the section in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-06/NB06_clinical_text_mining.ipynb#scrollTo=own-data).

## Optional research assignment

Search PubMed for one study, published in 2020 or later, that extracted diagnoses, measurements or findings from cardiology reports or discharge summaries with natural language processing or a large language model. Summarise it in half a page: the type, language and number of the reports, the reference and how many readers gave it, the sensitivity, the positive predictive value and the F1, whether the method was tested on the reports of another hospital, and whether the reports were sent to a cloud service. The three questions of [the paper of the week](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-06/lecture.html#the-paper-of-the-week) can guide the summary. The assignment is not graded.

## Next week

**[Week 7: Vision Transformer (ViT): The new generation in image processing](../../en/week-07/README.md)**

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
