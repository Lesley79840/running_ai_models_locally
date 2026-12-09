# Running AI Models Locally

A simple guide with all the code you need to run AI models on your own computer.

**Local AI** means the model runs on *your* machine. No internet needed after setup, and your data stays with you.

---

## Contents

1. [Check that Ollama is installed](#1-check-that-ollama-is-installed)
2. [Download a model](#2-download-a-model)
3. [See your downloaded models](#3-see-your-downloaded-models)
4. [Chat with a model in the terminal](#4-chat-with-a-model-in-the-terminal)
5. [Use a model from Python (Ollama API)](#5-use-a-model-from-python-ollama-api)
6. [Run models with Python and Hugging Face](#6-run-models-with-python-and-hugging-face)

---

## Part 1: Ollama

Ollama is one of the easiest tools for running models locally. It runs on CPU, Apple Silicon, or NVIDIA GPU.

### 1. Check that Ollama is installed

Open your terminal and run:

```bash
ollama --version
```

If you see a version number, you are good to go.

### 2. Download a model

This pulls the model files onto your computer. Here we use `llama3.2`.

```bash
ollama pull llama3.2
```

Models are saved on your computer in `~/.ollama/models`.

### 3. See your downloaded models

```bash
ollama list
```

This shows every model you have downloaded.

### 4. Chat with a model in the terminal

This is the quickest way to try a model. No setup, just type and chat.

```bash
ollama run llama3.2
```

Then ask it something:

```text
>>> Explain neural networks.

Neural networks are computational models inspired by...
```

### 5. Use a model from Python (Ollama API)

When Ollama is running, it also works as a small server on your computer (port `11434`). You can send it requests from your own code.

First, install the `requests` library:

```bash
pip install requests
```

Then run this:

```python
import requests

response = requests.post(
    "http://localhost:11434/api/generate",
    json={
        "model": "llama3.2",
        "prompt": "Explain neural networks.",
        "stream": False
    }
)
print(response.json()["response"])
```

**What this does:**

- Sends your question to the local Ollama server.
- `"stream": False` means you get the full answer in one go.
- Prints the model's reply.

---

## Part 2: Hugging Face Transformers

The `transformers` library lets you run models with just a few lines of Python.

Install it first:

```bash
pip install transformers torch
```

### 6. Run models with Python and Hugging Face

#### Task 1: Sentiment analysis

Find out if a piece of text sounds positive or negative.

```python
from transformers import pipeline

# Text Classification (Sentiment Analysis)
classifier = pipeline("sentiment-analysis")
result = classifier(
    "Running open-source models locally is super straightforward!"
)
print("Sentiment:", result)
```

**Output:**

```text
Sentiment: [{'label': 'POSITIVE', 'score': 0.9998}]
```

#### Task 2: Text generation (chat with an LLM)

Ask a small language model to write a reply.

```python
from transformers import pipeline

# Text Generation (Chat/LLM)
generator = pipeline(
    "text-generation",
    model="Qwen/Qwen3-0.6B",
    device_map="auto"
)
messages = [
    {"role": "user", "content": "Explain Python decorators in one sentence."}
]
output = generator(messages, max_new_tokens=50)
print("Generated:", output[0]["generated_text"][-1]["content"])
```

**Output:**

```text
Decorators wrap a function to modify its behavior without changing its source code.
```

---

## Quick summary

| Tool | Best for | How you use it |
|------|----------|----------------|
| Ollama (terminal) | Quick tests and chatting | `ollama run llama3.2` |
| Ollama (Python) | Adding AI to your own apps | Send requests to `localhost:11434` |
| Hugging Face Transformers | Running models in Python in a few lines | `pipeline(...)` |

**The simple idea:** install the tool, download a model, then run it, all on your own machine.
