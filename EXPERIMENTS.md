# Project Test | Experiment log

**December 2026 · Windows laptop · 16 GB RAM · RTX 3050 with 4 GB VRAM**

I wanted to answer two questions. Could a small model hold a natural conversation in Roman Hinglish? Could it share a laptop with local speech processing without exhausting memory?

This log separates observations from design decisions. Training figures come from the original run notes. The speed table below is recalculated from the recorded generation rates. I did not rerun training for this write-up.

## 1. The first adapter

I started with short conversations written as JSONL and separate evaluation examples. I checked the file format and ran a baseline before training. An early dataset note lists 300 records. The later training loader reported 540 valid examples. I did not preserve a manifest explaining that change, so I cannot establish the number of unique examples or rule out overlap between splits.

| Stage | What happened |
| --- | --- |
| Hardware check | A 4-bit NF4 forward and backward pass succeeded using PyTorch and bitsandbytes. |
| QLoRA trial | Qwen2.5 1.5B, about 1.09 million trainable parameters, 10 steps and a reported peak of 1,990 MB of VRAM. The trial adapter was about 4.37 MB. |
| Longer run | 405 steps over three epochs. Checkpoints were kept during the run. The resulting adapter was about 8.73 MB. |
| Conversation check | The model sometimes gave itself a different name, lost the requested grammar or produced incoherent answers. It also missed a basic DNS explanation. |

| Epoch | Mean training loss recorded |
| ---: | ---: |
| 1 | 2.0729 |
| 2 | 1.1036 |
| 3 | 0.6066 |

**The mistake.** I used the falling loss to decide to keep training before I had a repeatable way to score replies. The loss only tracked the training objective. I had no comparable held-out score showing that the third checkpoint was better in conversation.

**What changed.** I paused adapter work and compared existing local models with the same task prompts. For the next training run I would keep the base model, prompt template, split membership and generation settings fixed, then compare the base and every checkpoint on unseen examples.

## 2. Five models, eight prompts each

I sent individual requests to Ollama and stopped each model after its group of prompts. The benchmark used a 4,096-token context, a 160-token output cap, seed 42, temperature 0.3, top-p 0.9, repetition penalty 1.1 and a five-minute keep-alive. Streaming was off. The Qwen3 8B request explicitly disabled thinking. A separate conversational preset used temperature 0.7.

**Generation speed in tokens per second** · Eight observations per row

| Model | Median | Minimum | Maximum |
| --- | ---: | ---: | ---: |
| `qwen2.5:3b` | 80.215 | 73.06 | 88.52 |
| `qwen2.5:7b` | 9.455 | 9.27 | 12.27 |
| `qwen3:8b` | 7.430 | 5.77 | 9.19 |
| `gemma3:4b` | 29.295 | 28.56 | 31.57 |
| Qwen3 4B Hinglish Q4_K_M | 26.405 | 24.81 | 28.58 |

The median is the mean of the fourth and fifth sorted speeds. The original rates were rounded to two decimal places. The extra digit in the median comes from averaging those values.

<details>
<summary><strong>Inspect all 40 generation rates</strong></summary>

```csv
model,p1,p2,p3,p4,p5,p6,p7,p8
qwen2.5:3b,73.06,79.16,80.14,82.15,80.29,79.98,88.52,82.97
qwen2.5:7b,12.27,10.17,9.37,9.54,9.37,9.27,9.69,9.27
qwen3:8b,9.19,8.56,7.58,7.46,7.40,5.77,7.39,7.09
gemma3:4b,28.60,28.99,28.56,30.73,29.22,29.37,31.57,30.94
Qwen3-4B-Instruct-2507-Hinglish-GGUF:Q4_K_M,26.51,28.58,27.60,27.24,25.18,26.30,24.81,25.40
```

Each column is a prompt position. The prompt text and raw replies are omitted. I divided generated tokens by generation time in seconds, using `eval_count / (eval_duration / 1e9)`.

</details>

**How I read the result.** The 3B model generated tokens fastest on this laptop. The Hinglish-specific model still made mistakes on identity, tone and grammar. Neither the model label nor the speed told me which one a person would prefer. These are generation rates for short replies. Model loading, microphone capture and playback would add time to a full turn. No standardized quality ranking was recorded.

## 3. From typed replies to speech

I switched to an Ollama-based text loop. Later speech experiments used a different Gemma configuration from the five-model comparison. I kept the visible reply separate from the version prepared for speech.

| Problem | Change in the prototype | Remaining question |
| --- | --- | --- |
| Roman Hindi and English technical words sounded inconsistent | Convert selected Hindi words for speech, protect technical tokens such as DNS and RAM, and keep the original typed reply intact. | Can ambiguous words be handled consistently in both languages? |
| A fresh speech process repeated setup work | An earlier implementation launched a child for each request. The 0.4.2 design kept an Indic Parler-TTS worker available within the session. | How much memory stays allocated after repeated turns? |
| Speech and text competed for GPU memory | Ask the text model to unload, wait up to 20 seconds and check for at least 2,800 MiB of free VRAM before attempting speech. | This threshold was a local guard. Other hardware needs separate measurement. |
| A speech failure could interrupt the conversation | Keep the text reply, time out the worker, validate the WAV before playback and skip speech on failure. | Measure the rate of skipped speech and the delay before the next text reply. |

I also added a transcript review step so a user could confirm, edit or cancel microphone input. For memory, the design separated session context from explicitly stored information. Private mode was intended to keep the conversation in RAM. A full check of disk writes in private mode remains outstanding.

## 4. Desktop and memory experiments

| Prototype | Change | Evidence boundary |
| --- | --- | --- |
| 0.5.0 | Desktop helper for time, battery, RAM, reminders, app launch and limited file search, with confirmation checks. | Development notes report 180/180 automated checks. Live Windows behavior still needed testing. |
| 0.5.1 | Forcing Hindi transcription interfered with English commands. Added English as the default, selectable Hindi and experimental auto mode. | 189/189 checks reported. English input worked in a manual check. Mixed speech needed broader coverage. |
| 0.5.2 | Added Eco and Performance modes. Eco released idle models to reduce memory use, with a potential delay on the next turn. | 205/205 checks reported. A second launch produced an existing-instance warning. Long sessions and repeated wake-ups remained untested. |

The test sets changed between versions. The counts describe checks recorded at the time. They are not a conversational accuracy score. The original test harness is outside this archive.

### Three memory snapshots

| Condition | Available system RAM |
| --- | ---: |
| Earlier active session | 3.24 GiB |
| After stopping the assistant and model | 8.04 GiB |
| Later standby check with no model listed by Ollama | 7.86 GiB |

I initially focused on video memory. In one check the GPU showed zero usage while a model was still running on the CPU. Stopping the processes freed system RAM. These snapshots were taken under different conditions, so subtracting them would overstate what I could attribute to Eco mode.

In a separate load attempt the runtime offloaded 23 of 36 layers and then reported a CUDA initialization failure. A context warning earlier in that log was explicitly marked as expected during memory fitting. I did not establish the root cause of the later failure.

## 5. Stopping point

I paused the prototype at 0.5.2. The next iteration starts with an independent AI identity, a small set of held-out conversations and a measured text-only baseline. Memory, speech and desktop actions come back one at a time, each with a separate check.
