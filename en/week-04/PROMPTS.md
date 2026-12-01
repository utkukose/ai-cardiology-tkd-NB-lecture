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
Write an application in Python that runs in a single code cell.
1. Build EfficientNet-B0 of torchvision with the weights EfficientNet_B0_Weights.IMAGENET1K_V1 and
set it to evaluation mode. Count all its parameters and store the number as effnet_params; count the
parameters of its last layer (the attribute classifier) and store them as classifier_params.
2. Build DenseNet-121 of torchvision with weights=None and store the number of its parameters as
densenet_params.
3. Download the file list of the ACDC data set from
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/acdc/acdc_files.csv
as acdc_files.csv, unless the file is already there (columns patient, group, split, ed_frame,
es_frame, file, item_id). Download the files of patient134 from
https://humanheart-project.creatis.insa-lyon.fr/database/api/v1/item/<item_id>/download into
acdc/patient134/<file>; skip files that already exist.
4. Read patient134_frame01.nii.gz with nibabel, take the slice with index 6 of its third axis,
transpose it with .T, scale it between its 1st and 99th percentile to 0 to 1, repeat it as three
channels, resize it to 224 × 224 with torch.nn.functional.interpolate (bilinear) and normalise each
channel with the mean (0.485, 0.456, 0.406) and the standard deviation (0.229, 0.224, 0.225) of
ImageNet.
5. Print the five most likely classes of ImageNet for this image with their softmax probabilities,
using the names in EfficientNet_B0_Weights.IMAGENET1K_V1.meta["categories"].
6. Print effnet_params, classifier_params and densenet_params with commas as thousands separators.
```

**Expected result.** effnet_params is 5,288,548, classifier_params 1,281,000 and densenet_params 7,978,856.

### Application 1.2: Frozen features and a new last layer for ACDC

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-04/NB04_transfer_learning.ipynb#scrollTo=stop-1-2-prompt) · [Topic 3 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-04/lecture.html#topic-3)

#### Prompt 1.2: Frozen features of EfficientNet-B0 for normal hearts, DCM and HCM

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
digits>.nii.gz and their contours <patient>_frame<two digits>_gt.nii.gz (label 1 RV, 2 myocardium, 3
LV).
3. For every patient, take the three slices nearest to the middle of the slices that contain label 3
at ED. For each slice, cut a square of 128 mm around the centre of mass of labels 2 and 3 at ED
(after .T) from the ED and the ES image, resample it to 64 × 64 pixels with
scipy.ndimage.map_coordinates (order 1), using the pixel size of header.get_zooms(), and scale it
between its 1st and 99th percentile of the values above 0 to 0 to 1.
4. The test set is the patients with split testing. From the training patients, choose 5 patients of
each group for validation with np.random.RandomState(2026).choice on the sorted names; the others
are for training.
5. Turn each slice into three channels, ED, ES and their mean, resize it to 128 × 128 (bilinear) and
normalise it with the mean (0.485, 0.456, 0.406) and the standard deviation (0.229, 0.224, 0.225) of
ImageNet.
6. Build EfficientNet-B0 of torchvision with the weights EfficientNet_B0_Weights.IMAGENET1K_V1 in
evaluation mode and compute, without gradients, the 1280 numbers of avgpool(features(x)) for every
slice.
7. Fit a pipeline of StandardScaler and LogisticRegression(C=0.1, max_iter=5000) on the training
slices. For each of the 30 test patients, average the probabilities of the three slices and take the
group with the largest mean. Store the accuracy of the 30 test patients as frozen_accuracy.
8. Store as head_weights the number of weights of a new last layer that would turn the 1280 features
into the three groups (weights and biases), and print frozen_accuracy and head_weights.
```

**Expected result.** frozen_accuracy, the accuracy of the frozen features on the 30 test patients, is at least 0.8, and head_weights is 3,843.

## Stop 2: Learning from few labelled patients

### Application 2.1: Few patients: Frozen features against fine-tuning

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-04/NB04_transfer_learning.ipynb#scrollTo=stop-2-1-prompt) · [Topic 4 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-04/lecture.html#topic-4)

#### Prompt 2.1: A learning curve of the frozen features

```text
Write an application in Python that runs in a single code cell.
1. Download the file list of the ACDC data set from
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/acdc/acdc_files.csv
as acdc_files.csv, unless the file is already there (columns patient, group, split, ed_frame,
es_frame, file, item_id). For the 90 patients whose group is NOR, DCM or HCM, download all files
from https://humanheart-project.creatis.insa-lyon.fr/database/api/v1/item/<item_id>/download into
acdc/<patient>/<file>; skip files that already exist.
2. Prepare three slices of every patient, the test set (split testing) and 5 validation patients per
group exactly as in prompt 1.2, and compute the 1280 frozen features of EfficientNet-B0
(IMAGENET1K_V1) of every slice from its three channels ED, ES and their mean at 128 × 128,
normalised like ImageNet.
3. With rng = np.random.default_rng(2026), for k in 1, 2, 5, 10 and 15 and for five draws (one draw
for k = 15), choose k training patients of each group with rng.choice on the sorted names of the
group, without repetition, in the order NOR, DCM, HCM.
4. For each draw, fit a pipeline of StandardScaler and LogisticRegression(C=0.1, max_iter=5000) on
the slices of the chosen patients and compute the accuracy on the 30 test patients, averaging the
probabilities of the three slices of each patient.
5. Store as few_table a table with one row per k (the index k) and the columns mean, min and max of
the accuracies, print it and draw the mean against k with the range from min to max.
```

**Expected result.** The table few_table has a mean accuracy of at least 0.8 for 15 patients per group and a lower mean for one patient per group.

### Application 2.2: Mini project: Reduced EF on the echocardiograms of CAMUS

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-04/NB04_transfer_learning.ipynb#scrollTo=stop-2-2-prompt) · [Topic 5 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-04/lecture.html#topic-5)

#### Prompt 2.2: A reduced EF from the frozen features of the two apical views

```text
Write an application in Python that runs in a single code cell.
1. Download the file list of CAMUS from
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/camus/camus_files.csv
as camus_files.csv, unless the file is already there (columns patient, split, file, item_id, bytes).
The patients of the course are the first 200 patients of the split training in sorted order, all
patients of the split validation and all of the split testing.
2. Download all files of these 300 patients from
https://humanheart-project.creatis.insa-lyon.fr/database/api/v1/item/<item_id>/download into
camus/<patient>/<file>; skip files that already exist, and use a ThreadPoolExecutor with 8 workers.
3. The image of a view and phase is camus/<patient>/<patient>_<2CH or 4CH>_<ED or ES>.nii.gz; read
it with nibabel and transpose it with .T. Info_2CH.cfg has lines "Key: value"; its key EF gives the
ejection fraction of the patient.
4. For each patient and each of the two views, put ED/255, ES/255 and their mean into three
channels, resize them to 128 × 128 (bilinear), normalise them with the mean (0.485, 0.456, 0.406)
and the standard deviation (0.229, 0.224, 0.225) of ImageNet and compute, without gradients, the
1280 numbers of avgpool(features(x)) of EfficientNet-B0 (IMAGENET1K_V1, evaluation mode).
Concatenate the 2CH and the 4CH features of each patient into 2560 numbers.
5. The label is 1 when the EF is below 50 percent. Fit a pipeline of StandardScaler and
LogisticRegression(C=0.1, max_iter=5000) on the 200 training patients and store the AUC on the 50
test patients as mini_auc.
6. With rng = np.random.default_rng(2026), repeat the fit ten times with 20 training patients of
each class drawn with rng.choice without repetition, and store the mean of the ten AUC values as
mini_auc_20. Print mini_auc and mini_auc_20 and draw the ROC curve of the model of step 5.
```

**Expected result.** mini_auc, the AUC of all 200 training patients for an EF below 50 percent, is at least 0.75, and mini_auc_20, the mean AUC with 20 patients per class, is lower.

## Stop 3: The U-Net, automatic EF and clinical validation

### Application 3.1: A U-Net for the echocardiograms of CAMUS

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-04/NB04_transfer_learning.ipynb#scrollTo=stop-3-1-prompt) · [Topic 7 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-04/lecture.html#topic-7)

#### Prompt 3.1: A U-Net for the LV cavity, the myocardium and the left atrium

```text
Write an application in Python that runs in a single code cell.
1. Download the file list of CAMUS from
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/camus/camus_files.csv
as camus_files.csv, unless the file is already there (columns patient, split, file, item_id, bytes).
The patients of the course are the first 200 patients of the split training in sorted order
(training), all patients of the split validation (validation) and all of the split testing (test).
2. Download all files of these 300 patients from
https://humanheart-project.creatis.insa-lyon.fr/database/api/v1/item/<item_id>/download into
camus/<patient>/<file>; skip files that already exist, and use a ThreadPoolExecutor with 8 workers.
3. For every patient, read the four frames camus/<patient>/<patient>_<2CH or 4CH>_<ED or ES>.nii.gz
and their outlines <...>_gt.nii.gz with nibabel, transposed with .T. The outlines have the labels 0
background, 1 LV cavity, 2 myocardium and 3 left atrium. Resize the images to 96 × 96 with PIL
(bilinear) and divide them by 255; resize the outlines with the nearest neighbour.
4. After torch.manual_seed(2026), build a U-Net with four classes: blocks of two Conv2d (3 × 3,
padding 1), each followed by BatchNorm2d and ReLU; three steps down with 8, 16 and 32 channels and
max pooling, a bottom of 64 channels, three steps up with ConvTranspose2d (2 × 2, stride 2),
concatenation with the output of the same level and a block, and a last Conv2d of 1 × 1 to 4
channels.
5. Train it for 15 epochs on the training frames with Adam and OneCycleLR (max_lr 0.003 over all
steps), mini-batches of 16 frames in a random order of a torch.Generator seeded with 2026, and the
loss cross-entropy + soft Dice loss (1 minus the mean soft Dice of the classes 1 to 3, with 1 added
to the numerator and to the denominator). After each epoch, compute the Dice coefficient of label 1
on the validation frames in evaluation mode and keep the weights of the epoch with the highest mean.
6. Store the mean Dice coefficient of label 1 on the 200 test frames as unet_test_dice, print it and
save the weights of the network as unet_camus.pt.
```

**Expected result.** unet_test_dice, the mean Dice coefficient of the LV cavity on the 200 test frames, is at least 0.88.

### Application 3.2: The EF by the biplane method of discs

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-04/NB04_transfer_learning.ipynb#scrollTo=stop-3-2-prompt) · [Topic 8 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-04/lecture.html#topic-8)

#### Prompt 3.2: The EF of the test patients of CAMUS by the method of discs

```text
Write an application in Python that runs in a single code cell.
1. Download the file list of CAMUS from
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/camus/camus_files.csv
as camus_files.csv, unless the file is already there (columns patient, split, file, item_id, bytes).
Download all files of the patients of the split testing from
https://humanheart-project.creatis.insa-lyon.fr/database/api/v1/item/<item_id>/download into
camus/<patient>/<file>; skip files that already exist.
2. Read the outlines camus/<patient>/<patient>_<2CH or 4CH>_<ED or ES>_gt.nii.gz with nibabel,
transposed with .T; the size of a pixel in mm (row, column) is (zooms[1], zooms[0]) of
header.get_zooms() of the image. Label 1 is the LV cavity and label 3 the left atrium. Info_2CH.cfg
has lines "Key: value"; its key EF gives the EF of CAMUS.
3. In each frame, keep the largest connected region of label 1 with its holes filled. Take as the
annulus the cavity pixels within two dilations of label 3, as points in mm; its two ends are the
pair of points farthest apart, and the base is their middle. The apex is the cavity point farthest
from the base.
4. Cut the cavity into 20 discs perpendicular to the axis from the base to the apex, at the middles
of 20 equal parts. For each disc, walk from the axis along the perpendicular in steps of 0.25 mm to
both sides until leaving the cavity; the two distances give the diameter.
5. The volume is π/4 × the sum of a_i × b_i (2CH diameters a_i, 4CH diameters b_i) × the thickness,
divided by 1000 for mL. As in CAMUS, both EDV and ESV use the thickness of the longest of the four
long axes divided by 20. EF = 100 × (EDV − ESV)/EDV.
6. Store as disc_mae the mean absolute difference between this EF and the EF of CAMUS over the 50
test patients, and as case_ef the EF of patient0201; print both.
```

**Expected result.** disc_mae, the mean absolute difference from the EF of CAMUS on the 50 test patients, is at most 2 points, and case_ef, the EF of patient 201, is about 42 percent.

### Application 3.3: Agreement with the expert: Bland-Altman

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-04/NB04_transfer_learning.ipynb#scrollTo=stop-3-3-prompt) · [Topic 9 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-04/lecture.html#topic-9)

#### Prompt 3.3: The automatic EF against the expert

```text
Write an application in Python that runs in a single code cell.
1. Download the 300 patients of CAMUS of the course and prepare their four frames at 96 × 96 exactly
as in prompt 3.1 (steps 1 to 3). Keep the original outlines and the size of a pixel in mm (row,
column) = (zooms[1], zooms[0]) of each frame.
2. Build the U-Net of prompt 3.1 after torch.manual_seed(2026). If the file unet_camus.pt exists,
load its weights; otherwise train the network as in prompt 3.1 and save the weights as
unet_camus.pt.
3. For the 50 test patients, compute the softmax probabilities of the network, resize each of the
four probability maps of a frame to the original size of the frame with PIL (bilinear) and take the
class with the largest probability as the outline of the network.
4. Compute EDV, ESV and EF from the outlines of the expert and from those of the network with the
biplane method of discs exactly as in prompt 3.2 (steps 3 to 5).
5. For the EF, compute the differences network − expert, their mean (the bias) and the limits of
agreement bias ± 1.96 × SD (SD with ddof=1). Store them as ef_bias, ef_low and ef_high, print them
and draw a Bland-Altman plot of the EF.
6. Print the cross table of the EF of the expert and of the network in the three ranges 40 percent
or less, 41 to 49 percent and 50 percent or more.
```

**Expected result.** ef_bias, the mean difference of the EF of the network from the expert, lies between −8 and 2 points, and the limits of agreement ef_low and ef_high are less than 50 points apart.

## Weekly project: Automatic ejection fraction

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-04/NB04_transfer_learning.ipynb#scrollTo=project)

```text
Write an application in Python that runs in a single code cell.
1. Download the 300 patients of CAMUS of the course, prepare their frames and build, load or train
the U-Net exactly as in prompt 3.3 (steps 1 and 2). Read for each patient its sex, age and the image
quality of both views from Info_2CH.cfg and Info_4CH.cfg.
2. Compute the outlines of the network at the original size and EDV, ESV and EF from the outlines of
the expert and of the network for the 50 test patients, exactly as in prompt 3.3 (steps 3 and 4),
and the mean Dice coefficient of label 1 of the four frames of each patient.
3. Store a table report with one row per test patient (index patient) and the columns sex, age,
quality, dice, edv_expert, esv_expert, ef_expert, edv_network, esv_network, ef_network and the
ranges of the two EF (40 percent or less, 41 to 49 percent, 50 percent or more) as range_expert and
range_network.
4. Print the mean Dice by image quality, the bias and the limits of agreement of EF, EDV and ESV,
and the cross table of the two ranges.
5. Show the four frames of the three patients with the largest absolute differences of the EF, with
the outline of label 1 of the expert in green and of the network in orange, and the note "CAMUS, CC
BY-NC-SA 4.0".
6. Build a screen with ipywidgets: a Dropdown of the 50 test patients that starts with patient0201,
an HTML widget with the values of the chosen patient from report, and an Image widget with its four
frames and both outlines; update both widgets with observe when another patient is chosen. Do not
use an Output widget.
7. Store the range of the EF of the network for patient0201 as case_range (a text).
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
