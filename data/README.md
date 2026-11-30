# Data of the course

This folder holds the public data files used by the Python notebooks, so that the notebooks run without registration. [DATASETS.md](../DATASETS.md) gives the source, the license and the citation of every data set ([Türkçe](../DATASETS.tr.md)).

| Folder | Content | License |
|---|---|---|
| `uci-heart-disease/` | Cleveland data of the UCI Heart Disease data set | CC BY 4.0 |
| `physionet/mitdb/` | Record 100 of the MIT-BIH Arrhythmia Database | ODC-By 1.0 |
| `physionet/ptbdb/patient001/` | Record s0010_re of the PTB Diagnostic ECG Database | ODC-By 1.0 |
| `virtual-clinic/` | The patient registry of the virtual clinic (500 synthetic patients) and the 12-lead ECGs of the 24 patients of the day list of Week 1; the registry of 2,000 patients, its follow-up and the phenogroups of heart failure of Week 2; the four inpatients of the risk score for QTc prolongation with their ECGs and the 24-hour Holter recording of patient VC-0128 of Week 5. The report archive of Week 6, with 3,600 discharge summaries and 2,311 coronary angiography reports, is in `virtual-clinic/reports/`, and the synthetic coronary angiograms of Week 7, as patches and the two angiograms of patient VC-2427, are in `virtual-clinic/angiograms/`. The chest pain unit of Week 8, with 4,000 presentations of hospital A and 1,000 of hospital B and the median beats of their ECGs, is in `virtual-clinic/chest-pain/`, and the median beats of the resting ECGs of the 2,000 patients of Week 2 are in `virtual-clinic/ecg_beats_2000.npz`. Its README is the data dictionary | CC BY 4.0 |
| `examples/` | Example caliper measurements of RR, PR, QRS and QT on five patients of the virtual clinic, in the format that Part C of the interactive lab of Week 1 exports. Stop 4 of the Python notebook of Week 1 uses them when no measurements of your own are given | CC BY 4.0 |
| `acdc/acdc_files.csv` | The file list of the ACDC data set: every file of its 150 examinations with its number in the database of the Human Heart Project. The Python notebooks of Weeks 3 and 4 download the files with this list; the images themselves are not stored here. | CC BY-NC-SA 4.0, as the data set |
| `camus/camus_files.csv` | The file list of the CAMUS data set: the ten files of each of its 500 patients (the frames at end-diastole and end-systole of both apical views with their outlines, and the two information files), with the split of CAMUS and the number of each file in the database of the Human Heart Project. The Python notebook of Week 4 downloads the files with this list; the images themselves are not stored here. | CC BY-NC-SA 4.0, as the data set |
| `downloads/` | The three data sets above as zip files, each with its citation and license, for the source *computer* of the data cells: Download a zip file, extract it and put its files next to the Python notebook | as above |

The files of the public data sets are unchanged copies of the published files. The files of the virtual clinic are synthetic: They were created once with the course package `vclinic`, which also creates the synthetic patients of the other weeks when a notebook runs.
