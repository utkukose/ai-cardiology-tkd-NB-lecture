# The virtual cardiology clinic

The virtual cardiology clinic is the running project of the course. Its patients are synthetic: No value in these files belongs to a real person, so the files can be shared, downloaded and used in prompts without any risk to privacy. The data are teaching material and are not for clinical use.

The patients were generated once with the code in the folder [`vclinic`](../../vclinic) of this repository (`make_cohort(500, seed=2026)` and `patient_ecg`). The files of Week 2 were generated in the same way, with `make_cohort(2000, seed=2026)` and `add_followup(seed=2026)`. The relations between the variables follow broad clinical patterns, for example older age, smoking or diabetes raise the chance of coronary artery disease, and heart failure raises the natriuretic peptide. The Python notebooks do not run this code: They download the files below.

## Files

| File | Content |
|---|---|
| `registry.csv` | The patient registry: 500 patients, one row per patient, 33 columns |
| `ecg/VC-0301.csv` to `ecg/VC-0324.csv` | The 12-lead electrocardiograms (ECGs) of the 24 patients on the list of the ECG laboratory in Week 1 |
| `registry_2000.csv` | The registry of the risk outpatient clinic in Week 2: 2,000 patients, one row per patient, 39 columns. The first 500 rows are the patients of `registry.csv`, and six echocardiographic columns follow the 33 columns of the registry |
| `followup.csv` | The follow-up of the 2,000 patients of `registry_2000.csv`: the time to the first event or to the last contact, and the event |
| `phenogroups.csv` | The phenogroup of each of the 407 patients with heart failure, kept out of the registry |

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

## License

The files are released under the Creative Commons Attribution 4.0 International license (CC BY 4.0), like the content of the course: Kose, U. (2026). *Artificial Intelligence with Python: A Hands-on Training Program for Cardiologists* [Course materials]. GitHub. https://github.com/utkukose/ai-cardiology-tkd-NB-lecture
