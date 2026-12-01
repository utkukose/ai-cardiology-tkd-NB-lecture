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
Write an application that runs in a single code cell of Python.
1. The memory holds what the first cell of this part defined: RECORDS (the names of the 25 records
of the AFDB),
SET (the set of every record: training, validation or test), beats(record) (the times of the beats,
in seconds)
and af_episodes(record) (the start and end times of the AF episodes that the experts marked, in
seconds).
2. Cut every record into windows of one minute, starting at the first beat, and take in each window
the RR
intervals that end in that minute. Leave out minutes with fewer than 20 intervals or with an
interval longer
than 3 seconds. Let af be 1 when more than half of the minute lies in an AF episode, and 0
otherwise.
3. Compute four numbers for every minute: hr = 60 / mean interval, cv = standard deviation (ddof=1)
/ mean,
rmssd = the square root of the mean of the squared successive differences / mean, and pnn50 = the
share of
successive differences larger than 0.05 seconds.
4. Fit a LogisticRegression(max_iter=3000) on the training minutes: take the logarithm of cv and
rmssd, and turn
the four numbers into z-scores with the mean and the standard deviation of the training minutes.
5. On the validation minutes, choose the highest threshold between 0.05 and 0.95, in steps of 0.01,
that still
finds at least 95 percent of the AF minutes, and keep it as threshold. Keep the validation AUC as
auc_validation.
6. For every validation record, count the runs of consecutive alarm minutes, the alarm episodes, and
count
separately the episodes without a single AF minute, the false alarm episodes; print a table with one
row per record.
```

**Expected result.** The threshold lies between 0.30 and 0.45, and the AUC on the validation records between 0.93 and 0.96 (threshold and auc_validation; 0.37 and 0.945 in the code of the course).

### Application 1.2: The model file, its fingerprint and a web interface with Streamlit

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-10/NB10_clinical_decision_support.ipynb#scrollTo=stop-1-2-prompt) · [Topic 2 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-10/lecture.html#topic-2)

#### Prompt 1.2: A web interface that reads the model file

```text
Write a single code cell that writes a web interface with Streamlit; the cell starts with the line
%%writefile app_af.py.
1. The working folder holds the file af_model_v1.0.0.json: a JSON dictionary with the keys name,
version, features
(["hr", "cv", "rmssd", "pnn50"]), mean and sd (the mean and the standard deviation of each number),
coef (the
coefficient of each number), intercept and threshold. Read the file and compute the SHA-256 digest
of its text.
2. In the side bar, a selectbox lists the part RECORD of the files beats_RECORD.csv in the folder
beats. Their
column time_s holds the times of the beats in seconds. Write the version, the threshold and the
first 12 digits
of the SHA-256 digest in the side bar as well.
3. Cut the chosen record into windows of one minute, starting at the first beat; take in each window
the RR
intervals that end in that minute, and leave out minutes with fewer than 20 intervals or with an
interval longer
than 3 seconds.
4. For every minute compute hr = 60 / mean, cv = standard deviation (ddof=1) / mean, rmssd = the
square root of
the mean of the squared successive differences / mean, and pnn50 = the share of successive
differences larger
than 0.05 seconds. Take the logarithm of cv and rmssd, find the z-scores with mean and sd of the
file and compute
the probability as 1 / (1 + exp(−(intercept + coefficients · z))). Minutes whose probability is at
or above the
threshold are alarm minutes; consecutive alarm minutes form an alarm episode.
5. Show three st.metric in this order: "AF burden" (the percent of alarm minutes, with one decimal
and "%"),
"Alarm episodes" and "Minutes analysed". Below them, show the probability and the threshold with
st.line_chart
and the alarm episodes as a table.
```

**Expected result.** The page runs without an error, and when record 08219 is chosen in the side bar, its first metric shows an AF burden of 62.4 percent (app_af.py; 62.4 percent in the code of the course as well).

## Stop 2: Linking the prototype to the workflow: The FHIR report, the prediction service and the mini project

### Application 2.1: The report as HL7 FHIR resources

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-10/NB10_clinical_decision_support.ipynb#scrollTo=stop-2-1-prompt) · [Topic 3 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-10/lecture.html#topic-3)

#### Prompt 2.1: The four resources of the report

```text
Write an application that runs in a single code cell of Python.
1. The memory holds what the first cell of this part defined: model (a dictionary with the keys name
and version),
digest (the SHA-256 fingerprint of the model file, as text) and result (a dictionary with the keys
start, end,
burden_percent and text).
2. Build a Bundle dictionary that follows HL7 FHIR R4 and keep it as bundle: resourceType "Bundle",
type
"collection", four resources in the list entry; the fullUrl of each entry is
"http://example.org/fhir/Type/id".
3. Device (id "af-rr"): the name of the model in deviceName, its version in version, and "SHA-256 "
with the
fingerprint in note.
4. Observation (id "af-burden"): status "preliminary", code text "AF burden", subject
"Patient/AFDB-07910",
valueQuantity with the value result["burden_percent"], unit "%", system "http://unitsofmeasure.org"
and code "%",
the device reference "Device/af-rr", and effectivePeriod with start and end from result.
5. DiagnosticReport (id "af-report"): status "preliminary", the same subject, issued as the present
time (ISO 8601),
the reference "Observation/af-burden" in the list result, and result["text"] as conclusion.
6. Provenance (id "af-provenance"): target "DiagnosticReport/af-report", recorded as the present
time, and in the list
agent one element with the type text "author" and the who reference "Device/af-rr". Print the bundle
indented with json.dumps.
```

**Expected result.** The Bundle consists of a Device, an Observation, a DiagnosticReport and a Provenance, every reference resolves, and the preliminary Observation carries the AF burden with a UCUM unit (bundle; 13.7 percent in the code of the course).

### Application 2.2: A real-time prediction service

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-10/NB10_clinical_decision_support.ipynb#scrollTo=stop-2-2-prompt) · [Topic 4 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-10/lecture.html#topic-4)

#### Prompt 2.2: A prediction service and its first request

```text
Write an application that runs in a single code cell of Python.
1. The memory holds what the first cell of this part defined: the function predict(request, model,
digest)
(request is a dictionary with the keys patient_id and beat_times_s; the function returns the answer
as a
dictionary), model, digest and beats_07910 (the beat times of record 07910, in seconds, as a list).
2. Write a prediction service with http.server of the standard library of Python: Read the body of a
request
POST /predict as JSON, compute the answer with predict and send it back as JSON with the header
Content-Type
application/json. A request to another address gets the status code 404, and a request that cannot
be read 400.
3. Start the server as a ThreadingHTTPServer at 127.0.0.1 with the port 0 (a free port) in a thread.
4. Send the request {"patient_id": "AFDB-07910", "beat_times_s": beats_07910} to the service with
urllib.request;
use an opener built with urllib.request.build_opener(urllib.request.ProxyHandler({})) so that the
request stays on
this computer. Keep the answer as service_answer and print its fields except episodes. Stop the
server at the end with
server.shutdown().
```

**Expected result.** The service returns an AF burden of 13.7 percent, 3 alarm episodes and the fingerprint of the model for record 07910 (service_answer; episodes of 4, 29 and 49 minutes in the code of the course).

### Application 2.3: Mini project: AF detection CDSS: Upload an ECG → the model predicts → SHAP shows the explanation → a report is produced

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-10/NB10_clinical_decision_support.ipynb#scrollTo=stop-2-3-prompt) · [Topic 5 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-10/lecture.html#topic-5)

#### Prompt 2.3: From an uploaded ECG to the alarm episodes and the explanation

```text
Write an application that runs in a single code cell of Python.
1. The memory holds what the first cell of this part defined: r_peaks(signal, fs) (the sample
numbers of the R
peaks), minutes_of(beat_s, episodes, record) (the windows of one minute with the columns start_s, rr
and af_share),
four_numbers(rr), af_probability(model, table), alarm_episodes(alarm), af_episodes(record),
design(table, names),
model (with the keys features, mean, sd, coef, intercept and threshold), FS = 250 and
read_strip(record, start_s, seconds).
2. Read the third hour of the record with read_strip("08219", 10800, 3600), write the second signal
(column 1) with
three decimals into the file ecg_08219_0300.csv with a column mV, and read the file again: This is
the uploaded ECG.
3. Find the beats with r_peaks and add 10800 seconds. Compute the minutes with minutes_of(beats,
af_episodes("08219"), "08219"), their numbers with four_numbers and their probabilities with
af_probability; af is 1
when af_share is above 0.5. Keep the table as upload_minutes and print the alarm episodes with their
start in
hours and their length.
4. For the minute whose start is nearest to 3.38 hours, compute what each number adds: take the
logarithms with
design, find the z-score with model["mean"] and model["sd"], and multiply by the coefficient. Keep
the
contributions in a dictionary named contributions, and print their sum with the intercept and the
probability of the minute.
```

**Expected result.** Between 50 and 60 minutes of the uploaded hour are analysed, and the contributions with the intercept give the log-odds of a minute (upload_minutes and contributions; 56 minutes, and for the minute at 3.38 hours a log-odds of 4.02 and a probability of 0.982 in the code of the course).

## Stop 3: Versions, the decision of the physician and data privacy

### Application 3.1: Versions: The sample entropy and version 1.1

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-10/NB10_clinical_decision_support.ipynb#scrollTo=stop-3-1-prompt) · [Topic 6 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-10/lecture.html#topic-6)

#### Prompt 3.1: Version 1.1 and the comparison of the two versions

```text
Write an application that runs in a single code cell of Python.
1. The memory holds what the first cell of this part defined: the table minutes (for every minute
the columns
record, rr (the array of RR intervals), af, set, and hr, cv, rmssd, pnn50), the functions
sample_entropy(rr),
fit_model(names, version, training), af_probability(model, table), choose_threshold(p, y) and
by_record(table, p, threshold) (a table with the columns episodes and false_episodes for every
record), and model,
which is version 1.0.
2. Compute the sample entropy of every minute with sample_entropy, write it into the column sampen
and build the
training, validation and test tables again.
3. Fit version 1.1 with fit_model(["hr", "cv", "rmssd", "pnn50", "sampen"], "1.1.0", training);
choose its threshold
on the validation minutes with choose_threshold and keep it as threshold_11.
4. Compare the two versions side by side in one table, first on the validation and then on the test
minutes, with
the AUC, the sensitivity, the specificity, the positive predictive value, the alarm episodes and the
false alarm
episodes. Keep the number of false alarm episodes of version 1.1 on the validation records as
false_11.
```

**Expected result.** The threshold of version 1.1 lies between 0.20 and 0.35, and the false alarm episodes of the validation records fall below 99 (threshold_11 and false_11; 0.28 and 69 in the code of the course).

### Application 3.2: The physician decides: Alarm episodes, automation bias and the decision log

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-10/NB10_clinical_decision_support.ipynb#scrollTo=stop-3-2-prompt) · [Topic 7 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-10/lecture.html#topic-7)

#### Prompt 3.2: The decision log and confirmations without the strip

```text
Write an application that runs in a single code cell of Python.
1. The memory holds what the first cell of this part defined: the table review (the alarm episodes
of the validation
records: the columns record, start_h, minutes, highest_p, af_minutes and false; false is True when
the episode holds
no AF minute), model (with the key version) and digest (the fingerprint of the model file).
2. Assume that the physician opens the strip of every episode and decides as the annotation says: An
episode with
an AF minute gets the decision "confirmed", the others "rejected"; the reason is "irregular RR
without P waves" or
"not AF", in this order.
3. For every decision build a row with the fields time (ISO 8601, with the time zone), record,
start_h, decision,
reason, physician ("dr-demo"), version and sha256; write the rows into the file decision_log.csv and
keep the table as decision_log.
4. Print the share of rejected episodes of every record. Also: If the physician opened the strip
only of the episodes
whose highest probability is below 0.9 and confirmed the others without the strip, how many false
alarm episodes
would be confirmed? Keep the number as blind_confirmed and print it.
```

**Expected result.** The decision log holds one row for every alarm episode, the rejected episodes are as many as the false ones, and the false episodes confirmed without the strip are counted correctly (decision_log and blind_confirmed; 178 decisions, 99 rejections and 32 episodes in the code of the course).

### Application 3.3: Pseudonyms, data minimisation and the access log

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-10/NB10_clinical_decision_support.ipynb#scrollTo=stop-3-3-prompt) · [Topic 9 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-10/lecture.html#topic-9)

#### Prompt 3.3: The pseudonymous and minimised request

```text
Write an application that runs in a single code cell of Python.
1. The memory holds what the first cell of this part defined: the dictionary export (the keys name,
national_id,
birth_date, ward, bed, recording_start and beats_unix_s; the last one is the list of beat times as
Unix time), KEY
(a key as bytes) and the function identifiers_in(text) (it returns the list of names, 11-digit
numbers and dates
left in a text).
2. Build the pseudonym of the patient with hmac and hashlib.sha256 from the first 12 hexadecimal
digits of the keyed
digest of national_id with KEY, with "P-" in front, and keep it as pseudonym.
3. Build the request of the service with two fields only: the pseudonym as patient_id and, as
beat_times_s, the beat
times in seconds from the first beat (with three decimals). Keep the request as service_request.
4. Check the text json.dumps(service_request) with identifiers_in and print the result; check the
JSON text of the identity
fields of the export with the same function and show the two results side by side.
```

**Expected result.** The request carries only the pseudonym and the beat times from zero, and the check function finds no identifier in it (service_request; the pseudonym P-00855e31e93e and 36,599 beat times in the code of the course).

## Weekly project: User test session: Improving the CDSS prototype with feedback

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-10/NB10_clinical_decision_support.ipynb#scrollTo=project)

```text
Write an application that runs in a single code cell of Python.
1. Download the annotation files of the 25 records of the AFDB as in Application 1.1, compute the minutes and
the four numbers, and add the sample entropy of every minute (m = 1, r = 0.03 s). Fit version 1.0
(hr, cv, rmssd, pnn50) and version 1.1 (the same four numbers and sampen) on the training records;
choose their thresholds on the validation records as the highest threshold that still finds at least
95 percent of the AF minutes; write both models into JSON files and compute their fingerprints.
2. Download from the repository of the course data/virtual-clinic/telemetry/ward.csv, events.csv and
the four beat files named in the column beats_file of ward.csv (address:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/).
Compute the minutes from the beats of every patient; af comes from the times of the rows of
events.csv with event = af.
3. For every version and every patient collect the AF minutes, the alarm minutes, the alarm
episodes, the false alarm episodes and the false alarm minutes in a table workload. Write a decision
row for every alarm episode: confirmed when the episode holds an AF minute, rejected otherwise; the
reason of a rejection is the diagnosis of the patient (VC-0347 premature atrial beats, VC-0733
electrode noise).
4. Find the R peaks of the ECG from 13:00 to 14:00 in VC-0128_ecg_1300.csv (250 Hz, column mV) with
the detector of Application 2.3, compare them with the beats of the recorder, and print the time of the first
alarm minute of version 1.1. Build the 24-hour result of VC-0128 as an HL7 FHIR report as in Application 2.1,
final with the confirmation of the cardiologist, and keep it as case_report.
5. Improvement: Show alarm episodes separated by at most two minutes without an alarm as one episode
(version 1.2). Compare the alarm episodes, the false alarm episodes and the share of AF minutes
inside the shown episodes of versions 1.1 and 1.2 on the validation records, on the ward and on the
test records.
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
