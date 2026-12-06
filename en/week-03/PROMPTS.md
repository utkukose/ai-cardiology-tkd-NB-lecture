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
1. Download the list of the files of the ACDC cardiac MRI data set as acdc_files.csv; do not
download it again if the file is there. The file is at this address:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/acdc/acdc_files.csv
For every file, the list gives the patient (patient), the group of the patient (group), whether the
patient belongs to the training or the test set (split: training or testing), the numbers of the
end-diastolic and end-systolic frames (ed_frame and es_frame), the name of the file (file) and its
identifier (item_id).
2. Download the information files (Info.cfg) and the contour files, whose names end with _gt.nii.gz,
of the 90 patients whose group is normal (NOR), dilated cardiomyopathy (DCM) or hypertrophic
cardiomyopathy (HCM). The download address of a file is built from its identifier (item_id) in the
list; for example, the file with the identifier 63721d7473e9f0047faa0533 has this address:
https://humanheart-project.creatis.insa-lyon.fr/database/api/v1/item/63721d7473e9f0047faa0533/download
Save the files of every patient in a folder named after the patient inside the folder acdc (for
example acdc/patient001), and do not download again files that are already there.
3. Every line of the information file (Info.cfg) has the form "Key: value"; ED and ES give the
numbers of the end-diastolic and end-systolic frames, Group the group of the patient, Height the
height (cm) and Weight the weight (kg).
4. The files are in the NIfTI format. The short-axis slices of a frame are in the file named with
the name of the patient and the frame number with two digits (for example
patient001_frame01.nii.gz), and the contours of the expert are in the file with the same name and
_gt at the end (for example patient001_frame01_gt.nii.gz). In the contours, 2 marks the myocardium
and 3 the left ventricular cavity. The size of a voxel in mm is in the header of the file.
5. For every patient, compute EDV and ESV in mL from the end-diastolic and end-systolic contours
(number of voxels of the left ventricular cavity × volume of one voxel / 1000), EF in percent, the
body surface area (BSA) with the formula of Mosteller (the square root of height × weight / 3600)
and LVEDVI = EDV / BSA.
6. Collect the results in a table named measurements with the columns patient, group, split, edv,
esv, ef, bsa and lvedvi. Round bsa to three decimals and the other values to one decimal.
7. Print the mean LVEDVI and the mean EF of each group.
```

**Expected result.** The table measurements has 90 rows; patient 101 has an EF of about 29.9 percent and an LVEDVI of about 115.6 mL/m².

### Application 1.2: A neuron and a small network

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-03/NB03_deep_learning_and_cnns.ipynb#scrollTo=stop-1-2-prompt) · [Topic 2 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-03/lecture.html#topic-2)

#### Prompt 1.2: A neuron and a small network for cardiomyopathy

```text
Write an application in Python that runs in a single code cell. Use PyTorch for deep learning. Use
the number 2026 wherever randomness is needed.
1. Download the list of the files of the ACDC cardiac MRI data set as acdc_files.csv; do not
download it again if the file is there. The file is at this address:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/acdc/acdc_files.csv
For every file, the list gives the patient (patient), the group of the patient (group), whether the
patient belongs to the training or the test set (split: training or testing), the numbers of the
end-diastolic and end-systolic frames (ed_frame and es_frame), the name of the file (file) and its
identifier (item_id).
2. Download the information files (Info.cfg) and the contour files, whose names end with _gt.nii.gz,
of the 90 patients whose group is normal (NOR), dilated cardiomyopathy (DCM) or hypertrophic
cardiomyopathy (HCM). The download address of a file is built from its identifier (item_id) in the
list; for example, the file with the identifier 63721d7473e9f0047faa0533 has this address:
https://humanheart-project.creatis.insa-lyon.fr/database/api/v1/item/63721d7473e9f0047faa0533/download
Save the files of every patient in a folder named after the patient inside the folder acdc (for
example acdc/patient001), and do not download again files that are already there.
3. Every line of the information file (Info.cfg) has the form "Key: value"; ED and ES give the
numbers of the end-diastolic and end-systolic frames, Group the group of the patient, Height the
height (cm) and Weight the weight (kg).
4. The files are in the NIfTI format. The short-axis slices of a frame are in the file named with
the name of the patient and the frame number with two digits (for example
patient001_frame01.nii.gz), and the contours of the expert are in the file with the same name and
_gt at the end (for example patient001_frame01_gt.nii.gz). In the contours, 2 marks the myocardium
and 3 the left ventricular cavity. The size of a voxel in mm is in the header of the file.
5. For every patient, compute the end-diastolic volume (EDV, mL), the body surface area (BSA) with
the formula of Mosteller (the square root of height × weight / 3600) and LVEDVI = EDV / BSA.
6. Compute the thickest wall at end-diastole in mm: in every slice with at least 20 pixels of
myocardium, find for each pixel on the edge of the left ventricular cavity that borders the
myocardium the distance in mm to the nearest pixel outside the region of cavity and myocardium,
using the pixel sizes of both axes. The wall of the slice is the largest of these distances minus
one pixel size; the thickest wall is the largest value over the slices.
7. The patients whose split in the list is training are the training patients, and those with
testing the test patients. Standardise LVEDVI and the thickest wall with the mean and the standard
deviation of the training patients (the standard deviation with the number of patients as the
divisor). The label is 1 for DCM or HCM and 0 for NOR.
8. Train a single neuron with a sigmoid activation on the training patients with gradient descent:
the weights and the bias start at 0; use 200 steps with a learning rate of 0.5 and the gradients of
the mean binary cross-entropy. Print the test accuracy of the neuron at the threshold 0.5 and keep
it under the name neuron_accuracy.
9. Build a small neural network with two inputs, a hidden layer of 8 neurons with ReLU activation
and two outputs. Train it on all training patients at once for 300 epochs with the Adam optimiser
(learning rate 0.01) and the cross-entropy loss. Print the test accuracy of the network and keep it
under the name network_accuracy.
```

**Expected result.** The neuron and the network both recognise at least 27 of the 30 test patients: neuron_accuracy and network_accuracy are at least 0.9.

## Stop 2: Cine MR images and a convolutional neural network

### Application 2.1: Images and the convolution operation

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-03/NB03_deep_learning_and_cnns.ipynb#scrollTo=stop-2-1-prompt) · [Topic 3 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-03/lecture.html#topic-3)

#### Prompt 2.1: A filter for edges on a cine MR slice

```text
Write an application in Python that runs in a single code cell. Use PyTorch for deep learning.
1. Download the list of the files of the ACDC cardiac MRI data set as acdc_files.csv; do not
download it again if the file is there. The file is at this address:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/acdc/acdc_files.csv
For every file, the list gives the patient (patient), the group of the patient (group), whether the
patient belongs to the training or the test set (split: training or testing), the numbers of the
end-diastolic and end-systolic frames (ed_frame and es_frame), the name of the file (file) and its
identifier (item_id).
2. Download all files of the patient patient101 in the list. The download address of a file is built
from its identifier (item_id) in the list; for example, the file with the identifier
63721d7473e9f0047faa0533 has this address:
https://humanheart-project.creatis.insa-lyon.fr/database/api/v1/item/63721d7473e9f0047faa0533/download
Save the files in the folder acdc/patient101, and do not download again files that are already
there. Every line of the information file (Info.cfg) has the form "Key: value"; ED is the number of
the end-diastolic frame.
3. The files are in the NIfTI format. The short-axis slices of a frame are in the file named with
the name of the patient and the frame number with two digits (for example
patient101_frame01.nii.gz), and the contours of the expert are in the file with the same name and
_gt at the end (for example patient101_frame01_gt.nii.gz). In the contours, 2 marks the myocardium
and 3 the left ventricular cavity. The size of a voxel in mm is in the header of the file. Read the
end-diastolic image and its contours. Take the middle one of the slices that contain the left
ventricular cavity; in this slice, swap the rows and the columns of the image and of the contours
(transpose).
4. In this slice, cut a square of 128 mm × 128 mm centred on the centre of mass of the myocardium
and the left ventricular cavity, and resample it to 64 × 64 pixels with linear interpolation. Scale
the brightness of the square to the range 0 to 1, leaving out the lowest and the highest 1 percent
of the values.
5. Build a 3 × 3 filter that finds vertical edges: its left column is −1, −2, −1 from top to bottom,
its middle column 0, 0, 0 and its right column 1, 2, 1. Apply the filter with the two-dimensional
convolution of PyTorch, adding one pixel of zeros at the edges, and keep the result under the name
feature_map as an array of 64 × 64. Apply max pooling of 2 × 2 to the result and keep the result of
32 × 32 under the name pooled.
6. Draw four panels: the square, the filter, feature_map with a red-blue colour scale centred on 0,
and pooled. Print the sizes of the three arrays.
```

**Expected result.** feature_map is an array of 64 × 64 with positive and negative values, and pooled an array of 32 × 32.

### Application 2.2: A convolutional neural network for cine MR

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-03/NB03_deep_learning_and_cnns.ipynb#scrollTo=stop-2-2-prompt) · [Topic 4 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-03/lecture.html#topic-4)

#### Prompt 2.2: A convolutional network for normal hearts, DCM and HCM

```text
Write an application in Python that runs in a single code cell. Use PyTorch for deep learning. Use
the number 2026 wherever randomness is needed.
1. Download the list of the files of the ACDC cardiac MRI data set as acdc_files.csv; do not
download it again if the file is there. The file is at this address:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/acdc/acdc_files.csv
For every file, the list gives the patient (patient), the group of the patient (group), whether the
patient belongs to the training or the test set (split: training or testing), the numbers of the
end-diastolic and end-systolic frames (ed_frame and es_frame), the name of the file (file) and its
identifier (item_id).
2. Download all files in the list of the 90 patients whose group is normal (NOR), dilated
cardiomyopathy (DCM) or hypertrophic cardiomyopathy (HCM). The download address of a file is built
from its identifier (item_id) in the list; for example, the file with the identifier
63721d7473e9f0047faa0533 has this address:
https://humanheart-project.creatis.insa-lyon.fr/database/api/v1/item/63721d7473e9f0047faa0533/download
Save the files of every patient in a folder named after the patient inside the folder acdc (for
example acdc/patient001), and do not download again files that are already there.
3. Every line of the information file (Info.cfg) has the form "Key: value"; ED and ES give the
numbers of the end-diastolic and end-systolic frames, Group the group of the patient, Height the
height (cm) and Weight the weight (kg). The files are in the NIfTI format. The short-axis slices of
a frame are in the file named with the name of the patient and the frame number with two digits (for
example patient001_frame01.nii.gz), and the contours of the expert are in the file with the same
name and _gt at the end (for example patient001_frame01_gt.nii.gz). In the contours, 2 marks the
myocardium and 3 the left ventricular cavity. The size of a voxel in mm is in the header of the
file.
4. For every patient, choose the three slices closest to the middle of the slices that contain the
left ventricular cavity at end-diastole. In each slice, swap the rows and the columns of the images
and of the contours (transpose). Cut from both the end-diastolic and the end-systolic image a square
of 128 mm × 128 mm, centred on the centre of mass of the myocardium and the left ventricular cavity
in the end-diastolic contours, and resample it to 64 × 64 pixels with linear interpolation. Scale
the brightness of each square to the range 0 to 1, leaving out the lowest and the highest 1 percent
of the values. Stack the end-diastolic and the end-systolic square as two channels.
5. The 30 patients whose split in the list is testing are the test patients. From the sorted names
of the training patients, choose at random 5 patients of each group for validation; the remaining 45
patients are for training. Normalise all images with the mean and the standard deviation of the
training images.
6. Build the network: three convolution layers with 8, 16 and 32 filters of 3 × 3, with one pixel of
zeros added at the edges; after every convolution come batch normalisation, ReLU and max pooling of
2 × 2. Then flatten the output, apply dropout of 30 percent and add a fully connected layer with
three outputs.
7. Train the network for 40 epochs with the Adam optimiser (learning rate 0.003), the cross-entropy
loss and mini-batches of 16 slices; shuffle the order of the slices in every epoch. After every
epoch, compute the loss on the validation slices in evaluation mode, and use the weights of the
epoch with the lowest validation loss.
8. In evaluation mode, compute the probabilities of the three groups for the test slices, take the
mean of the probabilities over the three slices of every patient, and choose the group with the
largest mean as the decision of the network. Keep the accuracy on the 30 test patients under the
name patient_accuracy. Print the confusion matrix (rows: true group, columns: decision of the
network), the precision, recall and F1 of every group and the macro F1.
```

**Expected result.** patient_accuracy, the accuracy on the 30 test patients, is at least 0.8.

## Stop 3: Mini project: EchoNet-Dynamic (optional)

### Application 3.1: Mini project: Normal and abnormal echocardiograms of EchoNet-Dynamic (optional)

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-03/NB03_deep_learning_and_cnns.ipynb#scrollTo=stop-3-1-prompt) · [Topic 7 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-03/lecture.html#topic-7)

This stop is optional: It needs a copy of EchoNet-Dynamic of your own, obtained through a personal registration.

#### Prompt 3.1: Normal or abnormal EF from two frames

```text
Write an application in Python that runs in a single code cell. Use PyTorch for deep learning. Use
the number 2026 wherever randomness is needed.
1. Your copy of EchoNet-Dynamic.zip, downloaded after a personal registration, is in the folder
where the code runs. Open it without extracting its contents and find the file whose name ends with
FileList.csv; the part of the name before FileList.csv is the folder of the data set inside the
archive. Read the files FileList.csv (columns FileName, EF and Split) and VolumeTracings.csv
(columns FileName and Frame) of this folder. The videos are in the folder Videos inside this folder;
add .avi to FileName when it does not end with .avi.
2. Keep the videos with tracings of the expert, that is, the videos that appear in
VolumeTracings.csv. Choose at random 1000 videos whose Split is TRAIN and 400 videos whose Split is
TEST.
3. Read every video by writing it from the archive to a temporary file, and turn its frames into
grey scale. Take the two frames with tracings of the expert: the first frame of a video in
VolumeTracings.csv is the end-systolic frame and the last one the end-diastolic frame. Shrink both
frames to 64 × 64 pixels with area interpolation, divide them by 255 and stack them as two channels,
the end-diastolic frame first.
4. The label is 1 when EF is below 50 and 0 otherwise. Normalise the images with the mean and the
standard deviation of the training images.
5. Build the network: three convolution layers with 8, 16 and 32 filters of 3 × 3, with one pixel of
zeros added at the edges; after every convolution come batch normalisation, ReLU and max pooling of
2 × 2. Then flatten the output, apply dropout of 30 percent and add a fully connected layer with two
outputs. Train the network for 15 epochs with the Adam optimiser (learning rate 0.003), the
cross-entropy loss and mini-batches of 32 videos; shuffle the order of the videos in every epoch.
6. In evaluation mode, compute the probability of an abnormal EF for the test videos. Print the AUC
and keep it under the name echo_auc.
```

**Expected result.** echo_auc, the AUC for an EF below 50 percent, is at least 0.75.

## Weekly project: The imaging laboratory

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-03/NB03_deep_learning_and_cnns.ipynb#scrollTo=project)

```text
Write an application in Python that runs in a single code cell. Use PyTorch for deep learning. Use
the number 2026 wherever randomness is needed.
1. Download the list of the files of the ACDC cardiac MRI data set as acdc_files.csv; do not
download it again if the file is there. The file is at this address:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/acdc/acdc_files.csv
For every file, the list gives the patient (patient), the group of the patient (group), whether the
patient belongs to the training or the test set (split: training or testing), the numbers of the
end-diastolic and end-systolic frames (ed_frame and es_frame), the name of the file (file) and its
identifier (item_id).
2. Download all files in the list of the 90 patients whose group is normal (NOR), dilated
cardiomyopathy (DCM) or hypertrophic cardiomyopathy (HCM). The download address of a file is built
from its identifier (item_id) in the list; for example, the file with the identifier
63721d7473e9f0047faa0533 has this address:
https://humanheart-project.creatis.insa-lyon.fr/database/api/v1/item/63721d7473e9f0047faa0533/download
Save the files of every patient in a folder named after the patient inside the folder acdc (for
example acdc/patient001), and do not download again files that are already there.
3. Every line of the information file (Info.cfg) has the form "Key: value"; ED and ES give the
numbers of the end-diastolic and end-systolic frames, Group the group of the patient, Height the
height (cm) and Weight the weight (kg).
4. The files are in the NIfTI format. The short-axis slices of a frame are in the file named with
the name of the patient and the frame number with two digits (for example
patient001_frame01.nii.gz), and the contours of the expert are in the file with the same name and
_gt at the end (for example patient001_frame01_gt.nii.gz). In the contours, 1 marks the right
ventricle, 2 the myocardium and 3 the left ventricular cavity. The size of a voxel in mm is in the
header of the file.
5. For every patient, compute EDV and ESV in mL from the end-diastolic and end-systolic contours
(number of voxels of the left ventricular cavity × volume of one voxel / 1000), EF in percent, the
body surface area (BSA) with the formula of Mosteller (the square root of height × weight / 3600)
and LVEDVI = EDV / BSA.
6. Compute the thickest wall at end-diastole in mm: in every slice with at least 20 pixels of
myocardium, find for each pixel on the edge of the left ventricular cavity that borders the
myocardium the distance in mm to the nearest pixel outside the region of cavity and myocardium,
using the pixel sizes of both axes. The wall of the slice is the largest of these distances minus
one pixel size; the thickest wall is the largest value over the slices.
7. Make a decision with the rules of ACDC: DCM when LVEDVI is above 100 mL/m² and EF is below 40
percent; otherwise HCM when the thickest wall is above 15 mm and EF is at least 50 percent; NOR in
all other cases.
8. Prepare the images for a convolutional neural network. For every patient, choose the three slices
closest to the middle of the slices that contain the left ventricular cavity at end-diastole. In
each slice, swap the rows and the columns of the images and of the contours (transpose). Cut from
both the end-diastolic and the end-systolic image a square of 128 mm × 128 mm, centred on the centre
of mass of the myocardium and the left ventricular cavity in the end-diastolic contours, and
resample it to 64 × 64 pixels with linear interpolation. Scale the brightness of each square to the
range 0 to 1, leaving out the lowest and the highest 1 percent of the values. Stack the
end-diastolic and the end-systolic square as two channels.
9. The 30 patients whose split in the list is testing are the test patients. From the sorted names
of the training patients, choose at random 5 patients of each group for validation; the remaining 45
patients are for training. Normalise all images with the mean and the standard deviation of the
training images.
10. Build the network: three convolution layers with 8, 16 and 32 filters of 3 × 3, with one pixel
of zeros added at the edges; after every convolution come batch normalisation, ReLU and max pooling
of 2 × 2. Then flatten the output, apply dropout of 30 percent and add a fully connected layer with
three outputs.
11. Train the network for 40 epochs with the Adam optimiser (learning rate 0.003), the cross-entropy
loss and mini-batches of 16 slices; shuffle the order of the slices in every epoch. After every
epoch, compute the loss on the validation slices in evaluation mode, and use the weights of the
epoch with the lowest validation loss. In evaluation mode, compute the probabilities of the three
groups for the test slices, take the mean of the probabilities over the three slices of every
patient, and choose the group with the largest mean as the decision of the network.
12. Make a table named report with one row per test patient, the rows named after the patient (for
example patient134). The table holds the true group (group), edv, esv, ef, lvedvi, the thickest wall
(wall), the decision of the rules, the three probabilities of the network, the decision of the
network and a note that says whether the two decisions agree. Print how many patients the rules and
the network put into the right group.
13. Make a small interactive interface: a selection list holds the test patients and starts with
patient134. Below it, the end-diastolic and the end-systolic square of the middle slice of the
selected patient, a bar chart of the three probabilities of the network and the preliminary report
of the patient as text are shown.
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
