# Prompts of Week 7

**Artificial Intelligence with Python: A Hands-on Training Program for Cardiologists**<br>
Turkish Society of Cardiology · First version: November 2026

[Week 7](README.md) · [Türkçe](../../tr/hafta-07/PROMPTLAR.md)

This file holds every prompt of the Python notebook of Week 7: the prompts of the parts *Prompt and application* of the applications, the prompt of the weekly project and the fix prompt. Each prompt asks an AI tool for a whole application, from the download of the data to the result. On GitHub, every prompt has a copy button in its upper right corner.

The prompts contain no patient data, and no patient data may be added to them. Real patient data are processed only on the computer of the institution; they never go into a prompt, into Google Colab or into an AI tool.

1. [Working with a prompt](#working-with-a-prompt)
2. [Stop 1: From the receptive field to attention](#stop-1-from-the-receptive-field-to-attention)
   - [Application 1.1: The angiograms of the virtual clinic and the receptive field of a convolutional network](#application-11-the-angiograms-of-the-virtual-clinic-and-the-receptive-field-of-a-convolutional-network)
   - [Application 1.2: Attention by hand: The patches of an angiogram as tokens](#application-12-attention-by-hand-the-patches-of-an-angiogram-as-tokens)
3. [Stop 2: Building a vision transformer and the mini project](#stop-2-building-a-vision-transformer-and-the-mini-project)
   - [Application 2.1: Patches and ViT-B/16](#application-21-patches-and-vit-b16)
   - [Application 2.2: A small vision transformer built with PyTorch and ViT-B/16 from the Hugging Face Hub](#application-22-a-small-vision-transformer-built-with-pytorch-and-vit-b16-from-the-hugging-face-hub)
   - [Application 2.3: Mini project: A small vision transformer from CIFAR-10 to echocardiography](#application-23-mini-project-a-small-vision-transformer-from-cifar-10-to-echocardiography)
4. [Stop 3: Stenosis detection: From synthetic patches to real angiograms](#stop-3-stenosis-detection-from-synthetic-patches-to-real-angiograms)
   - [Application 3.1: A convolutional network, a vision transformer and a hybrid model on the patches of synthetic angiograms](#application-31-a-convolutional-network-a-vision-transformer-and-a-hybrid-model-on-the-patches-of-synthetic-angiograms)
   - [Application 3.2: Stenoses on the real angiograms of ARCADE](#application-32-stenoses-on-the-real-angiograms-of-arcade)
   - [Application 3.3: Attention maps](#application-33-attention-maps)
5. [Weekly project: Stenosis detection on angiograms and attention maps](#weekly-project-stenosis-detection-on-angiograms-and-attention-maps)
6. [Fix prompt](#fix-prompt)

## Working with a prompt

| Step | What to do |
|---|---|
| 1. Copy | Copy the prompt and send it to an AI tool: Gemini in Google Colab, or ChatGPT, Claude, Copilot or Gemini in another tab of the browser. |
| 2. Paste and run | Paste the code of the AI tool into the empty cell below the prompt in the Python notebook and run it. The code downloads its data itself. |
| 3. Check | Run the check cell. It prints whether the result is right. |
| 4. Fix | If the code stops with an error or the check cell prints *not yet*, send the fix prompt. If the result is still not right, open and run the *Ready code* cell. |
| 5. Explain and record | Ask the AI tool to explain the code in plain words, and write the tool, the prompt and what was checked in your AI usage log. |

## Stop 1: From the receptive field to attention

### Application 1.1: The angiograms of the virtual clinic and the receptive field of a convolutional network

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-07/NB07_vision_transformers.ipynb#scrollTo=stop-1-1-prompt) · [Topic 1 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-07/lecture.html#topic-1)

#### Prompt 1.1: The angiograms of the catheterisation laboratory and the receptive field

```text
Write an application in Python that runs in a single code cell.
1. Download four files of the catheter laboratory of the virtual clinic; do not download them again
if they are there. The table of the lesions is at this address:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/angiograms/lesions.csv
The left and right coronary angiograms of patient VC-2427 are at these addresses:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/angiograms/VC-2427_left.png
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/angiograms/VC-2427_right.png
The stenoses of this patient are in this table:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/angiograms/VC-2427_stenoses.csv
The table of the lesions has one row for each lesion, with the columns patient_id, split, view (left
or right), vessel, territory, segment, stenosis (percent stenosis), kind and significant (1 for a
significant stenosis).
2. Draw the two angiograms of patient VC-2427 (grey images of 512 × 512 pixels) side by side. For
each stenosis of the table of the stenoses, draw the box given by the columns box_x, box_y, box_w
and box_h (top left corner, width and height) on the angiogram named in the column view: Show the
significant stenoses in red and the others in gold, and write the vessel and the percent stenosis
above the box.
3. Count the lesions in a cross table by the columns split, view and significant and print it. Store
the number of different patients with at least one significant lesion in the test set as n_test_sig.
4. Compute the receptive field after each layer of a list of layers (name, kernel size, stride): The
field starts at 1 and the total stride at 1; in each layer the field grows by (kernel size − 1) ×
total stride, and then the total stride is multiplied by the stride of the layer. Apply the
computation to a network of four times a 3 × 3 convolution (stride 1) followed by a 2 × 2 max
pooling (stride 2); print the field after each layer as a table and store the last receptive field
as field_last.
```

**Expected result.** 314 patients of the test set have a significant stenosis (n_test_sig), and after four layers of convolution and pooling the receptive field of the last position is 46 × 46 pixels (field_last).

### Application 1.2: Attention by hand: The patches of an angiogram as tokens

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-07/NB07_vision_transformers.ipynb#scrollTo=stop-1-2-prompt) · [Topic 2 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-07/lecture.html#topic-2)

#### Prompt 1.2: Self-attention between the patches of an angiogram

```text
Write an application in Python that runs in a single code cell.
1. Download the left coronary angiogram of patient VC-2427 from this address; do not download the
file again if it is there:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/angiograms/VC-2427_left.png
Shrink the image to 224 × 224 pixels with bilinear interpolation and divide the values by 255 to
bring them between 0 and 1.
2. Cut the image row by row into squares of 16 × 16 pixels; each square becomes a row of 256 numbers
(an array of 196 × 256). Take the squares number 40, 41, 54, 120 and 190 (counting from 0) as five
tokens.
3. From a random number generator started with the number 2026, draw in this order three matrices of
256 × 16 named Wq, Wk and Wv from the normal distribution with mean 0 and standard deviation 0.05.
Multiply the tokens by these matrices to get Q, K and V, and find the 5 × 5 weights of the scaled
dot-product attention with softmax(Q Kᵀ / √16) (softmax applied to each row on its own). Print the
weights with three decimals, store them as weights and draw them as a heat map.
4. Split the 16 columns of Q, K and V into four heads of four columns each, compute the weights of
each head on its own, scaled by √4, and print the weights of the first query for each head.
5. Compute the number of weights of one Transformer block of the network ViT-B/16 with d = 768 and
d_ff = 3072: 4 (d² + d) for the query, key, value and output transformations, d · d_ff + d_ff + d_ff
· d + d for the two-layer network and 4d for the two layer normalisations. Store the sum as
block_weights and print it with commas as thousands separators.
```

**Expected result.** Every row of the table of attention weights (weights, 5 × 5) sums to 1, and one block of ViT-B/16 holds 7,087,872 weights (block_weights).

## Stop 2: Building a vision transformer and the mini project

### Application 2.1: Patches and ViT-B/16

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-07/NB07_vision_transformers.ipynb#scrollTo=stop-2-1-prompt) · [Topic 3 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-07/lecture.html#topic-3)

#### Prompt 2.1: The parts of ViT-B/16 and its attention on the angiogram

```text
Write an application in Python that runs in a single code cell. Use PyTorch for deep learning.
1. Load the network ViT-B/16 with its weights trained on the ImageNet-1K data set and put it into
evaluation mode for prediction. Count the weights by parts and print them as a table: the patch
embedding layer, the class token, the positions, the 12 blocks, the last layer normalisation and the
last layer. Store the total of all weights as vit_params.
2. Download the left coronary angiogram of patient VC-2427 from this address; do not download the
file again if it is there:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/angiograms/VC-2427_left.png
Shrink the image to 224 × 224 pixels with bilinear interpolation and divide the values by 255 to
bring them between 0 and 1. Repeat the grey channel three times to build an input of 1 × 3 × 224 ×
224, and normalise each channel with the mean (0.485, 0.456, 0.406) and standard deviation (0.229,
0.224, 0.225) of the ImageNet images.
3. Print the five most likely ImageNet classes from the softmax probabilities of the network, with
the class names that come with the weights; store the name of the first class as top_class.
4. Take the attention weights of each block. For this, pass the image through the patch embedding
layer, put the class token in front and add the positions; then run the 12 blocks yourself, one
after the other. In each block, pass the tokens through the first layer normalisation, compute the
self-attention with these tokens and keep the attention table of 197 × 197, the mean of the 12
heads; add the output of the attention to the tokens, then add the output of the two-layer network
applied to the tokens after the second layer normalisation. In this way, collect 12 attention
tables. Compute the attention rollout: Start with the identity matrix; in each block turn the table
(A) into 0.5 · A + 0.5 · I, scale its rows so that they add up to 1, and multiply the previous
result from the left by this table. Store the result as roll.
5. Draw the row of the class token (the last 196 values of the first row) of block 1, block 12 and
the rollout as maps of 14 × 14, semi-transparent over the angiogram.
```

**Expected result.** ViT-B/16 holds 86,567,656 weights (vit_params), and the attention rollout is an array of 197 × 197 (roll).

### Application 2.2: A small vision transformer built with PyTorch and ViT-B/16 from the Hugging Face Hub

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-07/NB07_vision_transformers.ipynb#scrollTo=stop-2-2-prompt) · [Topic 4 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-07/lecture.html#topic-4)

#### Prompt 2.2: A small vision transformer with PyTorch and a ready model from the Hugging Face Hub

```text
Write an application in Python that runs in a single code cell. Use PyTorch for deep learning.
1. Build a small Vision Transformer for one-channel patches of 64 × 64 pixels. Patch embedding: A
convolution with an 8 × 8 kernel and a stride of 8 that turns 1 channel into 64 channels cuts the
patch into 64 tokens (8 × 8). A learned class token is put in front of the tokens, and 65 learned
position vectors are added to the tokens. Then 4 Transformer blocks follow; each block has first
layer normalisation (LayerNorm) and self-attention with 4 heads, then layer normalisation and a
two-layer network (64 → 128 → 64, with GELU between); both are added to their input through residual
connections. In the self-attention, the queries, keys and values come from one linear layer (64 →
192), the weights are computed with softmax(Q Kᵀ / √16), and a linear layer (64 → 64) gives the
output. After the last block a layer normalisation is applied, and the class token is turned into
one output by a linear layer.
2. Use the number 2026 wherever randomness is needed. Count the weights of the network by parts
(patch embedding, class token, positions, 4 blocks, last layer normalisation and last layer), print
the table and store the total as small_params. Pass two random patches through the network and print
the shapes of the tokens and of the output.
3. Load the configuration, the image processor and the weights trained for image classification of
this model from the Hugging Face Hub:
google/vit-base-patch16-224
If the weights cannot be downloaded, build the network with the same configuration and random
weights, and print this. Print the image size, the patch size and the numbers of layers, heads and
classes; store the total of the weights as hf_params.
4. Download the left coronary angiogram of patient VC-2427 from this address; do not download the
file again if it is there:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/angiograms/VC-2427_left.png
Shrink the image to 224 × 224 pixels, repeat the grey channel three times and pass it through the
image processor. If the weights came from the Hub, print the ImageNet class with the highest score
with the class names of the configuration.
```

**Expected result.** The small vision transformer holds 142,465 weights (small_params) and ViT-B/16 of the Hugging Face Hub 86,567,656 (hf_params).

### Application 2.3: Mini project: A small vision transformer from CIFAR-10 to echocardiography

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-07/NB07_vision_transformers.ipynb#scrollTo=stop-2-3-prompt) · [Topic 5 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-07/lecture.html#topic-5)

#### Prompt 2.3: Mini project: A small vision transformer from CIFAR-10 to echocardiography

```text
Write an application in Python that runs in a single code cell. Use PyTorch for deep learning.
1. Download the training and test photographs of the CIFAR-10 data set into the folder cifar10. Turn
the photographs into arrays of n × 3 × 32 × 32 and standardise each colour channel with the mean and
standard deviation of the training photographs.
2. Build a small Vision Transformer: The three-channel images of 32 × 32 pixels are cut into 64
tokens by a convolution with a 4 × 4 kernel and a stride of 4 that turns 3 channels into 64; a
learned class token and 65 learned positions are added. Then 4 Transformer blocks are applied; each
block has first layer normalisation (LayerNorm) and self-attention with 4 heads, then layer
normalisation and a two-layer network (64 → 128 → 64, with GELU between); both are added to their
input through residual connections. After a last layer normalisation, the class token is turned into
ten classes by a linear layer. Train the network with the AdamW method (learning rate 0.001, weight
decay 0.05), in batches of 128 photographs that are shuffled in every epoch, with the cross entropy
for 5 epochs. Shift the photographs of every batch at random by at most 4 pixels in each direction
and mirror half of them from left to right. Store the test accuracy as cifar_accuracy. Use the
number 2026 wherever randomness is needed.
3. Download the list of the files of the CAMUS echocardiography data set from this address:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/camus/camus_files.csv
The list gives for each file the patient (patient), the set of the patient (split: training,
validation or testing), the name of the file (file) and its identifier (item_id). Take the first 200
patients of the set training, with the names sorted, and all patients of the sets validation and
testing. Download the end-diastolic (ED) and end-systolic (ES) frames of the views 2CH and 4CH of
these patients (for example patient0001_2CH_ED.nii.gz) and their files Info_2CH.cfg. The download
address of a file is built from its patient and file values in the list; for example, the file
patient0001_2CH_ED.nii.gz is at this address:
https://huggingface.co/datasets/miyuki17/CAMUS_public/resolve/main/database_nifti/patient0001/patient0001_2CH_ED.nii.gz
Save the files of each patient in a folder named after the patient inside the folder camus (for
example camus/patient0001); do not download files again that are already there. Read the frames in
the NIfTI format, transpose them (rows and columns swap places), shrink them to 32 × 32 pixels and
divide them by 255. For each view (2CH or 4CH), the ED frame, the ES frame and the difference ES −
ED are the three channels. The label is whether the value in the line starting with "EF:" of the
file Info_2CH.cfg of the patient is below 50.
4. Compare two starts of the network: random weights, and a copy of the network trained on CIFAR-10
whose last layer is replaced by a new linear layer with one output. Train each with the Adam method
(learning rate 0.0005), in batches of 32 images, with the binary cross entropy for 30 epochs, and
use the weights of the epoch with the highest validation AUC. Store and print the two test AUC
values as auc_random and auc_cifar.
```

**Expected result.** The accuracy of the small network on the test photographs of CIFAR-10 is above 40 percent (cifar_accuracy; 0.600 in the code of the course). The test AUCs of the two starts on the echocardiograms are kept as auc_random and auc_cifar (0.783 and 0.816 in the code of the course).

## Stop 3: Stenosis detection: From synthetic patches to real angiograms

### Application 3.1: A convolutional network, a vision transformer and a hybrid model on the patches of synthetic angiograms

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-07/NB07_vision_transformers.ipynb#scrollTo=stop-3-1-prompt) · [Topic 7 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-07/lecture.html#topic-7)

#### Prompt 3.1: A convolutional network, a vision transformer and a hybrid model on synthetic patches

```text
Write an application in Python that runs in a single code cell. Use PyTorch for deep learning.
1. Download the synthetic angiogram patches prepared in the catheter laboratory of the virtual
clinic; do not download the files again if they are there. The training, validation and test patches
are in these three files:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/angiograms/patches_training.npz
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/angiograms/patches_validation.npz
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/angiograms/patches_test.npz
Each file holds the arrays X (patch × 64 × 64, values between 0 and 255) and y (1 for a patch whose
centre lies on a significant stenosis, 0 for the other patches). Divide the values of X by 255.
Standardise every patch on its own: (patch − mean) / (standard deviation + 0.02).
2. Build three networks. Convolutional network: four blocks, each with a 3 × 3 convolution, batch
normalisation, ReLU and 2 × 2 max pooling, with 16, 32, 64 and 64 channels; then the mean of each
channel over the positions and a linear layer with one output. Vision Transformer: A convolution
with an 8 × 8 kernel and a stride of 8 cuts the patch into squares of 8 × 8 pixels and turns each
square into a token of 64 numbers; a learned class token is put in front of the tokens and learned
positions are added. Then 4 Transformer blocks follow; each block has first layer normalisation
(LayerNorm) and self-attention with 4 heads, then layer normalisation and a two-layer network (64 →
128 → 64, with GELU between); both are added to their input through residual connections. After the
last block a layer normalisation is applied and the class token goes to a linear layer with one
output. Hybrid model: Three blocks with 16, 32 and 64 channels, as in the convolutional network,
turn the patch into 8 × 8 positions; these 64 positions, with the class token and learned positions,
are the tokens of 2 Transformer blocks as in the Vision Transformer; after the last layer
normalisation the class token is turned into one output.
3. Train each network with the Adam method (learning rate 0.001), in batches of 64 patches that are
shuffled in every epoch, with the binary cross entropy for 8 epochs. Turn the patches of every batch
by a random quarter turn and mirror half of them. After every epoch, compute the validation AUC and
use the weights of the epoch with the highest value. Use the number 2026 wherever randomness is
needed. Start the randomness again with 2026 before building each network.
4. Print a table with the number of weights and the test AUC of each network; store the three test
AUC values as auc_cnn, auc_vit and auc_hybrid.
```

**Expected result.** The AUC of the convolutional network on the synthetic test patches is above 0.9 (auc_cnn), and those of the vision transformer and the hybrid model are above 0.7 (auc_vit and auc_hybrid); the code of the course gives 0.965, 0.855 and 0.968.

### Application 3.2: Stenoses on the real angiograms of ARCADE

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-07/NB07_vision_transformers.ipynb#scrollTo=stop-3-2-prompt) · [Topic 8 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-07/lecture.html#topic-8)

#### Prompt 3.2: From synthetic to real angiograms

```text
Write an application in Python that runs in a single code cell. Use PyTorch for deep learning.
1. Download the archive of the ARCADE data set (451.6 MB) into the folder arcade from this address:
https://zenodo.org/records/10390295/files/arcade.zip?download=1
If the file arcade/stenosis/test/annotations/test.json is already there, do not download the archive
again. Check that the MD5 digest of the archive is c5b1973ade06f7dff210f878161e1a76, and extract
from the archive only the files whose names start with arcade/stenosis/. The folder stenosis holds
one folder for each of the sets train, val and test, named after the set. Read the JSON file in the
annotations folder of each set (for example stenosis/train/annotations/train.json): It is in the
COCO format; the list images holds the images, the list annotations the stenoses, and the bbox of
each stenosis consists of x, y, width and height. Read the images from the images folder of the same
set (for example stenosis/train/images) in grey, with values between 0 and 1.
2. Cut patches of 64 × 64 pixels from every angiogram; for this, extend the image by 64 pixels at
its edges by mirroring. Positive patches: for each stenosis, two patches whose centres are shifted
at random by at most 6 pixels in each direction from the centre of the box of the stenosis. Negative
patches: three patches for each positive patch; their centres are chosen at random among the points
that are in the top 3 percent of the black top-hat transform with a disc-shaped structuring element
of radius 6 pixels, at least 48 pixels inside the edge of the image and at least 48 pixels away from
every stenosis. Use a generator started with the number 2026 for the randomness. Standardise every
patch on its own: (patch − mean) / (standard deviation + 0.02).
3. Download the synthetic angiogram patches prepared in the catheter laboratory of the virtual
clinic; do not download the files again if they are there. The training, validation and test patches
are in these three files:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/angiograms/patches_training.npz
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/angiograms/patches_validation.npz
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/angiograms/patches_test.npz
Each file holds the arrays X (patch × 64 × 64, values between 0 and 255) and y (1 for a patch whose
centre lies on a significant stenosis, 0 for the other patches). Divide the values of X by 255.
Standardise every patch on its own: (patch − mean) / (standard deviation + 0.02). Build a
convolutional network: four blocks, each with a 3 × 3 convolution, batch normalisation, ReLU and 2 ×
2 max pooling, with 16, 32, 64 and 64 channels; then the mean of each channel over the positions and
a linear layer with one output. Train the network on the synthetic training patches with the Adam
method (learning rate 0.001), in batches of 64 patches that are shuffled in every epoch, with the
binary cross entropy for 8 epochs. Turn the patches of every batch by a random quarter turn and
mirror half of them. After every epoch, compute the validation AUC and use the weights of the epoch
with the highest value. Use the number 2026 wherever randomness is needed. Start the randomness
again with 2026 before building each network. Compute the test AUC both on the synthetic test
patches and on the ARCADE test patches; store the second as auc_syn_arcade.
4. Train the same network in the same way on the ARCADE training patches (choose the best epoch with
the ARCADE validation patches) and store the test AUC as auc_arcade. Choose the threshold that gives
a sensitivity of 0.90 on the validation patches; print the sensitivity, specificity and positive
predictive value on the test patches both at the prevalence of the patches and at a prevalence of 2
percent (PPV = Se · p / (Se · p + (1 − Sp) · (1 − p)), with p the prevalence). Store the positive
predictive value at a prevalence of 2 percent as ppv_2.
```

**Expected result.** The AUC of the network trained on synthetic patches is below 0.7 on the test patches of ARCADE (auc_syn_arcade; 0.538 in the code of the course), and that of the network trained on ARCADE is above 0.75 (auc_arcade; 0.810). The positive predictive value at a prevalence of 2 percent is below 0.5 (ppv_2; 0.032).

### Application 3.3: Attention maps

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-07/NB07_vision_transformers.ipynb#scrollTo=stop-3-3-prompt) · [Topic 9 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-07/lecture.html#topic-9)

#### Prompt 3.3: Where does the vision transformer look?

```text
Write an application in Python that runs in a single code cell. Use PyTorch for deep learning.
1. Download the archive of the ARCADE data set (451.6 MB) into the folder arcade from this address:
https://zenodo.org/records/10390295/files/arcade.zip?download=1
If the file arcade/stenosis/test/annotations/test.json is already there, do not download the archive
again. Check that the MD5 digest of the archive is c5b1973ade06f7dff210f878161e1a76, and extract
from the archive only the files whose names start with arcade/stenosis/. The folder stenosis holds
one folder for each of the sets train, val and test, named after the set. Read the JSON file in the
annotations folder of each set (for example stenosis/train/annotations/train.json): It is in the
COCO format; the list images holds the images, the list annotations the stenoses, and the bbox of
each stenosis consists of x, y, width and height. Read the images from the images folder of the same
set (for example stenosis/train/images) in grey, with values between 0 and 1.
2. Cut patches of 64 × 64 pixels from every angiogram; for this, extend the image by 64 pixels at
its edges by mirroring. Positive patches: for each stenosis, two patches whose centres are shifted
at random by at most 6 pixels in each direction from the centre of the box of the stenosis. Negative
patches: three patches for each positive patch; their centres are chosen at random among the points
that are in the top 3 percent of the black top-hat transform with a disc-shaped structuring element
of radius 6 pixels, at least 48 pixels inside the edge of the image and at least 48 pixels away from
every stenosis. Use a generator started with the number 2026 for the randomness. Standardise every
patch on its own: (patch − mean) / (standard deviation + 0.02).
3. Build a small Vision Transformer. A convolution with an 8 × 8 kernel and a stride of 8 cuts the
patch into squares of 8 × 8 pixels and turns each square into a token of 64 numbers; a learned class
token is put in front of the tokens and learned positions are added. Then 4 Transformer blocks
follow; each block has first layer normalisation (LayerNorm) and self-attention with 4 heads, then
layer normalisation and a two-layer network (64 → 128 → 64, with GELU between); both are added to
their input through residual connections. After the last block a layer normalisation is applied and
the class token goes to a linear layer with one output. Every attention layer keeps the attention
weights of its last call (patch × head × 65 × 65). Train the network on the ARCADE training patches
with the Adam method (learning rate 0.001), in batches of 64 patches that are shuffled in every
epoch, with the binary cross entropy for 8 epochs. Turn the patches of every batch by a random
quarter turn and mirror half of them. After every epoch, compute the AUC on the ARCADE validation
patches and use the weights of the epoch with the highest value. Use the number 2026 wherever
randomness is needed. Start the randomness again with 2026 before building each network. Store the
test AUC as auc_vit_arcade.
4. Compute the attention rollout for every test patch: Start with the identity matrix; in each block
take the mean of the attention weights of the heads (A), build the matrix 0.5 · A + 0.5 · I, scale
its rows so that they add up to 1, and multiply the previous result from the left by this matrix.
From the row of the class token in the result, take the shares going to the 64 tokens and make a map
of 8 × 8.
5. In every map, compute the share of the central 4 × 4 squares (rows and columns 2-5, counting from
0); store the mean over the test patches with a stenosis as share_pos and over those without as
share_neg. Draw two true positive and two true negative patches with their maps.
```

**Expected result.** The AUC of the small vision transformer on the test patches of ARCADE is above 0.8 (auc_vit_arcade; 0.930 in the code of the course). The share of the 16 central tokens is kept as share_pos for the patches with a stenosis and as share_neg for those without one (0.323 and 0.311).

## Weekly project: Stenosis detection on angiograms and attention maps

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-07/NB07_vision_transformers.ipynb#scrollTo=project)

```text
Write an application in Python that runs in a single code cell. Use PyTorch for deep learning.
1. Download the archive of the ARCADE data set (451.6 MB) into the folder arcade from this address:
https://zenodo.org/records/10390295/files/arcade.zip?download=1
If the file arcade/stenosis/test/annotations/test.json is already there, do not download the archive
again. Check that the MD5 digest of the archive is c5b1973ade06f7dff210f878161e1a76, and extract
from the archive only the files whose names start with arcade/stenosis/. The folder stenosis holds
one folder for each of the sets train, val and test, named after the set. Read the JSON file in the
annotations folder of each set (for example stenosis/train/annotations/train.json): It is in the
COCO format; the list images holds the images, the list annotations the stenoses, and the bbox of
each stenosis consists of x, y, width and height. Read the images from the images folder of the same
set (for example stenosis/train/images) in grey, with values between 0 and 1.
2. Cut patches of 64 × 64 pixels from every angiogram; for this, extend the image by 64 pixels at
its edges by mirroring. Positive patches: for each stenosis, two patches whose centres are shifted
at random by at most 6 pixels in each direction from the centre of the box of the stenosis. Negative
patches: three patches for each positive patch; their centres are chosen at random among the points
that are in the top 3 percent of the black top-hat transform with a disc-shaped structuring element
of radius 6 pixels, at least 48 pixels inside the edge of the image and at least 48 pixels away from
every stenosis. Use a generator started with the number 2026 for the randomness. Standardise every
patch on its own: (patch − mean) / (standard deviation + 0.02).
3. Build three networks for the ARCADE patches. Convolutional network: four blocks, each with a 3 ×
3 convolution, batch normalisation, ReLU and 2 × 2 max pooling, with 16, 32, 64 and 64 channels;
then the mean of each channel over the positions and a linear layer with one output. Vision
Transformer: A convolution with an 8 × 8 kernel and a stride of 8 cuts the patch into squares of 8 ×
8 pixels and turns each square into a token of 64 numbers; a learned class token is put in front of
the tokens and learned positions are added. Then 4 Transformer blocks follow; each block has first
layer normalisation (LayerNorm) and self-attention with 4 heads, then layer normalisation and a
two-layer network (64 → 128 → 64, with GELU between); both are added to their input through residual
connections. After the last block a layer normalisation is applied and the class token goes to a
linear layer with one output. Hybrid model: Three blocks with 16, 32 and 64 channels, as in the
convolutional network, turn the patch into 8 × 8 positions; these 64 positions, with the class token
and learned positions, are the tokens of 2 Transformer blocks as in the Vision Transformer; after
the last layer normalisation the class token is turned into one output. Train each network on the
ARCADE training patches with the Adam method (learning rate 0.001), in batches of 64 patches that
are shuffled in every epoch, with the binary cross entropy for 8 epochs. Turn the patches of every
batch by a random quarter turn and mirror half of them. After every epoch, compute the AUC on the
ARCADE validation patches and use the weights of the epoch with the highest value. Use the number
2026 wherever randomness is needed. Start the randomness again with 2026 before building each
network.
4. Compute the test AUC of each network. Build 2,000 bootstrap samples that draw the test angiograms
with replacement (with a generator started with 2026); in each sample, compute the AUC of the three
networks with the patches of the drawn angiograms. Print a table with the 95 percent interval of
each network, and the mean and 95 percent interval of the difference of the Vision Transformer and
of the hybrid model from the convolutional network. Store the test AUC values in a dictionary named
aucs.
5. For each network separately: Choose the threshold that gives a sensitivity of 0.90 on the
validation patches; print the sensitivity, specificity and positive predictive value on the test
patches both at the prevalence of the patches and at a prevalence of 2 percent (PPV = Se · p / (Se ·
p + (1 − Sp) · (1 − p)), with p the prevalence).
6. With the network with the highest test AUC, scan each of the 300 test angiograms with a window of
64 × 64 pixels every 32 pixels (extend the image by 32 pixels at its edges by mirroring and
standardise each window on its own). Count a stenosis as found when a window closer than 32 pixels
to the centre of its box reaches the threshold; store the share of found stenoses as found_share.
Print the mean number per angiogram of windows that reach the threshold and are more than 32 pixels
away from every stenosis.
7. For the Vision Transformer and the hybrid model, compute the attention rollout of every test
patch: Start with the identity matrix; in each block take the mean of the attention weights of the
heads (A), build the matrix 0.5 · A + 0.5 · I, scale its rows so that they add up to 1, and multiply
the previous result from the left by this matrix. From the row of the class token in the result,
take the shares going to the 64 tokens and make a map of 8 × 8. For each network, store the means of
the share of the central 4 × 4 tokens (rows and columns 2-5) over the test patches with and without
a stenosis in a dictionary named att_share. Draw two found stenoses, two missed stenoses and two
false alarms by the threshold of the Vision Transformer, with their maps.
8. Download the synthetic angiogram patches prepared in the catheter laboratory of the virtual
clinic; do not download the files again if they are there. The training, validation and test patches
are in these three files:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/angiograms/patches_training.npz
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/angiograms/patches_validation.npz
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/angiograms/patches_test.npz
Each file holds the arrays X (patch × 64 × 64, values between 0 and 255) and y (1 for a patch whose
centre lies on a significant stenosis, 0 for the other patches). Divide the values of X by 255.
Standardise every patch on its own: (patch − mean) / (standard deviation + 0.02).
Train a new hybrid model on these synthetic patches in the same way and choose its threshold so that
it gives a sensitivity of 0.90 on the synthetic validation patches.
9. Download the two angiograms and the table of the stenoses of patient VC-2427; do not download the
files again if they are there:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/angiograms/VC-2427_left.png
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/angiograms/VC-2427_right.png
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/angiograms/VC-2427_stenoses.csv
The table gives for each stenosis the view (left or right), vessel, stenosis (percent stenosis), the
centre of the stenosis (x, y) and its box (box_x, box_y, box_w, box_h). Scan the two angiograms with
the hybrid model of step 8 as in step 6, draw the probabilities as heat maps over the angiograms and
add the boxes of the stenoses. For each stenosis, store whether a window closer than 32 pixels to
its centre reaches the threshold in a dictionary named case_found whose keys give the vessel and the
percent stenosis, such as "LAD %90".
```

**Expected result.** The AUCs of the three networks on the test patches of ARCADE are above 0.75 (aucs; in the code of the course 0.810 for the convolutional network, 0.930 for the vision transformer and 0.936 for the hybrid model). When the best network scans the whole test angiograms, more than half of the stenoses are found with at least one alarm window (found_share; 0.997). The shares of attention are in the dictionary att_share, and whether the three stenoses of patient VC-2427 are found is in the dictionary case_found.

## Fix prompt

If the code of a prompt stops with an error, or if the check cell prints *not yet*, send the text below to the AI tool. Replace the square brackets with the whole error message, or with the text of the check cell.

```text
The code you wrote did not give the expected result: [error message or text of the check cell].
Explain the cause of the problem in two sentences and write the whole code again, corrected.
```

---

*Prof. Dr. Utku Kose · Süleyman Demirel University · [utkukose.com](https://www.utkukose.com) · Content CC BY 4.0, code MIT.*
