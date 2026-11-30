# Final project

**Artificial Intelligence with Python: A Hands-on Training Program for Cardiologists**<br>
Turkish Society of Cardiology · Week 11

[Course home](../../README.md) · [Syllabus](../../SYLLABUS.md) · [Türkçe](../../tr/final-projesi/README.md)

## Aim

The final project applies the methods of the course to a question from the participant's own clinical work. It builds an end-to-end pipeline: a clinical question, the data, a model or an analysis, an explanation of its decisions and a plan for its clinical evaluation. The project is presented in the session of Week 11 in 5 to 7 minutes and counts for 40 percent of the assessment. It can be done alone or in a group of two or three participants.

## Options

Seven options are open. Options A to F use synthetic or public data, and Option G uses data of the participant's institution. The last column names the weeks whose Python notebooks give the starting code.

| Option | Question | Data | Starting point |
|---|---|---|---|
| A. ECG | A rhythm or ischaemia question on 12-lead ECGs | The virtual clinic, PTB-XL or the PhysioNet/Computing in Cardiology Challenge 2020 | Weeks 1 and 5 |
| B. Risk | A risk model from clinical variables, with an explanation of its predictions | The virtual clinic or UCI Heart Disease | Weeks 2 and 9 |
| C. Imaging | Classification or segmentation of echocardiograms or cardiac magnetic resonance images | The virtual clinic or a public imaging data set | Weeks 3, 4 and 7 |
| D. Text | Extraction of information from clinical reports | Synthetic reports of the virtual clinic | Week 6 |
| E. Fusion | A model that combines several kinds of data of the same patients | The virtual clinic | Week 8 |
| F. Decision support | A prototype of a clinical decision support system with explanations and a user test | Any of the above | Weeks 9 and 10 |
| G. Own question | A question from the participant's clinic | Institutional data, with the permission of the institution and, where required, ethics committee approval | Any week |

Institutional data are processed only on a computer of the institution, in line with the Turkish Law on the Protection of Personal Data (KVKK). They never enter a cloud service such as Google Colab or an AI chat, and the report shows only aggregated results.

## What to submit

The submission holds four items. The report has four to six pages, written in the [report template](../templates/Report_Template.docx). It states the clinical question, the data and their source, the methods, the results with a measure of uncertainty, the explanation of the model, the limitations and a plan for the clinical evaluation. It ends with a personal action plan of half a page on how the participant will use AI in clinical practice. The Python notebook or the code files reproduce every result of the report. The AI usage log records every use of an AI tool. The slides of the presentation complete the submission.

## Suggested milestones

| Week | Milestone |
|---|---|
| 6 | Choice of the option and a proposal of one paragraph, sent by e-mail |
| 9 | Data prepared and a first result |
| 10 | Explanation of the model and a draft of the presentation |
| 11 | Presentation in the session; the report and the code are sent within one week |

## Rubric

The jury scores the project out of 100 points with the rubric below. The participants also evaluate the presentations, and the jury takes their evaluation into account.

| Criterion | Points |
|---|---|
| Clinical question: Clear, relevant and answerable with the data | 15 |
| Data: Source, quality, preparation and protection | 15 |
| Methods: Correct use of the methods of the course and a sound validation | 25 |
| Results: Correct, with a measure of uncertainty and compared with a reference | 15 |
| Explanation and limitations: What the model uses, where it fails and what a clinical evaluation would need | 15 |
| Presentation and reproducibility: Clear presentation, a Python notebook that reproduces the results and a complete AI usage log | 15 |

## Starting code

Each option builds on the Python notebooks of the weeks named in the table of options. The [Python notebook of Week 11](../week-11/NB11_final_project_workshop.ipynb) takes one final project of Option B on the Cleveland data from its question to its presentation. Its eight stops follow the question and the audit of the data, the reference and the choice of the model, the training with the contributions of the inputs, the calibration and a rule-out threshold, the whole project as one function, the presentation, the rubric of the jury and the conditions of the certificate. Stop 5 writes the toolbox of the final project, `final_project/code/project_tools.py`. Its function `run_pipeline` runs the whole worked project from the data to the table of results, and its functions `gain_interval` and `wilson` give two checks of Week 11 for the model of any option: the bootstrap interval of the gain over a reference and the Wilson interval of a proportion, such as the sensitivity or the negative predictive value. The results are saved with the seed value and the versions of the packages. The weekly project of the notebook puts the figure on one page, the case of one patient and the personal action plan together, and its last section audits a CSV file of one's own before any model. The [lecture page of Week 11](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-11/lecture.html) follows the same project step by step. Its interactive lab holds the canvas of the final project, the data that a model needs by the criteria of Riley and colleagues, the bootstrap by hand, the planner of the clinical evaluation with the rubric and a timer for the presentation, and the review of a final project written with an AI tool.

---

*Prof. Dr. Utku Kose · Süleyman Demirel University · [utkukose.com](https://www.utkukose.com) · First version: November 2026 · Content CC BY 4.0, code MIT.*
