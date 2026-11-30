# The virtual cardiology clinic

The virtual cardiology clinic is the running project of the course. Its patients are synthetic: No value in these files belongs to a real person, so the files can be shared, downloaded and used in prompts without any risk to privacy. The data are teaching material and are not for clinical use.

The patients were generated once with the code in the folder [`vclinic`](../../vclinic) of this repository (`make_cohort(500, seed=2026)` and `patient_ecg`). The files of Week 2 were generated in the same way, with `make_cohort(2000, seed=2026)` and `add_followup(seed=2026)`. The files of Week 5 come from the same code: The ECGs of the four inpatients from `patient_ecg`, and the Holter recording from `recording(seed=2026)` in [`vclinic/holter.py`](../../vclinic/holter.py). The report archive of Week 6 comes from `archive(seed=2026)` and `angiography_archive(seed=2026)` in [`vclinic/reports.py`](../../vclinic/reports.py), and the synthetic angiograms of Week 7 from `patient_frames` and `patches` in [`vclinic/angiogram.py`](../../vclinic/angiogram.py). The presentations of the chest pain unit of Week 8 come from `presentations("A")` and `presentations("B")` in [`vclinic/triage.py`](../../vclinic/triage.py), and the median beats of Week 8 from the ECGs of `ecg` in the same file and of `patient_ecg`. The telemetry ward of Week 10 comes from `ward` and `strip` in [`vclinic/holter.py`](../../vclinic/holter.py). The relations between the variables follow broad clinical patterns, for example older age, smoking or diabetes raise the chance of coronary artery disease, and heart failure raises the natriuretic peptide. The Python notebooks do not run this code: They download the files below.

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
| `angiograms/lesions.csv` | The catheterisation laboratory of Week 7: every lesion in the registry of the patients with an angiography, 5,253 lesions of 2,064 patients, with the set of Week 6 and the view in which the lesion is drawn |
| `angiograms/patches_training.npz`, `angiograms/patches_validation.npz` and `angiograms/patches_test.npz` | Patches of 64 × 64 pixels cut from the synthetic angiograms of 300 training, 100 validation and 100 test patients: 5,106, 1,652 and 1,700 patches |
| `angiograms/VC-2427_left.png` and `angiograms/VC-2427_right.png` | The two synthetic angiograms of patient VC-2427, the case of Week 7: the left and the right coronary artery, 512 × 512 pixels, grey |
| `angiograms/VC-2427_stenoses.csv` | The three stenoses drawn in the two angiograms of patient VC-2427, with their centres and boxes in pixels |
| `ecg_beats_2000.npz` | The 12-lead median beats of the resting ECGs of the 2,000 patients of `registry_2000.csv`, used in Week 8 |
| `chest-pain/presentations_A.csv` | The chest pain unit of Week 8: the 4,000 presentations with chest pain of hospital A, one row per presentation, 49 columns, in the sets training (2,400), validation (800) and test (800) |
| `chest-pain/presentations_B.csv` | The 1,000 presentations of hospital B, the external test set of Week 8, with the same columns |
| `chest-pain/ecg_beats_A.npz` and `chest-pain/ecg_beats_B.npz` | The 12-lead median beats of the ECGs at arrival of the presentations of hospitals A and B |
| `telemetry/ward.csv` | The telemetry ward of Week 10: the four patients, one row per patient, 10 columns |
| `telemetry/events.csv` | The true episodes of AF and the periods of electrode noise of the four recordings of the ward |
| `telemetry/VC-0347_beats.csv`, `telemetry/VC-0519_beats.csv` and `telemetry/VC-0733_beats.csv` | The 24-hour recordings of VC-0347, VC-0519 and VC-0733: every beat that the recorder found. The beats of VC-0128 are those of `holter/VC-0128_beats.csv` |
| `telemetry/VC-0128_ecg_1300.csv` | One hour of lead II of VC-0128, from 13:00 to 14:00, at 250 samples per second: 900,000 values |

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

## The synthetic angiograms of Week 7

Every patient with an angiography in the report archive of Week 6 has two synthetic X-ray angiograms of 512 × 512 pixels: a view of the left coronary artery, with the left main, the LAD, the circumflex artery and their branches, and a view of the right coronary artery with its posterior descending branch. The lesions drawn are the lesions of the registry, the same lesions that the angiography reports of Week 6 describe. The patches are the training material of Week 7. A positive patch is centred within 6 pixels, in each direction, of a significant stenosis, two for every significant stenosis. The negative patches lie on a vessel at least 48 pixels away from every stenosis: six for every significant stenosis of a view, and six for a view without one.

| File and column | Meaning | Unit or values |
|---|---|---|
| `lesions.csv`: `patient_id`, `split` | Patient number and set of Week 6 | VC-0001 to VC-3600; training, validation, test, external |
| `view`, `vessel` | View of the angiogram in which the lesion is drawn, and the vessel of the lesion | left, right; LM, LAD, LCX, RCA, D1, D2, OM1, OM2, PDA |
| `territory`, `segment` | Territory of the vessel and segment of the lesion | LM, LAD, LCX, RCA; ostial, proximal, body, mid, distal |
| `stenosis`, `kind`, `significant` | Degree of the stenosis, kind of the lesion and significant stenosis: 50 percent or more in LM, 70 percent or more elsewhere | percent; de novo, in-stent; 1 yes, 0 no |
| `patches_*.npz`: `X` | The patches | 64 × 64 pixels, grey values from 0 to 255 |
| `y` | A significant stenosis near the centre of the patch | 1 yes, 0 no |
| `patient_id`, `view` | Patient and view of the angiogram from which the patch was cut | VC-0001 to VC-3600; left, right |
| `vessel`, `stenosis` | Vessel and degree of the stenosis of a positive patch | empty and 0 for a negative patch |
| `VC-2427_stenoses.csv`: `view`, `vessel`, `territory`, `segment`, `stenosis`, `significant` | The stenosis, as in `lesions.csv` | as in `lesions.csv` |
| `x`, `y` | Centre of the stenosis in the angiogram | pixels |
| `box_x`, `box_y`, `box_w`, `box_h` | Box around the stenosis: left edge, top edge, width and height | pixels |

## The chest pain unit of Week 8

Every presentation is a patient who comes with chest pain. The table holds what the triage team knows at arrival (the patient, the triage note, the ECG, troponin and, for some patients, a bedside echocardiogram), the HEART score and what happened in the next 30 days. Hospital A is the chest pain unit of the course. Hospital B is another hospital: Its patients are older and sicker, it measures troponin I with another assay, its triage notes are short, and it sends more patients with angina to an urgent revascularisation.

| File and column | Meaning | Unit or values |
|---|---|---|
| `presentations_A.csv`, `presentations_B.csv`: `patient_id`, `hospital`, `set` | Number of the presentation, hospital and set | CP-0001 to CP-4000 at A, CPB-0001 to CPB-1000 at B; A, B; training, validation and test at A, external at B |
| `age`, `sex` | Age and sex | years; M, F |
| `egfr` | Estimated glomerular filtration rate (CKD-EPI 2021) | mL/min/1.73 m² |
| `smoker`, `diabetes`, `hypertension`, `hyperlipidaemia`, `obesity`, `family_history`, `known_cad` | Risk factors: current smoking, diabetes, hypertension, hyperlipidaemia, obesity, a family history of coronary artery disease and known coronary artery disease | 1 yes, 0 no |
| `diagnosis` | True diagnosis of the presentation | non-cardiac, stable angina, unstable angina, NSTEMI, STEMI |
| `hx_pressure`, `hx_radiation`, `hx_exertion`, `hx_sweating`, `hx_nausea` | Typical features of the pain: pressing, radiating to the arm or the jaw, started or worse on exertion, with sweating, with nausea | 1 yes, 0 no |
| `hx_sharp`, `hx_pleuritic`, `hx_positional`, `hx_palpation` | Atypical features of the pain: sharp, worse on breathing, changing with position, reproduced by pressing on the chest wall | 1 yes, 0 no |
| `hours` | Time from the start of the pain to the arrival | hours, 1 to 24 |
| `note_en`, `note_tr` | Triage note in English and in Turkish, with the same mentions of the features of the pain | text |
| `heart_rate`, `sbp` | Heart rate and systolic blood pressure at arrival | beats per minute; mmHg |
| `ecg_rhythm`, `ecg_conduction` | Rhythm and conduction of the ECG at arrival | sinus, AF; normal, LBBB |
| `ecg_qrs`, `ecg_qt`, `ecg_axis` | QRS duration, QT interval and QRS axis | ms; ms; degrees |
| `ecg_reading` | Reading of the ECG | normal, ST elevation, ST depression, T-wave inversion, LVH with repolarisation changes, LBBB |
| `troponin_assay`, `troponin_url` | High-sensitivity troponin assay and its upper reference limit (99th percentile) | hs-cTnT and 14 ng/L at A; hs-cTnI and 26 ng/L at B |
| `troponin_0h`, `troponin_1h` | Troponin at arrival and after one hour | ng/L; the second value is empty when it was not measured |
| `echo_done`, `lvef`, `rwma` | Bedside echocardiogram done, its ejection fraction and a regional wall motion abnormality | 1 yes, 0 no; percent; 1 yes, 0 no; both empty without an echocardiogram |
| `heart_h`, `heart_e`, `heart_a`, `heart_r`, `heart_t`, `heart` | The five items of the HEART score (history, ECG, age, risk factors, troponin) and their sum | 0 to 2 each; 0 to 10 |
| `mace30`, `mace_type` | Major adverse cardiac event within 30 days and its kind: an index myocardial infarction counts first, then an urgent revascularisation, then death | 1 yes, 0 no; none, myocardial infarction, revascularisation, death |
| `ecg_beats_A.npz`, `ecg_beats_B.npz` and `../ecg_beats_2000.npz`: `beats` | 12-lead median beats, one for each presentation or patient: 12 leads × 100 samples at 100 Hz, from 0.3 seconds before to 0.7 seconds after the R peak | microvolts, int16 |
| `patient_id` | Presentation or patient of each median beat, in the order of the table | CP-, CPB- or VC- numbers |
| `leads`, `fs`, `t0` | Names of the leads, sampling rate and time of the first sample relative to the R peak | I, II, III, aVR, aVL, aVF, V1 to V6; 100 Hz; −0.3 s |

## The telemetry ward of Week 10

The four recordings start at 08:00 and last 24 hours. Their times are given in seconds from the start of the recording, and the beat files have the columns of `holter/VC-0128_beats.csv`.

| File and column | Meaning | Unit or values |
|---|---|---|
| `ward.csv`: `patient_id`, `age`, `sex` | Patient, age and sex, as in `registry_2000.csv` | VC- numbers; years; M, F |
| `start_clock`, `hours` | Clock time of the start and length of the recording | hh:mm; hours |
| `beats`, `beats_file` | Number of beats that the recorder found, and the file that holds them | count; path from `data/virtual-clinic` |
| `true_af_burden_percent` | Share of the recording spent in true AF | percent |
| `description_en`, `description_tr` | Rhythm of the recording in English and in Turkish | text |
| `events.csv`: `patient_id`, `event` | Patient and kind of the event | VC- numbers; af, noise |
| `start_s`, `end_s` | Start and end of the event | s |
| `start_clock`, `end_clock` | Start and end of the event as clock times | hh:mm |
| `VC-0347_beats.csv`, `VC-0519_beats.csv`, `VC-0733_beats.csv`: `time_s`, `rr_s`, `af` | Time of a beat that the recorder found, time since the previous beat found (empty for the first beat), and whether the beat lies in a true episode of AF | s; s; 1 yes, 0 no |
| `VC-0128_ecg_1300.csv`: `mV` | Lead II from 13:00 to 14:00, 250 samples per second | mV |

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

**The synthetic angiograms of Week 7.** The vessels of each view follow fixed centrelines that are rotated, scaled, shifted and gently bent for every patient. A vessel is a tube whose darkness follows the length of the chord of the X-ray through it, on a background of soft structures with noise and blur; the image is a model, not a simulation of an X-ray system. A stenosis narrows the diameter of the vessel by its percentage over a few millimetres, and an occlusion stops the contrast, so that the distal vessel fills only faintly through collaterals. Each angiogram keeps its truth: the centre, the box, the vessel, the segment and the degree of every stenosis, and the mask of the vessels, from which the negative patches are taken.

**The chest pain unit of Week 8.** The risk factors depend on age and sex, and the true diagnosis comes from a logistic model of age, sex, the risk factors and known coronary artery disease; at A about one presentation in five has an acute coronary syndrome, split into unstable angina (25 percent), NSTEMI (50 percent) and STEMI (25 percent). Each feature of the pain is present with a probability that depends on the diagnosis, for example a pressing pain in 32 percent of the non-cardiac presentations and in 66 percent of STEMI. The triage note mentions a present feature with a probability of 0.88 and an absent one, as absent, with a probability of 0.35. The ECG follows the diagnosis: ST elevation in every STEMI, ST depression in 38 percent of NSTEMI and 22 percent of unstable angina, and T-wave inversion, LBBB or LVH in some of the other presentations. Troponin is the sum of a baseline value, which rises with age, with an eGFR below 60 and with known coronary artery disease, and, in a myocardial infarction, a rise of (1 − e^(−t/6)) times the size of the infarction, where t is the time since the start of the pain in hours; 8 percent of the presentations without an infarction, and 14 percent above the age of 70, have an acute myocardial injury of another cause. The values of hospital B are scaled by the ratio of the upper reference limits of the two assays and by 1.15. The second value is missing in 80 percent of STEMI and in 30 percent of the other presentations, and the echocardiogram is done more often when the ECG or troponin is abnormal, in known coronary artery disease and in older patients. The items of the HEART score are computed as follows: History 2 for three or more typical features without an atypical one and 0 for at most one typical feature with at least one atypical feature; ECG 2 for a significant ST deviation and 1 for LBBB, LVH or T-wave inversion; Age 2 from 65 years and 1 from 45 years; Risk factors 2 for known coronary artery disease or three or more risk factors and 1 for one or two; Troponin 2 above three times the upper reference limit and 1 above the limit. A MACE within 30 days is an index myocardial infarction (NSTEMI or STEMI), an urgent revascularisation, with a probability of 0.92 in STEMI, 0.65 in NSTEMI, 0.45 in unstable angina, 0.14 in stable angina and 0.005, or 0.02 with known coronary artery disease, in the other presentations at A (0.65 and 0.30 for the two kinds of angina at B), or death, from a logistic model of age, myocardial infarction, an eGFR below 45 and known coronary artery disease.

**The median beats of Week 8.** A median beat is the median, sample by sample, of the beats of a 10-second ECG at 500 Hz, from 0.3 seconds before to 0.7 seconds after each R peak, averaged over blocks of 5 samples to 100 Hz. The ECGs of the chest pain unit come from `ecg` in [`vclinic/triage.py`](../../vclinic/triage.py), and the resting ECGs of the registry from `patient_ecg`, as the ECG files of Week 1.

**The telemetry ward of Week 10.** The four recordings come from `ward` in [`vclinic/holter.py`](../../vclinic/holter.py), with the rules of the Holter recording of Week 5 and the settings of each patient. VC-0128 is the recording of Week 5. VC-0347 has no AF; its premature atrial beats come at a rate of 120 per hour, and of 1,800 per hour from 14:00 to 22:00. VC-0519 is in AF over the whole day, with a mean heart rate of 84 per minute and a coefficient of variation of the RR intervals of 0.17. VC-0733 has no AF; in four periods of electrode noise, from 09:00 to 09:30, from 13:00 to 13:42, from 17:00 to 17:18 and from 22:00 to 22:36, the recorder misses 30 percent of the beats and adds a false beat before 30 percent of them. The ECG of VC-0128 from 13:00 to 14:00 comes from `strip` in the same file, as the strips of Week 5.

## License

The files are released under the Creative Commons Attribution 4.0 International license (CC BY 4.0), like the content of the course: Kose, U. (2026). *Artificial Intelligence with Python: A Hands-on Training Program for Cardiologists* [Course materials]. GitHub. https://github.com/utkukose/ai-cardiology-tkd-NB-lecture
