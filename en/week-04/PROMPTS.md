# Prompts of Week 4

**Artificial Intelligence with Python: A Hands-on Training Program for Cardiologists**<br>
Turkish Society of Cardiology · First version: November 2026

[Week 4](README.md) · [Türkçe](../../tr/hafta-04/PROMPTLAR.md)

This file holds every prompt of the Python notebook of Week 4: the prompts of the parts *Prompt and application* of the applications, the prompt of the weekly project and the fix prompt. Each prompt asks an AI tool for a whole application, from the download of the data to the result. On GitHub, every prompt has a copy button in its upper right corner.

The prompts contain no patient data, and no patient data may be added to them. Real patient data are processed only on the computer of the institution; they never go into a prompt, into Google Colab or into an AI tool.

1. [Working with a prompt](#working-with-a-prompt)
2. [Stop 1: A pretrained network and a new last layer](#stop-1-a-pretrained-network-and-a-new-last-layer)
   - [Application 1.1: EfficientNet-B0 and DenseNet-121 from ImageNet](#application-11-efficientnet-b0-and-densenet-121-from-imagenet)
   - [Application 1.2: Frozen features and a new last layer for ACDC](#application-12-frozen-features-and-a-new-last-layer-for-acdc)
3. [Stop 2: Learning from few labelled patients](#stop-2-learning-from-few-labelled-patients)
   - [Application 2.1: Few patients: Frozen features against fine-tuning](#application-21-few-patients-frozen-features-against-fine-tuning)
   - [Application 2.2: Mini project: Reduced EF on the echocardiograms of CAMUS](#application-22-mini-project-reduced-ef-on-the-echocardiograms-of-camus)
4. [Stop 3: The U-Net, automatic EF and clinical validation](#stop-3-the-u-net-automatic-ef-and-clinical-validation)
   - [Application 3.1: A U-Net for the echocardiograms of CAMUS](#application-31-a-u-net-for-the-echocardiograms-of-camus)
   - [Application 3.2: The EF by the biplane method of discs](#application-32-the-ef-by-the-biplane-method-of-discs)
   - [Application 3.3: Agreement with the expert: Bland-Altman](#application-33-agreement-with-the-expert-bland-altman)
5. [Weekly project: Automatic ejection fraction](#weekly-project-automatic-ejection-fraction)
6. [Fix prompt](#fix-prompt)

## Working with a prompt

| Step | What to do |
|---|---|
| 1. Copy | Copy the prompt and send it to an AI tool: Gemini in Google Colab, or ChatGPT, Claude, Copilot or Gemini in another tab of the browser. |
| 2. Paste and run | Paste the code of the AI tool into the empty cell below the prompt in the Python notebook and run it. The code downloads its data itself. |
| 3. Check | Run the check cell. It prints whether the result is right. |
| 4. Fix | If the code stops with an error or the check cell prints *not yet*, send the fix prompt. If the result is still not right, open and run the *Ready code* cell. |
| 5. Explain and record | Ask the AI tool to explain the code in plain words, and write the tool, the prompt and what was checked in your AI usage log. |

## Stop 1: A pretrained network and a new last layer

### Application 1.1: EfficientNet-B0 and DenseNet-121 from ImageNet

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-04/NB04_transfer_learning.ipynb#scrollTo=stop-1-1-prompt) · [Topic 1 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-04/lecture.html#topic-1)

#### Prompt 1.1: Two networks of ImageNet and what they see

```text
Write an application in Python that runs in a single code cell. Use PyTorch for deep learning.
1. Build the EfficientNet-B0 network pretrained on ImageNet. Store the number of all its weights,
biases included, as effnet_params. Store the number of weights in its last layer, the layer that
computes the probabilities of the 1000 ImageNet classes, biases included, as classifier_params.
2. Build the DenseNet-121 network without pretrained weights and store the number of its weights,
biases included, as densenet_params.
3. Download the list of the files of the ACDC cardiac MRI data set from this address:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/acdc/acdc_files.csv
For every file, the list gives the patient (patient), the set of the patient (split: training or
testing) and the name of the file (file). Download the files of patient134. The download address of
a file is built from its split, patient and file values in the list; for example, the file
patient001_frame01.nii.gz has this address:
https://huggingface.co/datasets/MedOtter/ACDC/resolve/main/training/patient001/patient001_frame01.nii.gz
Save the files in the folder acdc/patient134, and do not download again files that are already
there.
4. The file patient134_frame01.nii.gz holds the short-axis slices of the patient at end-diastole.
Bring slice 6 of this file, counting from 0, into the form that EfficientNet-B0 needs. Print the
five most likely ImageNet classes that the network predicts for this slice, with their names and
probabilities.
5. Print effnet_params, classifier_params and densenet_params.
```

**Expected result.** effnet_params is 5,288,548, classifier_params 1,281,000 and densenet_params 7,978,856.

### Application 1.2: Frozen features and a new last layer for ACDC

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-04/NB04_transfer_learning.ipynb#scrollTo=stop-1-2-prompt) · [Topic 3 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-04/lecture.html#topic-3)

#### Prompt 1.2: Frozen features of EfficientNet-B0 for normal hearts, DCM and HCM

```text
Write an application in Python that runs in a single code cell. Use PyTorch for deep learning.
1. Download the list of the files of the ACDC cardiac MRI data set from this address:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/acdc/acdc_files.csv
For every file, the list gives the patient (patient), the group of the patient (group), whether the
patient belongs to the training or the test set (split: training or testing), the numbers of the
end-diastolic and end-systolic frames (ed_frame and es_frame), the name of the file (file) and its
identifier (item_id).
2. Download all files of the 90 patients whose group is normal (NOR), dilated cardiomyopathy (DCM)
or hypertrophic cardiomyopathy (HCM). The download address of a file is built from its split,
patient and file values in the list; for example, the file patient001_frame01.nii.gz has this
address:
https://huggingface.co/datasets/MedOtter/ACDC/resolve/main/training/patient001/patient001_frame01.nii.gz
Save the files of every patient in a folder named after the patient inside the folder acdc (for
example acdc/patient001), and do not download again files that are already there.
3. The short-axis slices of a frame are in a file named with the name of the patient and the frame
number with two digits (for example patient001_frame01.nii.gz). The contours of the expert are in
the file with the same name and _gt at the end (for example patient001_frame01_gt.nii.gz). In the
contours, 1 marks the right ventricle, 2 the myocardium and 3 the left ventricular cavity. The pixel
size in mm is in the header of the files.
4. For every patient, choose the three slices in the middle of the slices that contain the left
ventricular cavity at end-diastole. In each slice, cut a square of 128 mm × 128 mm, centred on the
myocardium and the left ventricular cavity, from both the end-diastolic and the end-systolic image.
Scale the brightness of the squares to the range 0 to 1, leaving out the lowest and the highest 1
percent of the values. Use the end-diastolic square, the end-systolic square and their mean as the
three colour channels of the image.
5. Use EfficientNet-B0 pretrained on ImageNet without changing its weights (frozen). Bring every
slice to 224 × 224 pixels and normalise it like the ImageNet images. Compute the 1280 numbers that
the network gives just before its classification layer as the features of the slice.
6. Train a logistic regression with standardised features on the slices of the training patients.
For each of the 30 test patients, average the probabilities of the three slices and take the group
with the highest probability as the prediction for the patient. Store the accuracy on the test
patients as frozen_accuracy.
7. Store as head_weights the number of weights, biases included, of a new last layer that would turn
the 1280 features into the three groups. Print frozen_accuracy and head_weights.
```

**Expected result.** frozen_accuracy, the accuracy of the frozen features on the 30 test patients, is at least 0.7, and head_weights is 3,843.

## Stop 2: Learning from few labelled patients

### Application 2.1: Few patients: Frozen features against fine-tuning

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-04/NB04_transfer_learning.ipynb#scrollTo=stop-2-1-prompt) · [Topic 4 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-04/lecture.html#topic-4)

#### Prompt 2.1: A learning curve of the frozen features

```text
Write an application in Python that runs in a single code cell. Use PyTorch for deep learning.
1. Download the list of the files of the ACDC cardiac MRI data set from this address:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/acdc/acdc_files.csv
For every file, the list gives the patient (patient), the group of the patient (group), whether the
patient belongs to the training or the test set (split: training or testing), the numbers of the
end-diastolic and end-systolic frames (ed_frame and es_frame), the name of the file (file) and its
identifier (item_id).
2. Download all files of the 90 patients whose group is normal (NOR), dilated cardiomyopathy (DCM)
or hypertrophic cardiomyopathy (HCM). The download address of a file is built from its split,
patient and file values in the list; for example, the file patient001_frame01.nii.gz has this
address:
https://huggingface.co/datasets/MedOtter/ACDC/resolve/main/training/patient001/patient001_frame01.nii.gz
Save the files of every patient in a folder named after the patient inside the folder acdc (for
example acdc/patient001), and do not download again files that are already there.
3. The short-axis slices of a frame are in a file named with the name of the patient and the frame
number with two digits (for example patient001_frame01.nii.gz). The contours of the expert are in
the file with the same name and _gt at the end (for example patient001_frame01_gt.nii.gz). In the
contours, 1 marks the right ventricle, 2 the myocardium and 3 the left ventricular cavity. The pixel
size in mm is in the header of the files.
4. For every patient, choose the three slices in the middle of the slices that contain the left
ventricular cavity at end-diastole. In each slice, cut a square of 128 mm × 128 mm, centred on the
myocardium and the left ventricular cavity, from both the end-diastolic and the end-systolic image.
Scale the brightness of the squares to the range 0 to 1, leaving out the lowest and the highest 1
percent of the values. Use the end-diastolic square, the end-systolic square and their mean as the
three colour channels of the image.
5. Use EfficientNet-B0 pretrained on ImageNet without changing its weights (frozen). Bring every
slice to 224 × 224 pixels and normalise it like the ImageNet images. Compute the 1280 numbers that
the network gives just before its classification layer as the features of the slice.
6. Try learning from few patients: For each k (1, 2, 5, 10 and 15), choose k random patients from
each group of the training set and train a logistic regression with standardised features on the
slices of these patients only. Make the choice five times with different patients for every k, and
once for k = 15. Each time, compute the accuracy on the 30 test patients by averaging the
probabilities of the three slices of each patient. Use the number 2026 wherever randomness is
needed.
7. For every k, store the mean, the smallest and the largest accuracy in a table named few_table,
with the values of k as rows and mean, min and max as columns, and print the table. Plot the mean
accuracy against k, with the range between the smallest and the largest value.
```

**Expected result.** The table few_table has a mean accuracy of at least 0.7 for 15 patients per group and a lower mean for one patient per group.

### Application 2.2: Mini project: Reduced EF on the echocardiograms of CAMUS

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-04/NB04_transfer_learning.ipynb#scrollTo=stop-2-2-prompt) · [Topic 5 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-04/lecture.html#topic-5)

#### Prompt 2.2: A reduced EF from the frozen features of the two apical views

```text
Write an application in Python that runs in a single code cell. Use PyTorch for deep learning.
1. Download the list of the files of the CAMUS echocardiography data set from this address:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/camus/camus_files.csv
For every file, the list gives the patient (patient), the set of the patient (split: training,
validation or testing), the name of the file (file) and its identifier (item_id). This application
uses 300 patients: With the names sorted, the first 200 patients of the training set are the
training patients, the 50 patients of the validation set are the validation patients and the 50
patients of the testing set are the test patients.
2. Download all files of these 300 patients. The download address of a file is built from its
patient and file values in the list; for example, the file patient0001_2CH_ED.nii.gz has this
address:
https://huggingface.co/datasets/miyuki17/CAMUS_public/resolve/main/database_nifti/patient0001/patient0001_2CH_ED.nii.gz
Save the files of every patient in a folder named after the patient inside the folder camus (for
example camus/patient0001). Do not download again files that are already there, and download several
files at the same time to make it faster. After an HTTP 429 answer, wait 30 seconds and try again.
3. Every patient has two apical views (2CH and 4CH). The end-diastolic (ED) and end-systolic (ES)
frames of these views are in separate files; the name of a file holds the name of the patient, the
view and the phase (for example patient0001_2CH_ED.nii.gz). In the file Info_2CH.cfg in the folder
of each patient, the line that starts with "EF:" gives the ejection fraction of the patient in CAMUS
(for example "EF: 42").
4. For each view of every patient, scale the brightness of the frames to the range 0 to 1, and use
the end-diastolic frame, the end-systolic frame and their mean as the three colour channels of the
image. Use EfficientNet-B0 pretrained on ImageNet without changing its weights (frozen): Bring the
image to 224 × 224 pixels, normalise it like the ImageNet images and compute the 1280 numbers that
the network gives just before its classification layer. Put the 2CH and 4CH features of every
patient one after the other to get 2560 numbers.
5. Patients with an ejection fraction below 50 percent form the low EF group. Train a logistic
regression with standardised features on the 200 training patients and store its AUC for low EF on
the 50 patients of the testing set as mini_auc. Plot the ROC curve of this model.
6. Train the same model ten times with 20 random patients from each class of the training patients
and store the mean of the ten AUC values as mini_auc_20. Use the number 2026 wherever randomness is
needed. Print mini_auc and mini_auc_20.
```

**Expected result.** mini_auc, the AUC of all 200 training patients for an EF below 50 percent, is at least 0.7, and mini_auc_20, the mean AUC with 20 patients per class, is lower.

## Stop 3: The U-Net, automatic EF and clinical validation

### Application 3.1: A U-Net for the echocardiograms of CAMUS

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-04/NB04_transfer_learning.ipynb#scrollTo=stop-3-1-prompt) · [Topic 7 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-04/lecture.html#topic-7)

#### Prompt 3.1: A U-Net for the LV cavity, the myocardium and the left atrium

```text
Write an application in Python that runs in a single code cell. Use PyTorch for deep learning.
1. Download the list of the files of the CAMUS echocardiography data set from this address:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/camus/camus_files.csv
For every file, the list gives the patient (patient), the set of the patient (split: training,
validation or testing), the name of the file (file) and its identifier (item_id). This application
uses 300 patients: With the names sorted, the first 200 patients of the training set are the
training patients, the 50 patients of the validation set are the validation patients and the 50
patients of the testing set are the test patients.
2. Download all files of these 300 patients. The download address of a file is built from its
patient and file values in the list; for example, the file patient0001_2CH_ED.nii.gz has this
address:
https://huggingface.co/datasets/miyuki17/CAMUS_public/resolve/main/database_nifti/patient0001/patient0001_2CH_ED.nii.gz
Save the files of every patient in a folder named after the patient inside the folder camus (for
example camus/patient0001). Do not download again files that are already there, and download several
files at the same time to make it faster. After an HTTP 429 answer, wait 30 seconds and try again.
3. The end-diastolic (ED) and end-systolic (ES) frames of the two apical views (2CH and 4CH) of
every patient are in separate files; the name of a file holds the name of the patient, the view and
the phase (for example patient0001_2CH_ED.nii.gz). The outlines drawn by the expert are in the files
with the same name and _gt at the end (for example patient0001_2CH_ED_gt.nii.gz). In the outlines, 0
marks the background, 1 the left ventricular (LV) cavity, 2 the myocardium and 3 the left atrium.
Bring the four frames of every patient and their outlines to 96 × 96 pixels. Scale the brightness of
the frames to the range 0 to 1, and keep the values of the labels when the outlines are made
smaller.
4. Build a small U-Net that separates the four classes. The encoder has three levels with 8, 16 and
32 channels, the bottom level has 64 channels, and the decoder has skip connections that join each
level to the same level of the encoder.
5. Train the network on the frames of the training patients for 15 epochs, with the sum of the cross
entropy and the Dice loss as the loss. After every epoch, compute the mean Dice coefficient of the
LV cavity on the frames of the validation patients, and use the weights of the epoch with the
highest value. Use the number 2026 wherever randomness is needed.
6. Store the mean Dice coefficient of the LV cavity on the 200 frames of the test patients as
unet_test_dice and print it. Save the weights of the network as unet_camus.pt.
```

**Expected result.** unet_test_dice, the mean Dice coefficient of the LV cavity on the 200 test frames, is at least 0.88.

### Application 3.2: The EF by the biplane method of discs

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-04/NB04_transfer_learning.ipynb#scrollTo=stop-3-2-prompt) · [Topic 8 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-04/lecture.html#topic-8)

#### Prompt 3.2: The EF of the test patients of CAMUS by the method of discs

```text
Write an application in Python that runs in a single code cell.
1. Download the list of the files of the CAMUS echocardiography data set from this address:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/camus/camus_files.csv
For every file, the list gives the patient (patient), the set of the patient (split: training,
validation or testing), the name of the file (file) and its identifier (item_id).
2. Download all files of the 50 patients whose split is testing in the list. The download address of
a file is built from its patient and file values in the list; for example, the file
patient0001_2CH_ED.nii.gz has this address:
https://huggingface.co/datasets/miyuki17/CAMUS_public/resolve/main/database_nifti/patient0001/patient0001_2CH_ED.nii.gz
Save the files of every patient in a folder named after the patient inside the folder camus (for
example camus/patient0001), and do not download again files that are already there.
3. The outlines drawn by the expert are in the files whose name holds the name of the patient, the
view (2CH or 4CH) and the phase (ED or ES) and ends with _gt (for example
patient0001_2CH_ED_gt.nii.gz). In the outlines, 1 marks the left ventricular (LV) cavity and 3 the
left atrium. The pixel sizes in mm are in the header of the files and can differ between the two
axes; compute all lengths in mm. In the file Info_2CH.cfg in the folder of each patient, the line
that starts with "EF:" gives the ejection fraction of the patient in CAMUS (for example "EF: 42").
4. In every frame, take the largest connected part of the LV cavity, with its holes filled. The
mitral annulus is the pixels of the LV cavity next to the left atrium; find them by widening the
left atrium by two pixels (if no pixel is found, widen it a little more). The two points of the
annulus farthest from each other are its ends, and the middle of the two ends is the base. The apex
is the point of the LV cavity farthest from the base.
5. Divide the long axis from the base to the apex into 20 equal parts and take a disc perpendicular
to the axis in the middle of each part. Measure the diameter of each disc by moving from the axis to
both sides, perpendicular to the axis, in steps of 0.25 mm until leaving the LV cavity.
6. Use the biplane method of discs: Volume (mL) = π/4 × Σ(a_i × b_i) × disc thickness / 1000, where
a_i are the disc diameters in the 2CH view and b_i those in the 4CH view (mm). As in CAMUS, the disc
thickness for both the end-diastolic and the end-systolic volume is one twentieth of the longest of
the four long axes of the patient. EF = 100 × (EDV − ESV) / EDV.
7. Store the mean absolute difference between your EF and the EF of CAMUS over the 50 patients as
disc_mae and the EF of patient0201 as case_ef, and print both.
```

**Expected result.** disc_mae, the mean absolute difference from the EF of CAMUS on the 50 test patients, is at most 2 points, and case_ef, the EF of patient 201, is about 42 percent.

### Application 3.3: Agreement with the expert: Bland-Altman

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-04/NB04_transfer_learning.ipynb#scrollTo=stop-3-3-prompt) · [Topic 9 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-04/lecture.html#topic-9)

#### Prompt 3.3: The automatic EF against the expert

```text
Write an application in Python that runs in a single code cell. Use PyTorch for deep learning.
1. Download the list of the files of the CAMUS echocardiography data set from this address:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/camus/camus_files.csv
For every file, the list gives the patient (patient), the set of the patient (split: training,
validation or testing), the name of the file (file) and its identifier (item_id). This application
uses 300 patients: With the names sorted, the first 200 patients of the training set are the
training patients, the 50 patients of the validation set are the validation patients and the 50
patients of the testing set are the test patients.
2. Download all files of these 300 patients. The download address of a file is built from its
patient and file values in the list; for example, the file patient0001_2CH_ED.nii.gz has this
address:
https://huggingface.co/datasets/miyuki17/CAMUS_public/resolve/main/database_nifti/patient0001/patient0001_2CH_ED.nii.gz
Save the files of every patient in a folder named after the patient inside the folder camus (for
example camus/patient0001). Do not download again files that are already there, and download several
files at the same time to make it faster. After an HTTP 429 answer, wait 30 seconds and try again.
3. The end-diastolic (ED) and end-systolic (ES) frames of the two apical views (2CH and 4CH) of
every patient are in separate files; the name of a file holds the name of the patient, the view and
the phase (for example patient0001_2CH_ED.nii.gz). The outlines drawn by the expert are in the files
with the same name and _gt at the end (for example patient0001_2CH_ED_gt.nii.gz). In the outlines, 0
marks the background, 1 the left ventricular (LV) cavity, 2 the myocardium and 3 the left atrium.
The pixel sizes in mm are in the header of the files and can differ between the two axes; compute
all lengths in mm. Bring the four frames of every patient and their outlines to 96 × 96 pixels.
Scale the brightness of the frames to the range 0 to 1, and keep the values of the labels when the
outlines are made smaller. Also keep the outlines of every frame in their original size.
4. Build a small U-Net that separates the four classes. The encoder has three levels with 8, 16 and
32 channels, the bottom level has 64 channels, and the decoder has skip connections that join each
level to the same level of the encoder. If the file unet_camus.pt exists and fits this network, load
the weights of the network from this file. If the file does not exist or does not fit, train the
network as follows and save its weights as unet_camus.pt: Train the network on the frames of the
training patients for 15 epochs, with the sum of the cross entropy and the Dice loss as the loss.
After every epoch, compute the mean Dice coefficient of the LV cavity on the frames of the
validation patients, and use the weights of the epoch with the highest value. Use the number 2026
wherever randomness is needed.
5. For every frame of the test patients, enlarge the probability maps that the network computes for
the four classes to the original size of the frame, and take the class with the highest probability
at every pixel as the outline of the network.
6. Compute EDV, ESV and EF from the outlines of the expert and of the network with the biplane
method of discs. In every frame, take the largest connected part of the LV cavity, with its holes
filled. The mitral annulus is the pixels of the LV cavity next to the left atrium; find them by
widening the left atrium by two pixels (if no pixel is found, widen it a little more). The two
points of the annulus farthest from each other are its ends, and the middle of the two ends is the
base. The apex is the point of the LV cavity farthest from the base. Divide the long axis from the
base to the apex into 20 equal parts and take a disc perpendicular to the axis in the middle of each
part. Measure the diameter of each disc by moving from the axis to both sides, perpendicular to the
axis, in steps of 0.25 mm until leaving the LV cavity. Volume (mL) = π/4 × Σ(a_i × b_i) × disc
thickness / 1000, where a_i are the disc diameters in the 2CH view and b_i those in the 4CH view
(mm). As in CAMUS, the disc thickness for both the end-diastolic and the end-systolic volume is one
twentieth of the longest of the four long axes of the patient. EF = 100 × (EDV − ESV) / EDV.
7. For every test patient, compute the difference between the EF of the network and the EF of the
expert (network minus expert). Store the mean of the differences as ef_bias, the mean minus 1.96
standard deviations as ef_low and the mean plus 1.96 standard deviations as ef_high, with the sample
standard deviation. Print these three values and draw a Bland-Altman plot for EF.
8. Divide the EF values of the expert and of the network into the ranges 40 percent or less, 41-49
percent and 50 percent or more, and print the cross table of the two measurements.
```

**Expected result.** ef_bias, the mean difference of the EF of the network from the expert, lies between −10 and 2 points, and the limits of agreement ef_low and ef_high are less than 60 points apart.

## Weekly project: Automatic ejection fraction

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-04/NB04_transfer_learning.ipynb#scrollTo=project)

```text
Write an application in Python that runs in a single code cell. Use PyTorch for deep learning.
1. Download the list of the files of the CAMUS echocardiography data set from this address:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/camus/camus_files.csv
For every file, the list gives the patient (patient), the set of the patient (split: training,
validation or testing), the name of the file (file) and its identifier (item_id). This application
uses 300 patients: With the names sorted, the first 200 patients of the training set are the
training patients, the 50 patients of the validation set are the validation patients and the 50
patients of the testing set are the test patients.
2. Download all files of these 300 patients. The download address of a file is built from its
patient and file values in the list; for example, the file patient0001_2CH_ED.nii.gz has this
address:
https://huggingface.co/datasets/miyuki17/CAMUS_public/resolve/main/database_nifti/patient0001/patient0001_2CH_ED.nii.gz
Save the files of every patient in a folder named after the patient inside the folder camus (for
example camus/patient0001). Do not download again files that are already there, and download several
files at the same time to make it faster. After an HTTP 429 answer, wait 30 seconds and try again.
3. The end-diastolic (ED) and end-systolic (ES) frames of the two apical views (2CH and 4CH) of
every patient are in separate files; the name of a file holds the name of the patient, the view and
the phase (for example patient0001_2CH_ED.nii.gz). The outlines drawn by the expert are in the files
with the same name and _gt at the end (for example patient0001_2CH_ED_gt.nii.gz). In the outlines, 0
marks the background, 1 the left ventricular (LV) cavity, 2 the myocardium and 3 the left atrium.
The pixel sizes in mm are in the header of the files and can differ between the two axes; compute
all lengths in mm. Bring the four frames of every patient and their outlines to 96 × 96 pixels.
Scale the brightness of the frames to the range 0 to 1, and keep the values of the labels when the
outlines are made smaller. Also keep the outlines of every frame in their original size. Read the
sex (Sex), the age (Age) and the quality of the two views (ImageQuality) of every patient from the
files Info_2CH.cfg and Info_4CH.cfg in the folder of the patient.
4. Build a small U-Net that separates the four classes. The encoder has three levels with 8, 16 and
32 channels, the bottom level has 64 channels, and the decoder has skip connections that join each
level to the same level of the encoder. If the file unet_camus.pt exists and fits this network, load
the weights of the network from this file. If the file does not exist or does not fit, train the
network as follows and save its weights as unet_camus.pt: Train the network on the frames of the
training patients for 15 epochs, with the sum of the cross entropy and the Dice loss as the loss.
After every epoch, compute the mean Dice coefficient of the LV cavity on the frames of the
validation patients, and use the weights of the epoch with the highest value. Use the number 2026
wherever randomness is needed.
5. For every frame of the test patients, enlarge the probability maps that the network computes for
the four classes to the original size of the frame, and take the class with the highest probability
at every pixel as the outline of the network. Compute the mean Dice coefficient of the LV cavity
over the four frames of every patient.
6. Compute EDV, ESV and EF from the outlines of the expert and of the network with the biplane
method of discs. In every frame, take the largest connected part of the LV cavity, with its holes
filled. The mitral annulus is the pixels of the LV cavity next to the left atrium; find them by
widening the left atrium by two pixels (if no pixel is found, widen it a little more). The two
points of the annulus farthest from each other are its ends, and the middle of the two ends is the
base. The apex is the point of the LV cavity farthest from the base. Divide the long axis from the
base to the apex into 20 equal parts and take a disc perpendicular to the axis in the middle of each
part. Measure the diameter of each disc by moving from the axis to both sides, perpendicular to the
axis, in steps of 0.25 mm until leaving the LV cavity. Volume (mL) = π/4 × Σ(a_i × b_i) × disc
thickness / 1000, where a_i are the disc diameters in the 2CH view and b_i those in the 4CH view
(mm). As in CAMUS, the disc thickness for both the end-diastolic and the end-systolic volume is one
twentieth of the longest of the four long axes of the patient. EF = 100 × (EDV − ESV) / EDV.
7. Build a table named report with one row for every test patient and the names of the patients as
row names. The table has the columns sex, age, quality, dice, edv_expert, esv_expert, ef_expert,
edv_network, esv_network and ef_network, and the columns range_expert and range_network, which give
the EF range of the expert and of the network as ≤40, 41-49 or ≥50.
8. Print the mean Dice coefficient by image quality, the mean difference between the network and the
expert and the limits of agreement for EF, EDV and ESV, and the cross table of the two EF ranges.
9. Show the four frames of the three patients with the largest absolute difference in EF, with the
outline of the LV cavity of the expert in green and that of the network in orange, and with the note
"CAMUS, CC BY-NC-SA 4.0".
10. Build an interactive screen under the cell. The screen has a drop-down list for choosing one of
the 50 test patients, with patient0201 chosen first, a text area that shows the values of the chosen
patient in the table report, and a picture area that shows the four frames of the patient with both
outlines. When another patient is chosen, the text and the picture are updated.
11. Store the EF range of the network for patient0201 as text named case_range.
```

**Expected result.** The table report has one row for each of the 50 test patients, the EF of the expert for patient0201 is about 42 percent, case_range is one of the three ranges of the EF, and the screen of the laboratory appears below the cell.

## Fix prompt

If the code of a prompt stops with an error, or if the check cell prints *not yet*, send the text below to the AI tool. Replace the square brackets with the whole error message, or with the text of the check cell.

```text
The code you wrote did not give the expected result: [error message or text of the check cell].
Explain the cause of the problem in two sentences and write the whole code again, corrected.
```

---

*Prof. Dr. Utku Kose · Süleyman Demirel University · [utkukose.com](https://www.utkukose.com) · Content CC BY 4.0, code MIT.*
