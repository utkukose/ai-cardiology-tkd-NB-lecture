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
Write an application that runs in a single code cell of Python.
1. Download the angiogram files of the virtual clinic from
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/angiograms/
: lesions.csv, VC-2427_left.png, VC-2427_right.png and VC-2427_stenoses.csv. Do not download a file
again
if it is already there. lesions.csv holds one row per lesion (patient_id, split, view, vessel,
territory,
segment, stenosis, kind, significant); the column significant is 1 for a significant stenosis.
2. Draw the two angiograms of patient VC-2427 (grey PNG of 512 × 512) side by side. For every
stenosis of
VC-2427_stenoses.csv, draw a box from the columns box_x, box_y, box_w and box_h: significant
stenoses in
red, the others in gold, and write the vessel and the stenosis in percent above the box.
3. Count the lesions crosswise by the columns split, view and significant and print the table. Keep
the
number of different patients of the test set with at least one significant lesion as n_test_sig.
4. Write a function that computes the receptive field after every layer of a list of layers (name,
kernel,
stride): The field starts at 1 and the step at 1; at every layer the field grows by (kernel − 1) ×
step,
then the step is multiplied by the stride of the layer. Apply it to a network of four times a
convolution
of 3 × 3 (stride 1) and a max pooling of 2 × 2 (stride 2), print the table and keep the last
receptive field
as field_last.
```

**Expected result.** 314 patients of the test set have a significant stenosis (n_test_sig), and after four layers of convolution and pooling the receptive field of the last position is 46 × 46 pixels (field_last).

### Application 1.2: Attention by hand: The patches of an angiogram as tokens

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-07/NB07_vision_transformers.ipynb#scrollTo=stop-1-2-prompt) · [Topic 2 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-07/lecture.html#topic-2)

#### Prompt 1.2: Self-attention between the patches of an angiogram

```text
Write an application that runs in a single code cell of Python.
1. Download
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/angiograms/VC-2427_left.png
(do not download it again if it is already there), resize it to 224 × 224 pixels with PIL (bilinear)
and bring
it to 0 to 1 by dividing by 255.
2. Cut the image row by row into squares of 16 × 16 pixels; every square becomes a row of 256
numbers (an
array of 196 × 256). Take the squares 40, 41, 54, 120 and 190 as five tokens.
3. With np.random.default_rng and a seed value of 2026, draw three matrices of 256 × 16 named Wq, Wk
and Wv,
in this order, from a normal distribution with a mean of 0 and a standard deviation of 0.05. Compute
Q, K and V
and find the 5 × 5 weights of scaled dot-product attention with softmax(Q Kᵀ / √16). Print the
weights with
three decimals, keep them as weights and draw them as a heat map.
4. Split the 16 columns of Q, K and V into four heads of four columns and compute the weights of
every head on
its own, scaled with √4; print the weights of the first query for every head.
5. Compute the weights of a transformer block of ViT-B/16 with d = 768 and d_ff = 3072: 4 (d² + d)
for the
query, key, value and output maps, d · d_ff + d_ff + d_ff · d + d for the two-layer network and 4d
for two
layer normalisations. Keep the sum as block_weights and print it with commas between the thousands.
```

**Expected result.** Every row of the table of attention weights (weights, 5 × 5) sums to 1, and one block of ViT-B/16 holds 7,087,872 weights (block_weights).

## Stop 2: Building a vision transformer and the mini project

### Application 2.1: Patches and ViT-B/16

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-07/NB07_vision_transformers.ipynb#scrollTo=stop-2-1-prompt) · [Topic 3 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-07/lecture.html#topic-3)

#### Prompt 2.1: The parts of ViT-B/16 and its attention on the angiogram

```text
Write an application that runs in a single code cell of Python.
1. Build the network vit_b_16 of torchvision with the weights ViT_B_16_Weights.IMAGENET1K_V1 and put
it into
evaluation mode. Count the weights by part and print them as a table: the patch embedding
(conv_proj), the
class token (class_token), the positions (encoder.pos_embedding), the 12 blocks (encoder.layers),
the final
normalisation (encoder.ln) and the last layer (heads). Keep the sum of all weights as vit_params.
2. Download
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/angiograms/VC-2427_left.png
(do not download it again if it is already there), resize it to 224 × 224 pixels with PIL (bilinear)
and bring
it to 0 to 1 by dividing by 255. Make a tensor of 1 × 3 × 224 × 224 by repeating the grey channel
three times
and normalise every channel with the mean (0.485, 0.456, 0.406) and the standard deviation
(0.229, 0.224, 0.225) of ImageNet.
3. Print the five most likely classes of ImageNet from the softmax probabilities of the network,
with the
names in ViT_B_16_Weights.IMAGENET1K_V1.meta["categories"]; keep the name of the first class as
top_class.
4. Take the attention of every block: Run the blocks one after the other (x = the patches of
conv_proj with the
class token and the positions added; in every block y = ln_1(x), self_attention(y, y, y,
need_weights=True,
average_attn_weights=True), x = x + output, x = x + mlp(ln_2(x))) and collect 12 tables of attention
of
197 × 197. Compute the attention rollout: Start with the identity matrix; at every layer make the
table
0.5 · A + 0.5 · I, scale its rows to 1 and multiply the result so far from the left by this table.
Keep the
result as roll.
5. Draw the row of the class token (the last 196 values of the first row) of layer 1, of layer 12
and of the
rollout as a map of 14 × 14, half transparent over the angiogram.
```

**Expected result.** ViT-B/16 holds 86,567,656 weights (vit_params), and the attention rollout is an array of 197 × 197 (roll).

### Application 2.2: A small vision transformer built with PyTorch and ViT-B/16 from the Hugging Face Hub

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-07/NB07_vision_transformers.ipynb#scrollTo=stop-2-2-prompt) · [Topic 4 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-07/lecture.html#topic-4)

#### Prompt 2.2: A small vision transformer with PyTorch and a ready model from the Hugging Face Hub

```text
Write an application that runs in a single code cell of Python.
1. Write three classes with PyTorch. Attention: d numbers per token and h heads; a single
nn.Linear(d, 3d) makes
the queries, the keys and the values, the weights are softmax(Q Kᵀ / √(d/h)), and an nn.Linear(d, d)
gives the
output. Block: first LayerNorm and Attention, then LayerNorm and a two-layer network with GELU (d →
2d → d);
both are added with a residual connection. SmallViT: cuts single-channel patches of 64 × 64 pixels
into 64
tokens with nn.Conv2d(1, 64, 8, stride=8), puts a learned class token in front of them, adds 65
learned
positions, applies 4 Blocks with 4 heads and, after a final LayerNorm, turns the class token into
one output
with nn.Linear(64, 1).
2. Build a SmallViT with torch.manual_seed(2026), count its weights by part (patch embedding, class
token,
positions, 4 blocks, final normalisation, last layer), print the table and keep the total as
small_params.
Pass two random patches through the network and print the shapes of the tokens and of the output.
3. With ViTConfig, ViTImageProcessor and ViTForImageClassification of the package transformers, load
the
configuration, the image processor and the weights of the model "google/vit-base-patch16-224" of the
Hugging
Face Hub. If the weights cannot be downloaded, build the network with the same configuration and
random
weights, and print that. Print the image size, the patch size and the numbers of layers, heads and
classes;
keep the sum of the weights as hf_params.
4. Download
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/angiograms/VC-2427_left.png
(do not download it again if it is already there), resize it to 224 × 224 pixels, repeat it into
three
channels and pass it through the image processor. If the weights came from the Hub, print the
ImageNet class
with the highest score with the dictionary id2label of the configuration.
```

**Expected result.** The small vision transformer holds 142,465 weights (small_params) and ViT-B/16 of the Hugging Face Hub 86,567,656 (hf_params).

### Application 2.3: Mini project: A small vision transformer from CIFAR-10 to echocardiography

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-07/NB07_vision_transformers.ipynb#scrollTo=stop-2-3-prompt) · [Topic 5 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-07/lecture.html#topic-5)

#### Prompt 2.3: Mini project: A small vision transformer from CIFAR-10 to echocardiography

```text
Write an application that runs in a single code cell of Python.
1. Download the training and test photographs of CIFAR-10 into the folder cifar10 with
torchvision.datasets.CIFAR10. Turn the photographs into tensors of n × 3 × 32 × 32 and standardise
every colour
channel with the mean and the standard deviation of the training photographs.
2. Build a small vision transformer: it cuts three-channel images of 32 × 32 pixels into 64 tokens
with
nn.Conv2d(3, 64, 4, stride=4), adds a learned class token and 65 learned positions, applies 4
transformer blocks
of LayerNorm, attention with 4 heads and a two-layer network with GELU (64 → 128 → 64), and turns
the class token,
after a final LayerNorm, into ten classes with nn.Linear(64, 10). Build it with
torch.manual_seed(2026) and train
it for 5 epochs with AdamW (learning rate 0.001, weight decay 0.05), shuffled groups of 128
photographs and the
cross-entropy. Shift every group by up to 4 pixels in each direction and mirror it from left to
right half of
the time. Keep the test accuracy as cifar_accuracy.
3. Download the file list of CAMUS from
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/camus/camus_files.csv
(columns: patient, split, file, item_id). Take the first 200 patients of the training split and all
patients of
the validation and testing splits; download the ED and ES frames of the 2CH and 4CH views of these
patients
(<patient>_<view>_<phase>.nii.gz) and their files Info_2CH.cfg from
https://humanheart-project.creatis.insa-lyon.fr/database/api/v1/item/<item_id>/download
into camus/<patient>/<file>; skip the files that are already there. Read the frames with nibabel,
transpose
them with .T, resize them to 32 × 32 pixels and divide by 255. For every view, the ED frame, the ES
frame and the
difference ES − ED make three channels; the label is an EF below 50 in the file Info_2CH.cfg.
4. Compare two starts of the network: random weights and a copy of the network trained on CIFAR-10
whose last
layer is replaced with nn.Linear(64, 1). Train each for 30 epochs with Adam (learning rate 0.0005),
groups of 32
pairs and the binary cross-entropy, and keep the weights of the epoch with the best validation AUC.
Keep the two
test AUCs as auc_random and auc_cifar and print them.
```

**Expected result.** The accuracy of the small network on the test photographs of CIFAR-10 is above 40 percent (cifar_accuracy; 0.600 in the code of the course). The test AUCs of the two starts on the echocardiograms are kept as auc_random and auc_cifar (0.783 and 0.816 in the code of the course).

## Stop 3: Stenosis detection: From synthetic patches to real angiograms

### Application 3.1: A convolutional network, a vision transformer and a hybrid model on the patches of synthetic angiograms

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-07/NB07_vision_transformers.ipynb#scrollTo=stop-3-1-prompt) · [Topic 7 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-07/lecture.html#topic-7)

#### Prompt 3.1: A convolutional network, a vision transformer and a hybrid model on synthetic patches

```text
Write an application that runs in a single code cell of Python.
1. Download the patches of the synthetic angiograms of the virtual clinic from
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/angiograms/
as patches_training.npz, patches_validation.npz and patches_test.npz; do not download a file again
if it is
already there. Every file holds the arrays X (n × 64 × 64, 0-255) and y (1 for a patch whose centre
lies on a
significant stenosis). Divide X by 255 and standardise every patch on its own: (patch − mean) /
(standard
deviation + 0.02).
2. Build three networks with PyTorch. Convolutional network: four blocks of 16, 32, 64 and 64
channels, each a
convolution of 3 × 3, batch normalisation, ReLU and a max pooling of 2 × 2, the mean of every
channel over the
positions and a linear layer with one output. Vision transformer: squares of 8 × 8 pixels, 64
numbers per token,
a learned class token and positions, 4 transformer blocks with 4 heads (LayerNorm, attention, a
network
64 → 128 → 64 with GELU, residual connections) and one output from the class token. Hybrid model:
three
convolution blocks of 16, 32 and 64 channels turn the patch into 8 × 8 positions; these positions,
with a class
token and learned positions, become the tokens of 2 transformer blocks.
3. Build every network with torch.manual_seed(2026) and train it for 8 epochs with Adam (learning
rate 0.001),
shuffled groups of 64 patches and the binary cross-entropy. Turn every group by a random quarter
turn and mirror
it half of the time. After every epoch, compute the validation AUC and keep the weights of the best
epoch.
4. Print the number of weights and the test AUC of every network as a table; keep the three test
AUCs as
auc_cnn, auc_vit and auc_hybrid.
```

**Expected result.** The AUC of the convolutional network on the synthetic test patches is above 0.9 (auc_cnn), and those of the vision transformer and the hybrid model are above 0.7 (auc_vit and auc_hybrid); the code of the course gives 0.965, 0.855 and 0.968.

### Application 3.2: Stenoses on the real angiograms of ARCADE

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-07/NB07_vision_transformers.ipynb#scrollTo=stop-3-2-prompt) · [Topic 8 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-07/lecture.html#topic-8)

#### Prompt 3.2: From synthetic to real angiograms

```text
Write an application that runs in a single code cell of Python.
1. Download ARCADE from https://zenodo.org/records/10390295/files/arcade.zip?download=1 into the
folder arcade
(451.6 MB; do not download it if arcade/stenosis/test/annotations/test.json is already there), check
that its MD5
checksum is c5b1973ade06f7dff210f878161e1a76 and unpack only the files that start with
arcade/stenosis/. For each
of the sets train, val and test, read stenosis/<set>/annotations/<set>.json (COCO format: images and
annotations; bbox = x, y, width, height), and read the images from stenosis/<set>/images/ as grey
values from 0
to 1.
2. Cut patches of 64 × 64 pixels from every angiogram (pad the image by 64 pixels with reflection):
two positive
patches around the centre of the box of every stenosis, shifted at random by up to 6 pixels in each
direction;
for every positive, three negative patches at random points that fall into the top 3 percent of
skimage.morphology.black_tophat(image, disk(6)), lie at least 48 pixels inside the border and at
least 48 pixels
from every stenosis. Use np.random.default_rng(2026). Standardise every patch on its own: (patch −
mean) /
(standard deviation + 0.02).
3. Download the synthetic patches of the virtual clinic from
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/angiograms/
as patches_training.npz, patches_validation.npz and patches_test.npz (X 0-255, y) and standardise
them in the
same way. Train a convolutional network of four convolution blocks of 16, 32, 64 and 64 channels
(convolution of
3 × 3, batch normalisation, ReLU, max pooling of 2 × 2), the mean of the channels and one output on
the synthetic
patches: torch.manual_seed(2026), Adam (0.001), groups of 64 patches, a random quarter turn and
mirroring, 8 epochs
and the weights of the best validation AUC. Compute its test AUC on the synthetic test patches and
on the test
patches of ARCADE; keep the second as auc_syn_arcade.
4. Train the same network in the same way on the training and validation patches of ARCADE and keep
its test AUC
as auc_arcade. Choose the threshold that gives a sensitivity of 0.90 on the validation patches;
print the
sensitivity, the specificity and the positive predictive value on the test patches at the prevalence
of the
patches and at a prevalence of 2 percent. Keep the value at 2 percent as ppv_2.
```

**Expected result.** The AUC of the network trained on synthetic patches is below 0.7 on the test patches of ARCADE (auc_syn_arcade; 0.538 in the code of the course), and that of the network trained on ARCADE is above 0.75 (auc_arcade; 0.810). The positive predictive value at a prevalence of 2 percent is below 0.5 (ppv_2; 0.032).

### Application 3.3: Attention maps

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-07/NB07_vision_transformers.ipynb#scrollTo=stop-3-3-prompt) · [Topic 9 on the lecture page](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/en/week-07/lecture.html#topic-9)

#### Prompt 3.3: Where does the vision transformer look?

```text
Write an application that runs in a single code cell of Python.
1. Prepare the stenosis set of ARCADE as in Application 3.2: Download the archive from
https://zenodo.org/records/10390295/files/arcade.zip?download=1 into the folder arcade (do not
download it if
arcade/stenosis/test/annotations/test.json is already there), check its MD5 checksum
(c5b1973ade06f7dff210f878161e1a76), unpack only the files of arcade/stenosis/ and cut positive and
negative patches
of 64 × 64 pixels from the sets train, val and test as in Application 3.2 (np.random.default_rng(2026));
standardise every
patch with (patch − mean) / (standard deviation + 0.02).
2. Build a small vision transformer of squares of 8 × 8 pixels, 64 numbers per token, a class token,
learned
positions and 4 transformer blocks with 4 heads; let the attention layer keep the weights of its
last call
(patch × head × 65 × 65). Build it with torch.manual_seed(2026) and train it with Adam (0.001),
groups of 64
patches, a random quarter turn and mirroring, 8 epochs and the weights of the best validation AUC.
Keep its test
AUC as auc_vit_arcade.
3. For every test patch compute the attention rollout: Start with the identity matrix; in every
block take the
mean of the heads, make it 0.5 · A + 0.5 · I, scale the rows to 1 and multiply the result so far
from the left
by this matrix. Make a map of 8 × 8 from the shares that go from the row of the class token to the
64 patches.
4. In every map compute the share of the central 4 × 4 squares (rows and columns 2-5); keep the mean
over the
test patches with a stenosis as share_pos and over those without as share_neg. Draw two true
positive and two
true negative patches with their maps.
```

**Expected result.** The AUC of the small vision transformer on the test patches of ARCADE is above 0.8 (auc_vit_arcade; 0.930 in the code of the course). The share of the 16 central tokens is kept as share_pos for the patches with a stenosis and as share_neg for those without one (0.323 and 0.311).

## Weekly project: Stenosis detection on angiograms and attention maps

[Open the part in the Python notebook](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/en/week-07/NB07_vision_transformers.ipynb#scrollTo=project)

```text
Write an application that runs in a single code cell of Python.
1. Prepare the stenosis set of ARCADE and its patches as in prompt 3.2. Train the three networks of
prompt 3.1 (the convolutional network, the vision transformer and the hybrid model) in the same way
on the training and validation patches of ARCADE.
2. Compute the test AUC of every network. Make 2,000 bootstrap samples that draw the test angiograms
with replacement (np.random.default_rng(2026)); compute the AUC of the three networks in every
sample and print, as a table, the 95 percent interval of every network and the mean and 95 percent
interval of the difference of the vision transformer and of the hybrid model to the convolutional
network. Keep the test AUCs in a dictionary named aucs.
3. For every network, choose the threshold that gives a sensitivity of 0.90 on the validation
patches and print the sensitivity, the specificity and the positive predictive value on the test
patches at the prevalence of the patches and at a prevalence of 2 percent.
4. With the network of the highest test AUC, scan each of the 300 test angiograms with a window of
64 × 64 pixels every 32 pixels (pad the image by 32 pixels with reflection and standardise every
window). Count a stenosis as found when a window whose centre lies within 32 pixels of the centre of
its box reaches the threshold; keep the share of stenoses found as found_share and print the mean
number of windows above the threshold far from the stenoses per angiogram.
5. Compute the attention rollout of the vision transformer and of the hybrid model of step 1 for
every test patch as in prompt 3.3 (start with the identity matrix; in every block take the mean of
the heads, make 0.5 · A + 0.5 · I, scale the rows to 1 and multiply the result so far from the left
by this matrix; make the shares of the class token over the 64 tokens a map of 8 × 8). For every
network, keep the mean share of the central 4 × 4 tokens on the test patches with and without a
stenosis in a dictionary named att_share. Draw two found stenoses, two missed stenoses and two false
alarms at the threshold of the vision transformer with their maps.
6. Train the hybrid model on the synthetic patches of prompt 3.1 and choose its threshold for a
sensitivity of 0.90 on the synthetic validation patches. Scan the angiograms VC-2427_left.png and
VC-2427_right.png in the same way, draw the probabilities as a heat map over the angiograms and add
the boxes of VC-2427_stenoses.csv. For every stenosis, keep whether a window around it reaches the
threshold in a dictionary named case_found, whose keys are the vessel and the stenosis in percent.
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
