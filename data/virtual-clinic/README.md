# The virtual cardiology clinic

The virtual cardiology clinic is the running project of the course. Its patients are synthetic: No value in these files belongs to a real person, so the files can be shared, downloaded and used in prompts without any risk to privacy. The data are teaching material and are not for clinical use.

The patients were generated once with the code in the folder [`vclinic`](../../vclinic) of this repository (`make_cohort(500, seed=2026)` and `patient_ecg`). The relations between the variables follow broad clinical patterns, for example older age, smoking or diabetes raise the chance of coronary artery disease, and heart failure raises the natriuretic peptide. The Python notebooks do not run this code: They download the files below.

## Files

| File | Content |
|---|---|
| `registry.csv` | The patient registry: 500 patients, one row per patient, 33 columns |
| `ecg/VC-0301.csv` to `ecg/VC-0324.csv` | The 12-lead electrocardiograms (ECGs) of the 24 patients on the list of the ECG laboratory in Week 1 |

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

## License

The files are released under the Creative Commons Attribution 4.0 International license (CC BY 4.0), like the content of the course: Kose, U. (2026). *Artificial Intelligence with Python: A Hands-on Training Program for Cardiologists* [Course materials]. GitHub. https://github.com/utkukose/ai-cardiology-tkd-NB-lecture
