> **Türkçe:** Bu eğitim Türkçe yürütülmektedir. **[Bu haftanın Türkçe sayfasına geçiniz](../../tr/hafta-04/README.md)**

<div align="center">

# Week 4: Transfer learning: Adapting ready-made power to cardiology

**Artificial Intelligence with Python: A Hands-on Training Program for Cardiologists**<br>
Turkish Society of Cardiology

*The virtual clinic, stage 4: Automatic ejection fraction*

[Course home](../../README.md) · [Syllabus](../../SYLLABUS.md) · [Setup](../../SETUP.md) · [Türkçe](../../tr/hafta-04/README.md)

</div>

To start the week directly, **[open the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-04/lecture.html)**. The materials, the order of the topics and the weekly project of the week are described below.

## About the week

This week adapts networks trained on photographs to cardiology. EfficientNet-B0 and DenseNet-121, trained on ImageNet, turn the cine magnetic resonance (MR) slices of the public ACDC data set into features, first frozen and then fine-tuned, and learning curves over several draws show how far each approach goes with few labelled patients. In the second part of the week, a U-Net outlines the left ventricle on the apical echocardiograms of the public CAMUS data set, the biplane method of discs turns the outlines into the ejection fraction (EF), and a Bland-Altman analysis compares the automatic measurement with the expert. Each topic is applied at a stop of the Python notebook, step by step in Python or with a ready prompt for an artificial intelligence (AI) tool. In the weekly project, the echocardiography laboratory of the virtual clinic measures the EF automatically.

The session lasts 4 hours. About 3 hours should be set aside for the weekly project.

## Materials

| Material | Link | What it is for |
|---|---|---|
| **Lecture page** | [Open the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-04/lecture.html) | The teaching of the ten topics of the week. The boxes in the topics lead to the parts of the interactive lab, and the stop boxes lead to the applications in the Python notebook. |
| **Formula guide** | [Open the formula guide](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-04/formulas.html) | Every formula of the lecture page in more detail: what it computes, how it is derived and its sources, with a calculator that solves it step by step with numbers. The button below each formula on the lecture page opens its section. |
| **Interactive lab** | [Open the interactive lab](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-04/lab.html) | Parts A to E, without code. The self-assessment, the reflection and the learning log are in the lab too. |
| **Python notebook** | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-04/NB04_transfer_learning.ipynb)<br>[Download for Jupyter Notebook (zip)](https://github.com/utkukose/ai-cardiology-tkd-NB-lecture/raw/main/en/week-04/NB04_transfer_learning.zip) | The seven applications of the three stops and the weekly project of the week are worked here. Each application has three parts: Python basics, Prompt and application, and Ready application. The Python notebook runs in Google Colab with nothing to install, or on your own computer as described on the [setup page](../../SETUP.md). |
| **Prompts** | [PROMPTS.md](PROMPTS.md) | Every prompt of the Python notebook, with the fix prompt. On GitHub, each prompt has a copy button. |
| **PDF lecture notes** | [Week04_Lecture_Notes.pdf](Week04_Lecture_Notes.pdf) | The printable version of the lecture page. |

## Flow of the week

Each topic is read on the lecture page, and the part of the interactive lab that belongs to it, if there is one, is done. The applications of the topics are worked at stops in the Python notebook that bring several topics together: Each stop comes after the topics it gathers on the lecture page and holds their applications in order. Each application has three parts, and each part opens with a button of its own colour in the stop boxes of the lecture page. In <img src="../../assets/readme/button_basics_en.png" alt="1 · Python basics" height="32" align="absmiddle">, the Python of the application is learned with small examples. In <img src="../../assets/readme/button_prompt_en.png" alt="2 · Prompt and application" height="32" align="absmiddle">, an AI tool writes the code of the application from a prepared prompt. <img src="../../assets/readme/button_ready_en.png" alt="3 · Ready application" height="32" align="absmiddle"> gives the complete code of the application step by step. Each part starts with a cell that downloads and reads its own data, so every part can be run on its own. The times below are for a participant who works through the week alone.

| Step | Lecture page | Interactive lab | Python notebook | Time |
|---|---|---|---|---|
| 1 | [Topic 1: Models pretrained on ImageNet (EfficientNet, DenseNet)](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-04/lecture.html#topic-1) |  |  | 20 minutes |
| 2 | [Topic 2: Feature extraction or fine-tuning: When?](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-04/lecture.html#topic-2) |  |  | 15 minutes |
| 3 | [Topic 3: Replacing the last layers for cardiac targets](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-04/lecture.html#topic-3) |  | **[Stop 1: A pretrained network and a new last layer](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-04/NB04_transfer_learning.ipynb#scrollTo=stop-1)**<br>1.1 [EfficientNet-B0 and DenseNet-121 from ImageNet](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-04/NB04_transfer_learning.ipynb#scrollTo=stop-1-1): [Python basics](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-04/NB04_transfer_learning.ipynb#scrollTo=stop-1-1-basics) · [Prompt and application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-04/NB04_transfer_learning.ipynb#scrollTo=stop-1-1-prompt) · [Ready application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-04/NB04_transfer_learning.ipynb#scrollTo=stop-1-1-app)<br>1.2 [Frozen features and a new last layer for ACDC](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-04/NB04_transfer_learning.ipynb#scrollTo=stop-1-2): [Python basics](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-04/NB04_transfer_learning.ipynb#scrollTo=stop-1-2-basics) · [Prompt and application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-04/NB04_transfer_learning.ipynb#scrollTo=stop-1-2-prompt) · [Ready application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-04/NB04_transfer_learning.ipynb#scrollTo=stop-1-2-app) | 1 hour 10 minutes |
| 4 | [Topic 4: How to reach high performance with little data](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-04/lecture.html#topic-4) | [Part A](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-04/lab.html#part-a) |  | 25 minutes |
| 5 | [Topic 5: Mini project: Classifying cardiomyopathy from few labelled images with EfficientNet-B0](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-04/lecture.html#topic-5) |  | **[Stop 2: Learning from few labelled patients](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-04/NB04_transfer_learning.ipynb#scrollTo=stop-2)**<br>2.1 [Few patients: Frozen features against fine-tuning](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-04/NB04_transfer_learning.ipynb#scrollTo=stop-2-1): [Python basics](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-04/NB04_transfer_learning.ipynb#scrollTo=stop-2-1-basics) · [Prompt and application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-04/NB04_transfer_learning.ipynb#scrollTo=stop-2-1-prompt) · [Ready application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-04/NB04_transfer_learning.ipynb#scrollTo=stop-2-1-app)<br>2.2 [Mini project: Reduced EF on the echocardiograms of CAMUS](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-04/NB04_transfer_learning.ipynb#scrollTo=stop-2-2): [Python basics](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-04/NB04_transfer_learning.ipynb#scrollTo=stop-2-2-basics) · [Prompt and application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-04/NB04_transfer_learning.ipynb#scrollTo=stop-2-2-prompt) · [Ready application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-04/NB04_transfer_learning.ipynb#scrollTo=stop-2-2-app) | 1 hour 15 minutes |
| 6 | [Topic 6: The U-Net architecture: Cardiac segmentation](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-04/lecture.html#topic-6) |  |  | 15 minutes |
| 7 | [Topic 7: Pixel-wise segmentation training](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-04/lecture.html#topic-7) | [Part B](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-04/lab.html#part-b) |  | 25 minutes |
| 8 | [Topic 8: Automatic measurement of the left ventricular EF (Simpson)](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-04/lecture.html#topic-8) | [Part C](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-04/lab.html#part-c) |  | 30 minutes |
| 9 | [Topic 9: Clinical validation methodology](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-04/lecture.html#topic-9) | [Part D](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-04/lab.html#part-d) | **[Stop 3: The U-Net, automatic EF and clinical validation](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-04/NB04_transfer_learning.ipynb#scrollTo=stop-3)**<br>3.1 [A U-Net for the echocardiograms of CAMUS](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-04/NB04_transfer_learning.ipynb#scrollTo=stop-3-1): [Python basics](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-04/NB04_transfer_learning.ipynb#scrollTo=stop-3-1-basics) · [Prompt and application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-04/NB04_transfer_learning.ipynb#scrollTo=stop-3-1-prompt) · [Ready application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-04/NB04_transfer_learning.ipynb#scrollTo=stop-3-1-app)<br>3.2 [The EF by the biplane method of discs](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-04/NB04_transfer_learning.ipynb#scrollTo=stop-3-2): [Python basics](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-04/NB04_transfer_learning.ipynb#scrollTo=stop-3-2-basics) · [Prompt and application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-04/NB04_transfer_learning.ipynb#scrollTo=stop-3-2-prompt) · [Ready application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-04/NB04_transfer_learning.ipynb#scrollTo=stop-3-2-app)<br>3.3 [Agreement with the expert: Bland-Altman](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-04/NB04_transfer_learning.ipynb#scrollTo=stop-3-3): [Python basics](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-04/NB04_transfer_learning.ipynb#scrollTo=stop-3-3-basics) · [Prompt and application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-04/NB04_transfer_learning.ipynb#scrollTo=stop-3-3-prompt) · [Ready application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-04/NB04_transfer_learning.ipynb#scrollTo=stop-3-3-app) | 1 hour 40 minutes |
| 10 | [Topic 10: Working with an AI tool: Reviewing a measurement pipeline](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-04/lecture.html#topic-10) | [Part E](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-04/lab.html#part-e) |  | 25 minutes |
| 11 | Self-assessment, reflection and the export of the learning log | [Tab *Check yourself*](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-04/lab.html#check) | | 20 minutes |
| | **Total without the weekly project** | | | **7 hours** |
| 12 | [Weekly project](#weekly-project-automatic-ejection-fraction) | | [Project in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-04/NB04_transfer_learning.ipynb#scrollTo=project) · [Project prompt](PROMPTS.md#weekly-project-automatic-ejection-fraction) | about 3 hours |

## Data sets of the week

The week uses two data sets. The lecture page presents each of them, with tables that show its contents, in a data box at the place where it is first used; the names in the first column lead to these boxes. The files of both data sets are not kept in the repository: The Python notebook downloads them with the file lists of the repository.

| Data set | Type and size | Where it is used | Files | License |
|---|---|---|---|---|
| [ACDC (Automated Cardiac Diagnosis Challenge)](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-04/lecture.html#data-acdc) | Real patients; cine MR of 90 patients in three groups, from Week 3 | Topics 1 to 4 (Stop 1 and Application 2.1) | [data/acdc/acdc_files.csv](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/data.html?f=data/acdc/acdc_files.csv) | CC BY-NC-SA 4.0 |
| [CAMUS (Cardiac Acquisitions for Multi-structure Ultrasound Segmentation)](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-04/lecture.html#data-camus) | Real patients; apical 2CH and 4CH echocardiograms of 300 of the 500 patients | Topics 5 to 10 (Application 2.2 and Stop 3) and the weekly project | [data/camus/camus_files.csv](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/data.html?f=data/camus/camus_files.csv) | CC BY-NC-SA 4.0 |

<table>
<tr><td width="50%"><img src="screenshots/lab_part_c_discs.png" alt="Interactive lab, Part C: The table lists the 20 discs of patient 201 of CAMUS at end-diastole. The steps below it add the discs up to the EDV, the ESV and the EF, and the computation of disc 8 is shown." width="100%"></td><td width="50%"><img src="screenshots/notebook_bland_altman.png" alt="Python notebook, Stop 3, Application 3.3, Ready application: The Bland-Altman plots compare the EF, the EDV and the ESV of the U-Net with those of the expert on the 50 test patients of CAMUS." width="100%"></td></tr>
<tr><td>Interactive lab, Part C: The table lists the 20 discs of patient 201 of CAMUS at end-diastole. The steps below it add the discs up to the EDV, the ESV and the EF, and the computation of disc 8 is shown.</td><td>Python notebook, Stop 3, Application 3.3, Ready application: The Bland-Altman plots compare the EF, the EDV and the ESV of the U-Net with those of the expert on the 50 test patients of CAMUS.</td></tr>
<tr><td width="50%"><img src="screenshots/lab_part_b_dice.png" alt="Interactive lab, Part B: A copy of the outline of the expert, shifted by three pixels, lies over the 4CH frame of patient 201. The steps on the right count the pixels and compute the Dice coefficient." width="100%"></td><td width="50%"><img src="figures/w04_scene.png" alt="Lecture page, 3D scene: The left ventricle of patient 201 is shown as 20 discs built from the outlines of the expert, with disc 8 selected and its diameters and volume in the panel." width="100%"></td></tr>
<tr><td>Interactive lab, Part B: A copy of the outline of the expert, shifted by three pixels, lies over the 4CH frame of patient 201. The steps on the right count the pixels and compute the Dice coefficient.</td><td>Lecture page, 3D scene: The left ventricle of patient 201 is shown as 20 discs built from the outlines of the expert, with disc 8 selected and its diameters and volume in the panel.</td></tr>
</table>

## Weekly project: Automatic ejection fraction

At stage 4 of the virtual clinic, the echocardiography laboratory measures the ejection fraction automatically. The project builds the measurement as one application that brings together the topics of the second part of the week: the U-Net that outlines the LV cavity, the myocardium and the left atrium on the four frames of each patient, the biplane method of discs that turns the outlines into the EDV, the ESV and the EF, and the Bland-Altman analysis that compares the result with the outlines of the expert on the 50 test patients of CAMUS. The screen of the laboratory is a small interface in the Python notebook: A test patient is chosen from a list, and the screen shows the four frames with both outlines, the volumes, the EF and its range.

> **The case of the week.** Patient 201 of the CAMUS test set is a woman of 56 years, and both of her views have good image quality. From the outlines of the expert, her EF is 42.1 percent. Which range of the EF does the laboratory report for her, and how far can the automatic measurement be trusted?

<p align="center"><img src="figures/w04_story.png" alt="The case of the week in the echocardiography laboratory" width="100%"></p>

*The 3D animation in the [weekly project of the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-04/lecture.html#weekly-project) follows the case step by step.*

**What is to be done?** Build the application of the echocardiography laboratory with the project prompt of the Python notebook, or step by step with the code of Stop 3, and run it. Then answer four questions in a report of one or two pages written with the [report template](../templates/Report_Template.docx): How well does the U-Net outline the LV cavity, by view, phase and image quality? How well do the EF, the EDV and the ESV of the network agree with the expert, and would you accept these limits of agreement in your laboratory? How many patients change their range of the EF, and what should the laboratory report for patient 201? What do the outlines of the three patients with the largest differences show, and how would you plan the external validation of the measurement before its use? Add the AI usage log of the week.

**What is to be submitted?** The Python notebook with the code and the outputs of the project, the report and the AI usage log are submitted. Figures with images of CAMUS carry the credit "CAMUS, CC BY-NC-SA 4.0" and serve non-commercial purposes only, as its terms require.

**Prompt and code.** The prompt of the project is in [PROMPTS.md](PROMPTS.md#weekly-project-automatic-ejection-fraction), and the complete code of the project is in a collapsed cell at the end of the Python notebook. [Open the project in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-04/NB04_transfer_learning.ipynb#scrollTo=project).

**Submission.** The weekly project is sent by e-mail to utkukose@sdu.edu.tr or utkukose@gmail.com before the session of Week 5. The e-mail holds the files named under "What is to be submitted?" and the learning log exported from the interactive lab. The weekly projects make up 40 percent of the assessment; the criteria are in the syllabus.

## Learning outcomes

By the end of the week, participants are expected to explain transfer learning from ImageNet and to compare EfficientNet-B0 and DenseNet-121 by their compound scaling and their dense blocks. They should be able to use a pretrained network as a frozen feature extractor, to replace its last layer for a cardiac task and to fine-tune it, and to judge with learning curves over several draws how far each approach goes with few labelled patients. They should be able to train a U-Net with the cross-entropy and the Dice loss on the echocardiograms of CAMUS and to measure its outlines with the Dice coefficient by view, phase and image quality. They should be able to compute the EDV, the ESV and the EF by the biplane method of discs with a stated rule for the thickness of the discs, and to judge the agreement of an automatic measurement with the expert by a Bland-Altman analysis and by the ranges of the EF. Finally, they should be able to plan the external validation of an automatic measurement and to review measurement code written by an AI tool.

## Training flow of the session

The four hours of the session follow the plan below, in the order of the topics.

| Time | Activity |
|---|---|
| 0:00-0:10 | The stage of the virtual clinic is introduced briefly. The Python notebook is opened in Google Colab, and its setup cell is run. |
| 0:10-0:25 | Topic 1 presents ImageNet and the architectures of EfficientNet-B0 and DenseNet-121. |
| 0:25-0:40 | Topic 2 presents feature extraction and fine-tuning and the situations in which each of them fits. |
| 0:40-1:15 | Topic 3 presents the replacement of the last layers for cardiac targets and the normalisation of ImageNet. The two applications of Stop 1 of the Python notebook follow. |
| 1:15-1:35 | Topic 4 presents the ways to reach high performance with little data. Part A of the interactive lab follows. |
| 1:35-2:05 | Topic 5 presents the mini project on the echocardiograms of CAMUS. The two applications of Stop 2 of the Python notebook follow. |
| 2:05-2:15 | A break is given. |
| 2:15-2:30 | Topic 6 presents the U-Net architecture for cardiac segmentation. |
| 2:30-2:45 | Topic 7 presents the pixel-wise training of a segmentation network with the cross-entropy and the Dice loss. Part B of the interactive lab follows. |
| 2:45-3:00 | Topic 8 presents the automatic measurement of the EF by the biplane method of discs, with the 3D scene of the left ventricle of patient 201. Part C of the interactive lab follows. |
| 3:00-3:40 | Topic 9 presents the Bland-Altman analysis and the planning of a clinical validation. Part D of the interactive lab and the three applications of Stop 3 of the Python notebook follow. |
| 3:40-3:50 | Topic 10 presents the review of measurement code written by an AI tool and the paper of the week. Part E of the interactive lab follows. |
| 3:50-4:00 | The weekly project, the automatic ejection fraction of the echocardiography laboratory, is introduced. |

## With your own data

The Python notebook closes with a section on running the measurement of the week on echocardiograms of your own institution: the export of the apical views as DICOM files, their reading with pydicom, the outlines and the sizes of the pixels. Real patient data are processed only on the computer of the institution; they are never uploaded to Colab, to another cloud service or to an AI tool. [Open the section in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-04/NB04_transfer_learning.ipynb#scrollTo=own-data).

## Optional research assignment

Search PubMed for one study, published in 2020 or later, that measured the ejection fraction automatically from echocardiograms with deep learning and compared it with experts. Summarise it in half a page: the patients and the machines, the reference and who measured it, the network, the bias and the limits of agreement, and whether the model was tested on patients of another hospital. The three questions of [the paper of the week](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-04/lecture.html#the-paper-of-the-week) can guide the summary. The assignment is not graded.

## Next week

**[Week 5: Time series analysis and ECG artificial intelligence](../../en/week-05/README.md)**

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
