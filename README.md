<h1 align="center">🎙️ Project Test</h1>

<p align="center"><a href="https://picachu7048.github.io/#project-test"><strong>View Project Test on my portfolio</strong></a></p>

<p align="center"><strong>Medium</strong> &nbsp;·&nbsp; <a href="https://medium.com/@picachuarmy199114/my-hinglish-ai-finished-training-and-still-got-its-own-name-wrong-cd1b3ebacb49">My Hinglish AI Finished Training and Still Got Its Own Name Wrong</a></p>

<p align="center">
  <strong>Offline Hinglish conversation on a laptop with 4 GB of VRAM</strong><br>
  An experiment in local language models, conversational memory and speech.
</p>

<p align="center">
  <a href="EXPERIMENTS.md"><img alt="Experiment log" src="https://img.shields.io/badge/Experiment_log-1767AE?style=for-the-badge&amp;logo=github&amp;logoColor=white"></a>
  <a href="REBUILD.md"><img alt="Rebuild guide" src="https://img.shields.io/badge/Rebuild_guide-067762?style=for-the-badge&amp;logo=readthedocs&amp;logoColor=white"></a>
  <a href="EVALUATION.md"><img alt="Evaluation sheet" src="https://img.shields.io/badge/Evaluation_sheet-6642A7?style=for-the-badge&amp;logo=markdown&amp;logoColor=white"></a>
</p>

<p align="center">
  December 2026 &nbsp;·&nbsp; Prototype paused at <strong>v0.5.2</strong> &nbsp;·&nbsp; Documentation archive
</p>

## 💻 Tech Stack

![Python](https://img.shields.io/badge/Python-306998?style=for-the-badge&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-C64326?style=for-the-badge&logo=pytorch&logoColor=white)
![QLoRA](https://img.shields.io/badge/QLoRA-6642A7?style=for-the-badge)
![Ollama](https://img.shields.io/badge/Ollama-303846?style=for-the-badge&logo=ollama&logoColor=white)
![NVIDIA](https://img.shields.io/badge/NVIDIA-497612?style=for-the-badge&logo=nvidia&logoColor=white)
![Indic Parler TTS](https://img.shields.io/badge/Indic_Parler_TTS-087B77?style=for-the-badge)

## What the training loss missed

A small model finished three epochs of fine-tuning on my laptop. The mean training loss dropped from **2.0729 to 0.6066**. When I asked the assistant who it was, it sometimes gave a different name. It also struggled to explain DNS in simple Hinglish.

That changed the question I wanted to answer. Could a local assistant keep a consistent identity, speak naturally in Roman Hinglish and answer a basic technical question across several turns? I moved to a comparison of five local models and started separating text quality from speech and memory problems.

| Experiment | Observation | What I learned |
| --- | --- | --- |
| 1.5B model with a 4-bit base | The short training run peaked at about 1,990 MB of VRAM. | A successful training run still needs a conversation test. |
| Five models, 40 responses | Qwen2.5 3B had the highest median generation rate at about 80.2 tokens/s. | Measure conversational quality separately from speed. |
| Speech under memory pressure | The prototype could unload the text model before starting speech. | Keep the text answer available when audio fails. |
| Eco mode | One standby check showed 7.86 GiB of free RAM. | Repeat wake-up cycles before drawing conclusions about long-term stability. |

[Read the training diary and inspect all 40 generation rates →](EXPERIMENTS.md)

## 🧩 How a turn worked

```mermaid
flowchart TB
    Typed["Typed message"] --> Chat["Local chat model"]
    Mic["Microphone"] --> Review["Review transcript"]
    Review -->|Confirmed| Chat
    Context["Session context and approved memory"] --> Chat
    Chat --> Reply["Display text reply"]
    Reply -->|Voice enabled| Check{"Enough free VRAM after unload?"}
    Check -->|Yes| Speech["Generate and validate audio"]
    Check -->|No| Text["Keep text only"]
    Speech -->|Valid WAV| Play["Play audio"]
    Speech -->|Failure| Text
    classDef input fill:#163C61,stroke:#58A6FF,color:#FFFFFF
    classDef core fill:#12524E,stroke:#37C7B1,color:#FFFFFF
    classDef audio fill:#493486,stroke:#AB94F4,color:#FFFFFF
    class Typed,Mic,Review,Context input
    class Chat,Reply,Text core
    class Check,Speech,Play audio
```

The text answer came first. A separate speech preview handled pronunciation so that words like DNS and RAM could stay intact on screen. A user could cancel a transcript before it reached the model.

## 🧪 Pick up the experiment

I paused the prototype to free up disk space for another lab. When I return to it, I’ll start with the smallest version I can test.

1. [Build the typed baseline](REBUILD.md). The guide includes a Python example, model settings and memory checks for Windows.
2. [Run 12 synthetic conversations](EVALUATION.md). Score identity, grammar, factual answers, corrections and unsupported claims.
3. Restore memory, microphone input, speech and desktop actions individually. Record the first failure after each change.

> [!NOTE]
> This repository preserves technical decisions, recorded results and a new rebuild example. The original application, model weights, adapters, chat history, training records and audio are excluded. The proposed tests have no live scores yet.
