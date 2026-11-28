# Working with the prompts

**Artificial Intelligence with Python: A Hands-on Training Program for Cardiologists**<br>
Turkish Society of Cardiology · First version: November 2026

[Course home](README.md) · [Python basics](PYTHON_PATH.md) · [Your own data](OWN_DATA.md) · [Türkçe](PROMPT_PATH.tr.md)

The topics of each week are taught on the lecture page and applied at the stops of the Python notebook of the week, where every stop has three parts: **Python basics**, **Prompt and application** and **Ready application**. This guide is about the prompts of the part «Prompt and application». They are meant for participants who do not write code and who may never have used an artificial intelligence (AI) tool. An AI tool writes the code from a ready prompt, a written instruction, and the participant runs the code and checks the result. The Python basics of the same stop teach how to write such code ([PYTHON_PATH.md](PYTHON_PATH.md)), and the ready application shows the complete program of the stop.

## What happens at a practice stop

The lecture page has two or three practice stops each week. At a stop, the button **2 · Prompt and application** opens the Python notebook in Google Colab at the start of this part. In Jupyter on your own computer, the heading «Stop N · Prompt and application» is in the table of contents. A stop has three to five prompts, and every prompt is worked in the same way.

| Step | What to do |
|---|---|
| 1. Read | Read the goal of the prompt in the Python notebook. |
| 2. Prepare the data | Run the start cell of the part once, then the data cell under the prompt. The data cell prepares the table "data" that the prompt describes and shows it. |
| 3. Copy and send | Copy the prompt and send it to an AI tool: Gemini in Google Colab, or ChatGPT, Claude, Copilot or Gemini in another browser tab. |
| 4. Run | Paste the code of the AI tool into the cell below the data cell and run it. |
| 5. Check | Run the check cell. It prints *correct* or *not yet* and the value of the result "answer". |
| 6. Repair | If the check prints *not yet*, send the repair prompt with the code. If the result is still wrong, run the *Ready code* cell, which gives the correct result. |
| 7. Explain and log | Ask the AI tool to explain the code in plain language, and write the tool, the prompt and what was checked in the AI usage log. |

The part opens with a start cell that repeats the setup and the data calls that the part uses, so it can also be started on another day. Each prompt then has its own data cell, which prepares and shows the table "data" that the prompt describes. The *Ready code* cell of each prompt always gives the correct result: Nobody gets stuck, and the next prompt can always start. The part «Ready application» that follows holds the complete program of the stop.

## Which AI tool?

Any AI tool that writes Python can be used, and the prompts of the course work with all of them.

| AI tool | Where it runs | What to know |
|---|---|---|
| [Gemini in Colab](https://developers.googleblog.com/en/new-ai-first-google-colab-now-available-to-everyone/) | Google Colab | Built into Colab and opened with its button at the top of the window. It writes code from a description and explains errors. The features may differ by account and region. |
| A chat tool such as ChatGPT, Claude, Copilot or Gemini | A second tab of the web browser | The prompt is pasted into the chat, and the code is copied back into the notebook. |
| [Anaconda Assistant](https://docs.anaconda.com/anaconda-notebooks/local-assistant) | JupyterLab in Anaconda, through Anaconda Toolbox (`conda install anaconda-toolbox`) | It needs an Anaconda account. A free account has a limited number of requests. |
| [Jupyter AI](https://jupyter-ai.readthedocs.io/en/latest/) | JupyterLab in Anaconda | An open-source extension with a chat panel. It needs the application programming interface (API) key of a model provider or a local model. Providers may charge for their use. |

The course does not depend on any one of these tools. AI tools change often, so the setup of each tool follows its own documentation.

## The prompt card

Every prompt of the course has the same seven fields, and reading them teaches how to write a good request to an AI tool. A prompt is written in clinical language. Only two names from the code appear in it: "data", the table that the data cell of each prompt prepares and shows, and "answer", the name under which the result is kept for the check. No package, function or setting of the code is named.

| Field | What it states |
|---|---|
| Role | Who the AI tool helps, and where its code will run: A cardiologist who does not write code, and a Python notebook |
| Context | The clinical question of the prompt |
| Data | The table "data": its rows, its columns and their units, and for signals the number of samples per second |
| Task | One clear task, with its formula or its rule |
| Constraints | What the code must not do: use other data, read files, download anything or install programs |
| Output | What is printed or drawn, and the result kept under the name "answer" |
| Test | A case whose answer is known, or a plausible range, so that the result can be checked |

An AI tool can write code that runs without an error and still gives a wrong number. The check of every prompt is therefore the most important part of the work with the prompts.

## Where the prompts are

| Week | Prompt library | Prompts in the Python notebook | Interactive lab |
|---|---|---|---|
| 1 | [PROMPTS.md](en/week-01/PROMPTS.md) | 10 prompts at 3 stops | Part F, prompt workshop |
| 2 | [PROMPTS.md](en/week-02/PROMPTS.md) | 9 prompts at 3 stops | Part F, prompt workshop |
| 3 | [PROMPTS.md](en/week-03/PROMPTS.md) | 5 prompts at 5 stops and the project prompt | |
| 4 | [PROMPTS.md](en/week-04/PROMPTS.md) | 9 prompts at 3 stops | Part F, prompt workshop |
| 5 | [PROMPTS.md](en/week-05/PROMPTS.md) | 11 prompts at 3 stops | Part F, prompt workshop |
| 6 | [PROMPTS.md](en/week-06/PROMPTS.md) | 11 prompts at 3 stops | Part F, prompt workshop |
| 7 | [PROMPTS.md](en/week-07/PROMPTS.md) | 11 prompts at 3 stops | Part F, prompt workshop |
| 8 | [PROMPTS.md](en/week-08/PROMPTS.md) | 11 prompts at 3 stops | Part F, prompt workshop |
| 9 | [PROMPTS.md](en/week-09/PROMPTS.md) | 13 prompts at 3 stops | Part F, prompt workshop |
| 10 | [PROMPTS.md](en/week-10/PROMPTS.md) | 10 prompts at 3 stops | Part F, prompt workshop |
| 11 | [PROMPTS.md](en/week-11/PROMPTS.md) | 9 prompts at 3 stops | Part F, prompt workshop |

The prompt file of the week holds every prompt of the stops with a copy button on GitHub, the fix prompt and the prompts of the weekly project. In the weeks with a Part F, the interactive lab trains the prompt card with a quality meter and a privacy check. The prompts of Week 3 ask for the whole application, from the download of the data to the result, and need no data cell.

## Privacy

No patient data enter a prompt. This includes names, dates of birth, national identity numbers, hospital and protocol numbers, dates of admission, free text from medical records and images that carry identifiers. The prompts of the course describe the structure of the data, such as column names, units and the sampling frequency, never a real patient. Real patient data stay on a computer of the institution, under its rules and those of the Turkish Law on the Protection of Personal Data (KVKK) [1]. [OWN_DATA.md](OWN_DATA.md) explains how the prompts are used with one's own data: The prompt describes the columns, and the data never leave the computer.

## The AI usage log and assessment

Code written with the prompts counts like code typed by hand. A weekly project is scored on its results, its methods and their explanation, its discussion and its records, as the [syllabus](SYLLABUS.md#assessment-and-certificate) describes. Each weekly project adds an AI usage log with one row for each use of an AI tool: the tool, the prompt, what was checked and what was changed.

## References

1. Kişisel Verilerin Korunması Kanunu [Law on the Protection of Personal Data], Law No. 6698. (2016). *Resmî Gazete, 29677 (7 April 2016)*. https://www.mevzuat.gov.tr/mevzuat?MevzuatNo=6698&MevzuatTur=1&MevzuatTertip=5

---

*Prof. Dr. Utku Kose · Süleyman Demirel University · [utkukose.com](https://www.utkukose.com) · Content CC BY 4.0, code MIT.*
