# Prompts of Week 3

**Artificial Intelligence with Python: A Hands-on Training Program for Cardiologists**<br>
Turkish Society of Cardiology · First version: November 2026

[Week 3](README.md) · [Türkçe](../../tr/hafta-03/PROMPTLAR.md)

This file holds every prompt of the Python notebook of Week 3: the prompts of the parts *Prompt and application* of the applications, the prompt of the weekly project and the fix prompt. Each prompt asks an AI tool for a whole application, from the download of the data to the result. On GitHub, every prompt has a copy button in its upper right corner.

The prompts contain no patient data, and no patient data may be added to them. Real patient data are processed only on the computer of the institution; they never go into a prompt, into Google Colab or into an AI tool.

1. [Working with a prompt](#working-with-a-prompt)
2. [Stop 1: The ACDC measurements and a neural network](#stop-1-the-acdc-measurements-and-a-neural-network)
   - [Application 1.1: From ACDC to measurements](#application-11-from-acdc-to-measurements)
   - [Application 1.2: A neuron and a small network](#application-12-a-neuron-and-a-small-network)
3. [Stop 2: Cine MR images and a convolutional neural network](#stop-2-cine-mr-images-and-a-convolutional-neural-network)
   - [Application 2.1: Images and the convolution operation](#application-21-images-and-the-convolution-operation)
   - [Application 2.2: A convolutional neural network for cine MR](#application-22-a-convolutional-neural-network-for-cine-mr)
4. [Stop 3: Mini project: EchoNet-Dynamic (optional)](#stop-3-mini-project-echonet-dynamic-optional)
   - [Application 3.1: Mini project: Normal and abnormal echocardiograms of EchoNet-Dynamic (optional)](#application-31-mini-project-normal-and-abnormal-echocardiograms-of-echonet-dynamic-optional)
5. [Weekly project: The imaging laboratory](#weekly-project-the-imaging-laboratory)
6. [Fix prompt](#fix-prompt)

## Working with a prompt

| Step | What to do |
|---|---|
| 1. Copy | Copy the prompt and send it to an AI tool: Gemini in Google Colab, or ChatGPT, Claude, Copilot or Gemini in another tab of the browser. |
| 2. Paste and run | Paste the code of the AI tool into the empty cell below the prompt in the Python notebook and run it. The code downloads its data itself. |
| 3. Check | Run the check cell. It prints whether the result is right. |
| 4. Fix | If the code stops with an error or the check cell prints *not yet*, send the fix prompt. If the result is still not right, open and run the *Ready code* cell. |
| 5. Explain and record | Ask the AI tool to explain the code in plain words, and write the tool, the prompt and what was checked in your AI usage log. |

## Stop 1: The ACDC measurements and a neural network

### Application 1.1: From ACDC to measurements

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-03/NB03_deep_learning_and_cnns.ipynb#scrollTo=stop-1-1-prompt) · [Topic 1 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-03/lecture.html#topic-1)

#### Prompt 1.1: The measurement table of 90 patients

```text
Write an application in Python that runs in a single code cell.
1. Download the file list of the ACDC data set from
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/acdc/acdc_files.csv
as acdc_files.csv, unless the file is already there. Each row of the list is one file, with the
columns patient, group, split, ed_frame, es_frame, file and item_id.
2. For the 90 patients whose group is NOR, DCM or HCM, download the files Info.cfg and the contour
files whose names end in _gt.nii.gz. The address of a file is
https://humanheart-project.creatis.insa-lyon.fr/database/api/v1/item/<item_id>/download. Save each
file as acdc/<patient>/<file> and skip files that already exist.
3. Each line of Info.cfg has the form "Key: value"; read ED, ES, Group, Height (cm) and Weight (kg).
4. Read the contour files with nibabel: get_fdata() gives the label array and header.get_zooms() the
size of a voxel in mm. Label 3 is the left ventricular cavity.
5. For every patient, compute EDV and ESV in mL from the ED and ES frames (number of voxels × volume
of a voxel / 1000), the EF in percent, the body surface area BSA with the formula of Mosteller,
sqrt(height × weight / 3600), and the LVEDVI = EDV / BSA.
6. Collect the results in a pandas table named measurements with the columns patient, group, split,
edv, esv, ef, bsa and lvedvi; round bsa to three decimals and the other values to one.
7. Print the mean LVEDVI and the mean EF of each group.
```

**Expected result.** The table measurements has 90 rows; patient 101 has an EF of about 29.9 percent and an LVEDVI of about 115.6 mL/m².

### Application 1.2: A neuron and a small network

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-03/NB03_deep_learning_and_cnns.ipynb#scrollTo=stop-1-2-prompt) · [Topic 2 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-03/lecture.html#topic-2)

#### Prompt 1.2: A neuron and a small network for cardiomyopathy

```text
Write an application in Python that runs in a single code cell.
1. Download the file list of the ACDC data set from
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/acdc/acdc_files.csv
as acdc_files.csv, unless the file is already there. Each row is one file, with the columns patient,
group, split, ed_frame, es_frame, file and item_id.
2. For the 90 patients whose group is NOR, DCM or HCM, download Info.cfg and the contour files whose
names end in _gt.nii.gz from
https://humanheart-project.creatis.insa-lyon.fr/database/api/v1/item/<item_id>/download into
acdc/<patient>/<file>; skip files that already exist. Info.cfg has lines "Key: value" with ED, ES,
Group, Height and Weight.
3. Read the contours with nibabel (get_fdata, header.get_zooms for the voxel size in mm). Label 3 is
the left ventricular cavity, label 2 the myocardium. For every patient compute the end-diastolic
volume in mL, the body surface area sqrt(height × weight / 3600) and LVEDVI = EDV / BSA.
4. Compute the thickest wall at end-diastole in mm: on every slice with at least 20 pixels of
myocardium, compute scipy.ndimage.distance_transform_edt of (cavity or myocardium) with sampling
equal to the pixel size; the edge of the cavity is cavity & ~binary_erosion(cavity) &
binary_dilation(myocardium); the wall of the slice is the largest distance on this edge minus one
pixel size. The thickest wall is the largest value over the slices.
5. Use the column split: training patients for learning, testing patients for the test. Standardise
LVEDVI and the thickest wall with the mean and the standard deviation (numpy std) of the training
patients. The label is 1 for DCM or HCM and 0 for NOR.
6. Train one neuron with a sigmoid by gradient descent on the training patients: weights and bias
start at 0, 200 steps, learning rate 0.5, gradients of the mean binary cross-entropy. Print its
accuracy on the test patients with the threshold 0.5 and store it as neuron_accuracy.
7. With PyTorch, after torch.manual_seed(2026), build nn.Sequential(nn.Linear(2, 8), nn.ReLU(),
nn.Linear(8, 2)) and train it on all training patients at once for 300 epochs with Adam (learning
rate 0.01) and nn.CrossEntropyLoss. Print its accuracy on the test patients and store it as
network_accuracy.
```

**Expected result.** The neuron and the network both recognise at least 27 of the 30 test patients: neuron_accuracy and network_accuracy are at least 0.9.

## Stop 2: Cine MR images and a convolutional neural network

### Application 2.1: Images and the convolution operation

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-03/NB03_deep_learning_and_cnns.ipynb#scrollTo=stop-2-1-prompt) · [Topic 3 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-03/lecture.html#topic-3)

#### Prompt 2.1: A filter for edges on a cine MR slice

```text
Write an application in Python that runs in a single code cell.
1. Download the file list of the ACDC data set from
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/acdc/acdc_files.csv
as acdc_files.csv, unless the file is already there (columns patient, group, split, ed_frame,
es_frame, file, item_id).
2. Download all files of patient101 from
https://humanheart-project.creatis.insa-lyon.fr/database/api/v1/item/<item_id>/download into
acdc/patient101/<file>; skip files that already exist. Info.cfg has lines "Key: value"; ED is the
number of the end-diastolic frame.
3. Read the end-diastolic image patient101_frame<ED, two digits>.nii.gz and its contours
..._gt.nii.gz with nibabel. Among the slices that contain label 3 (left ventricular cavity), take
the middle one, and transpose it with .T.
4. Cut a square of 128 mm around the centre of mass of labels 2 and 3 of that slice and resample it
to 64 × 64 pixels with scipy.ndimage.map_coordinates (order 1); the pixel size comes from
header.get_zooms(). Scale the values between their 1st and 99th percentile to 0 to 1.
5. Apply the filter for vertical edges [[-1, 0, 1], [-2, 0, 2], [-1, 0, 1]] with
torch.nn.functional.conv2d and padding 1, and store the result as a 64 × 64 NumPy array named
feature_map. Apply max pooling of 2 × 2 with torch.nn.functional.max_pool2d and store the 32 × 32
result as pooled.
6. Show four panels with matplotlib: the square, the filter, feature_map with a red-blue colour map
centred on 0, and pooled. Print the shapes of the three arrays.
```

**Expected result.** feature_map is an array of 64 × 64 with positive and negative values, and pooled an array of 32 × 32.

### Application 2.2: A convolutional neural network for cine MR

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-03/NB03_deep_learning_and_cnns.ipynb#scrollTo=stop-2-2-prompt) · [Topic 4 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-03/lecture.html#topic-4)

#### Prompt 2.2: A convolutional network for normal hearts, DCM and HCM

```text
Write an application in Python that runs in a single code cell.
1. Download the file list of the ACDC data set from
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/acdc/acdc_files.csv
as acdc_files.csv, unless the file is already there (columns patient, group, split, ed_frame,
es_frame, file, item_id).
2. For the 90 patients whose group is NOR, DCM or HCM, download all files from
https://humanheart-project.creatis.insa-lyon.fr/database/api/v1/item/<item_id>/download into
acdc/<patient>/<file>; skip files that already exist. Info.cfg has lines "Key: value" with ED and
ES, the numbers of the end-diastolic and end-systolic frames. The images are <patient>_frame<two
digits>.nii.gz and their contours <patient>_frame<two digits>_gt.nii.gz; read them with nibabel;
label 3 is the left ventricular cavity and label 2 the myocardium.
3. For every patient, take the three slices nearest to the middle of the slices that contain label 3
at ED. For each slice, cut a square of 128 mm around the centre of mass of labels 2 and 3 at ED
(after .T) from the ED and the ES image, resample it to 64 × 64 pixels with
scipy.ndimage.map_coordinates (order 1), using the pixel size of header.get_zooms(), and scale it
between its 1st and 99th percentile to 0 to 1. Stack the ED and the ES square as two channels.
4. The test set is the patients with split testing. From the training patients, choose 5 patients of
each group for validation with np.random.RandomState(2026).choice on the sorted names; the others
are for training. Normalise all images with the mean and the standard deviation of the training
images.
5. After torch.manual_seed(2026), build the network: three blocks of Conv2d (3 × 3, padding 1) with
8, 16 and 32 filters, each followed by BatchNorm2d, ReLU and MaxPool2d(2), then Flatten,
Dropout(0.3) and Linear(2048, 3).
6. Train for 40 epochs with Adam (learning rate 0.003), nn.CrossEntropyLoss and mini-batches of 16
slices in a random order of a torch.Generator seeded with 2026. After each epoch, compute the loss
on the validation slices in evaluation mode and keep the weights of the epoch with the lowest
validation loss.
7. In evaluation mode and with torch.no_grad(), compute the softmax probabilities of the test
slices, average them over the three slices of each patient and take the group with the largest mean.
Store the accuracy of the 30 test patients as patient_accuracy and print the confusion matrix (rows:
true group, columns: decision of the network), the precision, the recall and the F1 score of each
group and the macro F1.
```

**Expected result.** patient_accuracy, the accuracy on the 30 test patients, is at least 0.8.

## Stop 3: Mini project: EchoNet-Dynamic (optional)

### Application 3.1: Mini project: Normal and abnormal echocardiograms of EchoNet-Dynamic (optional)

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-03/NB03_deep_learning_and_cnns.ipynb#scrollTo=stop-3-1-prompt) · [Topic 7 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-03/lecture.html#topic-7)

This stop is optional: It needs a copy of EchoNet-Dynamic of your own, obtained through a personal registration.

#### Prompt 3.1: Normal or abnormal EF from two frames

```text
Write an application in Python that runs in a single code cell.
1. Open EchoNet-Dynamic.zip with zipfile without unpacking it. Find the file whose name ends in
FileList.csv; the part of its name before FileList.csv is the folder of the data set. Read
FileList.csv (FileName, EF, Split) and VolumeTracings.csv (FileName, Frame) with pandas. The videos
are in the folder Videos; add .avi to FileName where it is missing.
2. Keep the videos that have tracings. With random_state 2026, sample 1000 videos of the split TRAIN
and 400 of the split TEST.
3. For each video, read its frames with cv2.VideoCapture from a temporary file, turn them into grey
with cv2.cvtColor, and take the two traced frames: the first frame of the video in
VolumeTracings.csv is the end-systolic and the last the end-diastolic frame. Resize both to 64 × 64
with cv2.INTER_AREA, divide by 255 and stack them as two channels, ED first.
4. The label is 1 when the EF is below 50 and 0 otherwise. Normalise the images with the mean and
the standard deviation of the training images.
5. After torch.manual_seed(2026), build three blocks of Conv2d (3 × 3, padding 1) with 8, 16 and 32
filters, each followed by BatchNorm2d, ReLU and MaxPool2d(2), then Flatten, Dropout(0.3) and
Linear(2048, 2). Train it for 15 epochs with Adam (learning rate 0.003), nn.CrossEntropyLoss and
mini-batches of 32.
6. Compute the softmax probability of an abnormal EF for the test videos in evaluation mode, and
print and store the AUC (sklearn roc_auc_score) as echo_auc.
```

**Expected result.** echo_auc, the AUC for an EF below 50 percent, is at least 0.75.

## Weekly project: The imaging laboratory

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-03/NB03_deep_learning_and_cnns.ipynb#scrollTo=project)

```text
Write an application in Python that runs in a single code cell.
1. Download the file list of the ACDC data set from
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/acdc/acdc_files.csv
as acdc_files.csv, unless the file is already there (columns patient, group, split, ed_frame,
es_frame, file, item_id). For the 90 patients whose group is NOR, DCM or HCM, download all files
from https://humanheart-project.creatis.insa-lyon.fr/database/api/v1/item/<item_id>/download into
acdc/<patient>/<file>, skipping files that already exist. Info.cfg has lines "Key: value" with ED,
ES, Group, Height and Weight; images are <patient>_frame<two digits>.nii.gz, contours
<patient>_frame<two digits>_gt.nii.gz (label 3: left ventricular cavity, label 2: myocardium). Read
them with nibabel.
2. Compute the measurements of every patient: EDV and ESV in mL, EF in percent, body surface area
BSA = sqrt(height × weight / 3600), LVEDVI = EDV / BSA and the thickest wall at ED in mm. For the
wall, on every slice with at least 20 pixels of myocardium, compute
scipy.ndimage.distance_transform_edt of (cavity or myocardium) with the pixel size as sampling; the
edge of the cavity is cavity & ~binary_erosion(cavity) & binary_dilation(myocardium); the wall of
the slice is the largest distance on this edge minus one pixel size; take the largest value over the
slices.
3. Apply the rules of ACDC: DCM if LVEDVI > 100 and EF < 40; otherwise HCM if the thickest wall > 15
and EF >= 50; otherwise NOR.
4. Train the convolutional network in these steps: For every patient, take the three slices nearest
to the middle of the slices that contain label 3 at ED. For each slice, cut a square of 128 mm
around the centre of mass of labels 2 and 3 at ED (after .T) from the ED and the ES image, resample
it to 64 × 64 pixels with scipy.ndimage.map_coordinates (order 1), using the pixel size of
header.get_zooms(), and scale it between its 1st and 99th percentile to 0 to 1; stack the ED and the
ES square as two channels. The test set is the patients with split testing; from the sorted names of
the training patients, choose 5 patients of each group for validation with
np.random.RandomState(2026).choice. Normalise all images with the mean and the standard deviation of
the training images. After torch.manual_seed(2026), build three blocks of Conv2d (3 × 3, padding 1)
with 8, 16 and 32 filters, each followed by BatchNorm2d, ReLU and MaxPool2d(2), then Flatten,
Dropout(0.3) and Linear(2048, 3). Train for 40 epochs with Adam (learning rate 0.003),
nn.CrossEntropyLoss and mini-batches of 16 slices in a random order of a torch.Generator seeded with
2026, and keep the weights of the epoch with the lowest validation loss. In evaluation mode and with
torch.no_grad(), average the softmax probabilities of the three slices of each test patient.
5. Make a table named report with one row per test patient: group, edv, esv, ef, lvedvi, wall, the
decision of the rules, the three probabilities of the network, its decision and a note that says
whether the two decisions agree. Print how many patients the rules and the network place correctly.
6. Make a small interface with ipywidgets: a Dropdown with the test patients (starting with
patient134) and an Output area that shows the ED and the ES frame of the middle slice, a bar chart
of the three probabilities and the preliminary report of the chosen patient as text.
```

**Expected result.** The table report has one row for each of the 30 test patients, among them patient134, and the screen of the laboratory appears below the cell.

## Fix prompt

If the code of a prompt stops with an error, or if the check cell prints *not yet*, send the text below to the AI tool. Replace the square brackets with the whole error message, or with the text of the check cell.

```text
The code you wrote did not give the expected result: [error message or text of the check cell].
Explain the cause of the problem in two sentences and write the whole code again, corrected.
```

---

*Prof. Dr. Utku Kose · Süleyman Demirel University · [utkukose.com](https://www.utkukose.com) · Content CC BY 4.0, code MIT.*
