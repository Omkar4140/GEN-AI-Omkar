# Generative AI Learning Projects

A collection of hands-on notebooks and reference notes for learning generative AI, prompt engineering, Hugging Face, language-model fine-tuning, and retrieval-augmented generation (RAG). The examples are primarily designed to be explored interactively in Jupyter or Google Colab; they are independent exercises rather than one application.

> **What is in this repository?** The projects cover prompt-based inference with open language models, a DistilBERT restaurant-review sentiment classifier, parameter-efficient fine-tuning of Phi-2, and a document-question-answering RAG example. The repository also includes guides and supporting learning materials.

## Contents

| Section | Topic | Start here |
| --- | --- | --- |
| [01 — Generative AI Platforms](01_Introduction%20to%20Generative%20AI%20Platforms/) | Introductory multimedia and reading material | [PDF](01_Introduction%20to%20Generative%20AI%20Platforms/ai_based%20content.pdf) |
| [02 — Prompt Engineering](02_Prompt%20Engineering/) | Prompting techniques and local LLM inference | [Notebook](02_Prompt%20Engineering/prompt_engineering.ipynb) |
| [03 — Hugging Face Models for NLP and Computer Vision](03_Hugging%20Face%20Models%20for%20NLP%20and%20Computer%20Vision/) | Hugging Face model exploration | [Notebook](03_Hugging%20Face%20Models%20for%20NLP%20and%20Computer%20Vision/Basic_llm.ipynb) |
| [04 — Hugging Face Hub, Spaces, and Models](04_Introduction%20to%20Hugging%20Face%20Hub,%20Spaces,%20and%20Models/) | Downloading models, datasets, and Spaces | [Download notebook](04_Introduction%20to%20Hugging%20Face%20Hub,%20Spaces,%20and%20Models/Download_model.ipynb) · [Practice notebook](04_Introduction%20to%20Hugging%20Face%20Hub,%20Spaces,%20and%20Models/GEN_AI_Prac_4.ipynb) |
| [05 — Basic BERT Fine-Tuning](05_Basic%20Fine-tuning%20of%20BERT%20for%20NLP%20Tasks/) | Fine-tune DistilBERT for review sentiment and run a small web app | [Notebook](05_Basic%20Fine-tuning%20of%20BERT%20for%20NLP%20Tasks/Basic_Bert_Sentiment_analysis_Finetuning.ipynb) · [App](05_Basic%20Fine-tuning%20of%20BERT%20for%20NLP%20Tasks/app.py) |
| [06 — Advanced Fine-Tuning Techniques](06_Advanced%20Fine-tuning%20Techniques/) | LoRA/QLoRA and 4-bit Phi-2 fine-tuning | [Notebook](06_Advanced%20Fine-tuning%20Techniques/phi2_finetune_therapist_chat.ipynb) |
| [07 — Retrieval-Augmented Generation](07_Introduction%20to%20Retrieval-Augmented%20Generation%20(RAG)/) | PDF ingestion, Chroma retrieval, and Mistral answers | [Notebook](07_Introduction%20to%20Retrieval-Augmented%20Generation%20(RAG)/rag101.ipynb) |

## Projects and files

### 01 — Introduction to Generative AI Platforms

This folder contains learning resources rather than runnable Python code:

- [`ai_based content.pdf`](01_Introduction%20to%20Generative%20AI%20Platforms/ai_based%20content.pdf) — introductory reading material.
- [`The Enigmatic Discovery_ Unveiling Hidden Secrets.mp4`](01_Introduction%20to%20Generative%20AI%20Platforms/The%20Enigmatic%20Discovery_%20Unveiling%20Hidden%20Secrets.mp4) — a video resource/example.

### 02 — Prompt Engineering

[`prompt_engineering.ipynb`](02_Prompt%20Engineering/prompt_engineering.ipynb) demonstrates prompt design and compares responses from locally loaded GGUF models. The notebook downloads **Mistral-7B-Instruct-v0.2** and **medicine-chat** quantized GGUF files from Hugging Face and loads them with `ctransformers`. It explores zero-/few-shot prompting, chain-of-thought-style examples, task decomposition, and multiple mental-health-support prompt variants. There is no separate training dataset: the notebook supplies hand-written example prompts to already-pretrained models. The prompts are educational examples only; generated responses are not professional medical or mental-health advice.

### 03 — Hugging Face Models for NLP and Computer Vision

- [`Basic_llm.ipynb`](03_Hugging%20Face%20Models%20for%20NLP%20and%20Computer%20Vision/Basic_llm.ipynb) — notebook for experimenting with Hugging Face models.
- [`README.md`](03_Hugging%20Face%20Models%20for%20NLP%20and%20Computer%20Vision/README.md) — a short folder-level placeholder.

The folder name refers to NLP and computer vision, but the checked-in notebook is titled `Basic_llm.ipynb`; verify its cells for the specific model, tasks, and required inputs before running it. No standalone movie-genre-classification Python file is present in the repository's current `main` branch listing.

### 04 — Introduction to Hugging Face Hub, Spaces, and Models

- [`Download_model.ipynb`](04_Introduction%20to%20Hugging%20Face%20Hub,%20Spaces,%20and%20Models/Download_model.ipynb) — examples using `huggingface-cli` to download a GGUF model, selected model files, a full model repository, a dataset, and a Space. The examples name Dolphin Mixtral, GPT-2, Zephyr, and UltraChat; it does not train a model or use a local task dataset.
- [`GEN_AI_Prac_4.ipynb`](04_Introduction%20to%20Hugging%20Face%20Hub,%20Spaces,%20and%20Models/GEN_AI_Prac_4.ipynb) — practice notebook. Review its code cells for the specific exercise and model operations.
- [`Getting started with a hugging face .pdf`](04_Introduction%20to%20Hugging%20Face%20Hub,%20Spaces,%20and%20Models/Getting%20started%20with%20a%20hugging%20face%20.pdf) and [`basic llm qna.pdf`](04_Introduction%20to%20Hugging%20Face%20Hub,%20Spaces,%20and%20Models/basic%20llm%20qna.pdf) — supporting documents.

**Security note:** do not put Hugging Face access tokens in notebook cells, URLs, or committed files. One notebook contains commented example commands with token-shaped credentials; use a private environment variable or the Colab Secrets feature instead, and rotate any real token that may have been exposed.

### 05 — Basic Fine-Tuning of BERT for NLP Tasks

[`Basic_Bert_Sentiment_analysis_Finetuning.ipynb`](05_Basic%20Fine-tuning%20of%20BERT%20for%20NLP%20Tasks/Basic_Bert_Sentiment_analysis_Finetuning.ipynb) fine-tunes **DistilBERT** (`DistilBertForSequenceClassification`) for binary restaurant-review sentiment classification. The source data is [`Restaurant reviews.csv`](05_Basic%20Fine-tuning%20of%20BERT%20for%20NLP%20Tasks/Restaurant%20reviews.csv), which contains review text and ratings. The notebook removes missing rows, keeps ratings **1** and **5**, samples up to 1,200 reviews per rating, maps them to negative/positive labels, tokenizes with `DistilBertTokenizerFast`, and trains/evaluates a sequence-classification model using the Hugging Face `Trainer` and PyTorch. The notebook recommends a GPU runtime.

Other files:

- [`app.py`](05_Basic%20Fine-tuning%20of%20BERT%20for%20NLP%20Tasks/app.py) — Streamlit interface for classifying input text with a previously fine-tuned DistilBERT model. It expects a model archive named `finetuned_bert_sentiment_harsh.zip` in the working directory, extracts it, and loads the model/tokenizer from the expected extracted path. That archive is not listed among the tracked files, so the app will not run until you supply a compatible trained model archive or update the paths.
- [`About_Bert.md`](05_Basic%20Fine-tuning%20of%20BERT%20for%20NLP%20Tasks/About_Bert.md) — background on BERT and its architecture.
- [`README.md`](05_Basic%20Fine-tuning%20of%20BERT%20for%20NLP%20Tasks/README.md) — additional explanation of the sentiment fine-tuning workflow.

### 06 — Advanced Fine-Tuning Techniques

[`phi2_finetune_therapist_chat.ipynb`](06_Advanced%20Fine-tuning%20Techniques/phi2_finetune_therapist_chat.ipynb) adapts **Microsoft Phi-2** for conversational response generation using **LoRA** adapters and **4-bit NF4 quantization** (QLoRA-style training). It combines three Hugging Face datasets: `marmikpandya/mental-health`, `nbertagnolli/counsel-chat`, and `Amod/mental_health_counseling_conversations`. The notebook normalizes question/answer fields, drops missing entries, filters long answers, combines the data, formats examples with a support-oriented system prompt, then trains with PEFT and TRL's `SFTTrainer`. The notebook uses a 14,000-example training selection, a 1,000-example validation selection, and a 70-step run. A GPU with sufficient memory and the notebook's pinned dependencies are required.

Reference notes:

- [`PEFT.md`](06_Advanced%20Fine-tuning%20Techniques/PEFT.md) — parameter-efficient fine-tuning overview.
- [`Lora and Qlora .md`](06_Advanced%20Fine-tuning%20Techniques/Lora%20and%20Qlora%20.md) — LoRA and QLoRA concepts.
- [`BitsAndBytes .md`](06_Advanced%20Fine-tuning%20Techniques/BitsAndBytes%20.md) — BitsAndBytes/quantization notes.
- [`README.md`](06_Advanced%20Fine-tuning%20Techniques/README.md) — overview of PEFT, LoRA, QLoRA, TRL, and quantization.

**Important:** this model is an educational experiment, not a therapist or clinical tool. Do not rely on generated responses for diagnosis, treatment, or crisis support.

### 07 — Introduction to Retrieval-Augmented Generation (RAG)

[`rag101.ipynb`](07_Introduction%20to%20Retrieval-Augmented%20Generation%20(RAG)/rag101.ipynb) builds a small local PDF question-answering example. It loads [`pdf1.pdf`](07_Introduction%20to%20Retrieval-Augmented%20Generation%20(RAG)/pdf1.pdf) with LangChain's `PyPDFLoader`, splits the text into overlapping chunks, embeds it with `sentence-transformers/all-MiniLM-L6-v2`, and stores/searches vectors using **Chroma**. Retrieved passages are added to a prompt for **Mistral-7B-Instruct-v0.2** in GGUF format via `ctransformers`. The notebook prompts the model to answer from retrieved sources and say when it does not know.

- [`Vector Database .md`](07_Introduction%20to%20Retrieval-Augmented%20Generation%20(RAG)/Vector%20Database%20.md) — concepts and examples for vector stores.
- [`README.md`](07_Introduction%20to%20Retrieval-Augmented%20Generation%20(RAG)/README.md) — folder-level placeholder.

## Getting started

The notebooks are independent and several were authored for Google Colab. Open a notebook in Colab or Jupyter, select a Python runtime, and execute its cells in order. Some exercises download large models or datasets and can take significant time and disk space. GPU-backed runtimes are recommended for Phi-2 training and DistilBERT fine-tuning.

For local exploration:

```bash
git clone https://github.com/Omkar4140/GEN-AI-Omkar.git
cd GEN-AI-Omkar
python -m venv .venv
# Windows: .venv\Scripts\Activate.ps1
# macOS/Linux: source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install jupyter
jupyter lab
```

There is no repository-wide `requirements.txt` or `pyproject.toml`; install the libraries required by the specific notebook. The notebooks may include their own `pip install` cells.

The Streamlit classifier has its own runtime command once its model archive and packages are available:

```bash
python -m pip install streamlit torch transformers
streamlit run "05_Basic Fine-tuning of BERT for NLP Tasks/app.py"
```

For Hugging Face downloads, public model/dataset access may work without login; gated resources require your own Hugging Face token, stored securely outside the repository.

## Notes

- Notebooks can contain saved outputs, Colab-specific paths such as `/content/...`, and version-specific installation commands. Adjust paths and dependency versions for your runtime.
- Model and dataset availability, licenses, and access conditions are governed by their respective publishers. Check those terms before reuse or redistribution.
- This repository is a learning portfolio; its examples are not production-ready or substitutes for expert advice.
