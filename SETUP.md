# Setup

**Artificial Intelligence with Python: A Hands-on Training Program for Cardiologists**<br>
Turkish Society of Cardiology · First version: November 2026

[Course home](README.md) · [Türkçe](SETUP.tr.md)

Every Python notebook of the course runs in two places, with the same data and the same results. Choose the one you prefer; switching from one week to the next is possible. In every application at the practice stops of a notebook, an artificial intelligence (AI) tool can write the code from ready prompts, the Python basics teach how to write it, and the ready application gives the complete program.

| | Google Colab | Jupyter on your own computer (Anaconda) |
|---|---|---|
| What you need | A Google account and a web browser | A computer with Windows, macOS or Linux and about 5 GB of free space |
| Installation | None | About 20 minutes, once, before Week 1 |
| Opening a notebook | The buttons of a practice stop on the lecture page, or the Colab link of the week page | **Download for Jupyter Notebook (zip)** on the week page, or the whole course folder |
| AI tool for the prompts | Gemini is built in | Any AI tool in the browser; Anaconda Assistant or Jupyter AI inside Jupyter |
| Data of real patients | Never | Only on a computer of the institution, under its rules |

## Option A: Google Colab

1. On the lecture page of the week, press one of the three buttons of an application in a practice stop; each opens the Python notebook in Colab at its part of the application. The week page also has a link that opens the Python notebook in Colab.
2. Sign in with a Google account and keep your own copy with **File → Save a copy in Drive**, so that your changes are not lost.
3. Run **Section 0**, the setup cell. In Weeks 1 to 4, every part of the notebook then downloads and reads its own data in its first cell. In the other weeks, the start cell downloads the course package `vclinic` from GitHub in a few seconds, and the data files of the week follow when a cell first needs them. Every part of a notebook opens with a cell of its own that prepares its data, so a part can also be started directly.
4. Work through the three parts of each application: **Python basics**, **Prompt and application** and **Ready application**. Gemini, the AI tool of Colab, opens with its button at the top of the window.

Colab sessions are temporary: Files created in a session disappear when it ends, while the notebook saved in Drive stays. Colab already includes most packages of the course, PyTorch among them. The two ECG packages `wfdb` and `neurokit2` are installed by Section 0 of the Week 1 notebook, and lifelines, imbalanced-learn and umap-learn by Section 0 of the Week 2 notebook when Colab lacks them.

## Option B: Jupyter on your own computer

The steps below install Anaconda, which brings Python and Jupyter, and download the course folder. They take about 20 minutes and are done once. This is also the environment for later work with the data of your own clinic.

### 1. Install Anaconda

Download the Anaconda Distribution for the operating system of the computer from [anaconda.com/download](https://www.anaconda.com/download) and install it with the default options. Anaconda brings Python, Jupyter and most packages that Week 1 needs: NumPy, pandas, SciPy, Matplotlib and ipywidgets.

### 2. Download the course folder

On the [GitHub page of the course](https://github.com/utkukose/ai-cardiology-tkd-NB-lecture), choose **Code** and then **Download ZIP**, and unzip the file into a folder of your choice. A folder outside cloud synchronisation, for example `Documents/courses` rather than a OneDrive folder, avoids locked files. With git, the same folder is created with:

```bash
git clone https://github.com/utkukose/ai-cardiology-tkd-NB-lecture.git
```

### 3. Start Jupyter

Open **Anaconda Navigator** and launch **JupyterLab** or **Jupyter Notebook**, then move to the course folder in the file browser on the left. Alternatively, open **Anaconda Prompt** on Windows or **Terminal** on macOS and Linux, go to the course folder and start JupyterLab:

```bash
cd path/to/ai-cardiology-tkd-NB-lecture
jupyter lab
```

### 4. Check the computer with the start-here notebook

Open `en/start-here/NB00_start_here.ipynb` and run all its cells with **Run → Run All Cells**. The notebook checks the packages, downloads and draws a first ECG and prints **Ready for Week 1** when everything works.

### 5. Open the notebook of the week

Open the Python notebook in the folder of the week, for example `en/week-01/NB01_python_and_ecg_basics.ipynb`, and run Section 0 first. In Weeks 1 to 4, it checks the packages of the week. In the other weeks, its start cell also finds the course folder, loads the course package `vclinic` and prints the version of the package. **Kernel → Restart Kernel and Run All Cells** starts the notebook again from a clean state.

### 6. Packages of later weeks

From Week 3, the notebooks use PyTorch, the deep learning package of the course. Anaconda does not include it, and it is installed once with pip. Run in Anaconda Prompt on Windows or in Terminal on macOS:

```bash
pip install torch torchvision
```

On Linux, the default package also holds libraries for NVIDIA graphics cards and is large. The notebooks of the course need no graphics card, so the smaller version for the processor is enough:

```bash
pip install torch torchvision --index-url https://download.pytorch.org/whl/cpu
```

For other systems, the selector at [pytorch.org/get-started/locally](https://pytorch.org/get-started/locally/) gives the command. Restart the kernel of an open notebook after the installation. Colab includes PyTorch.

Week 3 also builds a first model with Keras, a high-level interface for deep learning. Colab includes it; elsewhere, `pip install keras` installs it, and the notebook runs it on PyTorch, so TensorFlow is not needed. Without Keras, the notebook skips this one cell.

From Week 7, the notebooks also use scikit-image for the processing of the images. Anaconda and Colab include it; in another Python environment, `pip install scikit-image` installs it.

From Week 6, the notebooks also use transformers, the package of Hugging Face for pretrained language models. On first use, it downloads the tokenizer and the weights of the tiny Turkish model of the course, about 19 MB, from the Hugging Face Hub. Colab includes the package; elsewhere, `pip install transformers` installs it.

Week 7 needs no new package. On first use, its notebook downloads the ImageNet weights of the vision transformer ViT-B/16, about 330 MB, through torchvision and the stenosis set of the ARCADE angiograms, about 452 MB, from Zenodo; both are kept on the computer for later runs.

Week 8 needs no new package and downloads nothing: The course package draws all its data on the computer.

Week 9 needs no new package. Its notebook uses the 300 patients of CAMUS of Week 4 and downloads them again, about 250 MB, only when they are missing. The optional package shap, installed with `pip install shap`, computes the Shapley values of the logistic regression a second way; without it, the notebook uses the closed form.

Week 10 needs one new package, Streamlit, for the web interface of the prototype; `pip install streamlit` installs it, and Application 1.2 installs it in Colab when it is missing. In Application 1.2, the ready application writes the interface as the file `app_af.py` in the folder of the week. The Anaconda Prompt, opened in that folder, starts it with `streamlit run app_af.py`, and the browser shows it at http://localhost:8501. Application 2.2 writes the prediction service a second time with Flask, which Anaconda and Colab include; without Flask, that cell says how to install it. On first use, the notebook downloads the header and annotation files of the 25 records of the MIT-BIH Atrial Fibrillation Database from PhysioNet, about 2.5 MB, and Applications 2.3 and 3.2 add the signal file of record 08219, 27.6 MB; no registration is needed. The weekly project downloads the files of the telemetry ward of the virtual clinic, about 13 MB, from the repository. The notebook also runs in Colab, but the web interface needs a computer of one's own.

Week 11 needs no new package and no new data: Its notebook reads the Cleveland data of Week 1 again and downloads the file, 18 kB, from the repository only when it is not yet in its folder `data`. The notebook writes the folder `final_project` next to itself, with the toolbox of the final project, `final_project/code/project_tools.py`, the results saved with the seed value and the versions of the packages, `final_project/results/results.json`, and the figure on one page, `final_project/figures/project_one_page.png`.

Week 1 reads and processes ECGs with the packages `wfdb` and `neurokit2`, which neither Anaconda nor Colab includes. In Google Colab, Section 0 of the Week 1 notebook installs them; on one's own computer, it prints the command that installs them. They can also be installed beforehand:

```bash
pip install wfdb neurokit2
```

Week 2 uses three more packages: lifelines for the survival analysis, imbalanced-learn for SMOTE and umap-learn for the UMAP maps. Section 0 of the Week 2 notebook prints the command for any of them that is missing; they can also be installed beforehand:

```bash
pip install lifelines imbalanced-learn umap-learn
```

A separate environment with all packages of the course, PyTorch included, can be created from the file `environment.yml` in the course folder:

```bash
conda env create -f environment.yml
conda activate ai-cardiology
jupyter lab
```

### 7. Update the course folder every week

New weeks are added to the repository during the course. With git, `git pull` in the course folder brings the new files. Without git, download the ZIP file again. Keep your own copies of the notebooks in a separate folder, so that an update does not overwrite your work.

## An AI tool for the prompts

An AI tool is optional. It is needed only for the [prompts](PROMPT_PATH.md) of the practice stops, and any AI tool that writes Python can be used. In Anaconda, Anaconda Assistant comes with Anaconda Toolbox. Install it from the Anaconda Toolbox tile in Navigator or with the command below. Then open a notebook in JupyterLab and sign in with an Anaconda account. A free account has a limited number of requests.

```bash
conda install anaconda-toolbox
```

Jupyter AI is an open-source extension for JupyterLab that works with the application programming interface (API) key of a model provider or with a local model. In Google Colab, Gemini is built in. The section [AI tools](PROMPT_PATH.md#which-ai-tool) of the guide to the prompts compares the options. No patient data enter any of them.

Real patient data never go into Colab or any other cloud service. All data of the course notebooks are synthetic or public.

## Common problems

| Problem | What to do |
|---|---|
| `No module named 'vclinic'` without an internet connection | Open the notebook from inside the course folder. The start cell then finds the folder and needs no download. |
| `No module named 'torch'` | Install PyTorch as step 6 describes, then restart the kernel. |
| `No module named 'skimage'` | Install scikit-image with `pip install scikit-image`, then restart the kernel. |
| `No module named 'transformers'` | Install it with `pip install transformers`, then restart the kernel. |
| The notebook opened outside the course folder | The start cell downloads the course package into a folder named `ai-cardiology-course` next to the notebook, and the data files are downloaded when they are first needed. This needs an internet connection once. |
| An error after running cells out of order | Choose **Kernel → Restart Kernel and Run All Cells**, or run the start cell at the beginning of the part. |
| A notebook on GitHub shows no output | GitHub only displays the notebook. Download it with the course folder and run it in Jupyter. |
| Files locked or missing in a OneDrive folder | Move the course folder to a folder outside cloud synchronisation. |

---

*Prof. Dr. Utku Kose · Süleyman Demirel University · [utkukose.com](https://www.utkukose.com) · Content CC BY 4.0, code MIT.*
