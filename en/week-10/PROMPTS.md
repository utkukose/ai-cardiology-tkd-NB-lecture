# Prompts of Week 10

**Artificial Intelligence with Python: A Hands-on Training Program for Cardiologists**<br>
Turkish Society of Cardiology · First version: November 2026

[Week 10](README.md) · [Türkçe](../../tr/hafta-10/PROMPTLAR.md)

This file holds every prompt of the Python notebook of Week 10: the prompts of the parts *Prompt and application* of the applications, the prompt of the weekly project and the fix prompt. Each prompt asks an AI tool for a whole application, from the download of the data to the result. On GitHub, every prompt has a copy button in its upper right corner.

The prompts contain no patient data, and no patient data may be added to them. Real patient data are processed only on the computer of the institution; they never go into a prompt, into Google Colab or into an AI tool.

1. [Working with a prompt](#working-with-a-prompt)
2. [Stop 1: The AF model of the prototype and its web interface](#stop-1-the-af-model-of-the-prototype-and-its-web-interface)
   - [Application 1.1: The AF model of the prototype: AF minute by minute from RR intervals](#application-11-the-af-model-of-the-prototype-af-minute-by-minute-from-rr-intervals)
   - [Application 1.2: The model file, its fingerprint and a web interface with Streamlit](#application-12-the-model-file-its-fingerprint-and-a-web-interface-with-streamlit)
3. [Stop 2: Linking the prototype to the workflow: The FHIR report, the prediction service and the mini project](#stop-2-linking-the-prototype-to-the-workflow-the-fhir-report-the-prediction-service-and-the-mini-project)
   - [Application 2.1: The report as HL7 FHIR resources](#application-21-the-report-as-hl7-fhir-resources)
   - [Application 2.2: A real-time prediction service](#application-22-a-real-time-prediction-service)
   - [Application 2.3: Mini project: AF detection CDSS: Upload an ECG → the model predicts → SHAP shows the explanation → a report is produced](#application-23-mini-project-af-detection-cdss-upload-an-ecg--the-model-predicts--shap-shows-the-explanation--a-report-is-produced)
4. [Stop 3: Versions, the decision of the physician and data privacy](#stop-3-versions-the-decision-of-the-physician-and-data-privacy)
   - [Application 3.1: Versions: The sample entropy and version 1.1](#application-31-versions-the-sample-entropy-and-version-11)
   - [Application 3.2: The physician decides: Alarm episodes, automation bias and the decision log](#application-32-the-physician-decides-alarm-episodes-automation-bias-and-the-decision-log)
   - [Application 3.3: Pseudonyms, data minimisation and the access log](#application-33-pseudonyms-data-minimisation-and-the-access-log)
5. [Weekly project: User test session: Improving the CDSS prototype with feedback](#weekly-project-user-test-session-improving-the-cdss-prototype-with-feedback)
6. [Fix prompt](#fix-prompt)

## Working with a prompt

| Step | What to do |
|---|---|
| 1. Copy | Copy the prompt and send it to an AI tool: Gemini in Google Colab, or ChatGPT, Claude, Copilot or Gemini in another tab of the browser. |
| 2. Paste and run | Paste the code of the AI tool into the empty cell below the prompt in the Python notebook and run it. The code downloads its data itself. |
| 3. Check | Run the check cell. It prints whether the result is right. |
| 4. Fix | If the code stops with an error or the check cell prints *not yet*, send the fix prompt. If the result is still not right, open and run the *Ready code* cell. |
| 5. Explain and record | Ask the AI tool to explain the code in plain words, and write the tool, the prompt and what was checked in your AI usage log. |

## Stop 1: The AF model of the prototype and its web interface

### Application 1.1: The AF model of the prototype: AF minute by minute from RR intervals

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-10/NB10_clinical_decision_support.ipynb#scrollTo=stop-1-1-prompt) · [Topic 1 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-10/lecture.html#topic-1)

#### Prompt 1.1: Four numbers, a model and a threshold

```text
Write an application in Python that runs in a single code cell.
1. Download the header (.hea), beat (.qrs) and rhythm annotation (.atr) files of the 25 records of
the MIT-BIH Atrial Fibrillation Database (AFDB) on PhysioNet into the folder afdb; do not download
the files again if they are there. The numbers and sets of the records are:
- Training: 00735, 03665, 04048, 04126, 04746, 05091, 05261, 06453, 07162, 07859, 07879, 08215,
08405, 08434 and 08455
- Validation: 04043, 04908, 06995, 08219 and 08378
- Test: 04015, 04936, 05121, 06426 and 07910
The address of a file is built from the number of the record and the extension of the file; for
example, the beat file of record 04015 is at this address:
https://physionet.org/files/afdb/1.0.0/04015.qrs
The files are in the WFDB format of PhysioNet, with 250 samples per second. Each annotation in the
beat file is a beat found by the recorder. In the rhythm annotations, the places where the rhythm
changes are marked with the texts (AFIB, (AFL, (J and (N; an AF episode lasts from an (AFIB
annotation to the next rhythm annotation or, when there is none, to the last beat.
2. Split each record into windows of 60 seconds starting at the first beat; the last window starts
at least 60 seconds before the last beat. In each window, take the RR intervals (the time between
two consecutive beats, in seconds) whose second beat lies in the window. Leave out the minutes with
fewer than 20 intervals or with an interval longer than 3 seconds. A minute counts as AF (1) when
more than half of it lies inside AF episodes, and 0 otherwise.
3. Compute four numbers for each minute: heart rate = 60 / mean interval; CV = standard deviation of
the intervals (with n − 1) / mean interval; RMSSD/RR = square root of the mean of the squared
successive differences / mean interval; pNN50 = share of the successive differences larger than 0.05
seconds in absolute value.
4. Model (version 1.0): fit a logistic regression on the minutes of the training records (C = 1 for
the regularisation). The inputs are the heart rate, the natural logarithm of CV, the natural
logarithm of RMSSD/RR and pNN50; turn each input into a z value with the mean and standard deviation
of the training minutes.
5. Threshold: on the validation minutes, find the highest threshold from 0.05 to 0.95 in steps of
0.01 for which the probability of at least 95 percent of the AF minutes is equal to or above the
threshold. Store the threshold as threshold and the AUC on the validation minutes as auc_validation.
6. The minutes whose probability is equal to or above the threshold give an alarm; taking the
minutes in order, consecutive alarm minutes form an alarm episode. An episode without any AF minute
is a false alarm episode. For each validation record, count the alarm episodes and the false alarm
episodes, and print a table with one row per record.
```

**Expected result.** The threshold lies between 0.30 and 0.45, and the AUC on the validation records between 0.93 and 0.96 (threshold and auc_validation; 0.37 and 0.945 in the code of the course).

### Application 1.2: The model file, its fingerprint and a web interface with Streamlit

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-10/NB10_clinical_decision_support.ipynb#scrollTo=stop-1-2-prompt) · [Topic 2 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-10/lecture.html#topic-2)

#### Prompt 1.2: A web interface that reads the model file

```text
Write an application in Python that runs in a single code cell. The cell also saves a web interface
written with Streamlit to a file named app_af.py.
1. Download the header (.hea), beat (.qrs) and rhythm annotation (.atr) files of the 25 records of
the MIT-BIH Atrial Fibrillation Database (AFDB) on PhysioNet into the folder afdb; do not download
the files again if they are there. The numbers and sets of the records are:
- Training: 00735, 03665, 04048, 04126, 04746, 05091, 05261, 06453, 07162, 07859, 07879, 08215,
08405, 08434 and 08455
- Validation: 04043, 04908, 06995, 08219 and 08378
- Test: 04015, 04936, 05121, 06426 and 07910
The address of a file is built from the number of the record and the extension of the file; for
example, the beat file of record 04015 is at this address:
https://physionet.org/files/afdb/1.0.0/04015.qrs
The files are in the WFDB format of PhysioNet, with 250 samples per second. Each annotation in the
beat file is a beat found by the recorder. In the rhythm annotations, the places where the rhythm
changes are marked with the texts (AFIB, (AFL, (J and (N; an AF episode lasts from an (AFIB
annotation to the next rhythm annotation or, when there is none, to the last beat.
2. Split each record into windows of 60 seconds starting at the first beat; the last window starts
at least 60 seconds before the last beat. In each window, take the RR intervals (the time between
two consecutive beats, in seconds) whose second beat lies in the window. Leave out the minutes with
fewer than 20 intervals or with an interval longer than 3 seconds. A minute counts as AF (1) when
more than half of it lies inside AF episodes, and 0 otherwise. Compute four numbers for each minute:
heart rate = 60 / mean interval; CV = standard deviation of the intervals (with n − 1) / mean
interval; RMSSD/RR = square root of the mean of the squared successive differences / mean interval;
pNN50 = share of the successive differences larger than 0.05 seconds in absolute value. Model
(version 1.0): fit a logistic regression on the minutes of the training records (C = 1 for the
regularisation). The inputs are the heart rate, the natural logarithm of CV, the natural logarithm
of RMSSD/RR and pNN50; turn each input into a z value with the mean and standard deviation of the
training minutes. Threshold: on the validation minutes, find the highest threshold from 0.05 to 0.95
in steps of 0.01 for which the probability of at least 95 percent of the AF minutes is equal to or
above the threshold.
3. Write the model to a JSON file named af_model_v1.0.0.json. The dictionary in the file has these
keys: name ("AF from RR intervals"), version ("1.0.0"), features (["hr", "cv", "rmssd", "pnn50"]),
mean and sd (the mean and standard deviation of each number in the training minutes; of the
logarithm for cv and rmssd), coef (the coefficient of each number), intercept and threshold. Sort
the keys alphabetically and compute the SHA-256 digest (64 hexadecimal digits) of the text of the
file.
4. For each validation and test record, write the beat times to a CSV file in the folder beats,
named after the number of the record (for example beats/beats_08219.csv), as the column time_s.
5. Web interface: the interface reads the file af_model_v1.0.0.json. A selection list in the sidebar
shows the numbers of the records in the folder beats; the sidebar also shows the version and
threshold of the model and the first 12 digits of the SHA-256 digest of the file. Compute the
minutes and the four numbers from the beat times of the selected record as above, and the
probability with the mean, standard deviation, coefficients and intercept in the model file. The
minutes whose probability is equal to or above the threshold give an alarm; taking the minutes in
order, consecutive alarm minutes form an alarm episode.
6. Show three large numbers (metrics) on the page, in this order: "AF burden" (the percentage of
alarm minutes, with one decimal and the % sign), "Alarm episodes" and "Reviewed minutes". Below
them, show the probability of each minute with the threshold in a line chart and the alarm episodes
in a table. Add a note to the page saying that this is a prototype of the course and not for
clinical use.
```

**Expected result.** The page runs without an error, and when record 08219 is chosen in the side bar, its first metric shows an AF burden of 62.4 percent (app_af.py; 62.4 percent in the code of the course as well).

## Stop 2: Linking the prototype to the workflow: The FHIR report, the prediction service and the mini project

### Application 2.1: The report as HL7 FHIR resources

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-10/NB10_clinical_decision_support.ipynb#scrollTo=stop-2-1-prompt) · [Topic 3 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-10/lecture.html#topic-3)

#### Prompt 2.1: The four resources of the report

```text
Write an application in Python that runs in a single code cell.
1. Download the header (.hea), beat (.qrs) and rhythm annotation (.atr) files of the 25 records of
the MIT-BIH Atrial Fibrillation Database (AFDB) on PhysioNet into the folder afdb; do not download
the files again if they are there. The numbers and sets of the records are:
- Training: 00735, 03665, 04048, 04126, 04746, 05091, 05261, 06453, 07162, 07859, 07879, 08215,
08405, 08434 and 08455
- Validation: 04043, 04908, 06995, 08219 and 08378
- Test: 04015, 04936, 05121, 06426 and 07910
The address of a file is built from the number of the record and the extension of the file; for
example, the beat file of record 04015 is at this address:
https://physionet.org/files/afdb/1.0.0/04015.qrs
The files are in the WFDB format of PhysioNet, with 250 samples per second. Each annotation in the
beat file is a beat found by the recorder. In the rhythm annotations, the places where the rhythm
changes are marked with the texts (AFIB, (AFL, (J and (N; an AF episode lasts from an (AFIB
annotation to the next rhythm annotation or, when there is none, to the last beat.
2. Split each record into windows of 60 seconds starting at the first beat; the last window starts
at least 60 seconds before the last beat. In each window, take the RR intervals (the time between
two consecutive beats, in seconds) whose second beat lies in the window. Leave out the minutes with
fewer than 20 intervals or with an interval longer than 3 seconds. A minute counts as AF (1) when
more than half of it lies inside AF episodes, and 0 otherwise. Compute four numbers for each minute:
heart rate = 60 / mean interval; CV = standard deviation of the intervals (with n − 1) / mean
interval; RMSSD/RR = square root of the mean of the squared successive differences / mean interval;
pNN50 = share of the successive differences larger than 0.05 seconds in absolute value. Model
(version 1.0): fit a logistic regression on the minutes of the training records (C = 1 for the
regularisation). The inputs are the heart rate, the natural logarithm of CV, the natural logarithm
of RMSSD/RR and pNN50; turn each input into a z value with the mean and standard deviation of the
training minutes. Threshold: on the validation minutes, find the highest threshold from 0.05 to 0.95
in steps of 0.01 for which the probability of at least 95 percent of the AF minutes is equal to or
above the threshold.
3. Write the model to a JSON file named af_model_v1.0.0.json. The dictionary in the file has these
keys: name ("AF from RR intervals"), version ("1.0.0"), features (["hr", "cv", "rmssd", "pnn50"]),
mean and sd (the mean and standard deviation of each number in the training minutes; of the
logarithm for cv and rmssd), coef (the coefficient of each number), intercept and threshold. Sort
the keys alphabetically and compute the SHA-256 digest (64 hexadecimal digits) of the text of the
file. Store the digest as digest.
4. Compute the probabilities in all minutes of test record 07910 and store the result in a
dictionary named result: start ("2026-11-17T21:00:00+03:00"), end ("2026-11-18T07:00:00+03:00"),
burden_percent (the percentage of alarm minutes among the reviewed minutes, with one decimal) and
text (a short sentence in English giving the AF burden, the number of reviewed minutes and the
number of alarm episodes).
5. Make a Bundle resource that follows the rules of HL7 FHIR R4 and store it as bundle: resourceType
"Bundle", type "collection" and four resources in the list entry. The fullUrl of each entry is built
by adding the type and the identifier of the resource to http://example.org/fhir/ (for example
http://example.org/fhir/Device/af-rr). Each reference is an object with a field reference (for
example {"reference": "Patient/AFDB-07910"}). The resources are:
- Device (id "af-rr"): the name of the model in deviceName, its version in version, and "SHA-256 "
with the digest of the file in note.
- Observation (id "af-burden"): status "preliminary", code text "AF burden", subject
"Patient/AFDB-07910", the value burden_percent of the dictionary result in valueQuantity with unit
"%", system "http://unitsofmeasure.org" and code "%", device "Device/af-rr", and the start and end
of the dictionary result in effectivePeriod.
- DiagnosticReport (id "af-report"): status "preliminary", the same subject, the current time as
issued (ISO 8601, with the time zone), "Observation/af-burden" in the list result and the text of
the dictionary result as conclusion.
- Provenance (id "af-provenance"): target "DiagnosticReport/af-report", the current time as
recorded, and an item in the list agent with the type text "author" and the reference who
"Device/af-rr".
6. Print the bundle as indented JSON.
```

**Expected result.** The Bundle consists of a Device, an Observation, a DiagnosticReport and a Provenance, every reference resolves, and the preliminary Observation carries the AF burden with a UCUM unit (bundle and result; 13.7 percent in the code of the course).

### Application 2.2: A real-time prediction service

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-10/NB10_clinical_decision_support.ipynb#scrollTo=stop-2-2-prompt) · [Topic 4 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-10/lecture.html#topic-4)

#### Prompt 2.2: A prediction service and its first request

```text
Write an application in Python that runs in a single code cell.
1. Download the header (.hea), beat (.qrs) and rhythm annotation (.atr) files of the 25 records of
the MIT-BIH Atrial Fibrillation Database (AFDB) on PhysioNet into the folder afdb; do not download
the files again if they are there. The numbers and sets of the records are:
- Training: 00735, 03665, 04048, 04126, 04746, 05091, 05261, 06453, 07162, 07859, 07879, 08215,
08405, 08434 and 08455
- Validation: 04043, 04908, 06995, 08219 and 08378
- Test: 04015, 04936, 05121, 06426 and 07910
The address of a file is built from the number of the record and the extension of the file; for
example, the beat file of record 04015 is at this address:
https://physionet.org/files/afdb/1.0.0/04015.qrs
The files are in the WFDB format of PhysioNet, with 250 samples per second. Each annotation in the
beat file is a beat found by the recorder. In the rhythm annotations, the places where the rhythm
changes are marked with the texts (AFIB, (AFL, (J and (N; an AF episode lasts from an (AFIB
annotation to the next rhythm annotation or, when there is none, to the last beat.
2. Split each record into windows of 60 seconds starting at the first beat; the last window starts
at least 60 seconds before the last beat. In each window, take the RR intervals (the time between
two consecutive beats, in seconds) whose second beat lies in the window. Leave out the minutes with
fewer than 20 intervals or with an interval longer than 3 seconds. A minute counts as AF (1) when
more than half of it lies inside AF episodes, and 0 otherwise. Compute four numbers for each minute:
heart rate = 60 / mean interval; CV = standard deviation of the intervals (with n − 1) / mean
interval; RMSSD/RR = square root of the mean of the squared successive differences / mean interval;
pNN50 = share of the successive differences larger than 0.05 seconds in absolute value. Model
(version 1.0): fit a logistic regression on the minutes of the training records (C = 1 for the
regularisation). The inputs are the heart rate, the natural logarithm of CV, the natural logarithm
of RMSSD/RR and pNN50; turn each input into a z value with the mean and standard deviation of the
training minutes. Threshold: on the validation minutes, find the highest threshold from 0.05 to 0.95
in steps of 0.01 for which the probability of at least 95 percent of the AF minutes is equal to or
above the threshold.
3. Write the model to a JSON file named af_model_v1.0.0.json. The dictionary in the file has these
keys: name ("AF from RR intervals"), version ("1.0.0"), features (["hr", "cv", "rmssd", "pnn50"]),
mean and sd (the mean and standard deviation of each number in the training minutes; of the
logarithm for cv and rmssd), coef (the coefficient of each number), intercept and threshold. Sort
the keys alphabetically and compute the SHA-256 digest (64 hexadecimal digits) of the text of the
file. Store the digest as digest.
4. Write a prediction function: it takes a request with the fields patient_id and beat_times_s (beat
times, seconds), computes the minutes, the four numbers and the probabilities as above, and returns
an answer with these fields: patient_id, model (the name of the model), version, sha256 (the digest
of the file), minutes (the number of reviewed minutes), alarm_minutes, burden_percent (with one
decimal) and episodes (for each alarm episode its start in seconds, start_s, and its length in
minutes, minutes). When beat_times_s is missing or cannot be read, the function returns the reason
for the error.
5. Write a prediction service with the web server of the standard library of Python: read the body
of a POST /predict request as JSON, compute the answer with the prediction function and send it back
as JSON. A request to another address gets the status code 404, and a request that cannot be read
gets 400. Start the server only at the address 127.0.0.1 of this computer, on a free port and in a
separate thread.
6. Send the service a request with "AFDB-07910" as patient_id and the beat times of record 07910 as
beat_times_s. Do not use a proxy server, so that the request does not leave the computer. Store the
answer as service_answer and print its fields except episodes. Stop the server at the end.
```

**Expected result.** The service returns an AF burden of 13.7 percent, 3 alarm episodes and the fingerprint of the model for record 07910 (service_answer and digest; episodes of 4, 29 and 49 minutes in the code of the course).

### Application 2.3: Mini project: AF detection CDSS: Upload an ECG → the model predicts → SHAP shows the explanation → a report is produced

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-10/NB10_clinical_decision_support.ipynb#scrollTo=stop-2-3-prompt) · [Topic 5 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-10/lecture.html#topic-5)

#### Prompt 2.3: From an uploaded ECG to the alarm episodes and the explanation

```text
Write an application in Python that runs in a single code cell.
1. Download the header (.hea), beat (.qrs) and rhythm annotation (.atr) files of the 25 records of
the MIT-BIH Atrial Fibrillation Database (AFDB) on PhysioNet into the folder afdb; do not download
the files again if they are there. The numbers and sets of the records are:
- Training: 00735, 03665, 04048, 04126, 04746, 05091, 05261, 06453, 07162, 07859, 07879, 08215,
08405, 08434 and 08455
- Validation: 04043, 04908, 06995, 08219 and 08378
- Test: 04015, 04936, 05121, 06426 and 07910
The address of a file is built from the number of the record and the extension of the file; for
example, the beat file of record 04015 is at this address:
https://physionet.org/files/afdb/1.0.0/04015.qrs
The files are in the WFDB format of PhysioNet, with 250 samples per second. Each annotation in the
beat file is a beat found by the recorder. In the rhythm annotations, the places where the rhythm
changes are marked with the texts (AFIB, (AFL, (J and (N; an AF episode lasts from an (AFIB
annotation to the next rhythm annotation or, when there is none, to the last beat.
2. Split each record into windows of 60 seconds starting at the first beat; the last window starts
at least 60 seconds before the last beat. In each window, take the RR intervals (the time between
two consecutive beats, in seconds) whose second beat lies in the window. Leave out the minutes with
fewer than 20 intervals or with an interval longer than 3 seconds. A minute counts as AF (1) when
more than half of it lies inside AF episodes, and 0 otherwise. Compute four numbers for each minute:
heart rate = 60 / mean interval; CV = standard deviation of the intervals (with n − 1) / mean
interval; RMSSD/RR = square root of the mean of the squared successive differences / mean interval;
pNN50 = share of the successive differences larger than 0.05 seconds in absolute value. Model
(version 1.0): fit a logistic regression on the minutes of the training records (C = 1 for the
regularisation). The inputs are the heart rate, the natural logarithm of CV, the natural logarithm
of RMSSD/RR and pNN50; turn each input into a z value with the mean and standard deviation of the
training minutes. Threshold: on the validation minutes, find the highest threshold from 0.05 to 0.95
in steps of 0.01 for which the probability of at least 95 percent of the AF minutes is equal to or
above the threshold.
3. Also download the signal file of record 08219 into the folder afdb (about 27.6 MB; do not
download it again if it is there):
https://physionet.org/files/afdb/1.0.0/08219.dat
The file is in the WFDB format: two ECG signals, 250 samples per second and 12-bit values in the
format 212; 200 units are 1 mV. Read the second signal between the 10,800th and the 14,400th second
from the start of the record in millivolts, write it to the file ecg_08219_0300.csv as a single
column named mV with three decimals, and read the file again: this is the uploaded ECG.
4. In the uploaded ECG, find the R peaks with these steps: a band-pass Butterworth filter of order 2
from 5 to 15 Hz (applied forwards and backwards, with zero phase); the square of the slope (per
second) of the filtered signal; a moving average over 150 ms; peaks whose height exceeds 0.3 times
the 99th percentile of this average and that are at least 250 ms apart. Move each peak to the
largest absolute value of the filtered signal within 75 ms. Add 10,800 seconds to the times of the
peaks.
5. Compute the minutes and the four numbers from these beat times; the AF episodes come from the
rhythm annotations of record 08219. Compute the probability of each minute with version 1.0, store
the table with the start second of the minutes (start_s), the four numbers, the AF value and the
probability as upload_minutes, and print the alarm episodes with their start hours and lengths.
6. For the minute whose start is closest to second 12,168 (3.38 hours), compute the contribution of
each number: the contribution is the z value of the number times its coefficient (the z value of the
logarithm for CV and RMSSD/RR). Store the contributions in a dictionary named contributions with the
names of the numbers, the intercept of the model as intercept and the probability of the minute as
p_minute; print the sum of the contributions and the intercept, and the probability.
```

**Expected result.** Between 50 and 60 minutes of the uploaded hour are analysed, and the contributions with the intercept give the log-odds of a minute (upload_minutes, contributions, intercept and p_minute; 56 minutes, and for the minute at 3.38 hours a log-odds of 4.02 and a probability of 0.982 in the code of the course).

## Stop 3: Versions, the decision of the physician and data privacy

### Application 3.1: Versions: The sample entropy and version 1.1

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-10/NB10_clinical_decision_support.ipynb#scrollTo=stop-3-1-prompt) · [Topic 6 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-10/lecture.html#topic-6)

#### Prompt 3.1: Version 1.1 and the comparison of the two versions

```text
Write an application in Python that runs in a single code cell.
1. Download the header (.hea), beat (.qrs) and rhythm annotation (.atr) files of the 25 records of
the MIT-BIH Atrial Fibrillation Database (AFDB) on PhysioNet into the folder afdb; do not download
the files again if they are there. The numbers and sets of the records are:
- Training: 00735, 03665, 04048, 04126, 04746, 05091, 05261, 06453, 07162, 07859, 07879, 08215,
08405, 08434 and 08455
- Validation: 04043, 04908, 06995, 08219 and 08378
- Test: 04015, 04936, 05121, 06426 and 07910
The address of a file is built from the number of the record and the extension of the file; for
example, the beat file of record 04015 is at this address:
https://physionet.org/files/afdb/1.0.0/04015.qrs
The files are in the WFDB format of PhysioNet, with 250 samples per second. Each annotation in the
beat file is a beat found by the recorder. In the rhythm annotations, the places where the rhythm
changes are marked with the texts (AFIB, (AFL, (J and (N; an AF episode lasts from an (AFIB
annotation to the next rhythm annotation or, when there is none, to the last beat.
2. Split each record into windows of 60 seconds starting at the first beat; the last window starts
at least 60 seconds before the last beat. In each window, take the RR intervals (the time between
two consecutive beats, in seconds) whose second beat lies in the window. Leave out the minutes with
fewer than 20 intervals or with an interval longer than 3 seconds. A minute counts as AF (1) when
more than half of it lies inside AF episodes, and 0 otherwise. Compute four numbers for each minute:
heart rate = 60 / mean interval; CV = standard deviation of the intervals (with n − 1) / mean
interval; RMSSD/RR = square root of the mean of the squared successive differences / mean interval;
pNN50 = share of the successive differences larger than 0.05 seconds in absolute value. Also compute
the sample entropy of each minute (m = 1 interval, tolerance r = 0.03 seconds): B is the number of
pairs of intervals, among all intervals of the minute except the last, that differ by at most r (an
interval is not compared with itself, and each pair is counted once). A is the number of pairs among
all runs of two consecutive intervals in which both the first and the second intervals differ by at
most r. The sample entropy is ln(B / A); use 1 instead of A when A is zero, and the natural
logarithm of the number of intervals in the minute when B is zero.
3. Model (version 1.0): fit a logistic regression on the minutes of the training records (C = 1 for
the regularisation). The inputs are the heart rate, the natural logarithm of CV, the natural
logarithm of RMSSD/RR and pNN50; turn each input into a z value with the mean and standard deviation
of the training minutes. Threshold: on the validation minutes, find the highest threshold from 0.05
to 0.95 in steps of 0.01 for which the probability of at least 95 percent of the AF minutes is equal
to or above the threshold. Then fit version 1.1 in the same way; the only difference is that the
sample entropy (as it is, without a logarithm) is added to the inputs. Choose the threshold of
version 1.1 with the same rule and store it as threshold_11.
4. The minutes whose probability is equal to or above the threshold give an alarm; taking the
minutes in order, consecutive alarm minutes form an alarm episode. An episode without any AF minute
is a false alarm episode. Compare the two versions side by side in a table, first on the validation
minutes and then on the test minutes: AUC, sensitivity, specificity, positive predictive value,
alarm episodes and false alarm episodes (count the episodes in each record separately and add them
up). Store the total number of false alarm episodes of version 1.1 in the validation records as
false_11.
```

**Expected result.** The threshold of version 1.1 lies between 0.20 and 0.35, and the false alarm episodes of the validation records fall below 99 (threshold_11 and false_11; 0.28 and 69 in the code of the course).

### Application 3.2: The physician decides: Alarm episodes, automation bias and the decision log

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-10/NB10_clinical_decision_support.ipynb#scrollTo=stop-3-2-prompt) · [Topic 7 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-10/lecture.html#topic-7)

#### Prompt 3.2: The decision log and confirmations without the strip

```text
Write an application in Python that runs in a single code cell.
1. Download the header (.hea), beat (.qrs) and rhythm annotation (.atr) files of the 25 records of
the MIT-BIH Atrial Fibrillation Database (AFDB) on PhysioNet into the folder afdb; do not download
the files again if they are there. The numbers and sets of the records are:
- Training: 00735, 03665, 04048, 04126, 04746, 05091, 05261, 06453, 07162, 07859, 07879, 08215,
08405, 08434 and 08455
- Validation: 04043, 04908, 06995, 08219 and 08378
- Test: 04015, 04936, 05121, 06426 and 07910
The address of a file is built from the number of the record and the extension of the file; for
example, the beat file of record 04015 is at this address:
https://physionet.org/files/afdb/1.0.0/04015.qrs
The files are in the WFDB format of PhysioNet, with 250 samples per second. Each annotation in the
beat file is a beat found by the recorder. In the rhythm annotations, the places where the rhythm
changes are marked with the texts (AFIB, (AFL, (J and (N; an AF episode lasts from an (AFIB
annotation to the next rhythm annotation or, when there is none, to the last beat.
2. Split each record into windows of 60 seconds starting at the first beat; the last window starts
at least 60 seconds before the last beat. In each window, take the RR intervals (the time between
two consecutive beats, in seconds) whose second beat lies in the window. Leave out the minutes with
fewer than 20 intervals or with an interval longer than 3 seconds. A minute counts as AF (1) when
more than half of it lies inside AF episodes, and 0 otherwise. Compute four numbers for each minute:
heart rate = 60 / mean interval; CV = standard deviation of the intervals (with n − 1) / mean
interval; RMSSD/RR = square root of the mean of the squared successive differences / mean interval;
pNN50 = share of the successive differences larger than 0.05 seconds in absolute value. Model
(version 1.0): fit a logistic regression on the minutes of the training records (C = 1 for the
regularisation). The inputs are the heart rate, the natural logarithm of CV, the natural logarithm
of RMSSD/RR and pNN50; turn each input into a z value with the mean and standard deviation of the
training minutes. Threshold: on the validation minutes, find the highest threshold from 0.05 to 0.95
in steps of 0.01 for which the probability of at least 95 percent of the AF minutes is equal to or
above the threshold.
3. Write the model to a JSON file named af_model_v1.0.0.json. The dictionary in the file has these
keys: name ("AF from RR intervals"), version ("1.0.0"), features (["hr", "cv", "rmssd", "pnn50"]),
mean and sd (the mean and standard deviation of each number in the training minutes; of the
logarithm for cv and rmssd), coef (the coefficient of each number), intercept and threshold. Sort
the keys alphabetically and compute the SHA-256 digest (64 hexadecimal digits) of the text of the
file. Store the digest as digest.
4. The minutes whose probability is equal to or above the threshold give an alarm; taking the
minutes in order, consecutive alarm minutes form an alarm episode. An episode without any AF minute
is a false alarm episode. Store all alarm episodes of the validation records in a table for the
physician to review, named review, with these columns: record, start_h (the start of the first
minute of the episode, in hours), minutes (the number of minutes of the episode), highest_p (the
highest probability in the episode), af_minutes (the AF minutes in the episode) and false (True when
the episode has no AF minute).
5. Assume that the physician opens the ECG strip of every episode and decides as the annotation
does: an episode with AF minutes gets the decision "confirmed", an episode without them "rejected";
the reason is "irregular RR without P waves" or "not AF", respectively.
6. For each decision make a row with these fields: time (the time of the decision, ISO 8601 with the
time zone), record, start_h, decision, reason, physician ("dr-demo"), version (the version of the
model) and sha256 (the digest of the file). Write the rows to the file decision_log.csv and store
the table as decision_log.
7. Print the share of rejected episodes for each record. Also compute how many false alarm episodes
would be confirmed if the physician opened the strips only of the episodes whose highest probability
is below 0.9 and confirmed the others without a strip, and store this number as blind_confirmed.
```

**Expected result.** The decision log holds one row for every alarm episode, the rejected episodes are as many as the false ones, and the false episodes confirmed without the strip are counted correctly (review, decision_log and blind_confirmed; 178 decisions, 99 rejections and 32 episodes in the code of the course).

### Application 3.3: Pseudonyms, data minimisation and the access log

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-10/NB10_clinical_decision_support.ipynb#scrollTo=stop-3-3-prompt) · [Topic 9 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-10/lecture.html#topic-9)

#### Prompt 3.3: The pseudonymous and minimised request

```text
Write an application in Python that runs in a single code cell.
1. Download the header and beat files of record 07910 of the MIT-BIH Atrial Fibrillation Database
(AFDB) on PhysioNet into the folder afdb; do not download the files again if they are there. The
beat file is at this address; the address of the header file is the same, only with the extension
.hea:
https://physionet.org/files/afdb/1.0.0/07910.qrs
The files are in the WFDB format of PhysioNet, with 250 samples per second. Each annotation in the
beat file is a beat; read the beat times in seconds.
2. Make a dictionary that imitates a file exported by the central station and carries made-up
identity data, and store it as export. Its fields are: name ("Sample Patient"), national_id
("12345678901"), birth_date ("1950-03-14"), ward ("Cardiology, telemetry"), bed ("T-4"),
recording_start ("2026-11-17T21:00:00+03:00") and beats_unix_s (the Unix times obtained by adding
1763402400 to the beat times, with three decimals).
3. Use the bytes of the text course-example-key as the key and store them as KEY. Make the pseudonym
of the patient by putting "P-" in front of the first 12 hexadecimal digits of the HMAC-SHA256 digest
of national_id computed with this key, and store it as pseudonym.
4. Make the request of the service with only two fields: the pseudonym as patient_id and the beat
times in seconds relative to the first beat (with three decimals) as beat_times_s. Store the request
as service_request.
5. Write a check that searches a text for direct identifiers: the name in the export, 11 digits in a
row and a date in the form year-month-day starting with 19 or 20 (for example 1950-03-14). Scan the
JSON text of the request and the JSON text of the identity fields of the export (the fields other
than beats_unix_s) with this check, and print the two results side by side.
```

**Expected result.** The request carries only the pseudonym and the beat times from zero, and the check finds no identifier in it (service_request, export and KEY; the pseudonym P-00855e31e93e and 36,599 beat times in the code of the course).

## Weekly project: User test session: Improving the CDSS prototype with feedback

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-10/NB10_clinical_decision_support.ipynb#scrollTo=project)

```text
Write an application in Python that runs in a single code cell.
1. Download the header (.hea), beat (.qrs) and rhythm annotation (.atr) files of the 25 records of
the MIT-BIH Atrial Fibrillation Database (AFDB) on PhysioNet into the folder afdb; do not download
the files again if they are there. The numbers and sets of the records are:
- Training: 00735, 03665, 04048, 04126, 04746, 05091, 05261, 06453, 07162, 07859, 07879, 08215,
08405, 08434 and 08455
- Validation: 04043, 04908, 06995, 08219 and 08378
- Test: 04015, 04936, 05121, 06426 and 07910
The address of a file is built from the number of the record and the extension of the file; for
example, the beat file of record 04015 is at this address:
https://physionet.org/files/afdb/1.0.0/04015.qrs
The files are in the WFDB format of PhysioNet, with 250 samples per second. Each annotation in the
beat file is a beat found by the recorder. In the rhythm annotations, the places where the rhythm
changes are marked with the texts (AFIB, (AFL, (J and (N; an AF episode lasts from an (AFIB
annotation to the next rhythm annotation or, when there is none, to the last beat.
2. Split each record into windows of 60 seconds starting at the first beat; the last window starts
at least 60 seconds before the last beat. In each window, take the RR intervals (the time between
two consecutive beats, in seconds) whose second beat lies in the window. Leave out the minutes with
fewer than 20 intervals or with an interval longer than 3 seconds. A minute counts as AF (1) when
more than half of it lies inside AF episodes, and 0 otherwise. Compute four numbers for each minute:
heart rate = 60 / mean interval; CV = standard deviation of the intervals (with n − 1) / mean
interval; RMSSD/RR = square root of the mean of the squared successive differences / mean interval;
pNN50 = share of the successive differences larger than 0.05 seconds in absolute value. Also compute
the sample entropy of each minute (m = 1 interval, tolerance r = 0.03 seconds): B is the number of
pairs of intervals, among all intervals of the minute except the last, that differ by at most r (an
interval is not compared with itself, and each pair is counted once). A is the number of pairs among
all runs of two consecutive intervals in which both the first and the second intervals differ by at
most r. The sample entropy is ln(B / A); use 1 instead of A when A is zero, and the natural
logarithm of the number of intervals in the minute when B is zero.
3. Model (version 1.0): fit a logistic regression on the minutes of the training records (C = 1 for
the regularisation). The inputs are the heart rate, the natural logarithm of CV, the natural
logarithm of RMSSD/RR and pNN50; turn each input into a z value with the mean and standard deviation
of the training minutes. Threshold: on the validation minutes, find the highest threshold from 0.05
to 0.95 in steps of 0.01 for which the probability of at least 95 percent of the AF minutes is equal
to or above the threshold. Then fit version 1.1 in the same way; the only difference is that the
sample entropy (as it is, without a logarithm) is added to the inputs. Choose the threshold of
version 1.1 with the same rule. Write each model to a JSON file (af_model_v1.0.0.json and
af_model_v1.1.0.json). The dictionary in the file has these keys: name ("AF from RR intervals"),
version ("1.0.0" or "1.1.0"), features (the names of the numbers: hr, cv, rmssd, pnn50 and, in
version 1.1, sampen), mean and sd (the mean and standard deviation of each number in the training
minutes; of the logarithm for cv and rmssd), coef (the coefficient of each number), intercept and
threshold. Sort the keys alphabetically and compute the SHA-256 digest (64 hexadecimal digits) of
the text of each file.
4. Download the patient table and the event table of the telemetry ward of the virtual clinic; do
not download the files again if they are there. The tables are at these addresses:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/telemetry/ward.csv
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/telemetry/events.csv
Each row of the patient table is a patient (patient_id), and the column beats_file gives the path of
the beat file of the patient. The address of a beat file is built by adding this path to the end of
this address:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/
For example, the beat file of patient VC-0347 is at this address:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/telemetry/VC-0347_beats.csv
Download the four beat files. In the beat files, the column time_s gives the beat times in seconds
from the start of the recording at 08:00. Each row of the event table is a period: patient_id, event
(af or noise), start_s and end_s (seconds) and start_clock and end_clock (clock time). Compute the
minutes of each patient as above; the AF episodes come from the periods of the event table whose
event is af.
5. The minutes whose probability is equal to or above the threshold give an alarm; taking the
minutes in order, consecutive alarm minutes form an alarm episode. An episode without any AF minute
is a false alarm episode. For each version ("1.0.0" or "1.1.0" in the column version) and each
patient, collect the AF minutes, alarm minutes, alarm episodes (episodes), false alarm episodes and
false alarm minutes in a table and store it as workload. Make a decision row for each alarm episode
and write the rows to the file decision_log_ward.csv: "confirmed" when the episode has AF minutes,
"rejected" otherwise; the reason for a rejection is "premature atrial beats" for VC-0347 and
"electrode noise" for VC-0733.
6. Download the ECG of patient VC-0128 between 13:00 and 14:00:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/telemetry/VC-0128_ecg_1300.csv
The file has a single column named mV, with 250 samples per second. In this ECG, find the R peaks
with these steps: a band-pass Butterworth filter of order 2 from 5 to 15 Hz (applied forwards and
backwards, with zero phase); the square of the slope (per second) of the filtered signal; a moving
average over 150 ms; peaks whose height exceeds 0.3 times the 99th percentile of this average and
that are at least 250 ms apart. Move each peak to the largest absolute value of the filtered signal
within 75 ms, and add 18,000 seconds to the times of the peaks. Print how many of these beats lie
within 50 ms of a beat found by the recorder; compute the minutes of this hour and print the clock
time of the first alarm minute with version 1.1.
7. Compute the 24-hour result of patient VC-0128 with version 1.1 and store it as an HL7 FHIR R4
Bundle named case_report: resourceType "Bundle", type "collection" and, in this order in the list
entry, Device (the model, its version and the digest of its file), Observation (the AF burden, with
the unit % and the system http://unitsofmeasure.org), DiagnosticReport and Provenance. Write the
report after the approval of the cardiologist: the field status of the Observation and the
DiagnosticReport is "final", "Practitioner/dr-demo" is the performer in the DiagnosticReport and the
verifier in the Provenance, and the DiagnosticReport carries a conclusionCode with the SNOMED CT
code 49436004 (atrial fibrillation).
8. Improvement (version 1.2): keep the model and threshold of version 1.1, and show alarm episodes
with at most two minutes without an alarm between them as a single episode. Compare versions 1.1 and
1.2 on the validation records, on the ward and on the test records in terms of alarm episodes, false
alarm episodes and the share of the AF minutes that lie inside the shown episodes.
```

**Expected result.** The alarm episodes that the physician reviews in 24 hours are kept in the table workload, and the report of VC-0128 in the Bundle case_report (81 alarm episodes with version 1.0 and 15 with version 1.1 in the code of the course; the report is final).

## Fix prompt

If the code of a prompt stops with an error, or if the check cell prints *not yet*, send the text below to the AI tool. Replace the square brackets with the whole error message, or with the text of the check cell.

```text
The code you wrote did not give the expected result: [error message or text of the check cell].
Explain the cause of the problem in two sentences and write the whole code again, corrected.
```

---

*Prof. Dr. Utku Kose · Süleyman Demirel University · [utkukose.com](https://www.utkukose.com) · Content CC BY 4.0, code MIT.*
