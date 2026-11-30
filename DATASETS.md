# Data sets

**Artificial Intelligence with Python: A Hands-on Training Program for Cardiologists**<br>
Turkish Society of Cardiology · First version: November 2026

[Course home](README.md) · [Türkçe](DATASETS.tr.md)

Every data set of the course is either synthetic or public. The files of Weeks 1 and 2 are included in the [data](data) folder, so that their Python notebooks run without registration. The synthetic files of the virtual clinic of Weeks 5 and 6 are in the same folder. Each data set keeps its own license, and its citation is given below.

## Data sets of Week 1

| Data set | Files in the repository | Source and license | Used in |
|---|---|---|---|
| UCI Heart Disease, Cleveland data [1, 2] | `data/uci-heart-disease/processed.cleveland.data`: 303 patients, 14 variables. The Heart Disease data set shared on Kaggle comes from these data | UCI Machine Learning Repository, [doi:10.24432/C52P4X](https://doi.org/10.24432/C52P4X); Creative Commons Attribution 4.0 International (CC BY 4.0) | Week 1, Stop 3; Week 2, Stops 1 and 5; Week 9, practice stops 1 to 3 |
| MIT-BIH Arrhythmia Database, record 100 [3, 4, 5] | `data/physionet/mitdb/100.hea`, `100.dat`, `100.atr`: 30 minutes of two leads (MLII and V5) at 360 Hz with beat annotations | PhysioNet, [doi:10.13026/C2F305](https://doi.org/10.13026/C2F305); Open Data Commons Attribution License v1.0 (ODC-By 1.0) | Week 1, Stop 5 |
| PTB Diagnostic ECG Database, patient 001, record s0010_re [5, 6, 7] | `data/physionet/ptbdb/patient001/s0010_re.hea`, `.dat`, `.xyz`: 38.4 seconds of the 12 standard leads and the 3 Frank leads at 1000 Hz | PhysioNet, [doi:10.13026/C28C71](https://doi.org/10.13026/C28C71); ODC-By 1.0 | Week 1, Stop 6 |
| Patient registry of the virtual clinic | `data/virtual-clinic/registry.csv`: 500 synthetic patients, 33 columns, from age, sex and risk factors to the laboratory values, the ejection fraction, the main diagnosis and the reference values of the ECG; the data dictionary is in `data/virtual-clinic/README.md` | Synthetic, created for the course; CC BY 4.0 | Week 1, Stops 2, 4 and 6 and the weekly project |
| ECGs of the day list of the virtual clinic | `data/virtual-clinic/ecg/VC-0301.csv` to `VC-0324.csv`: the 12-lead ECGs of 24 synthetic patients, 10 seconds at 500 samples per second, one column per lead in mV | Synthetic, created for the course; CC BY 4.0 | Week 1, Stops 4 and 6 and the weekly project |

The record of the PTB database comes from an 81-year-old woman admitted with an acute inferolateral myocardial infarction, as stated in its header file. The files are unchanged copies of the files published on PhysioNet and in the UCI repository.

## Data sets of Week 2

Week 2 returns to the Cleveland data of Week 1 and adds three files of the virtual clinic to the folder `data/virtual-clinic`.

| Data set | Files in the repository | Source and license | Used in |
|---|---|---|---|
| Registry of the risk outpatient clinic | `data/virtual-clinic/registry_2000.csv`: 2,000 synthetic patients and 39 columns, the 33 columns of the registry of Week 1 and six echocardiographic columns. The first 500 patients are those of Week 1 | Synthetic, created for the course; CC BY 4.0 | Week 2, Stops 2, 3, 4, 6, 7 and 8 and the weekly project |
| Follow-up of the registry | `data/virtual-clinic/followup.csv`: for each of the 2,000 patients, the time to the first event, death or hospitalisation for heart failure, or to the last contact, at most 60 months, and the event | Synthetic, created for the course; CC BY 4.0 | Week 2, Stops 7 and 8 and the weekly project |
| Phenogroups of heart failure | `data/virtual-clinic/phenogroups.csv`: the phenogroup of each of the 407 patients with heart failure, HFrEF, HFpEF-metabolic or HFpEF-cardiorenal, which the course keeps out of the registry | Synthetic, created for the course; CC BY 4.0 | Week 2, the weekly project |

## The virtual clinic

In Weeks 1, 2, 5 and 6, the data of the virtual clinic are files of the repository in the folder `data/virtual-clinic`. They were created once with the course package: the registry and the ECGs of the day list of Week 1 with `vclinic.make_cohort(500, seed=2026)` and `vclinic.patient_ecg`, the files of Week 2 with `vclinic.make_cohort(2000, seed=2026)` and `vclinic.add_followup(seed=2026)`, the four inpatients and the Holter recording of Week 5 with `vclinic.make_cohort(500)`, `vclinic.patient_ecg` and `vclinic.holter.recording()`, and the report archive of Week 6 with `vclinic.reports.archive()` and `vclinic.reports.angiography_archive()`. `data/virtual-clinic/README.md` describes every column and the rules by which the values were generated. In the other weeks, the course package `vclinic` creates the patients of the virtual clinic at run time. `vclinic.make_cohort(500)` returns a registry of 500 synthetic patients with demographic data, risk factors, laboratory values, the ejection fraction, the main diagnosis and the parameters of the electrocardiogram (ECG). `vclinic.patient_ecg` returns the 12-lead ECG of a patient together with the true values of its intervals and beat times. The same seed always gives the same patients, so every participant sees the same clinic. The relations between the variables follow broad clinical patterns, and their effect sizes are documented in `vclinic.TRUE_EFFECTS`. From Week 2, `vclinic.add_followup` adds echocardiographic variables, the phenogroup of heart failure and up to five years of follow-up, with death or hospitalisation for heart failure as the event. The data are teaching material and are not for clinical use. From Week 3, the package also reads real images from public archives with the modules `vclinic.acdc` and `vclinic.echonet`, described below.

## Data sets of Week 3

No file of Week 3 is stored in the repository. Each participant obtains the images from their source and accepts its terms, and the package reads them where they are saved.

| Data set | Access | Source and license | Used in |
|---|---|---|---|
| ACDC, Automated Cardiac Diagnosis Challenge [8]: 150 cine cardiac magnetic resonance (CMR) examinations of the University Hospital of Dijon in five groups, with expert contours of the left ventricular cavity, the myocardium and the right ventricular cavity at end-diastole and end-systole. The course uses the 90 examinations of the groups normal (NOR), dilated cardiomyopathy (DCM) and hypertrophic cardiomyopathy (HCM). | In Weeks 3 and 4, the Python notebook downloads every file from the public database of the Human Heart Project with the file list `data/acdc/acdc_files.csv` of the repository, which names each file and its number in the database. The files of the three groups take about 105 MB; the download works in Google Colab and on one's own computer alike and needs no registration. | [ACDC](https://www.creatis.insa-lyon.fr/Challenge/acdc/), University of Lyon (CREATIS) and University Hospital of Dijon; Creative Commons Attribution-NonCommercial-ShareAlike 4.0 (CC BY-NC-SA 4.0), for non-commercial scientific research. Figures of the course that show these images carry the credit "ACDC, CC BY-NC-SA 4.0" and fall under the same license. | Week 3, Stops 1 to 4 and the weekly project; Week 4, Stops 1 to 3 |
| EchoNet-Dynamic [9]: 10,030 apical four-chamber echocardiography videos of Stanford University Medical Center, 112 × 112 pixels, with the ejection fraction, the volumes and the expert tracings of the left ventricle at end-diastole and end-systole | Each participant registers personally at the [Stanford AIMI](https://aimi.stanford.edu/datasets/echonet-dynamic-cardiac-ultrasound) site and receives a personal download link. `vclinic.echonet` reads the zip file or the unpacked folder in `data/echonet`. The course does not share the files or the link. | Stanford University School of Medicine EchoNet-Dynamic Dataset Research Use Agreement: personal, non-commercial research use; every user registers individually. Dataset [doi:10.71718/yqp5-y078](https://doi.org/10.71718/yqp5-y078) | Week 3, Stop 5, for participants with a registration |

## Data sets of Week 4

Of Week 4, the repository holds only the file list `data/camus/camus_files.csv`, which names each file of CAMUS and its number in the public database. The Python notebook downloads the images and the weights from their source and reads them where they are saved.

| Data set | Access | Source and license | Used in |
|---|---|---|---|
| CAMUS, Cardiac Acquisitions for Multi-structure Ultrasound Segmentation [10]: apical two-chamber and four-chamber echocardiograms of 500 patients of the University Hospital of Saint-Étienne, recorded with a GE Vivid E95 machine. Each view comes with the outlines of an expert of the left ventricular cavity, the myocardium and the left atrium at end-diastole and end-systole, its image quality and the ejection fraction. The course uses 300 patients: 200 of the training set and the 50 patients each of the validation and the test set. | In Week 4, the Python notebook downloads the ten files of each patient, the end-diastolic and end-systolic frames of both views with their outlines and the two information files, from the public database of the Human Heart Project with the file list `data/camus/camus_files.csv` of the repository. The files of the 300 patients take about 227 MB; the download works in Google Colab and in Jupyter alike and needs no registration. | [CAMUS](https://www.creatis.insa-lyon.fr/Challenge/camus/), University of Lyon (CREATIS) and University Hospital of Saint-Étienne; Creative Commons Attribution-NonCommercial-ShareAlike 4.0 (CC BY-NC-SA 4.0), for non-commercial scientific research, with a citation of the paper of CAMUS in every use. Figures of the course that show these images carry the credit "CAMUS, CC BY-NC-SA 4.0" and fall under the same license. | Week 4, Stops 4 to 7 and the weekly project; Week 7, practice stop 1; Week 9, practice stop 2 and the weekly project |
| ImageNet weights of EfficientNet-B0 [11, 12]: the weights of the network trained on the 1,000 classes of the ImageNet challenge, about 21 MB | At its first use, the Python notebook downloads them once through torchvision to the cache of PyTorch on the computer. | Distributed with [torchvision](https://pytorch.org/vision/stable/models/efficientnet.html), whose code is under the BSD 3-Clause License. The weights were trained on ImageNet, whose terms allow non-commercial research and education; the course uses them for teaching only. | Week 4, Stops 1 to 4; Week 7, practice stop 1 |

## Data sets of Week 5

No recording of PTB-XL is stored in the repository: The Python notebook downloads the recordings from PhysioNet. The files of the two synthetic data sets of the virtual clinic are in the repository.

| Data set | Access | Source and license | Used in |
|---|---|---|---|
| PTB-XL [13, 14]: 21,799 clinical 12-lead ECGs of 10 seconds from 18,869 patients, recorded with devices of Schiller AG between 1989 and 1996 and described by up to two cardiologists with 71 statements of the SCP-ECG standard, divided by patient into ten folds. The course uses the recordings at 100 Hz of folds 1 and 2 (training), 9 (validation) and 10 (test), 8,737 recordings of 7,573 patients. | The Python notebook downloads the table of the records and the 8,737 recordings, about 216 MB, from PhysioNet into the folder `ptbxl`, and later parts read them from there. The download works in Google Colab and on one's own computer alike and needs no registration. | [PTB-XL 1.0.3](https://doi.org/10.13026/kfzx-aw45), Physikalisch-Technische Bundesanstalt, on PhysioNet; Creative Commons Attribution 4.0 International (CC BY 4.0), with a citation of the paper and of the data set in every use. Figures of the course that show these recordings carry the credit "PTB-XL, CC BY 4.0". | Week 5, Stops 1 to 7 and the weekly project |
| Four inpatients of the virtual clinic: the age, the sex, the main diagnosis and the values of the QTc risk score (loop diuretic, potassium, drugs that prolong the QT interval and sepsis) of four synthetic patients, with their 12-lead ECGs of 10 seconds at 500 samples per second | Files of the repository: `data/virtual-clinic/ward.csv` and `data/virtual-clinic/ecg/VC-0002.csv`, `VC-0009.csv`, `VC-0183.csv` and `VC-0335.csv` | Synthetic, created for the course; CC BY 4.0 | Week 5, Stop 7 |
| Synthetic 24-hour Holter recording of patient VC-0128 of the virtual clinic: three episodes of paroxysmal AF, an hour of frequent atrial premature beats and two periods of electrode noise | Files of the repository in `data/virtual-clinic/holter`: `VC-0128_beats.csv` holds the 104,314 detected beats with their time, their RR interval and the truth of AF beat by beat, `VC-0128_events.csv` the episodes of AF and the periods of noise, and `VC-0128_strips.csv` four strips of lead II of 10 seconds each | Synthetic, created for the course; CC BY 4.0 | Week 5, Stop 8 |

## Data sets of Week 6

The report archive of the virtual clinic is in the folder `data/virtual-clinic/reports` of the repository. The Python notebook downloads the two language models from the Hugging Face Hub.

| Data set | Access | Source and license | Used in |
|---|---|---|---|
| Discharge summaries of the report archive of the virtual clinic: one discharge summary for each of 3,600 synthetic patients, 3,000 of hospital A in full sentences, in Turkish and in English, and 600 of hospital B in a short style, in Turkish, together with the values of the registry and the annotated diagnoses, drugs and procedures with the assertion of every diagnosis | Files of the repository: `discharge_summaries.csv` holds the texts, `discharge_truth.csv` the six diagnoses, STEMI and the other values of the registry, and `discharge_entities.csv` the annotated entities with their positions in the text | Synthetic, created for the course; CC BY 4.0 | Week 6, Stops 1 to 6 and 8 and the weekly project |
| Angiography reports of the report archive of the virtual clinic: 2,311 synthetic coronary angiography reports, in Turkish and in English, of the patients with an angiography | Files of the repository: `angiography_reports.csv` holds the texts, `angiography_truth.csv` the largest stenosis of each of the four territories, its category and the number of diseased vessels in the registry, and `angiography_entities.csv` the annotated vessels, segments and stenoses | Synthetic, created for the course; CC BY 4.0 | Week 6, Stop 7 and the weekly project |
| Tiny Turkish BERT model `ytu-ce-cosmos/turkish-tiny-bert-uncased` [15]: 2 layers, 128 numbers per token, a vocabulary of 32,000 pieces and about 4.6 million parameters, pretrained on more than 75 GB of Turkish text | At its first use, the Python notebook downloads the tokenizer and the weights, about 19 MB, once through transformers to the cache of Hugging Face on the computer. | Cosmos Research Lab of Yıldız Technical University, on the [Hugging Face Hub](https://huggingface.co/ytu-ce-cosmos/turkish-tiny-bert-uncased); MIT License. | Week 6, Stops 3 to 6 |
| BioBERT `dmis-lab/biobert-base-cased-v1.2` [16]: the English BERT base model (12 layers, 768 numbers per token, a vocabulary of 28,996 pieces and about 108 million parameters), whose pretraining was continued on PubMed abstracts and PMC full-text articles | At its first use, the Python notebook downloads the tokenizer and the weights, about 436 MB, once through transformers to the cache of Hugging Face on the computer. | DMIS Lab of Korea University, on the [Hugging Face Hub](https://huggingface.co/dmis-lab/biobert-base-cased-v1.2). No license is stated with the weights; the course uses them for teaching only. | Week 6, Stop 3 |

## Data sets of Week 7

Week 7 stores no data in the repository. The course package draws the angiograms of the virtual clinic on the computer of the participant, ARCADE is downloaded from Zenodo, and the weights of ViT-B/16 come through torchvision. The echocardiograms of CAMUS and the weights of EfficientNet-B0 are those of Week 4.

| Data set | Access | Source and license | Used in |
|---|---|---|---|
| Synthetic coronary angiograms of the virtual clinic: a view of the left and a view of the right coronary artery, 512 × 512 pixels, for each of the 2,311 patients with an angiography, drawn from the lesions of the registry of Week 6, with the place, the degree and the box of every stenosis | `vclinic.angiogram.patient_frames()` draws the two views of a patient, and `vclinic.angiogram.patches()` cuts the patches of a set; nothing is downloaded. | Synthetic, part of the course package (MIT License). | Week 7, practice stops 1 and 2 |
| ARCADE, Automatic Region-based Coronary Artery Disease diagnostics using X-ray angiography imagEs [17]: the stenosis set, 1,500 X-ray coronary angiograms of 512 × 512 pixels with the outlines of the stenotic plaques drawn by experts, split into 1,000 images for training, 200 for validation and 300 for the test | `vclinic.arcade.download()` downloads the archive, about 452 MB, once from Zenodo, checks its MD5 checksum and keeps the stenosis set in the folder `data/arcade` of the course folder. | [ARCADE on Zenodo](https://doi.org/10.5281/zenodo.10390295); Creative Commons CC0 1.0. Figures of the course that show these images carry the credit "ARCADE, Popov et al. 2024, CC0". | Week 7, practice stops 2 and 3, the review of an image pipeline and the weekly project |
| ImageNet weights of ViT-B/16 [12, 18]: the weights of the vision transformer trained by torchvision on the 1,000 classes of the ImageNet challenge, 86.6 million parameters, about 330 MB | Section 0 of the notebook downloads them once through torchvision to the cache of PyTorch on the computer. | Distributed with [torchvision](https://pytorch.org/vision/stable/models/vision_transformer.html), whose code is under the BSD 3-Clause License. The weights were trained on ImageNet, whose terms allow non-commercial research and education; the course uses them for teaching only. | Week 7, practice stops 1 and 3 |

## Data sets of Week 8

Week 8 stores no data in the repository. The course package draws the registry and the chest pain unit of the virtual clinic on the computer of the participant; nothing is downloaded.

| Data set | Access | Source and license | Used in |
|---|---|---|---|
| Registry of the virtual clinic with follow-up: 3,600 synthetic patients drawn as in Week 2. The 3,227 patients with a heart failure event within 24 months or with at least 24 months of follow-up enter the mini project, with the measurements of their ECG, six echocardiographic variables and three laboratory values | `vclinic.followup.add_followup(vclinic.cohort.make_cohort(3600))` draws it in a few seconds; nothing is downloaded. | Synthetic, part of the course package (MIT License). | Week 8, practice stop 1 |
| Chest pain unit of the virtual clinic: 4,000 synthetic presentations with chest pain at hospital A and 1,000 at hospital B. Each presentation has a clinical table, a triage note in Turkish and in English, a 12-lead ECG of 10 seconds, high-sensitivity troponin at arrival and after one hour, a bedside echocardiogram for about half of the patients, the HEART score and major adverse cardiac events within 30 days. The patients of hospital B are older and sicker, its troponin I assay has another upper reference limit, and its notes are shorter | `vclinic.triage.presentations("A")` and `vclinic.triage.presentations("B")` write the tables in a few seconds, and `vclinic.triage.ecg_array()` draws the ECGs; nothing is downloaded. | Synthetic, part of the course package (MIT License). | Week 8, practice stops 1 to 3 and the weekly project |

## Data sets of Week 9

Week 9 stores no new data in the repository. It returns to three data sets described above.

| Data set | Access | Source and license | Used in |
|---|---|---|---|
| UCI Heart Disease, Cleveland data [1, 2]: 303 patients referred for coronary angiography, with the split of Week 2 into 227 training and 76 test patients | In the repository, as in Week 1 | UCI Machine Learning Repository; CC BY 4.0 | Week 9, practice stops 1 to 3 |
| CAMUS [10]: the 300 patients of Week 4, with 600 apical two-chamber and four-chamber views, their expert outlines and the ejection fraction | Section 0 of the notebook downloads them again, about 250 MB, only when they are missing | CC BY-NC-SA 4.0, as in Week 4; figures carry the credit "CAMUS, CC BY-NC-SA 4.0" | Week 9, practice stop 2 and the weekly project |
| Chest pain unit of the virtual clinic: 4,000 synthetic presentations with chest pain at hospital A and 1,000 at hospital B, as in Week 8 | `vclinic.triage` draws them on the computer; nothing is downloaded | Synthetic data of the course package (MIT License) | Week 9, practice stop 3 |

## Data sets of Week 10

Week 10 stores no recording in the repository. Each participant downloads the files of the MIT-BIH Atrial Fibrillation Database from PhysioNet, and the course package draws the telemetry ward of the virtual clinic on the computer.

| Data set | Access | Source and license | Used in |
|---|---|---|---|
| MIT-BIH Atrial Fibrillation Database (AFDB) [19, 20]: 25 Holter recordings of about 10 hours of people with atrial fibrillation, mostly paroxysmal, made at Beth Israel Hospital in Boston, with two ECG signals at 250 samples per second, rhythm annotations prepared by hand and beat annotations from an automatic detector; records 00735 and 03665 have no signals. Split by record, the course uses 15 records for training, 5 for validation and the user test and 5 for the test, cut into 14,883 windows of one minute | `vclinic.afdb.download()` saves the 75 header and annotation files of the 25 records and the signal files of records 04936, 06426 and 08219, about 86 MB, from PhysioNet to the folder `data/afdb` of the course folder and checks every file against the SHA-256 sums that PhysioNet publishes; no registration is needed. | [MIT-BIH AFDB 1.0.0](https://doi.org/10.13026/C2MW2D) on PhysioNet; Open Data Commons Attribution License v1.0 (ODC-By 1.0), with a citation of the paper and of the database in every use. Figures of the course that show these recordings carry the credit "MIT-BIH AFDB, PhysioNet, ODC-By 1.0". | Week 10, practice stops 1 to 3 and the weekly project |
| Telemetry ward of the virtual clinic: 24-hour recordings of four synthetic patients, VC-0128 (paroxysmal AF, premature atrial beats and two periods of electrode noise), VC-0347 (sinus rhythm with frequent premature atrial beats), VC-0519 (persistent AF) and VC-0733 (sinus rhythm with long periods of electrode noise). Each recording holds the beat times that a monitor would find and a lead II ECG of any ten seconds | `vclinic.holter.ward()` draws them in a few seconds; nothing is downloaded. | Synthetic, part of the course package (MIT License). | Week 10, practice stops 2 and 3 and the interactive lab |

## Data sets of Week 11

Week 11 adds no data to the repository. Its worked final project returns to the Cleveland data, and the data of the final projects of the participants never enter the repository.

| Data set | Access | Source and license | Used in |
|---|---|---|---|
| UCI Heart Disease, Cleveland data [1, 2]: 303 patients referred for coronary angiography after an exercise test, with the split of Week 2 into 227 training and 76 test patients | In the repository, as in Week 1 | UCI Machine Learning Repository; CC BY 4.0 | Week 11, practice stops 1 to 3 and the toolbox of the final project |

## Data sets of the final projects

The final projects may use further public data sets, for example the data of the PhysioNet/Computing in Cardiology Challenge 2020 for Option A or public data sets of echocardiography and cardiac magnetic resonance for Option C. They are not part of the repository: Each participant downloads them from their source and follows their license. Where a data set requires a personal registration, as EchoNet-Dynamic does, the registration is the participant's own. Data of one's own institution, Option G, are analysed only on a computer of the institution, with its permission and, for a study, the approval of an ethics committee.

## References

1. Janosi, A., Steinbrunn, W., Pfisterer, M., & Detrano, R. (1989). *Heart Disease* [Data set]. UCI Machine Learning Repository. https://doi.org/10.24432/C52P4X
2. Detrano, R., Janosi, A., Steinbrunn, W., Pfisterer, M., Schmid, J.-J., Sandhu, S., Guppy, K. H., Lee, S., & Froelicher, V. (1989). International application of a new probability algorithm for the diagnosis of coronary artery disease. *The American Journal of Cardiology, 64*(5), 304–310. https://doi.org/10.1016/0002-9149(89)90524-9
3. Moody, G. B., & Mark, R. G. (2005). *MIT-BIH Arrhythmia Database (version 1.0.0)* [Data set]. PhysioNet. https://doi.org/10.13026/C2F305
4. Moody, G. B., & Mark, R. G. (2001). The impact of the MIT-BIH Arrhythmia Database. *IEEE Engineering in Medicine and Biology Magazine, 20*(3), 45–50. https://doi.org/10.1109/51.932724
5. Goldberger, A. L., Amaral, L. A. N., Glass, L., Hausdorff, J. M., Ivanov, P. Ch., Mark, R. G., Mietus, J. E., Moody, G. B., Peng, C.-K., & Stanley, H. E. (2000). PhysioBank, PhysioToolkit, and PhysioNet: Components of a new research resource for complex physiologic signals. *Circulation, 101*(23), e215–e220. https://doi.org/10.1161/01.CIR.101.23.e215
6. Bousseljot, R., Kreiseler, D., & Schnabel, A. (2004). *The PTB Diagnostic ECG Database (version 1.0.0)* [Data set]. PhysioNet. https://doi.org/10.13026/C28C71
7. Bousseljot, R., Kreiseler, D., & Schnabel, A. (1995). Nutzung der EKG-Signaldatenbank CARDIODAT der PTB über das Internet. *Biomedizinische Technik / Biomedical Engineering, 40*(s1), 317–318. https://doi.org/10.1515/bmte.1995.40.s1.317
8. Bernard, O., Lalande, A., Zotti, C., Cervenansky, F., Yang, X., Heng, P.-A., Cetin, I., Lekadir, K., Camara, O., Gonzalez Ballester, M. A., Sanroma, G., Napel, S., Petersen, S., Tziritas, G., Grinias, E., Khened, M., Kollerathu, V. A., Krishnamurthi, G., Rohe, M.-M., Pennec, X., Sermesant, M., Isensee, F., Jager, P., Maier-Hein, K. H., Full, P. M., Wolf, I., Engelhardt, S., Baumgartner, C. F., Koch, L. M., Wolterink, J. M., Isgum, I., Jang, Y., Hong, Y., Patravali, J., Jain, S., Humbert, O., & Jodoin, P.-M. (2018). Deep learning techniques for automatic MRI cardiac multi-structures segmentation and diagnosis: Is the problem solved? *IEEE Transactions on Medical Imaging, 37*(11), 2514–2525. https://doi.org/10.1109/TMI.2018.2837502
9. Ouyang, D., He, B., Ghorbani, A., Yuan, N., Ebinger, J., Langlotz, C. P., Heidenreich, P. A., Harrington, R. A., Liang, D. H., Ashley, E. A., & Zou, J. Y. (2020). Video-based AI for beat-to-beat assessment of cardiac function. *Nature, 580*(7802), 252–256. https://doi.org/10.1038/s41586-020-2145-8
10. Leclerc, S., Smistad, E., Pedrosa, J., Østvik, A., Cervenansky, F., Espinosa, F., Espeland, T., Berg, E. A. R., Jodoin, P.-M., Grenier, T., Lartizien, C., D'hooge, J., Lovstakken, L., & Bernard, O. (2019). Deep learning for segmentation using an open large-scale dataset in 2D echocardiography. *IEEE Transactions on Medical Imaging, 38*(9), 2198–2210. https://doi.org/10.1109/TMI.2019.2900516
11. Tan, M., & Le, Q. (2019). EfficientNet: Rethinking model scaling for convolutional neural networks. In *Proceedings of the 36th International Conference on Machine Learning, PMLR 97* (pp. 6105–6114). https://proceedings.mlr.press/v97/tan19a.html
12. Russakovsky, O., Deng, J., Su, H., Krause, J., Satheesh, S., Ma, S., Huang, Z., Karpathy, A., Khosla, A., Bernstein, M., Berg, A. C., & Fei-Fei, L. (2015). ImageNet large scale visual recognition challenge. *International Journal of Computer Vision, 115*(3), 211–252. https://doi.org/10.1007/s11263-015-0816-y
13. Wagner, P., Strodthoff, N., Bousseljot, R.-D., Kreiseler, D., Lunze, F. I., Samek, W., & Schaeffter, T. (2020). PTB-XL, a large publicly available electrocardiography dataset. *Scientific Data, 7*(1), Article 154. https://doi.org/10.1038/s41597-020-0495-6
14. Wagner, P., Strodthoff, N., Bousseljot, R., Samek, W., & Schaeffter, T. (2022). *PTB-XL, a large publicly available electrocardiography dataset (version 1.0.3)* [Data set]. PhysioNet. https://doi.org/10.13026/kfzx-aw45
15. Kesgin, H. T., Yüce, M. K., & Amasyali, M. F. (2023). *Developing and evaluating tiny to medium-sized Turkish BERT models* (arXiv:2307.14134). arXiv. https://doi.org/10.48550/arXiv.2307.14134
16. Lee, J., Yoon, W., Kim, S., Kim, D., Kim, S., So, C. H., & Kang, J. (2020). BioBERT: A pre-trained biomedical language representation model for biomedical text mining. *Bioinformatics, 36*(4), 1234–1240. https://doi.org/10.1093/bioinformatics/btz682
17. Popov, M., Amanturdieva, A., Zhaksylyk, N., Alkanov, A., Saniyazbekov, A., Aimyshev, T., Ismailov, E., Bulegenov, A., Kuzhukeyev, A., Kulanbayeva, A., Kalzhanov, A., Temenov, N., Kolesnikov, A., Sakhov, O., & Fazli, S. (2024). Dataset for automatic region-based coronary artery disease diagnostics using X-ray angiography images. *Scientific Data, 11*, Article 20. https://doi.org/10.1038/s41597-023-02871-z
18. Dosovitskiy, A., Beyer, L., Kolesnikov, A., Weissenborn, D., Zhai, X., Unterthiner, T., Dehghani, M., Minderer, M., Heigold, G., Gelly, S., Uszkoreit, J., & Houlsby, N. (2021). An image is worth 16x16 words: Transformers for image recognition at scale. In *9th International Conference on Learning Representations (ICLR 2021)*. https://openreview.net/forum?id=YicbFdNTTy
19. Moody, G. B., & Mark, R. G. (1983). A new method for detecting atrial fibrillation using R-R intervals. *Computers in Cardiology, 10*, 227–230. https://physionet.org/content/afdb/1.0.0/
20. Moody, G. B., & Mark, R. G. (1992). *MIT-BIH Atrial Fibrillation Database (version 1.0.0)* [Data set]. PhysioNet. https://doi.org/10.13026/C2MW2D

---

*Prof. Dr. Utku Kose · Süleyman Demirel University · [utkukose.com](https://www.utkukose.com) · Content CC BY 4.0, code MIT.*
