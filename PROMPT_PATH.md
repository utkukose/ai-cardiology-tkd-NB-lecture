# Working with the prompts

**Artificial Intelligence with Python: A Hands-on Training Program for Cardiologists**<br>
Turkish Society of Cardiology · First version: November 2026

[Course home](README.md) · [Python basics](PYTHON_PATH.md) · [Your own data](OWN_DATA.md) · [Türkçe](PROMPT_PATH.tr.md)

The topics of each week are taught on the lecture page and applied in the applications at the stops of the Python notebook of the week. Every application has three parts: **Python basics**, **Prompt and application** and **Ready application**. This guide is about the part «Prompt and application», which is meant for participants who do not write code and who may never have used an artificial intelligence (AI) tool. In this part, a ready prompt, a written instruction, has an AI tool write the code of the application, and the participant runs the code and checks the result. The Python basics of the same application teach how such code is written ([PYTHON_PATH.md](PYTHON_PATH.md)), and the Ready application gives the complete code of the application step by step.

## Working with a prompt

Every stop box of the lecture page has three buttons for each of its applications, which open the parts of the application in Google Colab; the button **2 · Prompt and application** opens the Python notebook at the start of this part. In Jupyter on your own computer, the heading «N.M · Prompt and application» of the application is in the table of contents. Every prompt is worked in the same way.

| Step | What to do |
|---|---|
| 1. Read | Open the part «Prompt and application» of the application in the Python notebook and read what the prompt asks for. |
| 2. Copy and send | Copy the prompt and send it to an AI tool, for example Gemini in Google Colab or ChatGPT, Claude, Copilot or Gemini in another browser tab. |
| 3. Run | Paste the code of the AI tool into the empty cell under the prompt and run it. The code downloads and reads the data that the prompt names by itself. |
| 4. Check | Run the check cell. It compares the results named in the prompt with the expected values and prints *Correct* or *Not yet*. |
| 5. Fix | If the code stops with an error or the check cell prints *Not yet*, send the fix prompt to the AI tool together with the error message or the text of the check cell. If the result is still not right, open and run the *Ready code* cell. |
| 6. Explain and log | Ask the AI tool to explain the code in plain language. Write the tool, a short summary of the prompt, what was checked and what was changed in the AI usage log. |

The *Ready code* cell of every prompt gives the correct result, so nobody gets stuck and the stop can always go on. The part «Ready application» that follows explains the complete code of the application step by step.

## Which AI tool?

Any AI tool that writes Python code can be used, and the prompts of the course are written to work with all of them.

| AI tool | Where it runs | What to know |
|---|---|---|
| [Gemini in Colab](https://developers.googleblog.com/en/new-ai-first-google-colab-now-available-to-everyone/) | Google Colab | Built into Colab and opened with its button at the top of the window. It writes code from a description and explains errors. The features may differ by account and region. |
| A chat tool such as ChatGPT, Claude, Copilot or Gemini | A second tab of the web browser | The prompt is pasted into the chat, and the code is copied back into the Python notebook. |
| [Anaconda Assistant](https://docs.anaconda.com/anaconda-notebooks/local-assistant) | JupyterLab in Anaconda, through Anaconda Toolbox (`conda install anaconda-toolbox`) | It needs an Anaconda account. A free account has a limited number of requests. |
| [Jupyter AI](https://jupyter-ai.readthedocs.io/en/latest/) | JupyterLab in Anaconda | An open-source extension with a chat panel. It needs the application programming interface (API) key of a model provider or a local model. Providers may charge for their use. |

The course does not depend on any one of these tools. AI tools change often, so the setup of each tool follows its own documentation.

## How a prompt is written

A prompt of the course describes the whole application in numbered steps and in clinical language. The first step gives the address from which the data are downloaded and the folder in which they are kept, together with the structure of the data: the columns of a table with their units and codes, or the leads of a signal with its sampling frequency. The next steps give each calculation with its formula and unit, and each table, plot or value that is to be printed or drawn. Every result that the check cell tests is kept under a name that the prompt states, such as `mean_hr`. Where it helps, the prompt also asks the code to test itself with a case whose answer is known.

An AI tool can write code that runs without an error and still gives a wrong number, for example with an interval in milliseconds where seconds were needed. The check of every result is therefore the most important part of the work with the prompts.

## Where the prompts are

| Week | Prompt file | Prompts in the Python notebook |
|---|---|---|
| 1 | [PROMPTS.md](en/week-01/PROMPTS.md) | One prompt in each of the 6 applications of the 3 stops and the prompt of the weekly project |
| 2 | [PROMPTS.md](en/week-02/PROMPTS.md) | One prompt in each of the 8 applications of the 3 stops and the prompt of the weekly project |
| 3 | [PROMPTS.md](en/week-03/PROMPTS.md) | One prompt in each of the 5 applications of the 3 stops and the prompt of the weekly project |
| 4 | [PROMPTS.md](en/week-04/PROMPTS.md) | One prompt in each of the 7 applications of the 3 stops and the prompt of the weekly project |
| 5 | [PROMPTS.md](en/week-05/PROMPTS.md) | One prompt in each of the 8 applications of the 3 stops and the prompt of the weekly project |
| 6 | [PROMPTS.md](en/week-06/PROMPTS.md) | One prompt in each of the 8 applications of the 3 stops and the prompt of the weekly project |
| 7 | [PROMPTS.md](en/week-07/PROMPTS.md) | One prompt in each of the 8 applications of the 3 stops and the prompt of the weekly project |
| 8 | [PROMPTS.md](en/week-08/PROMPTS.md) | One prompt in each of the 8 applications of the 3 stops and the prompt of the weekly project |
| 9 | [PROMPTS.md](en/week-09/PROMPTS.md) | One prompt in each of the 8 applications of the 3 stops and the prompt of the weekly project |
| 10 | [PROMPTS.md](en/week-10/PROMPTS.md) | One prompt in each of the 8 applications of the 3 stops and the prompt of the weekly project |
| 11 | [PROMPTS.md](en/week-11/PROMPTS.md) | One prompt in each of the 8 applications of the 3 stops and the prompt of the weekly project |

The prompt file of a week holds the prompts of all its applications with a copy button on GitHub, the prompt of the weekly project and the fix prompt.

## Privacy

No patient data enter a prompt. This includes names, dates of birth, national identity numbers, hospital and protocol numbers, dates of admission, free text from medical records and images that carry identifiers. The prompts of the course describe the structure of the data, such as column names, units and the sampling frequency, never a real patient. Real patient data stay on a computer of the institution, under its rules and those of the Turkish Law on the Protection of Personal Data (KVKK) [1]. [OWN_DATA.md](OWN_DATA.md) explains how the prompts are used with one's own data. There, the prompt describes only the columns, and the data never leave the computer.

## The AI usage log and assessment

Code written with the prompts counts like code typed by hand. A weekly project is scored on its results, its methods and their explanation, its discussion and its records, as the [syllabus](SYLLABUS.md#assessment-and-certificate) describes. Each weekly project adds an AI usage log with one row for each use of an AI tool: the tool, a short summary of the prompt, what was checked and what was changed.

## References

1. Kişisel Verilerin Korunması Kanunu [Law on the Protection of Personal Data], Law No. 6698. (2016). *Resmî Gazete, 29677 (7 April 2016)*. https://www.mevzuat.gov.tr/mevzuat?MevzuatNo=6698&MevzuatTur=1&MevzuatTertip=5

---

*Prof. Dr. Utku Kose · Süleyman Demirel University · [utkukose.com](https://www.utkukose.com) · Content CC BY 4.0, code MIT.*
