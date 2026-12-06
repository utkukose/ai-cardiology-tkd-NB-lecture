> **Türkçe:** Bu eğitim Türkçe yürütülmektedir. **[Bu haftanın Türkçe sayfasına geçiniz](../../tr/hafta-03/README.md)**

<div align="center">

# Week 3: Deep learning and CNN fundamentals

**Artificial Intelligence with Python: A Hands-on Training Program for Cardiologists**<br>
Turkish Society of Cardiology

*The virtual clinic, stage 3: The imaging laboratory*

[Course home](../../README.md) · [Syllabus](../../SYLLABUS.md) · [Setup](../../SETUP.md) · [Türkçe](../../tr/hafta-03/README.md)

</div>

To start the week directly, **[open the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-03/lecture.html)**. The materials, the order of the topics and the weekly project of the week are described below.

## About the week

This week leads from the neuron, the smallest building block of an artificial neural network, to a convolutional neural network (CNN) that reads cine cardiac magnetic resonance (MR) images. The applications use the examinations of 90 patients of the public ACDC data set: normal hearts, dilated cardiomyopathy (DCM) and hypertrophic cardiomyopathy (HCM). The decisions of the network are compared with the measurements of the expert contours and with the rules of ACDC. Each topic is applied at a stop of the Python notebook, step by step in Python or with a ready prompt for an artificial intelligence (AI) tool. In the weekly project, the imaging laboratory of the virtual clinic is built.

The session lasts 4 hours. About 3 hours should be set aside for the weekly project.

## Materials

| Material | Link | What it is for |
|---|---|---|
| **Lecture page** | [Open the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-03/lecture.html) | The teaching of the seven topics of the week. The boxes in the topics lead to the parts of the interactive lab, and the stop boxes lead to the applications in the Python notebook. |
| **Formula guide** | [Open the formula guide](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-03/formulas.html) | Every formula of the lecture page in more detail: what it computes, how it is derived and its sources, with a calculator that solves it step by step with numbers. The button below each formula on the lecture page opens its section. |
| **Interactive lab** | [Open the interactive lab](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-03/lab.html) | Parts A to E, without code. The self-assessment, the reflection and the learning log are in the lab too. |
| **Python notebook** | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-03/NB03_deep_learning_and_cnns.ipynb)<br>[Download for Jupyter Notebook (zip)](https://github.com/utkukose/ai-cardiology-tkd-NB-lecture/raw/main/en/week-03/NB03_deep_learning_and_cnns.zip) | The five applications of the three stops and the weekly project of the week are worked here. Each application has three parts: Python basics, Prompt and application, and Ready application. The Python notebook runs in Google Colab with nothing to install, or on your own computer as described on the [setup page](../../SETUP.md). |
| **Prompts** | [PROMPTS.md](PROMPTS.md) | Every prompt of the Python notebook, with the fix prompt. On GitHub, each prompt has a copy button. |
| **PDF lecture notes** | [Week03_Lecture_Notes.pdf](Week03_Lecture_Notes.pdf) | The printable version of the lecture page. |

## Flow of the week

Each topic is read on the lecture page, and the part of the interactive lab that belongs to it, if there is one, is done. The applications of the topics are worked at stops in the Python notebook that bring several topics together: Each stop comes after the topics it gathers on the lecture page and holds their applications in order. Each application has three parts, and each part opens with a button of its own colour in the stop boxes of the lecture page. In <img src="../../assets/readme/button_basics_en.png" alt="1 · Python basics" height="32" align="absmiddle">, the Python of the application is learned with small examples. In <img src="../../assets/readme/button_prompt_en.png" alt="2 · Prompt and application" height="32" align="absmiddle">, an AI tool writes the code of the application from a prepared prompt. <img src="../../assets/readme/button_ready_en.png" alt="3 · Ready application" height="32" align="absmiddle"> gives the complete code of the application step by step. Each part starts with a cell that downloads and reads its own data, so every part can be run on its own. The times below are for a participant who works through the week alone.

| Step | Lecture page | Interactive lab | Python notebook | Time |
|---|---|---|---|---|
| 1 | [Topic 1: Cine cardiac MR and the ACDC data set](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-03/lecture.html#topic-1) |  |  | 20 minutes |
| 2 | [Topic 2: Neural networks: the neuron, the layer and the activation function](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-03/lecture.html#topic-2) | [Part A](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-03/lab.html#part-a) | **[Stop 1: The ACDC measurements and a neural network](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-03/NB03_deep_learning_and_cnns.ipynb#scrollTo=stop-1)**<br>1.1 [From ACDC to measurements](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-03/NB03_deep_learning_and_cnns.ipynb#scrollTo=stop-1-1): [Python basics](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-03/NB03_deep_learning_and_cnns.ipynb#scrollTo=stop-1-1-basics) · [Prompt and application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-03/NB03_deep_learning_and_cnns.ipynb#scrollTo=stop-1-1-prompt) · [Ready application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-03/NB03_deep_learning_and_cnns.ipynb#scrollTo=stop-1-1-app)<br>1.2 [A neuron and a small network](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-03/NB03_deep_learning_and_cnns.ipynb#scrollTo=stop-1-2): [Python basics](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-03/NB03_deep_learning_and_cnns.ipynb#scrollTo=stop-1-2-basics) · [Prompt and application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-03/NB03_deep_learning_and_cnns.ipynb#scrollTo=stop-1-2-prompt) · [Ready application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-03/NB03_deep_learning_and_cnns.ipynb#scrollTo=stop-1-2-app) | 2 hours |
| 3 | [Topic 3: Images and the convolution operation](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-03/lecture.html#topic-3) | [Part B](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-03/lab.html#part-b) |  | 25 minutes |
| 4 | [Topic 4: A convolutional neural network for cine MR](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-03/lecture.html#topic-4) | [Part C](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-03/lab.html#part-c) · [Part D](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-03/lab.html#part-d) | **[Stop 2: Cine MR images and a convolutional neural network](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-03/NB03_deep_learning_and_cnns.ipynb#scrollTo=stop-2)**<br>2.1 [Images and the convolution operation](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-03/NB03_deep_learning_and_cnns.ipynb#scrollTo=stop-2-1): [Python basics](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-03/NB03_deep_learning_and_cnns.ipynb#scrollTo=stop-2-1-basics) · [Prompt and application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-03/NB03_deep_learning_and_cnns.ipynb#scrollTo=stop-2-1-prompt) · [Ready application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-03/NB03_deep_learning_and_cnns.ipynb#scrollTo=stop-2-1-app)<br>2.2 [A convolutional neural network for cine MR](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-03/NB03_deep_learning_and_cnns.ipynb#scrollTo=stop-2-2): [Python basics](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-03/NB03_deep_learning_and_cnns.ipynb#scrollTo=stop-2-2-basics) · [Prompt and application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-03/NB03_deep_learning_and_cnns.ipynb#scrollTo=stop-2-2-prompt) · [Ready application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-03/NB03_deep_learning_and_cnns.ipynb#scrollTo=stop-2-2-app) | 2 hours 10 minutes |
| 5 | [Topic 5: The VGG16 and ResNet50 architectures (conceptual)](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-03/lecture.html#topic-5) |  |  | 15 minutes |
| 6 | [Topic 6: Working with an AI tool: Reviewing a training loop](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-03/lecture.html#topic-6) | [Part E](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-03/lab.html#part-e) |  | 25 minutes |
| 7 | [Topic 7: Mini project: Classifying normal and abnormal echocardiograms of the EchoNet-Dynamic data set](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-03/lecture.html#topic-7) |  | **[Stop 3: Mini project: EchoNet-Dynamic (optional)](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-03/NB03_deep_learning_and_cnns.ipynb#scrollTo=stop-3)**<br>3.1 [Mini project: Normal and abnormal echocardiograms of EchoNet-Dynamic (optional)](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-03/NB03_deep_learning_and_cnns.ipynb#scrollTo=stop-3-1): [Python basics](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-03/NB03_deep_learning_and_cnns.ipynb#scrollTo=stop-3-1-basics) · [Prompt and application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-03/NB03_deep_learning_and_cnns.ipynb#scrollTo=stop-3-1-prompt) · [Ready application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-03/NB03_deep_learning_and_cnns.ipynb#scrollTo=stop-3-1-app) | 20 minutes; the optional Stop 3 takes 45 minutes more |
| 8 | Self-assessment, reflection and the export of the learning log | [Tab *Check yourself*](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-03/lab.html#check) | | 20 minutes |
| | **Total without the weekly project** | | | **6 hours 15 minutes** |
| 9 | [Weekly project](#weekly-project-the-imaging-laboratory) | | [Project in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-03/NB03_deep_learning_and_cnns.ipynb#scrollTo=project) · [Project prompt](PROMPTS.md#weekly-project-the-imaging-laboratory) | about 3 hours |

## Data sets of the week

The week uses two data sets, ACDC and EchoNet-Dynamic, and two tables prepared from ACDC in the Python notebook. The lecture page presents each of them, with tables that show its contents, in a data box at the place where it is first used; the names in the first column lead to these boxes. The files of ACDC and EchoNet-Dynamic are not kept in the repository.

| Data set | Type and size | Where it is used | Files | License |
|---|---|---|---|---|
| [ACDC (Automated Cardiac Diagnosis Challenge)](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-03/lecture.html#data-acdc) | Real patients; cine MR of 90 patients in three groups | Topics 1 to 4 (Stops 1 and 2) and the weekly project | [data/acdc/acdc_files.csv](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/data.html?f=data/acdc/acdc_files.csv) | CC BY-NC-SA 4.0 |
| [The measurement table of the 90 patients](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-03/lecture.html#data-measurements) | Computed from the contours of ACDC; 90 patients, 9 columns | Topic 2 (Application 1.2) and the weekly project | Computed in the Python notebook | CC BY-NC-SA 4.0 |
| [The data set of the network (slices of 90 patients)](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-03/lecture.html#data-slices) | Prepared from the images of ACDC; 270 slices of 2 × 64 × 64 | Topic 4 (Application 2.2) and the weekly project | Prepared in the Python notebook | CC BY-NC-SA 4.0 |
| [EchoNet-Dynamic](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-03/lecture.html#data-echonet) | Real patients; 10,030 echocardiography videos | Topic 7, the optional mini project (Stop 3) | [Personal copy from Stanford AIMI](https://aimi.stanford.edu/datasets/echonet-dynamic-cardiac-ultrasound) | Stanford AIMI research use agreement |

<table>
<tr><td width="50%"><img src="screenshots/lab_part_b_convolution.png" alt="Interactive lab, Part B: A 3 × 3 filter slides over a short-axis slice of ACDC. The table shows the products at one position, and the feature map grows on the right." width="100%"></td><td width="50%"><img src="screenshots/notebook_learning_curves.png" alt="Python notebook, Stop 2, Application 2.2, Ready application: The figure shows the learning curves and the test accuracies of the network of the course in four ways of training." width="100%"></td></tr>
<tr><td>Interactive lab, Part B: A 3 × 3 filter slides over a short-axis slice of ACDC. The table shows the products at one position, and the feature map grows on the right.</td><td>Python notebook, Stop 2, Application 2.2, Ready application: The figure shows the learning curves and the test accuracies of the network of the course in four ways of training.</td></tr>
<tr><td width="50%"><img src="screenshots/lab_part_c_overfitting.png" alt="Interactive lab, Part C: The part shows the learning curves of four ways of training against overfitting and a slice rotated in quarter turns." width="100%"></td><td width="50%"><img src="figures/w03_scene_mri3d.png" alt="Lecture page, 3D scene: The scene shows the examination of patient 134 in the imaging laboratory. The slices that the network reads and the slice with the thickest wall are marked." width="100%"></td></tr>
<tr><td>Interactive lab, Part C: The part shows the learning curves of four ways of training against overfitting and a slice rotated in quarter turns.</td><td>Lecture page, 3D scene: The scene shows the examination of patient 134 in the imaging laboratory. The slices that the network reads and the slice with the thickest wall are marked.</td></tr>
</table>

## Weekly project: The imaging laboratory

At stage 3 of the virtual clinic, the imaging laboratory opens, and every cine MR examination that reaches it needs a preliminary report. The project builds this laboratory as one application that brings together two approaches of the week: the measurements of the expert contours with the rules of ACDC, and the convolutional network that reads the images. For each of the 30 test patients, the application puts the measurements, the decision of the rules and the decision of the network side by side. When the two decisions differ, its report sends the examination to an expert. The screen of the laboratory is a small interface in the Python notebook: A patient is chosen from a list, and the screen shows the slices, the probabilities of the network and the report.

> **The case of the week.** Patient 134 of the ACDC test set is 185 cm tall, weighs 104 kg and belongs to the group HCM. What does the laboratory report for this patient, and why?

<p align="center"><img src="figures/w03_story.png" alt="The case of the week in the imaging laboratory" width="100%"></p>

*The 3D animation in the [weekly project of the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-03/lecture.html#weekly-project) follows the case step by step.*

**What is to be done?** Build the application of the imaging laboratory with the project prompt of the Python notebook, or step by step with the code of the stops, and run it. Then answer four questions in a report of one or two pages written with the [report template](../templates/Report_Template.docx): How many of the 30 patients do the rules and the network place correctly, and which patients do they miss? For which patients do the two decisions differ? What does the laboratory report for patient 134, and why does the network miss this patient? Which error of the laboratory would matter most in a clinic, and why? Add the AI usage log of the week.

**What is to be submitted?** The Python notebook with the code and the outputs of the project, the report and the AI usage log are submitted.

**Prompt and code.** The prompt of the project is in [PROMPTS.md](PROMPTS.md#weekly-project-the-imaging-laboratory), and the complete code of the project is in a collapsed cell at the end of the Python notebook. [Open the project in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-03/NB03_deep_learning_and_cnns.ipynb#scrollTo=project).

**Submission.** The weekly project is sent by e-mail to utkukose@sdu.edu.tr or utkukose@gmail.com before the session of Week 4. The e-mail holds the files named under "What is to be submitted?" and the learning log exported from the interactive lab. The weekly projects make up 40 percent of the assessment; the criteria are in the syllabus.

## Learning outcomes

By the end of the week, participants are expected to compute the volumes of the left ventricle, the ejection fraction and the thickest wall from the expert contours of ACDC and to apply the rules of ACDC to these measurements. They should be able to explain how a neuron, a layer and a network compute their outputs, with a medical analogy, and how a loss, its gradients and the update of the weights make a network learn. They should be able to treat a cine MR slice as an array of numbers, to follow a convolution and a pooling step, and to train a small convolutional network with dropout and batch normalisation on sets split by patient. They should be able to place this network among the VGG16 and ResNet50 architectures, to recognise and prevent overfitting in the learning curves, to choose augmentations that respect the anatomy and to read the result with the confusion matrix, precision, recall and the F1 score. Finally, they should be able to review training code written by an AI tool and to obtain a registered data set such as EchoNet-Dynamic under its terms of use.

## Training flow of the session

The four hours of the session follow the plan below, in the order of the topics.

| Time | Activity |
|---|---|
| 0:00-0:10 | The stage of the virtual clinic is introduced briefly. The Python notebook is opened in Google Colab, and its setup cell is run. |
| 0:10-0:30 | Topic 1 presents cine cardiac MR and the ACDC data set. |
| 0:30-1:20 | Topic 2 presents the neuron, the layer and the activation function, learning and the Keras Sequential API. Part A of the interactive lab and the two applications of Stop 1 of the Python notebook follow. |
| 1:20-1:45 | Topic 3 presents images as arrays, the convolution operation and pooling. Part B of the interactive lab follows. |
| 1:45-1:55 | A break is given. |
| 1:55-3:05 | Topic 4 presents dropout and batch normalisation, the network of the course, training, overfitting, augmentation, the confusion matrix and the F1 score. Parts C and D of the interactive lab and the two applications of Stop 2 of the Python notebook follow. |
| 3:05-3:20 | Topic 5 presents the VGG16 and ResNet50 architectures. |
| 3:20-3:40 | Topic 6 presents the review of training code written by an AI tool. Part E of the interactive lab follows. |
| 3:40-3:50 | Topic 7 presents the mini project with EchoNet-Dynamic and the paper of the week. Stop 3 is optional for participants with a personal registration; the instructor runs it on the shared screen. |
| 3:50-4:00 | The weekly project, the imaging laboratory, is introduced. |

## With your own data

The Python notebook closes with a section on running the applications of the week on cine MR examinations of your own institution: the conversion of the examinations to NIfTI, the drawing of the contours and the reading of the files. Real patient data are processed only on the computer of the institution; they are never uploaded to Colab, to another cloud service or to an AI tool. [Open the section in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-03/NB03_deep_learning_and_cnns.ipynb#scrollTo=own-data).

## Optional research assignment

Search PubMed for one study, published in 2020 or later, that trained a deep learning model on echocardiograms or on cardiac MR images to detect a disease. Summarise it in half a page: the images and how many patients they came from, the labels and who gave them, the network, the measures reported for each class and how the model was tested on patients from another hospital, if at all. The three questions of [the paper of the week](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-03/lecture.html#paper-of-the-week) can guide the summary. The assignment is not graded.

## Next week

**[Week 4: Transfer learning: Adapting ready-made power to cardiology](../../en/week-04/README.md)**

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
