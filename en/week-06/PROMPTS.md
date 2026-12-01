# Prompts of Week 6

**Artificial Intelligence with Python: A Hands-on Training Program for Cardiologists**<br>
Turkish Society of Cardiology · First version: November 2026

[Week 6](README.md) · [Türkçe](../../tr/hafta-06/PROMPTLAR.md)

This file holds every prompt of the Python notebook of Week 6: the prompts of the parts *Prompt and application* of the applications, the prompt of the weekly project and the fix prompt. Each prompt asks an AI tool for a whole application, from the download of the data to the result. On GitHub, every prompt has a copy button in its upper right corner.

The prompts contain no patient data, and no patient data may be added to them. Real patient data are processed only on the computer of the institution; they never go into a prompt, into Google Colab or into an AI tool.

1. [Working with a prompt](#working-with-a-prompt)
2. [Stop 1: From words to language models](#stop-1-from-words-to-language-models)
   - [Application 1.1: The words of the discharge summaries and a rule for six diagnoses](#application-11-the-words-of-the-discharge-summaries-and-a-rule-for-six-diagnoses)
   - [Application 1.2: TF-IDF, logistic regression and word vectors](#application-12-tf-idf-logistic-regression-and-word-vectors)
   - [Application 1.3: BERT and BioBERT from the Hugging Face Hub](#application-13-bert-and-biobert-from-the-hugging-face-hub)
3. [Stop 2: A Turkish language model, NER and the extraction of diagnoses](#stop-2-a-turkish-language-model-ner-and-the-extraction-of-diagnoses)
   - [Application 2.1: A Turkish language model: Tokens and the masked language model](#application-21-a-turkish-language-model-tokens-and-the-masked-language-model)
   - [Application 2.2: Fine-tuning for entities: Diagnosis, drug and procedure](#application-22-fine-tuning-for-entities-diagnosis-drug-and-procedure)
   - [Application 2.3: Mini project: STEMI, AF and heart failure with an NER pipeline](#application-23-mini-project-stemi-af-and-heart-failure-with-an-ner-pipeline)
4. [Stop 3: Summarising reports and screening for trials](#stop-3-summarising-reports-and-screening-for-trials)
   - [Application 3.1: Summarising angiography reports: Vessel, stenosis and conclusion](#application-31-summarising-angiography-reports-vessel-stenosis-and-conclusion)
   - [Application 3.2: Screening the archive for a course trial](#application-32-screening-the-archive-for-a-course-trial)
5. [Weekly project: Stenosis and vessel in angiography reports](#weekly-project-stenosis-and-vessel-in-angiography-reports)
6. [Fix prompt](#fix-prompt)

## Working with a prompt

| Step | What to do |
|---|---|
| 1. Copy | Copy the prompt and send it to an AI tool: Gemini in Google Colab, or ChatGPT, Claude, Copilot or Gemini in another tab of the browser. |
| 2. Paste and run | Paste the code of the AI tool into the empty cell below the prompt in the Python notebook and run it. The code downloads its data itself. |
| 3. Check | Run the check cell. It prints whether the result is right. |
| 4. Fix | If the code stops with an error or the check cell prints *not yet*, send the fix prompt. If the result is still not right, open and run the *Ready code* cell. |
| 5. Explain and record | Ask the AI tool to explain the code in plain words, and write the tool, the prompt and what was checked in your AI usage log. |

## Stop 1: From words to language models

### Application 1.1: The words of the discharge summaries and a rule for six diagnoses

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-06/NB06_clinical_text_mining.ipynb#scrollTo=stop-1-1-prompt) · [Topic 1 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-06/lecture.html#topic-1)

#### Prompt 1.1: A rule for six diagnoses: Assertion, drugs and laboratory values

```text
Write an application in Python that runs in a single code cell.
1. Download the two files of the report archive of the virtual clinic, discharge_summaries.csv and
discharge_truth.csv, from
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/reports/;
do not download them again if they are there. Join the two tables on the column patient_id. The
summaries are in the column text_tr; the columns HF, AF, CAD, HT, DM and CKD give the six diagnoses
of the registry as 1 or 0, and the column split gives the set (training, validation, test,
external).
2. Write a function that lower-cases a text by the rules of Turkish: first replace I with ı and İ
with i, then call lower().
3. Search the words of the six diagnoses as whole words: for HF "kalp yetersizliği", "kalp
yetmezliği", "konjestif kalp yetmezliği", "ky", "kky"; for AF "atriyal fibrilasyon", "af", "afib";
for CAD "koroner arter hastalığı", "kah", "iskemik kalp hastalığı", "miyokard enfarktüsü", "akut
koroner sendrom"; for HT "hipertansiyon", "ht"; for DM "diyabet", "diyabetes mellitus", "dm"; for
CKD "kronik böbrek hastalığı", "kronik böbrek yetmezliği", "kbh", "kby".
4. Decide the assertion of every mention. The scope after a mention ends at the first full stop, the
first semicolon or the next mention of another diagnosis; the mention is negated if the scope
contains "yok", "izlenmedi", "saptanmadı", "tanımlamıyor", "dışlandı" or "(-)", and possible if it
contains "şüphe", "olası" or "ön tanı". The mention is family history if "babası", "annesi",
"kardeşi", "babada", "annede" or "soygeçmiş" stands before it in its sentence. A diagnosis is
present if at least one of its mentions is in none of these three states.
5. Use further evidence: furosemid or sakubitril show HF; apiksaban, rivaroksaban, edoksaban or
dabigatran AF; klopidogrel, tikagrelor, pkg, kabg or stent CAD; amlodipin or hidroklorotiyazid HT;
metformin, gliklazid, insülin or sitagliptin DM. Count CKD as present if the first number after the
word "egfr" is below 60, and DM if the first number after "hba1c" (it may have a decimal comma) is
6.5 or more.
6. Apply the rule to the sets test and external. For each set, print a table with the sensitivity,
the positive predictive value and the F1 of each diagnosis; keep the mean of the six F1 values as
macro_f1_a (test, hospital A) and macro_f1_b (external, hospital B).
```

**Expected result.** The macro F1 of the six diagnoses is at least 0.95 on the test set of hospital A (macro_f1_a) and in hospital B (macro_f1_b); the rule of the course reaches 0.980 and 0.985.

### Application 1.2: TF-IDF, logistic regression and word vectors

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-06/NB06_clinical_text_mining.ipynb#scrollTo=stop-1-2-prompt) · [Topic 2 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-06/lecture.html#topic-2)

#### Prompt 1.2: A model that learns from the summaries: TF-IDF and logistic regression

```text
Write an application in Python that runs in a single code cell.
1. Download discharge_summaries.csv and discharge_truth.csv of the report archive of the virtual
clinic from
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/reports/
(do not download them again if they are there) and join them on the column patient_id. The summaries
are in the column text_tr; the columns HF, AF, CAD, HT, DM and CKD give the six diagnoses as 1 or 0,
and the column split gives the set (training, validation, test, external).
2. Fit scikit-learn's TfidfVectorizer on the training summaries with a Turkish lower-case function
(first I → ı and İ → i, then lower()), token_pattern=r"(?u)\b\w+\b", ngram_range=(1, 2), min_df=2
and sublinear_tf=True; only transform the other sets.
3. Train one LogisticRegression(C=10, max_iter=2000) per diagnosis. Choose its threshold among the
values from 0.05 to 0.95 in steps of 0.05 as the value with the highest F1 on the validation set.
4. With the chosen thresholds, print the F1 of each diagnosis on the sets test (hospital A) and
external (hospital B); keep the means of the six F1 values as macro_f1_a and macro_f1_b. Keep the
number of terms as n_terms.
5. Show the eight terms with the largest weights of the models of AF, HT and CKD in horizontal bar
charts.
```

**Expected result.** The vectorizer keeps between 3,500 and 4,200 terms (n_terms; 3,887 in the code of the course). The macro F1 is at least 0.95 in hospital A and at least 0.1 lower in hospital B (0.990 and 0.708 in the code of the course).

### Application 1.3: BERT and BioBERT from the Hugging Face Hub

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-06/NB06_clinical_text_mining.ipynb#scrollTo=stop-1-3-prompt) · [Topic 3 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-06/lecture.html#topic-3)

#### Prompt 1.3: The configurations and tokens of two language models

```text
Write an application in Python that runs in a single code cell.
1. Download the summaries of the virtual clinic from
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/reports/discharge_summaries.csv
(do not download the file again if it is there) and read them with keep_default_na=False. The
Turkish summaries are in text_tr, the English versions of hospital A in text_en and the sets in the
column split.
2. Load the configuration (AutoConfig), the tokenizer (AutoTokenizer) and the model (AutoModel) of
two models from the Hugging Face Hub with the package transformers:
"dmis-lab/biobert-base-cased-v1.2" (with do_lower_case=False for its tokenizer) and
"ytu-ce-cosmos/turkish-tiny-bert-uncased".
3. Print a table with the number of layers, the length of the vectors, the number of attention
heads, the width of the feed-forward layer, the size of the vocabulary and the number of parameters
of the two models. Keep the numbers of parameters as n_params_bio and n_params_tr.
4. In the first 200 summaries whose split is test, compute the mean number of tokens per word; count
the words as the runs of letters and digits of the text in Turkish lower case (first I → ı and İ →
i, then lower()). Use the English and the Turkish texts as written for BioBERT, and the Turkish
texts in Turkish lower case for the Turkish model. Keep the results as pieces_bio_en, pieces_bio_tr
and pieces_tr_tr.
5. Print the sentence "Kalp yetmezliğinin nedeni koroner arter hastalığıdır." cut by the tokenizers
of the two models.
```

**Expected result.** BioBERT has 108,310,272 parameters and the Turkish model 4,575,104 (n_params_bio, n_params_tr). BioBERT cuts a Turkish word into more pieces than the Turkish model (pieces_bio_tr and pieces_tr_tr; about 3.4 and 2.1).

## Stop 2: A Turkish language model, NER and the extraction of diagnoses

### Application 2.1: A Turkish language model: Tokens and the masked language model

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-06/NB06_clinical_text_mining.ipynb#scrollTo=stop-2-1-prompt) · [Topic 4 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-06/lecture.html#topic-4)

#### Prompt 2.1: The tokens of the Turkish model and its masked language model

```text
Write an application in Python that runs in a single code cell.
1. Download the summaries of the virtual clinic from
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/reports/discharge_summaries.csv
(do not download the file again if it is there) and read them with keep_default_na=False. The
Turkish summaries are in text_tr and the sets in the column split; training and test belong to
hospital A, external to hospital B.
2. Load the tokenizer of the model "ytu-ce-cosmos/turkish-tiny-bert-uncased" from the Hugging Face
Hub.
3. Tokenize the summaries of the sets training and external in three forms: as written, with
Python's lower() method and in Turkish lower case (first I → ı and İ → i, then lower()). For each
form and set, print a table with the mean number of tokens per summary and the percentage of unknown
tokens ([UNK]), leaving out [CLS] and [SEP]. Keep the percentages of the form as written as
unk_raw_a and unk_raw_b, and those in Turkish lower case as unk_tr_a and unk_tr_b.
4. Load the same model with transformers' pipeline("fill-mask", model=...) and print the five most
likely tokens with their probabilities for the sentences "hastanın kan [MASK] yüksekti.", "hasta
[MASK] ağrısı yakınmasıyla başvurdu." and "taburcu tedavisi: [MASK] 40 mg.".
```

**Expected result.** With the Turkish lower case, no unknown token is left in either hospital (unk_tr_a and unk_tr_b are zero). With the text as written, the share of unknown tokens is at least 5 percent in hospital A and higher in hospital B (unk_raw_a and unk_raw_b; about 12.6 and 19.5 percent).

### Application 2.2: Fine-tuning for entities: Diagnosis, drug and procedure

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-06/NB06_clinical_text_mining.ipynb#scrollTo=stop-2-2-prompt) · [Topic 5 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-06/lecture.html#topic-5)

#### Prompt 2.2: Fine-tuning the model for entities

```text
Write an application in Python that runs in a single code cell.
1. Download discharge_summaries.csv and discharge_entities.csv from
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/reports/
(do not download them again if they are there). The summaries are in text_tr and the sets in split
(training and test belong to hospital A, external to hospital B). The file of the entities holds
patient_id, language, start, end and label (DIAG, DRUG or PROC) for each entity; use the rows whose
language is tr. start is the position of the first character, end the position after the last
character.
2. Load the tokenizer of the model "ytu-ce-cosmos/turkish-tiny-bert-uncased" from the Hugging Face
Hub and the model with seven tags through AutoModelForTokenClassification: O, B-DIAG, I-DIAG,
B-DRUG, I-DRUG, B-PROC, I-PROC.
3. Turn each summary into Turkish lower case (first I → ı and İ → i, then lower(); this keeps the
positions) and cut it into at most 384 tokens with return_offsets_mapping=True. A token takes the
type of an entity if its first character lies inside the entity: B- if it starts at the first
character of the entity, I- otherwise. Give the special tokens -100.
4. With the seed value 2026, fine-tune the model on the training summaries for 4 epochs, in shuffled
groups of 16 summaries, with AdamW and a learning rate of 0.0003.
5. Tag the summaries of test and external, join the tokens of each entity into one span of
characters (start, end, type), and compute the precision, recall and F1 of the entities by exact
match: A predicted entity is right if its type, start and end equal those of an annotated entity.
Print the F1 of both sets by type and for all entities; keep the F1 of all entities as ner_f1_a and
ner_f1_b.
```

**Expected result.** The entity F1 of the fine-tuned model on the test set of hospital A (ner_f1_a) is at least 0.90, and the value in hospital B (ner_f1_b) is lower.

### Application 2.3: Mini project: STEMI, AF and heart failure with an NER pipeline

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-06/NB06_clinical_text_mining.ipynb#scrollTo=stop-2-3-prompt) · [Topic 6 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-06/lecture.html#topic-6)

#### Prompt 2.3: STEMI, AF and heart failure from the entities

```text
Write an application in Python that runs in a single code cell.
1. Build and train the model of prompt 2.2 as in steps 1 to 4; with the model, find the entities
(start, end, type) of the summaries of the sets test and external. Also download
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/reports/discharge_truth.csv
and join it with the summaries on patient_id; the columns STEMI, AF and HF give the diagnoses of the
registry as 1 or 0.
2. Link each DIAG entity to a diagnosis by the word lists of prompt 1.1: If the text of the entity
contains a word of a list as a whole word, give it that diagnosis; otherwise give it the diagnosis
of the most similar word by difflib.SequenceMatcher (the similarity must be at least 0.8; otherwise
skip the entity). Decide the assertion of each entity with the scope rule of prompt 1.1.
3. Count AF as present if there is a present AF entity or a DRUG entity containing apiksaban,
rivaroksaban, edoksaban or dabigatran; count HF as present if there is a present HF entity or a DRUG
entity containing furosemid or sakubitril. Count STEMI as present if there is a present entity whose
text is "akut koroner sendrom" or "aks" and the summary in Turkish lower case contains "st
yükselmesi".
4. For each set and the three diagnoses, print a table with the number of patients with the
diagnosis, the sensitivity, the positive predictive value and the F1, and keep the table as
mini_table. Keep the F1 of STEMI on the sets test and external as f1_stemi_a and f1_stemi_b, and the
F1 of AF on the set external as f1_af_b.
```

**Expected result.** The F1 of STEMI in hospital A (f1_stemi_a) and the F1 of AF in hospital B (f1_af_b) are at least 0.90; the F1 of STEMI in hospital B (f1_stemi_b) is below 0.5.

## Stop 3: Summarising reports and screening for trials

### Application 3.1: Summarising angiography reports: Vessel, stenosis and conclusion

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-06/NB06_clinical_text_mining.ipynb#scrollTo=stop-3-1-prompt) · [Topic 7 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-06/lecture.html#topic-7)

#### Prompt 3.1: A table of territories and a conclusion from the angiography reports

```text
Write an application in Python that runs in a single code cell.
1. Download angiography_reports.csv and angiography_truth.csv from
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/reports/
(do not download them again if they are there), read them with keep_default_na=False and join them
on patient_id. The reports are in text_tr and the sets in the column split; max_LM, max_LAD, max_LCX
and max_RCA give the largest stenosis of each territory in percent, and n_vessels the number of
diseased vessels.
2. Split a report into sentences at full stops followed by a space and a capital letter or a digit,
and turn each sentence into Turkish lower case (first I → ı and İ → i, then lower()). Skip the
sentences that start with "endikasyon", "öykü", "sol ventrikülografi", "sv:", "girişim" or "işlem".
3. Search the arteries in each sentence: for LM "sol ana koroner" or "lmca"; for the LAD territory
"sol ön inen", "lad" and the diagonal branches (d1, d2, "birinci diyagonal", "ikinci diyagonal");
for the LCX territory "sirkumfleks", "cx", "lcx" and the obtuse marginal branches (om1, om2); for
the RCA territory "sağ koroner", "rca", "arka inen", "posterior desendan" and "pda". Search the
abbreviations as whole words. A sentence without the name of an artery belongs to the first artery
of the sentence before.
4. Read the degrees of stenosis of each sentence: numbers such as "%80" or "yüzde 80" (a range such
as "%70-80" counts with its upper end) and words: "total oklüzyon", "tam tıkanıklık" and "to" 100,
"subtotal" 99, "kritik" 95, "ileri derecede" 80, "orta derecede" 60, "hafif", "plak" and "plaklı"
30. Keep the largest stenosis of each territory.
5. For each report of the set test, compare the categories (0 below 50, 1 for 50-69, 2 for 70-89, 3
for 90-99, 4 for 100) territory by territory with those of the registry and print the rates of
agreement. Compare the number of diseased vessels (those of LAD, LCX and RCA with a stenosis of 70
percent or more) with n_vessels and keep the rate of correct numbers as nv_acc_a.
6. For patient VC-2464, build a conclusion in the form "2 damar hastalığı: LAD %95, RCA %75." and
keep it as conclusion_case: the number of diseased vessels, followed by every stenosis of 50 percent
or more in LM and of 70 percent or more in the other territories; a stenosis of 100 percent is
written in the form "LCX tıkalı". If LM has a stenosis of 50 percent or more, the sentence starts
with "Sol ana koroner hastalığı".
```

**Expected result.** The number of diseased vessels is right in at least 90 percent of the test reports of hospital A (nv_acc_a; 95.9 percent in the code of the course), and the conclusion of patient VC-2464 (conclusion_case) contains LAD and RCA.

### Application 3.2: Screening the archive for a course trial

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-06/NB06_clinical_text_mining.ipynb#scrollTo=stop-3-2-prompt) · [Topic 8 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-06/lecture.html#topic-8)

#### Prompt 3.2: The five criteria of a course trial

```text
Write an application in Python that runs in a single code cell.
1. Download discharge_summaries.csv and discharge_truth.csv from
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/reports/
(do not download them again if they are there), read them with keep_default_na=False and join them
on patient_id. The summaries are in text_tr and the sets in the column split; by the registry, HF
gives heart failure (1 or 0), lvef the ejection fraction, age the age, egfr the eGFR and
main_diagnosis the main diagnosis ("ACS" for an acute coronary syndrome).
2. Read the five criteria of a course trial from each summary in Turkish lower case (first I → ı and
İ → i, then lower()). Heart failure: HF present by the rule of prompt 1.1. Ejection fraction: the
"%" and the number after "ejeksiyon fraksiyonu" or "ef"; the criterion is met if the number is 40 or
less. Age: the first number followed by "yaşında" or by the whole word "y"; the criterion is met if
it lies between 18 and 85 (ends included). eGFR: the criterion of exclusion is met if the first
number after the word "egfr" is below 30. Acute coronary syndrome: the criterion of exclusion is met
if one of the mentions "akut koroner sendrom" or the whole word "aks" is present by the assertion
rule of prompt 1.1.
3. A patient is eligible for the trial if the three criteria of inclusion are met and none of the
two criteria of exclusion. Compute the eligibility by the registry with the same criteria: HF 1,
lvef at most 40, age 18-85, egfr 30 or more and main_diagnosis not ACS.
4. For the sets test and external, print the rate of agreement of each criterion with the registry
and the sensitivity and positive predictive value of the decision of eligibility. Keep the
sensitivities as se_a and se_b and the positive predictive values as ppv_a and ppv_b.
```

**Expected result.** The sensitivity and the positive predictive value of the decision of eligibility are at least 0.90 in both hospitals (se_a, se_b, ppv_a and ppv_b); all four are 1.0 in the code of the course.

## Weekly project: Stenosis and vessel in angiography reports

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-06/NB06_clinical_text_mining.ipynb#scrollTo=project)

```text
Write an application in Python that runs in a single code cell.
1. Build the pipeline of prompt 3.1 as in its steps 1 to 4 and apply it to every report of the sets
test and external; keep for each report the largest stenosis of the four territories, the number of
diseased vessels and the conclusion of prompt 3.1.
2. Print a table with the rate of agreement of the categories with the registry for each set and
territory, and the rate of correct numbers of diseased vessels.
3. Compare left main disease (a stenosis of 50 percent or more in LM) with the column left_main of
the registry for both sets; print the sensitivity and the positive predictive value. Print a cross
table of the number of diseased vessels of the registry against that of the pipeline.
4. Count the reports in which the category of at least one territory is wrong; print the number of
the patient, the two sets of values and the first 400 characters of the text of the first three.
5. Apply the rule of prompt 1.1 to the summaries of discharge_summaries.csv and join each
angiography with the summary of the same patient on patient_id. Count the patients who have
significant stenosis by the pipeline (at least one diseased vessel or a stenosis of 50 percent or
more in LM) but no coronary artery disease (CAD) in their summary, and keep the count as n_no_cad.
6. Build a screen with ipywidgets: a Dropdown with the reports of both sets, starting with VC-2914;
an HTML widget that shows the text of the chosen report with the arteries in blue and the degrees of
stenosis in red; a second HTML widget with the values of the pipeline and the registry for the four
territories and the two conclusions. Update both widgets with observe when another report is chosen.
Do not use an Output widget.
7. Keep the table whose index is patient_id and whose columns are split, LM, LAD, LCX, RCA,
n_vessels_found, conclusion and cad_summary as report, and the conclusion of VC-2914 as
case_conclusion.
```

**Expected result.** The table report holds the 767 reports of the two sets. The conclusion of patient VC-2914 (case_conclusion) is "3 damar hastalığı: LAD %95, LCX tıkalı, RCA %80." (three-vessel disease), and 35 patients (n_no_cad) have significant stenosis but no coronary artery disease in their summary. The screen of the archive appears below the cell.

## Fix prompt

If the code of a prompt stops with an error, or if the check cell prints *not yet*, send the text below to the AI tool. Replace the square brackets with the whole error message, or with the text of the check cell.

```text
The code you wrote did not give the expected result: [error message or text of the check cell].
Explain the cause of the problem in two sentences and write the whole code again, corrected.
```

---

*Prof. Dr. Utku Kose · Süleyman Demirel University · [utkukose.com](https://www.utkukose.com) · Content CC BY 4.0, code MIT.*
