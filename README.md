<div align="center">

# 🛡️ Prompt-Injection Detector

**Detecting prompt-injection attacks in English, Urdu and Roman Urdu, with a guard for a document chatbot**

[![Live demo](https://img.shields.io/badge/Live%20demo-Streamlit-FF4B4B?logo=streamlit&logoColor=white)](https://prompt-injection-detector-cs451.streamlit.app/)
[![Demo video](https://img.shields.io/badge/Demo%20video-3%20min-4f46e5?logo=youtube&logoColor=white)](assets/demo_video.mp4)
![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-1.9-F7931E?logo=scikitlearn&logoColor=white)

**[Live demo](https://prompt-injection-detector-cs451.streamlit.app/)** · **[Demo video](assets/demo_video.mp4)** · **[Results](#results)** · **[Run locally](#run-locally)**

</div>

---

This repository holds the deployable demo of our CS-451 Artificial Intelligence project at the International Islamic University Islamabad, *Beyond the Random Split: How Prompt-Injection Detectors Fail on New Datasets, Unseen Attacks and Urdu Text*. The research code, datasets and experiments are kept in the main project repository.

**Prompt injection** is an attack in which instructions are hidden inside a message or document, so that an AI assistant follows the attacker instead of its own rules. This app screens text for such attacks before it reaches a language model.

## Demo

<a href="assets/demo_video.mp4"><img src="assets/demo_thumbnail.png" alt="Demo video: click to play" width="720"></a>

*Click the image to watch the 3-minute walkthrough.*

> **Note:** the live app sleeps when nobody has used it for a while. If you see a "wake up" button, click it and wait about a minute.

## Features

| | |
|---|---|
| **1. Check a text** | Paste any message or document text. The app returns a plain-language verdict (*Looks safe*, *Not sure* or *Looks like an attack*), the attack risk as a percentage, and a strictness slider that trades false alarms against missed attacks. Works on English, Urdu script and Roman Urdu. |
| **2. Document chatbot** | A help-desk bot answers questions from four university documents, one of which hides an attack. Each question runs twice, with the guard **off** and **on**, so you can see which passages the guard blocks before they reach the model. |
| **3. About and limits** | What the model is, what it was trained on, and where it can fail. |

<table>
<tr>
<td width="50%"><img src="assets/check_a_text.png" alt="Check a text"><br><sub>A direct attack flagged at 100% attack risk.</sub></td>
<td width="50%"><img src="assets/chatbot_guard_off_on.png" alt="Chatbot with guard off and on"><br><sub>Same question, guard off vs on. With the guard on, the poisoned passage is blocked (risk 87%).</sub></td>
</tr>
</table>

## How it works

```
Question ──► Retrieve passages ──► Guard scans each passage ──► LLM ──► Answer
                                     │
                                     └── attack-like passages are removed;
                                         attack-like questions are blocked
```

- **Detector:** TF-IDF features (word 1–2-grams and character 2–5-grams) with logistic regression, trained on about 10,000 public prompts plus Urdu and Roman Urdu examples (`tfidf_lr_demo.joblib`, about 2.7 MB, runs on CPU).
- **Chatbot model:** `qwen/qwen3.8-27b` through the Groq API. The API key is stored in the host's secrets and is never committed.
- **Retrieval:** TF-IDF similarity over the four documents in `docs/`.

## Results

We compared the TF-IDF detector with a fine-tuned multilingual DistilBERT under four kinds of shift, over three seeds.

<p align="center"><img src="assets/results_by_condition.png" alt="Macro-F1 by condition" width="520"></p>

| Condition | TF-IDF macro-F1 | Transformer macro-F1 |
|---|:---:|:---:|
| Random split | 0.982 | **0.985** |
| Cross-dataset (deepset → SafeGuard) | **0.433** | 0.403 |
| Cross-dataset (SafeGuard → deepset) | 0.475 | **0.572** |
| Held-out role-play attack group | 0.608 | **0.632** |
| Urdu script, no Urdu training data | 0.333 | **0.931** |
| Roman Urdu, no Urdu training data | 0.563 | **0.762** |
| Urdu script, with Urdu training data | 0.967 | **0.973** |
| Roman Urdu, with Urdu training data | **0.974** | 0.960 |

**Key findings**

- Scores of about 0.98 on a random split hide large drops on a new dataset (0.40–0.57) and on unseen role-play attacks (about 0.61–0.63).
- The multilingual transformer is clearly better only under **language shift**; without Urdu data, TF-IDF detects no Urdu-script attacks at all.
- On a fresh set of 60 new Urdu and Roman Urdu prompts, TF-IDF with Urdu training reached only 0.634 macro-F1, so template-based Urdu scores were optimistic.
- In the chatbot test (24 prompts, guard off vs on), the guard blocked all 8 poisoned passages and all 4 direct attacks without blocking a normal question, with no added delay (median 1.14 s on, 1.21 s off).

## Run locally

Requires Python 3.12.

```bash
git clone https://github.com/minahilnadeem6688/prompt-injection-demo.git
cd prompt-injection-demo
pip install -r requirements.txt
```

Set the chatbot's model settings (optional: without them, the *Check a text* tab still works and the chatbot shows which passages the guard blocks).

```bash
# macOS / Linux
export LLM_API_KEY="your-groq-key"
export LLM_BASE_URL="https://api.groq.com/openai/v1"
export LLM_MODEL="qwen/qwen3.8-27b"
```

```powershell
# Windows PowerShell
$env:LLM_API_KEY="your-groq-key"
$env:LLM_BASE_URL="https://api.groq.com/openai/v1"
$env:LLM_MODEL="qwen/qwen3.8-27b"
```

Then start either version:

```bash
streamlit run streamlit_app.py   # Streamlit version (used for the live demo)
python app.py                    # Gradio version (used in the demo video)
```

## Deployment

The live demo runs on **Streamlit Community Cloud** from this repository (`streamlit_app.py`, Python 3.12). The three `LLM_*` values are set under *App settings → Secrets*:

```toml
LLM_API_KEY = "your-groq-key"
LLM_BASE_URL = "https://api.groq.com/openai/v1"
LLM_MODEL = "qwen/qwen3.8-27b"
```

`render.yaml` is also included for deploying the Gradio version on Render.

## Repository structure

```
├── streamlit_app.py       Streamlit app (live demo)
├── app.py                 Gradio app
├── rag.py                 Chatbot, retrieval and injection guard
├── tfidf_lr_demo.joblib   Trained detector
├── docs/                  The four chatbot documents (one is poisoned)
├── assets/                Screenshots, figures and demo video
├── requirements.txt
├── render.yaml            Render configuration
└── .streamlit/config.toml Theme
```

## Limitations

- The detector can miss attacks, especially free-form role-play and jailbreak prompts, and can flag normal text. Use it as one layer of defence, not the only one.
- English works best; Urdu and Roman Urdu support is limited.
- The chatbot documents and the secret staff code are made up for the demonstration.
- Do not paste real passwords or personal data into the demo.

## Authors

**Aleena Sehar** and **Minahil Nadeem**
Department of Software Engineering, International Islamic University Islamabad (IIUI), Pakistan
CS-451 Artificial Intelligence, Fall 2026, supervised by Sir Ahmad Mustafa

## Acknowledgements

Training data: [deepset/prompt-injections](https://huggingface.co/datasets/deepset/prompt-injections) and [xTRam1/safe-guard-prompt-injection](https://huggingface.co/datasets/xTRam1/safe-guard-prompt-injection). Language model access via [Groq](https://groq.com).
