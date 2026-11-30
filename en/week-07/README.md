> **Türkçe:** Bu eğitim Türkçe yürütülmektedir. **[Bu haftanın Türkçe sayfasına geçiniz](../../tr/hafta-07/README.md)**

<div align="center">

# Week 7: Vision Transformer (ViT): The new generation in image processing

**Artificial Intelligence with Python: A Hands-on Training Program for Cardiologists**<br>
Turkish Society of Cardiology

*The virtual clinic, stage 7: The catheterisation laboratory*

[Course home](../../README.md) · [Syllabus](../../SYLLABUS.md) · [Setup](../../SETUP.md) · [Türkçe](../../tr/hafta-07/README.md)

</div>

To start the week directly, **[open the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-07/lecture.html)**. The materials, the order of the topics and the weekly project of the week are described below.

## About the week

This week is about the vision transformer, which stands beside convolutional networks in image processing. The topics start from the observation that the receptive field of a convolutional network grows slowly from layer to layer and has trouble seeing distant regions of an angiogram together. Self-attention is computed by hand over the patches of an angiogram, and ViT-B/16 shows how an image is cut into patches of 16 × 16 pixels and turned into tokens. A small vision transformer is built with PyTorch, and a ready ViT-B/16 is loaded from the Hugging Face Hub. In the mini project, a small vision transformer is pretrained on the photographs of CIFAR-10 and transferred to echocardiograms. The second part of the week presents the shifted window attention of the Swin Transformer and the hybrid architecture of a CNN backbone with a Transformer head. A convolutional network, a vision transformer and a hybrid model look for stenoses first on the synthetic angiograms of the virtual clinic and then on the real angiograms of ARCADE. Attention maps are read together with their limits, and an image pipeline written by an AI tool is reviewed with six questions. Each topic is applied at a stop of the Python notebook, step by step in Python or with a ready prompt for an artificial intelligence (AI) tool. In the weekly project, the catheterisation laboratory of the virtual clinic opens, and the three networks are compared for detecting stenoses on real angiograms, together with their attention maps.

The session lasts 4 hours. About 3 hours should be set aside for the weekly project.

## Materials

| Material | Link | What it is for |
|---|---|---|
| **Lecture page** | [Open the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-07/lecture.html) | The teaching of the ten topics of the week. The boxes at the end of a topic lead to its part of the interactive lab and to its stop in the Python notebook. |
| **Interactive lab** | [Open the interactive lab](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-07/lab.html) | Parts A to E, without code. The self-assessment, the reflection and the learning log are in the lab too. |
| **Python notebook** | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-07/NB07_vision_transformers.ipynb)<br>[Download for Jupyter Notebook (zip)](https://github.com/utkukose/ai-cardiology-tkd-NB-lecture/raw/main/en/week-07/NB07_vision_transformers.zip) | The eight stops and the weekly project of the week are worked here. Each stop has three parts: Python basics, Prompt and application, and Ready application. |
| **Prompts** | [PROMPTS.md](PROMPTS.md) | Every prompt of the Python notebook, with the fix prompt. On GitHub, each prompt has a copy button. |
| **PDF lecture notes** | [Week07_Lecture_Notes.pdf](Week07_Lecture_Notes.pdf) | The printable version of the lecture page. |

## Flow of the week

Each topic is read on the lecture page. Then the part of the interactive lab that belongs to it is done, and the topic is applied at its stop in the Python notebook. Each stop has three parts. In **Python basics**, the Python of the stop is learned with small examples. In **Prompt and application**, an AI tool writes the code of the application from a prepared prompt. **Ready application** gives the complete code of the application step by step. Each part starts with a cell that downloads and reads its own data, so every part can be run on its own. Topic 6 has no stop; the windows of the Swin Transformer are followed with the figure and the arithmetic of the lecture page. The times below are for a participant who works through the week alone.

| Step | Lecture page | Interactive lab | Python notebook | Time |
|---|---|---|---|---|
| 1 | [Topic 1: The limits of CNNs: Lack of global context](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-07/lecture.html#topic-1) |  | **[Stop 1: The angiograms of the virtual clinic and the receptive field of a convolutional network](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-07/NB07_vision_transformers.ipynb#scrollTo=stop-1)**<br>[Python basics](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-07/NB07_vision_transformers.ipynb#scrollTo=stop-1-basics) · [Prompt and application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-07/NB07_vision_transformers.ipynb#scrollTo=stop-1-prompt) · [Ready application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-07/NB07_vision_transformers.ipynb#scrollTo=stop-1-app) | 35 minutes |
| 2 | [Topic 2: Self-attention: The relation between different regions of the image](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-07/lecture.html#topic-2) | [Part A](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-07/lab.html#part-a) | **[Stop 2: Attention by hand: The patches of an angiogram as tokens](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-07/NB07_vision_transformers.ipynb#scrollTo=stop-2)**<br>[Python basics](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-07/NB07_vision_transformers.ipynb#scrollTo=stop-2-basics) · [Prompt and application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-07/NB07_vision_transformers.ipynb#scrollTo=stop-2-prompt) · [Ready application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-07/NB07_vision_transformers.ipynb#scrollTo=stop-2-app) | 45 minutes |
| 3 | [Topic 3: Patch embedding: Dividing the image into 16×16 patches](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-07/lecture.html#topic-3) | [Part B](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-07/lab.html#part-b) | **[Stop 3: Patches and ViT-B/16](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-07/NB07_vision_transformers.ipynb#scrollTo=stop-3)**<br>[Python basics](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-07/NB07_vision_transformers.ipynb#scrollTo=stop-3-basics) · [Prompt and application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-07/NB07_vision_transformers.ipynb#scrollTo=stop-3-prompt) · [Ready application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-07/NB07_vision_transformers.ipynb#scrollTo=stop-3-app) | 40 minutes |
| 4 | [Topic 4: Building a ViT with PyTorch; A ready ViT model from Hugging Face](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-07/lecture.html#topic-4) |  | **[Stop 4: A small vision transformer built with PyTorch and ViT-B/16 from the Hugging Face Hub](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-07/NB07_vision_transformers.ipynb#scrollTo=stop-4)**<br>[Python basics](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-07/NB07_vision_transformers.ipynb#scrollTo=stop-4-basics) · [Prompt and application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-07/NB07_vision_transformers.ipynb#scrollTo=stop-4-prompt) · [Ready application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-07/NB07_vision_transformers.ipynb#scrollTo=stop-4-app) | 45 minutes |
| 5 | [Topic 5: Mini project: Training a mini ViT on CIFAR-10, then transfer to EchoNet](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-07/lecture.html#topic-5) |  | **[Stop 5: Mini project: A small vision transformer from CIFAR-10 to echocardiography](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-07/NB07_vision_transformers.ipynb#scrollTo=stop-5)**<br>[Python basics](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-07/NB07_vision_transformers.ipynb#scrollTo=stop-5-basics) · [Prompt and application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-07/NB07_vision_transformers.ipynb#scrollTo=stop-5-prompt) · [Ready application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-07/NB07_vision_transformers.ipynb#scrollTo=stop-5-app) | 60 minutes |
| 6 | [Topic 6: Swin Transformer: Shifted window attention](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-07/lecture.html#topic-6) |  |  | 20 minutes |
| 7 | [Topic 7: Hybrid architecture: CNN backbone + Transformer head](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-07/lecture.html#topic-7) |  | **[Stop 6: A convolutional network, a vision transformer and a hybrid model on the patches of synthetic angiograms](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-07/NB07_vision_transformers.ipynb#scrollTo=stop-6)**<br>[Python basics](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-07/NB07_vision_transformers.ipynb#scrollTo=stop-6-basics) · [Prompt and application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-07/NB07_vision_transformers.ipynb#scrollTo=stop-6-prompt) · [Ready application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-07/NB07_vision_transformers.ipynb#scrollTo=stop-6-app) | 45 minutes |
| 8 | [Topic 8: Coronary angiography analysis: Stenosis detection](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-07/lecture.html#topic-8) | [Part C](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-07/lab.html#part-c) | **[Stop 7: Stenoses on the real angiograms of ARCADE](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-07/NB07_vision_transformers.ipynb#scrollTo=stop-7)**<br>[Python basics](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-07/NB07_vision_transformers.ipynb#scrollTo=stop-7-basics) · [Prompt and application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-07/NB07_vision_transformers.ipynb#scrollTo=stop-7-prompt) · [Ready application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-07/NB07_vision_transformers.ipynb#scrollTo=stop-7-app) | 55 minutes |
| 9 | [Topic 9: Visualising attention maps and their clinical interpretation](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-07/lecture.html#topic-9) | [Part D](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-07/lab.html#part-d) | **[Stop 8: Attention maps](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-07/NB07_vision_transformers.ipynb#scrollTo=stop-8)**<br>[Python basics](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-07/NB07_vision_transformers.ipynb#scrollTo=stop-8-basics) · [Prompt and application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-07/NB07_vision_transformers.ipynb#scrollTo=stop-8-prompt) · [Ready application](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-07/NB07_vision_transformers.ipynb#scrollTo=stop-8-app) | 35 minutes |
| 10 | [Topic 10: Reviewing an image pipeline written by an AI tool](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-07/lecture.html#topic-10) | [Part E](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-07/lab.html#part-e) |  | 20 minutes |
| 11 | Self-assessment, reflection and export of the learning log | [The tab *Check yourself*](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-07/lab.html#check) | | 20 minutes |
| | **Total without the weekly project** | | | **7 hours** |
| 12 | [Weekly project](#weekly-project-stenosis-detection-on-angiograms-and-attention-maps) | | [Project in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-07/NB07_vision_transformers.ipynb#scrollTo=project) · [Project prompt](PROMPTS.md#weekly-project-stenosis-detection-on-angiograms-and-attention-maps) | about 3 hours |

## Data sets of the week

The week uses the synthetic angiograms of the virtual clinic, CIFAR-10, the CAMUS echocardiograms of Week 4 and the real coronary angiograms of ARCADE. The lecture page presents the synthetic angiograms in Topic 1, CIFAR-10 in Topic 5 and ARCADE in Topic 8, each in a data box; the names in the first column lead to these boxes. The files of the synthetic angiograms are in the repository; the Python notebook downloads the other data sets. The ImageNet weights of ViT-B/16 for Stop 3 (about 330 MB) are downloaded through torchvision, and its copy for Stop 4 (about 350 MB) from the Hugging Face Hub.

| Data set | Type and size | Where it is used | Files | License |
|---|---|---|---|---|
| [The synthetic angiograms of the virtual clinic](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-07/lecture.html#data-angiograms) | Synthetic; 8,458 patches of 64 × 64 pixels cut from angiograms drawn from the lesions of the registry of Week 6, the two angiograms of patient VC-2427 and 5,253 lesions | Topics 1-3, 7 and 8 (Stops 1-3, 6 and 7) and the weekly project | [data/virtual-clinic/angiograms/](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/data.html?f=data/virtual-clinic/angiograms) | CC BY 4.0 |
| [CIFAR-10](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-07/lecture.html#data-cifar) | 60,000 colour photographs of 32 × 32 pixels in ten classes | Topic 5 (Stop 5) | Downloaded in the Python notebook with torchvision (about 170 MB). | No license is given; users are asked to cite the technical report. |
| [CAMUS echocardiograms](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-04/lecture.html#data-camus) | The end-diastolic and end-systolic frames of the apical two- and four-chamber views of 300 patients | Topic 5 (Stop 5) | Downloaded from the database of the Human Heart Project with the file list [camus_files.csv](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/data.html?f=data/camus/camus_files.csv). | CC BY-NC-SA 4.0 |
| [ARCADE](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-07/lecture.html#data-arcade) | 1,500 real X-ray coronary angiograms of 512 × 512 pixels with the regions of the stenoses drawn by experts | Topics 8 and 9 (Stops 7 and 8) and the weekly project | Downloaded in the Python notebook from Zenodo (451.6 MB). | CC0 1.0 |

<table>
<tr><td width="50%"><img src="screenshots/lab_part_a_attention.png" alt="Interactive lab, Part A: the attention of a query over three tokens, computed by hand. The table gives the dot products, the scores divided by the square root of the length of the keys, the softmax weights and the output." width="100%"></td><td width="50%"><img src="screenshots/notebook_attention_maps.png" alt="Python notebook, Stop 8: the attention rollout maps of the small vision transformer trained on ARCADE, on real test patches. The patches are in the upper row and the maps in the lower row." width="100%"></td></tr>
<tr><td>Interactive lab, Part A: the attention of a query over three tokens, computed by hand. The table gives the dot products, the scores divided by the square root of the length of the keys, the softmax weights and the output.</td><td>Python notebook, Stop 8: the attention rollout maps of the small vision transformer trained on ARCADE, on real test patches. The patches are in the upper row and the maps in the lower row.</td></tr>
<tr><td width="50%"><img src="screenshots/lab_part_c_thresholds.png" alt="Interactive lab, Part C: the histogram of the probabilities that a network gives to the test patches of ARCADE, the threshold and the ROC curve. The panel gives the sensitivity, the specificity and the positive predictive value at two prevalences." width="100%"></td><td width="50%"><img src="figures/w07_scene.png" alt="Lecture page, 3D scene: the left angiogram of patient VC-2427 cut into the 196 patches of ViT-B/16. The bars show the share of each patch in the attention rollout of the class token, and the gold boxes mark the stenoses." width="100%"></td></tr>
<tr><td>Interactive lab, Part C: the histogram of the probabilities that a network gives to the test patches of ARCADE, the threshold and the ROC curve. The panel gives the sensitivity, the specificity and the positive predictive value at two prevalences.</td><td>Lecture page, 3D scene: the left angiogram of patient VC-2427 cut into the 196 patches of ViT-B/16. The bars show the share of each patch in the attention rollout of the class token, and the gold boxes mark the stenoses.</td></tr>
</table>

## Weekly project: Stenosis detection on angiograms and attention maps

At stage 7 of the virtual clinic, the catheterisation laboratory opens: The coronary angiograms that the angiography reports of Week 6 describe are added to the reports. The project builds the laboratory as one application that brings together the topics of the week. The three small networks of the week, the convolutional network, the vision transformer and the hybrid model, are trained on the training patches of ARCADE and compared on the 300 test angiograms; the intervals of the test AUCs come from bootstrap samples of the test angiograms. The thresholds are chosen on the validation patches, the positive predictive value is judged at two prevalences, and the best network scans the whole test angiograms with windows. The attention maps of the vision transformer and of the hybrid model are read, and the hybrid model trained on synthetic patches scans the two angiograms of the case of the week.

> **The case of the week.** Patient VC-2427 of the test set is a man of 80 years with heart failure, a myocardial infarction in 2018 and an ejection fraction of 37 percent. A coronary angiography was done to look for the cause of his heart failure. The angiography report describes a stenosis of 80 to 90 percent in the proximal LAD, of 60 percent in the middle of the circumflex artery and of 80 percent in the middle of the RCA; the number of diseased vessels is two. When the hybrid model trained on synthetic patches scans the two angiograms of this patient, which stenoses does it find, how many false alarms does it raise and where does it look?

<p align="center"><img src="figures/w07_story.png" alt="The case of the week in the catheterisation laboratory" width="100%"></p>

*The 3D animation in the [weekly project of the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-07/lecture.html#weekly-project) follows the case step by step.*

**What is to be done?** Build and run the application of the catheterisation laboratory step by step with the project prompt of the Python notebook or with the code of Stops 6, 7 and 8. Then answer five questions in a report of one or two pages written with the [report template](../templates/Report_Template.docx): What are the test AUCs of the three networks and their intervals, and are the differences enough to call one network better than another? At the chosen thresholds, how likely is an alarm to be right at a prevalence of 2 percent? When whole angiograms are scanned, how many of the stenoses are found and how many alarm windows does each angiogram give; would such a map help a cardiologist? How is the attention of the vision transformer and of the hybrid model spread over patches with and without a stenosis, and where does the network look in missed stenoses and false alarms? Which stenoses of patient VC-2427 does the hybrid model find, and how would you explain to a heart team in half a page what such a tool can and cannot do in the catheterisation laboratory? Add the AI usage log of the week.

**What is to be submitted?** The Python notebook with the code and the outputs of the project, the report and the AI usage log are submitted. Figures with images of ARCADE carry the credit "ARCADE, Popov et al. 2024, CC0".

**Prompt and code.** The prompt of the project is in [PROMPTS.md](PROMPTS.md#weekly-project-stenosis-detection-on-angiograms-and-attention-maps), and the complete code of the project is in a collapsed cell at the end of the Python notebook. [Open the project in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-07/NB07_vision_transformers.ipynb#scrollTo=project).

**Submission.** The weekly project is sent by e-mail to utkukose@sdu.edu.tr or utkukose@gmail.com before the session of Week 8. The e-mail holds the files named under "What is to be submitted?" and the learning log exported from the interactive lab. The weekly projects make up 40 percent of the assessment; the criteria are in the syllabus.

## Learning outcomes

By the end of the week, participants are expected to compute the receptive field of a convolutional network layer by layer and to explain why such networks have trouble seeing distant regions of an image together. They should be able to describe attention with queries, keys and values, to compute it by hand for a few tokens and to show how a vision transformer turns an image into a sequence of patches with a class token and positions. They should be able to build a small vision transformer with PyTorch, to load a ready model from the Hugging Face Hub and to measure what pretraining adds by transferring a small network pretrained on CIFAR-10 to echocardiograms. They should be able to explain how the Swin Transformer computes attention in shifted windows and how a hybrid model of a CNN backbone and a Transformer head joins the two. They should be able to compare a convolutional network, a vision transformer and a hybrid model for stenoses on coronary angiograms with bootstrap intervals by angiogram, to recognise the domain shift between synthetic and real images and to read the positive predictive value of a threshold against the prevalence. Finally, they should be able to read attention maps together with their limits and to review an image pipeline written by an AI tool with six questions.

## Training flow of the session

The four hours of the session follow the plan below, in the order of the topics.

| Time | Activity |
|---|---|
| 0:00-0:10 | The stage of the virtual clinic is introduced briefly. The Python notebook is opened in Google Colab, and its setup cell is run. |
| 0:10-0:30 | Topic 1 presents the angiograms of the virtual clinic, the receptive field of a convolutional network and the lack of global context. Stop 1 follows. |
| 0:30-1:00 | Topic 2 presents self-attention, queries, keys and values, multi-head attention and the Transformer block. Part A of the interactive lab and Stop 2 follow. |
| 1:00-1:25 | Topic 3 presents patch embedding, the class token, the positions and ViT-B/16. Part B of the interactive lab and Stop 3 follow. |
| 1:25-1:50 | Topic 4 builds a small vision transformer with PyTorch and loads a ready ViT-B/16 from the Hugging Face Hub. Stop 4 follows. |
| 1:50-2:00 | A break is given. |
| 2:00-2:25 | Topic 5 presents the mini project in which a small vision transformer pretrained on CIFAR-10 is transferred to echocardiograms. Stop 5 follows. |
| 2:25-2:35 | Topic 6 presents the shifted window attention of the Swin Transformer. |
| 2:35-3:00 | Topic 7 presents the hybrid architecture of a CNN backbone and a Transformer head and compares three small networks on synthetic patches. Stop 6 follows. |
| 3:00-3:30 | Topic 8 presents stenosis detection on the real angiograms of ARCADE, the domain shift, the threshold and the prevalence, and the scan of a whole angiogram. Part C of the interactive lab and Stop 7 follow. |
| 3:30-3:45 | Topic 9 presents attention maps, attention rollout and their limits. Part D of the interactive lab and Stop 8 follow. |
| 3:45-3:55 | Topic 10 presents the review of an image pipeline written by an AI tool and the paper of the week. Part E of the interactive lab follows. |
| 3:55-4:00 | The weekly project, stenosis detection on angiograms and attention maps, is introduced. |

## With your own data

The Python notebook closes with a section on running the methods of the week on the images of your own catheterisation laboratory: the choice of the frame of the best filling from the DICOM films, stenoses marked independently by two interventional cardiologists, a test on the frames of another laboratory, and a de-identification that must clear both the header and the pixels. Real patient data are processed only on the computer of the institution; they are never uploaded to Colab, to another cloud service or to an AI tool. [Open the section in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-07/NB07_vision_transformers.ipynb#scrollTo=own-data).

## Optional research assignment

Search PubMed for one study, published in 2020 or later, that used a vision transformer or a hybrid model of convolutions and attention on cardiac images (angiograms, echocardiograms, cardiac magnetic resonance or computed tomography). Summarise it in half a page: the type, number and centres of the images, the task and the reference, whether the network was pretrained and on what, the comparison with a convolutional network, whether it was tested in another centre, and how attention maps were used. The three questions of [the paper of the week](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-07/lecture.html#the-paper-of-the-week) can guide the summary. The assignment is not graded.

## Next week

**[Week 8: Multimodal artificial intelligence and data fusion](../../en/week-08/README.md)**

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
