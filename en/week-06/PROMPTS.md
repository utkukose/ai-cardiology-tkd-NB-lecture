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
1. Download two tables of the report archive of the virtual clinic; do not download them again if
the files are there. The summaries are in this table:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/reports/discharge_summaries.csv
The values of the registry are in this table:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/reports/discharge_truth.csv
Join the two tables on the column patient_id. The summaries are in the column text_tr. The columns
HF, AF, CAD, HT, DM and CKD give the six diagnoses of the registry as 1 or 0, and the column split
gives the set of each summary (training, validation, test or external).
2. Turn the summaries into Turkish lower case: First change the capital I into ı and the capital İ
into i, then lower-case all letters.
3. The words used for the six diagnoses are: for HF "kalp yetersizliği", "kalp yetmezliği",
"konjestif kalp yetmezliği", "ky" and "kky"; for AF "atriyal fibrilasyon", "af" and "afib"; for CAD
"koroner arter hastalığı", "kah", "iskemik kalp hastalığı", "miyokard enfarktüsü" and "akut koroner
sendrom"; for HT "hipertansiyon" and "ht"; for DM "diyabet", "diyabetes mellitus" and "dm"; for CKD
"kronik böbrek hastalığı", "kronik böbrek yetmezliği", "kbh" and "kby". Search these words in the
summaries as whole words, the longer expressions before the shorter ones.
4. Decide the assertion of every mention. If "babası", "annesi", "kardeşi", "babada", "annede" or
"soygeçmiş" stands before the mention in the same sentence (after the last full stop or colon), the
mention is family history. Otherwise look at the scope after the mention: The scope ends at the
first full stop or semicolon after the mention or at the next mention of another diagnosis. The
mention is negated if the scope contains "yok", "izlenmedi", "saptanmadı", "tanımlamıyor",
"dışlandı" or "(-)"; if not, it is possible if the scope contains "şüphe", "olası" or "ön tanı". A
mention in none of these three states is present. Count a diagnosis as present if at least one of
its mentions is present.
5. Use further evidence: furosemid or sakubitril show HF; apiksaban, rivaroksaban, edoksaban or
dabigatran AF; klopidogrel, tikagrelor, pkg, kabg or stent CAD; amlodipin or hidroklorotiyazid HT;
metformin, gliklazid, insülin or sitagliptin DM. Search these words from the start of a word so that
forms with suffixes are found too (for example, "stent" is found in "stentli"). Count CKD as present
if the number right after the word "egfr" (a space or a % sign may stand between) is below 60, and
DM if the number right after "hba1c" (a space or a % sign may stand between; the decimal separator
is a comma) is 6.5 or more.
6. Apply the rule to the summaries of the sets test and external. For each set, print a table with
the sensitivity, the positive predictive value and the F1 of each diagnosis. Store the mean of the
six F1 values as macro_f1_a for the set test (hospital A) and as macro_f1_b for the set external
(hospital B).
```

**Expected result.** The macro F1 of the six diagnoses is at least 0.95 on the test set of hospital A (macro_f1_a) and in hospital B (macro_f1_b); the rule of the course reaches 0.980 and 0.985.

### Application 1.2: TF-IDF, logistic regression and word vectors

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-06/NB06_clinical_text_mining.ipynb#scrollTo=stop-1-2-prompt) · [Topic 2 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-06/lecture.html#topic-2)

#### Prompt 1.2: A model that learns from the summaries: TF-IDF and logistic regression

```text
Write an application in Python that runs in a single code cell.
1. Download two tables of the report archive of the virtual clinic; do not download them again if
the files are there. The summaries are in this table:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/reports/discharge_summaries.csv
The values of the registry are in this table:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/reports/discharge_truth.csv
Join the two tables on the column patient_id. The summaries are in the column text_tr. The columns
HF, AF, CAD, HT, DM and CKD give the six diagnoses of the registry as 1 or 0, and the column split
gives the set of each summary (training, validation, test or external).
2. Turn the summaries into numbers with the TF-IDF method. First turn it into Turkish lower case
(first change the capital I into ı and the capital İ into i, then lower-case all letters); take the
words as strings of letters and digits, and count words of a single letter as words too. Use single
words and pairs of neighbouring words as terms, keep only the terms that appear in at least two
training summaries, and use 1 plus the logarithm of the count of a term in a summary instead of the
count. Learn the terms from the summaries of the set training and only transform the summaries of
the other sets with these terms. Store the number of terms as n_terms.
3. Train a logistic regression model for each diagnosis with weak regularisation (C = 10). For each
diagnosis, choose the threshold among the values from 0.05 to 0.95 in steps of 0.05 as the value
with the highest F1 on the set validation.
4. With the chosen thresholds, print the F1 of each diagnosis on the sets test (hospital A) and
external (hospital B); store the mean of the six F1 values as macro_f1_a and macro_f1_b.
5. Show the eight terms with the largest weights of the models for AF, HT and CKD as horizontal bar
charts.
```

**Expected result.** The TF-IDF transformation uses between 3,500 and 4,200 terms (n_terms; 3,887 in the code of the course). The macro F1 is at least 0.95 in hospital A and at least 0.1 lower in hospital B (0.990 and 0.708 in the code of the course).

### Application 1.3: BERT and BioBERT from the Hugging Face Hub

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-06/NB06_clinical_text_mining.ipynb#scrollTo=stop-1-3-prompt) · [Topic 3 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-06/lecture.html#topic-3)

#### Prompt 1.3: The configurations and tokens of two language models

```text
Write an application in Python that runs in a single code cell. Use PyTorch for deep learning.
1. Download the summaries of the virtual clinic from this address; do not download the file again if
it is there:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/reports/discharge_summaries.csv
The Turkish summaries are in the column text_tr, the English versions of the summaries of hospital A
in text_en and the sets in split.
2. Load these two models from the Hugging Face Hub with their configurations and tokenizers, as base
models without a task layer on top:
dmis-lab/biobert-base-cased-v1.2
ytu-ce-cosmos/turkish-tiny-bert-uncased
Load the tokenizer of BioBERT so that it keeps capital and small letters apart (without lower-casing
the text).
3. Print a table with the number of layers, the vector size, the number of attention heads, the
width of the feed-forward layer, the size of the vocabulary and the number of parameters of both
models. Store the numbers of parameters as n_params_bio (BioBERT) and n_params_tr (Turkish model).
4. On the first 200 summaries whose split is test, compute the number of tokens per word: For each
summary, divide the number of tokens (without special tokens such as [CLS] and [SEP]) by the number
of words, and take the mean over the 200 summaries. Count the words as the strings of letters and
digits in the text in Turkish lower case (first change the capital I into ı and the capital İ into
i, then lower-case all letters). For BioBERT, use the English and the Turkish texts as written; for
the Turkish model, use the Turkish texts in Turkish lower case. Store the results as pieces_bio_en
(BioBERT, English), pieces_bio_tr (BioBERT, Turkish) and pieces_tr_tr (Turkish model, Turkish).
5. Cut the sentence "Kalp yetmezliğinin nedeni koroner arter hastalığıdır." into tokens with both
tokenizers and print the pieces; for the Turkish model, turn the sentence into Turkish lower case
first.
```

**Expected result.** BioBERT has 108,310,272 parameters and the Turkish model 4,575,104 (n_params_bio, n_params_tr). BioBERT cuts a Turkish word into more pieces than the Turkish model (pieces_bio_tr and pieces_tr_tr; about 3.4 and 2.1).

## Stop 2: A Turkish language model, NER and the extraction of diagnoses

### Application 2.1: A Turkish language model: Tokens and the masked language model

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-06/NB06_clinical_text_mining.ipynb#scrollTo=stop-2-1-prompt) · [Topic 4 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-06/lecture.html#topic-4)

#### Prompt 2.1: The tokens of the Turkish model and its masked language model

```text
Write an application in Python that runs in a single code cell. Use PyTorch for deep learning.
1. Download the summaries of the virtual clinic from this address; do not download the file again if
it is there:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/reports/discharge_summaries.csv
The Turkish summaries are in the column text_tr and the sets in split; the summaries of the sets
training and test come from hospital A, those of the set external from hospital B.
2. Load the tokenizer of this model from the Hugging Face Hub:
ytu-ce-cosmos/turkish-tiny-bert-uncased
3. Cut the summaries of the sets training and external into tokens in three forms: as written, with
the standard lower case of Python (without the Turkish rules) and in Turkish lower case (first
change the capital I into ı and the capital İ into i, then lower-case all letters). For each form
and set, print a table with the mean number of tokens per summary and the percentage of unknown
tokens ([UNK]), leaving out [CLS] and [SEP]. Store the percentages of the form as written as
unk_raw_a (training, hospital A) and unk_raw_b (external, hospital B), and those in Turkish lower
case as unk_tr_a and unk_tr_b.
4. Load the same model as a masked language model. For the sentences "hastanın kan [MASK]
yüksekti.", "hasta [MASK] ağrısı yakınmasıyla başvurdu." and "taburcu tedavisi: [MASK] 40 mg.",
print the five most likely tokens in place of [MASK] with their probabilities.
```

**Expected result.** With the Turkish lower case, no unknown token is left in either hospital (unk_tr_a and unk_tr_b are zero). With the text as written, the share of unknown tokens is at least 5 percent in hospital A and higher in hospital B (unk_raw_a and unk_raw_b; about 12.6 and 19.5 percent).

### Application 2.2: Fine-tuning for entities: Diagnosis, drug and procedure

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-06/NB06_clinical_text_mining.ipynb#scrollTo=stop-2-2-prompt) · [Topic 5 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-06/lecture.html#topic-5)

#### Prompt 2.2: Fine-tuning the model for entities

```text
Write an application in Python that runs in a single code cell. Use PyTorch for deep learning.
1. Download two tables of the report archive of the virtual clinic; do not download them again if
the files are there. The summaries are in this table:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/reports/discharge_summaries.csv
The entities of the summaries are in this table:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/reports/discharge_entities.csv
The Turkish summaries are in the column text_tr and the sets in split; the summaries of the sets
training and test come from hospital A, those of the set external from hospital B. The table of the
entities holds the columns patient_id, language, start, end and label (DIAG diagnosis, DRUG drug,
PROC procedure) for each entity; use the rows whose language is tr. start is the position of the
first character of the entity in the text, and end the position of the character after its last
character.
2. Load this model from the Hugging Face Hub, with its tokenizer, as a token classification model
that gives every token one of seven tags (O, B-DIAG, I-DIAG, B-DRUG, I-DRUG, B-PROC, I-PROC):
ytu-ce-cosmos/turkish-tiny-bert-uncased
3. Turn each summary into Turkish lower case (first change the capital I into ı and the capital İ
into i, then lower-case all letters); this keeps the positions of the characters. Cut the summary
into at most 384 tokens and take the start and end position of each token in the text as well. A
token whose first character lies inside an entity takes the type of that entity: Its tag starts with
B- if the token starts at the first character of the entity and with I- otherwise (for example
B-DIAG or I-DIAG); tokens outside the entities get the tag O. Special tokens such as [CLS] and [SEP]
do not count in the loss.
4. Fine-tune the model on the summaries of the set training for 4 epochs, in batches of 16 summaries
that are shuffled in every epoch, with the AdamW method and a learning rate of 0.0003. Fill shorter
summaries up to the length of the longest summary of the batch; the tokens added for this do not
count in the loss. Use the number 2026 wherever randomness is needed.
5. Tag the summaries of the sets test and external with the model and join consecutive tokens into
entities: A tag starting with B-, or a tag I- of another type than the previous entity, starts a new
entity; a tag I- of the same type extends it, and the tag O ends it. Keep each entity as start, end
and type. A predicted entity is right if its type, start and end equal those of an annotated entity.
Print the precision, recall and F1 of both sets by type and for all entities; store the F1 values of
all entities as ner_f1_a (test) and ner_f1_b (external).
```

**Expected result.** The entity F1 of the fine-tuned model on the test set of hospital A (ner_f1_a) is at least 0.90, and the value in hospital B (ner_f1_b) is lower.

### Application 2.3: Mini project: STEMI, AF and heart failure with an NER pipeline

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-06/NB06_clinical_text_mining.ipynb#scrollTo=stop-2-3-prompt) · [Topic 6 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-06/lecture.html#topic-6)

#### Prompt 2.3: STEMI, AF and heart failure from the entities

```text
Write an application in Python that runs in a single code cell. Use PyTorch for deep learning.
1. Download three tables of the report archive of the virtual clinic; do not download them again if
the files are there. The summaries are in this table:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/reports/discharge_summaries.csv
The values of the registry are in this table:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/reports/discharge_truth.csv
The entities of the summaries are in this table:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/reports/discharge_entities.csv
Join the summaries and the values of the registry on the column patient_id. The Turkish summaries
are in the column text_tr and the sets in split; the summaries of the sets training and test come
from hospital A, those of the set external from hospital B. The columns STEMI, AF and HF give the
diagnoses of the registry as 1 or 0. The table of the entities holds the columns patient_id,
language, start, end and label (DIAG diagnosis, DRUG drug, PROC procedure) for each entity; use the
rows whose language is tr. start is the position of the first character of the entity in the text,
and end the position of the character after its last character.
2. Load this model from the Hugging Face Hub, with its tokenizer, as a token classification model
that gives every token one of seven tags (O, B-DIAG, I-DIAG, B-DRUG, I-DRUG, B-PROC, I-PROC):
ytu-ce-cosmos/turkish-tiny-bert-uncased
3. Turn each summary into Turkish lower case (first change the capital I into ı and the capital İ
into i, then lower-case all letters); this keeps the positions of the characters. Cut the summary
into at most 384 tokens and take the start and end position of each token in the text as well. A
token whose first character lies inside an entity takes the type of that entity: Its tag starts with
B- if the token starts at the first character of the entity and with I- otherwise (for example
B-DIAG or I-DIAG); tokens outside the entities get the tag O. Special tokens such as [CLS] and [SEP]
do not count in the loss.
4. Fine-tune the model on the summaries of the set training for 4 epochs, in batches of 16 summaries
that are shuffled in every epoch, with the AdamW method and a learning rate of 0.0003. Fill shorter
summaries up to the length of the longest summary of the batch; the tokens added for this do not
count in the loss. Use the number 2026 wherever randomness is needed.
5. Tag the summaries of the sets test and external with the model and join consecutive tokens into
entities: A tag starting with B-, or a tag I- of another type than the previous entity, starts a new
entity; a tag I- of the same type extends it, and the tag O ends it. Keep each entity as start, end
and type.
6. Link every DIAG entity to a diagnosis. The words used for the six diagnoses are: for HF "kalp
yetersizliği", "kalp yetmezliği", "konjestif kalp yetmezliği", "ky" and "kky"; for AF "atriyal
fibrilasyon", "af" and "afib"; for CAD "koroner arter hastalığı", "kah", "iskemik kalp hastalığı",
"miyokard enfarktüsü" and "akut koroner sendrom"; for HT "hipertansiyon" and "ht"; for DM "diyabet",
"diyabetes mellitus" and "dm"; for CKD "kronik böbrek hastalığı", "kronik böbrek yetmezliği", "kbh"
and "kby". If the text of the entity in Turkish lower case contains one of these words as a whole
word, link the entity to the diagnosis of that word. If not, compare the text with all words and
link the entity to the diagnosis of the most similar word; measure the similarity with the
Ratcliff-Obershelp ratio (twice the total length of the common parts of the two texts, divided by
the total length of both texts). Skip the entity if the highest ratio is below 0.8.
7. Decide the assertion of every entity linked to a diagnosis. If "babası", "annesi", "kardeşi",
"babada", "annede" or "soygeçmiş" stands before the entity in the same sentence (after the last full
stop or colon), the entity is family history. Otherwise look at the scope after the entity: The
scope ends at the first full stop or semicolon after the entity or at the next entity linked to
another diagnosis. The entity is negated if the scope contains "yok", "izlenmedi", "saptanmadı",
"tanımlamıyor", "dışlandı" or "(-)"; if not, it is possible if the scope contains "şüphe", "olası"
or "ön tanı". An entity in none of these three states is present.
8. Count AF as present if there is a present AF entity or a DRUG entity containing apiksaban,
rivaroksaban, edoksaban or dabigatran; count HF as present if there is a present HF entity or a DRUG
entity containing furosemid or sakubitril. Count STEMI as present if there is a present entity whose
text is "akut koroner sendrom" or "aks" and the summary in Turkish lower case contains "st
yükselmesi".
9. For each set and the three diagnoses, store the number of patients with the diagnosis, the
sensitivity, the positive predictive value and the F1 in a table named mini_table and print it.
Store the F1 of STEMI on the sets test and external as f1_stemi_a and f1_stemi_b, and the F1 of AF
on the set external as f1_af_b.
```

**Expected result.** The F1 of STEMI in hospital A (f1_stemi_a) and the F1 of AF in hospital B (f1_af_b) are at least 0.90; the F1 of STEMI in hospital B (f1_stemi_b) is below 0.5.

## Stop 3: Summarising reports and screening for trials

### Application 3.1: Summarising angiography reports: Vessel, stenosis and conclusion

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-06/NB06_clinical_text_mining.ipynb#scrollTo=stop-3-1-prompt) · [Topic 7 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-06/lecture.html#topic-7)

#### Prompt 3.1: A table of territories and a conclusion from the angiography reports

```text
Write an application in Python that runs in a single code cell.
1. Download two tables of the report archive of the virtual clinic; do not download them again if
the files are there. The angiography reports are in this table:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/reports/angiography_reports.csv
The values of the registry are in this table:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/reports/angiography_truth.csv
Join the two tables on the column patient_id. The reports are in the column text_tr and the sets in
split. In the registry, the columns max_LM, max_LAD, max_LCX and max_RCA give the largest stenosis
of each territory in percent, cat_LM, cat_LAD, cat_LCX and cat_RCA the categories of these stenoses,
and n_vessels the number of diseased vessels.
2. Cut every report into sentences: A sentence ends at a full stop followed by a space and a capital
letter or a digit. Turn every sentence into Turkish lower case (first change the capital I into ı
and the capital İ into i, then lower-case all letters). Skip the sentences that start with
"endikasyon", "öykü", "sol ventrikülografi", "sv:", "girişim" or "işlem".
3. Search the arteries in every sentence: for LM "sol ana koroner" or "lmca"; for the LAD territory
"sol ön inen", "lad" and the diagonal branches ("birinci diyagonal", "1. diyagonal", "d1", "ikinci
diyagonal", "2. diyagonal", "d2"); for the LCX territory "sirkumfleks", "cx", "lcx" and the obtuse
marginal branches ("birinci obtus", "1. obtus", "om1", "ikinci obtus", "2. obtus", "om2"); for the
RCA territory "sağ koroner", "rca", "arka inen", "posterior desendan" and "pda". Search the
abbreviations as whole words. Give all stenoses of a sentence to the territory of the first artery
named in that sentence; give the stenoses of a sentence without an artery to the territory of the
first artery of the last sentence that named one.
4. Find the degrees of stenosis in every sentence: numbers such as "%80", "% 80" or "yüzde 80" (a
range such as "%70-80" counts with its upper end) and these expressions, searched as whole words:
"total oklüzyon", "tam tıkanıklık" and "to" 100, "subtotal" 99, "kritik" 95, "ileri derecede" 80,
"orta derecede" 60, "hafif", "plak" and "plaklı" 30. Keep the largest stenosis of each territory
(LM, LAD, LCX and RCA); a territory without a stenosis gets 0.
5. Put the stenoses into categories: below 50 is 0, 50-69 is 1, 70-89 is 2, 90-99 is 3 and 100 is 4.
On the reports of the set test, compare the categories with those of the registry territory by
territory and print the rates of agreement. Compute the number of diseased vessels as the number of
the territories LAD, LCX and RCA with a stenosis of 70 percent or more. Compare this number with the
column n_vessels and store the share of correct numbers as nv_acc_a.
6. For patient VC-2464, build a conclusion such as "2 damar hastalığı: LAD %95, RCA %75." and store
it as conclusion_case. The sentence starts with the number of diseased vessels and "damar
hastalığı"; after the colon, every stenosis of 50 percent or more in LM and of 70 percent or more in
the other territories follows in the order LM, LAD, LCX and RCA. A stenosis of 100 percent is
written as "LCX tıkalı". If LM has a stenosis of 50 percent or more, the sentence starts with "Sol
ana koroner hastalığı", followed by a comma and the number of vessels if there are diseased vessels
(for example "Sol ana koroner hastalığı, 2 damar hastalığı: LM %60, LAD %80, RCA %90."). Without a
significant stenosis the sentence is "Anlamlı darlık yok."
```

**Expected result.** The number of diseased vessels is right in at least 90 percent of the test reports of hospital A (nv_acc_a; 95.9 percent in the code of the course), and the conclusion of patient VC-2464 (conclusion_case) contains LAD and RCA.

### Application 3.2: Screening the archive for a course trial

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-06/NB06_clinical_text_mining.ipynb#scrollTo=stop-3-2-prompt) · [Topic 8 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-06/lecture.html#topic-8)

#### Prompt 3.2: The five criteria of a course trial

```text
Write an application in Python that runs in a single code cell.
1. Download two tables of the report archive of the virtual clinic; do not download them again if
the files are there. The summaries are in this table:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/reports/discharge_summaries.csv
The values of the registry are in this table:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/reports/discharge_truth.csv
Join the two tables on the column patient_id. The summaries are in the column text_tr and the sets
in split. In the registry, HF gives heart failure (1 or 0), lvef the ejection fraction, age the age,
egfr the eGFR and main_diagnosis the main diagnosis (ACS for acute coronary syndrome).
2. Turn every summary into Turkish lower case (first change the capital I into ı and the capital İ
into i, then lower-case all letters) and take the five criteria of a course trial below from the
summary. For heart failure and acute coronary syndrome, decide the assertion of every mention as
follows: If "babası", "annesi", "kardeşi", "babada", "annede" or "soygeçmiş" stands before the
mention in the same sentence (after the last full stop or colon), the mention is family history.
Otherwise look at the scope after the mention: The scope ends at the first full stop or semicolon
after the mention. The mention is negated if the scope contains "yok", "izlenmedi", "saptanmadı",
"tanımlamıyor", "dışlandı" or "(-)"; if not, it is possible if the scope contains "şüphe", "olası"
or "ön tanı". A mention in none of these three states is present.
- Heart failure (inclusion): Search "kalp yetersizliği", "kalp yetmezliği", "konjestif kalp
yetmezliği", "ky" and "kky" as whole words (the longer expressions before the shorter ones). The
criterion is met if at least one mention is present or the summary contains the word "furosemid" or
"sakubitril" (also with suffixes).
- Ejection fraction (inclusion): The criterion is met if the number after the % sign that follows
"ejeksiyon fraksiyonu" or "ef" (spaces may stand between) is 40 or less.
- Age (inclusion): The criterion is met if the first number followed by "yaşında" or by the single
letter "y" (a space may stand between) lies between 18 and 85 (both included).
- eGFR (exclusion): The criterion is met if the number right after the word "egfr" (a space or a %
sign may stand between) is below 30.
- Acute coronary syndrome (exclusion): The criterion is met if one of the mentions of "akut koroner
sendrom" or of the abbreviation "aks" as a whole word is present.
3. A patient who meets the three inclusion criteria and none of the two exclusion criteria is
eligible for the trial. Compute the eligibility by the registry with the same criteria: HF 1, lvef
at most 40, age 18-85, egfr 30 or more and main_diagnosis not ACS.
4. For the sets test and external, print the rate of agreement of each criterion with the registry
and the sensitivity and positive predictive value of the decision of eligibility. Store the
sensitivities as se_a (test) and se_b (external) and the positive predictive values as ppv_a and
ppv_b.
```

**Expected result.** The sensitivity and the positive predictive value of the decision of eligibility are at least 0.90 in both hospitals (se_a, se_b, ppv_a and ppv_b); all four are 1.0 in the code of the course.

## Weekly project: Stenosis and vessel in angiography reports

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-06/NB06_clinical_text_mining.ipynb#scrollTo=project)

```text
Write an application in Python that runs in a single code cell.
1. Download three tables of the report archive of the virtual clinic; do not download them again if
the files are there. The angiography reports are in this table:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/reports/angiography_reports.csv
The values of the registry are in this table:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/reports/angiography_truth.csv
The discharge summaries are in this table:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/reports/discharge_summaries.csv
Join the reports and the values of the registry on the column patient_id. The reports and the
summaries are in the column text_tr and the sets in split. In the registry, the columns max_LM,
max_LAD, max_LCX and max_RCA give the largest stenosis of each territory in percent, cat_LM,
cat_LAD, cat_LCX and cat_RCA the categories of these stenoses, left_main left main coronary artery
disease (1 or 0), and n_vessels the number of diseased vessels.
2. Build a pipeline for the angiography reports and apply it to every report of the sets test and
external. Cut every report into sentences: A sentence ends at a full stop followed by a space and a
capital letter or a digit. Turn every sentence into Turkish lower case (first change the capital I
into ı and the capital İ into i, then lower-case all letters). Skip the sentences that start with
"endikasyon", "öykü", "sol ventrikülografi", "sv:", "girişim" or "işlem".
3. Search the arteries in every sentence: for LM "sol ana koroner" or "lmca"; for the LAD territory
"sol ön inen", "lad" and the diagonal branches ("birinci diyagonal", "1. diyagonal", "d1", "ikinci
diyagonal", "2. diyagonal", "d2"); for the LCX territory "sirkumfleks", "cx", "lcx" and the obtuse
marginal branches ("birinci obtus", "1. obtus", "om1", "ikinci obtus", "2. obtus", "om2"); for the
RCA territory "sağ koroner", "rca", "arka inen", "posterior desendan" and "pda". Search the
abbreviations as whole words. Give all stenoses of a sentence to the territory of the first artery
named in that sentence; give the stenoses of a sentence without an artery to the territory of the
first artery of the last sentence that named one.
4. Find the degrees of stenosis in every sentence: numbers such as "%80", "% 80" or "yüzde 80" (a
range such as "%70-80" counts with its upper end) and these expressions, searched as whole words:
"total oklüzyon", "tam tıkanıklık" and "to" 100, "subtotal" 99, "kritik" 95, "ileri derecede" 80,
"orta derecede" 60, "hafif", "plak" and "plaklı" 30. Keep the largest stenosis of each territory
(LM, LAD, LCX and RCA); a territory without a stenosis gets 0. Put the stenoses into categories:
below 50 is 0, 50-69 is 1, 70-89 is 2, 90-99 is 3 and 100 is 4. Compute the number of diseased
vessels as the number of the territories LAD, LCX and RCA with a stenosis of 70 percent or more.
5. Build a conclusion for every report. The sentence starts with the number of diseased vessels and
"damar hastalığı"; after the colon, every stenosis of 50 percent or more in LM and of 70 percent or
more in the other territories follows in the order LM, LAD, LCX and RCA. A stenosis of 100 percent
is written as "LCX tıkalı". If LM has a stenosis of 50 percent or more, the sentence starts with
"Sol ana koroner hastalığı", followed by a comma and the number of vessels if there are diseased
vessels (for example "Sol ana koroner hastalığı, 2 damar hastalığı: LM %60, LAD %80, RCA %90.").
Without a significant stenosis the sentence is "Anlamlı darlık yok."
6. Print a table with the rate of agreement of the categories with the registry for each set and
territory, and the rate of correct numbers of diseased vessels.
7. Compare left main disease (a stenosis of 50 percent or more in LM) with the column left_main for
both sets; print the sensitivity and the positive predictive value. Print a cross table of the
number of diseased vessels of the registry against the number found by the pipeline.
8. Count the reports in which the category of at least one territory is wrong; for the first three
of them, print the number of the patient, the two sets of values and the first 400 characters of the
text.
9. Decide with this rule whether a summary reports coronary artery disease (CAD). Turn the summaries
into Turkish lower case (first change the capital I into ı and the capital İ into i, then lower-case
all letters). The words used for the six diagnoses are: for HF "kalp yetersizliği", "kalp
yetmezliği", "konjestif kalp yetmezliği", "ky" and "kky"; for AF "atriyal fibrilasyon", "af" and
"afib"; for CAD "koroner arter hastalığı", "kah", "iskemik kalp hastalığı", "miyokard enfarktüsü"
and "akut koroner sendrom"; for HT "hipertansiyon" and "ht"; for DM "diyabet", "diyabetes mellitus"
and "dm"; for CKD "kronik böbrek hastalığı", "kronik böbrek yetmezliği", "kbh" and "kby". Search
these words as whole words, the longer expressions before the shorter ones. The words of the other
diagnoses are needed for the limit of the scope below. Decide the assertion of every mention. If
"babası", "annesi", "kardeşi", "babada", "annede" or "soygeçmiş" stands before the mention in the
same sentence (after the last full stop or colon), the mention is family history. Otherwise look at
the scope after the mention: The scope ends at the first full stop or semicolon after the mention or
at the next mention of another diagnosis. The mention is negated if the scope contains "yok",
"izlenmedi", "saptanmadı", "tanımlamıyor", "dışlandı" or "(-)"; if not, it is possible if the scope
contains "şüphe", "olası" or "ön tanı". A mention in none of these three states is present. Count
CAD as present if at least one mention of CAD is present or the summary contains the word
klopidogrel, tikagrelor, pkg, kabg or stent (also with suffixes).
10. Match every angiography with the summary of the same patient on patient_id. Count the patients
who have a significant stenosis by the pipeline (at least one diseased vessel or a stenosis of 50
percent or more in LM) but no CAD in their summary, and store the count as n_no_cad.
11. Build an interactive screen under the cell. The screen has three parts: a drop-down list of the
reports of both sets with the report of patient VC-2914 chosen first, a text area that shows the
text of the chosen report with the arteries in blue and the degrees of stenosis in red, and a second
text area that shows the values of the pipeline and of the registry for the four territories, with
the two conclusions built from them. When another report is chosen, both text areas are updated.
12. Store the table with the patient_id values as row names and the columns split, LM, LAD, LCX,
RCA, n_vessels_found, conclusion and cad_summary as report, and the conclusion of patient VC-2914 as
case_conclusion.
```

**Expected result.** The table report holds the 767 reports of the two sets. The conclusion of patient VC-2914 (case_conclusion) is "3 damar hastalığı: LAD %95, LCX tıkalı, RCA %80." (three-vessel disease), and 35 patients (n_no_cad) have significant stenosis but no coronary artery disease in their summary. The interactive screen appears below the cell.

## Fix prompt

If the code of a prompt stops with an error, or if the check cell prints *not yet*, send the text below to the AI tool. Replace the square brackets with the whole error message, or with the text of the check cell.

```text
The code you wrote did not give the expected result: [error message or text of the check cell].
Explain the cause of the problem in two sentences and write the whole code again, corrected.
```

---

*Prof. Dr. Utku Kose · Süleyman Demirel University · [utkukose.com](https://www.utkukose.com) · Content CC BY 4.0, code MIT.*
