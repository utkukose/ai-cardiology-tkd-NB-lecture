# The virtual cardiology clinic

The virtual cardiology clinic is the running project of the course. Its patients are synthetic: No value in these files belongs to a real person, so the files can be shared, downloaded and used in prompts without any risk to privacy. The data are teaching material and are not for clinical use.

The patients were generated once with the code in the folder [`vclinic`](../../vclinic) of this repository (`make_cohort(500, seed=2026)` and `patient_ecg`). The files of Week 2 were generated in the same way, with `make_cohort(2000, seed=2026)` and `add_followup(seed=2026)`. The files of Week 5 come from the same code: The ECGs of the four inpatients from `patient_ecg`, and the Holter recording from `recording(seed=2026)` in [`vclinic/holter.py`](../../vclinic/holter.py). The report archive of Week 6 comes from `archive(seed=2026)` and `angiography_archive(seed=2026)` in [`vclinic/reports.py`](../../vclinic/reports.py). The relations between the variables follow broad clinical patterns, for example older age, smoking or diabetes raise the chance of coronary artery disease, and heart failure raises the natriuretic peptide. The Python notebooks do not run this code: They download the files below.

## Files

| File | Content |
|---|---|
| `registry.csv` | The patient registry: 500 patients, one row per patient, 33 columns |
| `ecg/VC-0301.csv` to `ecg/VC-0324.csv` | The 12-lead electrocardiograms (ECGs) of the 24 patients on the list of the ECG laboratory in Week 1 |
| `registry_2000.csv` | The registry of the risk outpatient clinic in Week 2: 2,000 patients, one row per patient, 39 columns. The first 500 rows are the patients of `registry.csv`, and six echocardiographic columns follow the 33 columns of the registry |
| `followup.csv` | The follow-up of the 2,000 patients of `registry_2000.csv`: the time to the first event or to the last contact, and the event |
| `phenogroups.csv` | The phenogroup of each of the 407 patients with heart failure, kept out of the registry |
| `ward.csv` | The four inpatients of Week 5 for whom the risk score for QTc prolongation is computed: one row per patient, 8 columns |
| `ecg/VC-0002.csv`, `ecg/VC-0009.csv`, `ecg/VC-0183.csv` and `ecg/VC-0335.csv` | The 12-lead ECGs of the four inpatients of `ward.csv` |
| `holter/VC-0128_beats.csv` | The 24-hour Holter recording of patient VC-0128 in Week 5: every beat that the recorder found, 104,314 rows |
| `holter/VC-0128_events.csv` | The true episodes of atrial fibrillation (AF) and the periods of electrode noise of the recording |
| `holter/VC-0128_strips.csv` | Four strips of lead II of the recording, 10 seconds each at 250 Hz |
| `reports/discharge_summaries.csv` | The report archive of Week 6: one discharge summary for each of 3,600 patients, from hospital A in Turkish and English and from hospital B in Turkish |
| `reports/discharge_truth.csv` | The values of the registry for the patients of the summaries: the six chronic diagnoses, STEMI, age, sex, ejection fraction, eGFR and main diagnosis |
| `reports/discharge_entities.csv` | The annotated mentions of diagnoses, drugs and procedures in the summaries, with their character positions and assertions |
| `reports/angiography_reports.csv` | One coronary angiography report for each of the 2,311 patients of the archive with an angiography |
| `reports/angiography_truth.csv` | The values of the registry for the angiographies: the largest stenosis of each territory, its category and significance, left main disease, the number of diseased vessels and the treatment |
| `reports/angiography_entities.csv` | The annotated mentions of vessels, segments and stenoses in the angiography reports |

## The registry

| Column | Meaning | Unit or values |
|---|---|---|
| `patient_id` | Patient number | VC-0001 to VC-0500 |
| `age` | Age | years |
| `sex` | Sex | F, M |
| `height_cm`, `weight_kg`, `bmi` | Height, weight and body mass index | cm, kg, kg/m² |
| `smoker`, `diabetes`, `hypertension`, `family_history` | Risk factors | 1 yes, 0 no |
| `sbp`, `dbp` | Systolic and diastolic blood pressure | mmHg |
| `ldl`, `hdl`, `triglycerides`, `total_chol` | Lipids | mg/dL |
| `creatinine` | Serum creatinine | mg/dL |
| `egfr` | Estimated glomerular filtration rate, CKD-EPI 2021 | mL/min/1.73 m² |
| `cad` | Coronary artery disease at angiography | 1 yes, 0 no |
| `af` | Atrial fibrillation | 1 yes, 0 no |
| `main_diagnosis` | Main diagnosis | none, CCS (chronic coronary syndrome), ACS (acute coronary syndrome), HFrEF, HFpEF |
| `lvef` | Left ventricular ejection fraction | % |
| `ntprobnp` | N-terminal pro-B-type natriuretic peptide | pg/mL |
| `troponin` | High-sensitivity cardiac troponin | ng/L |
| `ecg_rhythm`, `ecg_conduction` | Rhythm and conduction on the ECG | sinus, AF; normal, LBBB |
| `ecg_hr` | Heart rate on the ECG | beats per minute |
| `ecg_pr`, `ecg_qrs`, `ecg_qt` | PR interval, QRS duration and QT interval; the PR is empty in AF | ms |
| `ecg_axis` | Frontal QRS axis | degrees |
| `stemi_territory` | Territory of an ST-elevation myocardial infarction | none, anterior, inferior, lateral |
| `ecg_hrv` | Relative heart rate variability of the generator | 0.3 to 1.5 |

The ECG values of the registry are the reference measurements of the clinic: The ECG files below were generated from them.

## The ECG files

Every file holds 10 seconds of a 12-lead ECG sampled 500 times per second: 5,000 rows and the 12 columns I, II, III, aVR, aVL, aVF and V1 to V6. The values are in millivolts (mV) with three decimals. Row `k` is the sample at the time `k / 500` seconds.

## The registry of Week 2

`registry_2000.csv` holds the 33 columns of the registry and six echocardiographic columns:

| Column | Meaning | Unit |
|---|---|---|
| `lvedd_mm` | Left ventricular end-diastolic diameter | mm |
| `ivs_mm` | Thickness of the interventricular septum | mm |
| `lv_mass_index` | Left ventricular mass index | g/m² |
| `lavi` | Left atrial volume index | mL/m² |
| `e_e_prime` | E/e', the ratio of the early mitral inflow velocity to the early diastolic velocity of the mitral annulus | no unit |
| `tapse_mm` | Tricuspid annular plane systolic excursion (TAPSE) | mm |

## The follow-up

| Column | Meaning | Unit or values |
|---|---|---|
| `patient_id` | Patient number | VC-0001 to VC-2000 |
| `followup_months` | Time from the start of the follow-up to the first event or to the last contact | months |
| `event` | Whether the follow-up ended with an event | 1 event, 0 censored |
| `event_type` | Type of the first event | none, death, hf_hospitalisation |

The event is the first of death and hospitalisation for heart failure. The follow-up of a patient ends at the first event, at the end of the study or when the patient is lost to follow-up. A patient whose follow-up ends without an event is censored.

## The phenogroups

`phenogroups.csv` has two columns, `patient_id` and `phenogroup`. The phenogroup is HFrEF for the 206 patients with HFrEF, and HFpEF-metabolic (106 patients) or HFpEF-cardiorenal (95 patients) for the patients with HFpEF. The file is kept apart from the registry, so that the clustering of Week 2 does not see it. The weekly project of Week 2 compares the clusters with it.

## The inpatients of Week 5

| Column | Meaning | Unit or values |
|---|---|---|
| `patient_id` | Patient number, as in the registry | VC-0335, VC-0009, VC-0183, VC-0002 |
| `age` | Age, as in the registry | years |
| `sex` | Sex, as in the registry | M, F |
| `main_diagnosis` | Main diagnosis, as in the registry | ACS, HFrEF, CCS, none |
| `loop_diuretic` | Treatment with a loop diuretic | 1 yes, 0 no |
| `potassium` | Serum potassium | mmol/L |
| `qt_drugs` | Number of drugs that prolong the QT interval | count |
| `sepsis` | Sepsis | 1 yes, 0 no |

The ECG files of the four patients have the format of the other ECG files.

## The Holter recording of Week 5

The recording of patient VC-0128 starts at 08:00 and lasts 24 hours. Its times are given in seconds from the start of the recording.

| File and column | Meaning | Unit or values |
|---|---|---|
| `VC-0128_beats.csv`: `time_s` | Time of a beat that the recorder found | s |
| `VC-0128_beats.csv`: `rr_s` | Time since the previous beat found; empty for the first beat | s |
| `VC-0128_beats.csv`: `af` | Whether the beat lies in a true episode of AF | 1 yes, 0 no |
| `VC-0128_events.csv`: `event` | Kind of the event | af, noise |
| `VC-0128_events.csv`: `start_s`, `end_s` | Start and end of the event | s |
| `VC-0128_events.csv`: `start_clock`, `end_clock` | Start and end of the event as clock times | hh:mm |
| `VC-0128_strips.csv`: `time_s` | Time from the start of the strip | s |
| `VC-0128_strips.csv`: `sinus_0830`, `af_1325`, `pac_1801`, `noise_0705` | Lead II at 08:30 (sinus rhythm), 13:25 (AF), 18:01 (premature atrial beats) and 07:05 (electrode noise) | mV |

## The report archive of Week 6

The archive has four sets. Hospital A wrote 3,000 discharge summaries in full sentences, in Turkish and, for the same patients, in English: 1,800 for training, 600 for validation and 600 for the test. Hospital B wrote the other 600 in Turkish in a short style with (+) and (-); they form the external test set and are never used for training. The coronary angiography reports belong to the same patients and keep their sets.

| File and column | Meaning | Unit or values |
|---|---|---|
| `discharge_summaries.csv`, `angiography_reports.csv`: `patient_id` | Patient number | VC-0001 to VC-3600 |
| `split` | Set of the patient | training, validation, test, external |
| `hospital` | Hospital that wrote the report | A, B |
| `text_tr`, `text_en` | The report in Turkish and in English; `text_en` is empty for hospital B | text |
| `discharge_truth.csv`: `HF`, `AF`, `CAD`, `HT`, `DM`, `CKD` | Heart failure, atrial fibrillation, coronary artery disease, hypertension, diabetes mellitus and chronic kidney disease in the registry | 1 yes, 0 no |
| `STEMI`, `stemi_territory` | ST-elevation myocardial infarction and its territory | 1 or 0; none, anterior, inferior, lateral |
| `age`, `sex`, `lvef`, `egfr`, `main_diagnosis` | Values of the registry, as in `registry.csv` | years; M, F; percent; mL/min/1.73 m²; diagnosis |
| `angiography_truth.csv`: `max_LM`, `max_LAD`, `max_LCX`, `max_RCA` | Largest stenosis of the territory | percent |
| `cat_LM` ... `cat_RCA` | Category of the largest stenosis | 0 below 50, 1 for 50-69, 2 for 70-89, 3 for 90-99, 4 for an occlusion |
| `sig_LM` ... `sig_RCA` | Significant stenosis: 50 percent or more in LM, 70 percent or more elsewhere | 1 yes, 0 no |
| `left_main`, `n_vessels`, `treatment` | Left main disease; number of diseased vessels (LAD, LCX and RCA with 70 percent or more); treatment | 1 or 0; 0 to 3; PCI, CABG, medical |
| `*_entities.csv`: `patient_id`, `language` | Patient number and language of the text | tr, en |
| `start`, `end` | Position of the first character and the position after the last character of the mention in the text | characters |
| `label`, `code` | Type of the mention and its code | DIAG, DRUG, PROC, VESSEL, SEGMENT, STENOSIS; for a stenosis its value in percent |
| `assertion`, `text` | Assertion of a diagnosis and the text of the mention | present, negated, possible, family; text |

## How the values were generated

The course set the rules below, so that a model can be compared with the known truth. The exact code is in [`vclinic/cohort.py`](../../vclinic/cohort.py) and [`vclinic/followup.py`](../../vclinic/followup.py).

**Coronary artery disease.** The column `cad` was drawn from a logistic model with the coefficients `TRUE_EFFECTS` of the course. The probability of CAD is 1 / (1 + e^(−z)), where

```text
z = -1.15 + 0.55 × (age - 60)/10 + 0.90 × male + 0.60 × smoker + 0.50 × diabetes + 0.40 × hypertension
          + 0.45 × (LDL - 130)/40 - 0.35 × (HDL - 50)/15 + 0.40 × family history
```

| Term | Coefficient | Odds ratio |
|---|---|---|
| intercept | −1.15 | |
| `age_per_10y`, (age − 60) / 10 | 0.55 | 1.73 |
| `male` | 0.90 | 2.46 |
| `smoker` | 0.60 | 1.82 |
| `diabetes` | 0.50 | 1.65 |
| `hypertension` | 0.40 | 1.49 |
| `ldl_per_40`, (LDL − 130) / 40 | 0.45 | 1.57 |
| `hdl_per_15`, (HDL − 50) / 15 | −0.35 | 0.70 |
| `family_history` | 0.40 | 1.49 |

**The phenogroups.** Every patient with HFpEF received two scores, each with its own standard normal random number u:

```text
metabolic score   = (BMI - 30)/4 + 1.2 × diabetes - (age - 68)/9 + 0.6 × u
cardiorenal score = (age - 72)/7 + 1.0 × AF + (60 - eGFR)/15 + 0.4 × female + 0.6 × u
```

A patient with HFpEF belongs to HFpEF-metabolic when the metabolic score is at least as large as the cardiorenal score, and to HFpEF-cardiorenal otherwise. The phenogroup then shapes the echocardiographic values and the risk of an event: The cardiorenal phenogroup, for example, has larger atria, a higher E/e' and a lower TAPSE.

**The follow-up.** The monthly hazard of the first event is

```text
hazard = base hazard × 1.35^((age - 70)/10) × 1.35 (if eGFR < 60) × 1.15 (if AF) × 1.15^(ln NT-proBNP - ln 400)
```

The exponent of the last factor is limited to the range from −3 to 4. The base hazard is 0.0009 per month for the patients without heart failure, 0.0075 for HFrEF, 0.0038 for HFpEF-metabolic and 0.0070 for HFpEF-cardiorenal. The time to the event follows an exponential distribution with this hazard. The study ends for each patient at a time drawn evenly between 36 and 60 months, and the time to a loss to follow-up follows an exponential distribution with a mean of 240 months. Of the events, 45 percent are deaths in the patients with heart failure and 70 percent in the other patients.

**The inpatients of Week 5.** The age, the sex and the main diagnosis of the four patients are those of the registry. The course set the loop diuretic, the potassium, the number of QT-prolonging drugs and sepsis, so that the four patients cover different levels of the risk score. The ECGs come from `patient_ecg`, like the ECGs of Week 1.

**The Holter recording of Week 5.** In sinus rhythm the heart rate follows the time of day, from about 55 beats per minute at 04:00 to about 73 at 16:00, and the hour of walking from 09:30 to 10:30 adds 30 beats per minute. Premature atrial beats come at a rate of 6 per hour, and of 150 per hour between 18:00 and 19:00; each is followed by a pause. Three episodes of AF were set: 165 minutes from 13:20 with a mean heart rate of 118 per minute, 12 minutes from 21:40 with 126 per minute and 45 minutes from 02:10 with 104 per minute. In AF the RR intervals were drawn from a gamma distribution with the coefficients of variation 0.15, 0.24 and 0.20. In the two periods of electrode noise, from 23:30 to 23:36 and from 07:00 to 07:24, the recorder misses 10 percent of the beats and adds a false beat before 8 percent of them. The episodes of AF cover 15.4 percent of the recording.

**The report archive of Week 6.** Every patient of `make_cohort(3600, seed=2026)` received a discharge summary written from the values of the registry: the complaint, the history, the examination, the ECG, the echocardiogram, the laboratory values, the course in hospital and the drugs at discharge. The summaries carry no list of diagnoses: The six chronic diagnoses appear in the narrative as terms, abbreviations, misspellings, negations, family history, drugs and laboratory values, and some appear only as drugs or laboratory values. The two languages of hospital A share every random choice, so that the two texts say the same. Every patient with coronary artery disease and a quarter of the other patients received a coronary angiography; its report names the arteries one by one and gives the degrees of stenosis as numbers, ranges or words. Every mention was annotated with its character positions while the text was written. The truth of the diagnoses and of the stenoses comes from the registry, not from the text.

## License

The files are released under the Creative Commons Attribution 4.0 International license (CC BY 4.0), like the content of the course: Kose, U. (2026). *Artificial Intelligence with Python: A Hands-on Training Program for Cardiologists* [Course materials]. GitHub. https://github.com/utkukose/ai-cardiology-tkd-NB-lecture
