# Project Test | Rebuild from a clean machine

[Experiment log](EXPERIMENTS.md) · [Evaluation sheet](EVALUATION.md)

**Restart here.** Build a short, typed Roman Hinglish conversation first. The instructions below recreate a baseline with a publicly available model. The old adapter, conversation data, memory database and audio are outside this repository. Exact reproduction of the historical responses is unavailable.

## 1. Establish a baseline

The original laptop had 16 GB of RAM and 4 GB of dedicated graphics memory. The 3B model was the fastest of the five tested, so it is a practical first comparison. Use the same test prompts before deciding whether a slower model is worth keeping.

Install [Ollama for Windows](https://docs.ollama.com/windows) and Python 3.10 or newer. Open PowerShell. Download the [Qwen2.5 3B model](https://ollama.com/library/qwen2.5:3b) while connected. Record the version and local model ID since tags can change.

```powershell
py -3 --version
ollama --version
ollama pull qwen2.5:3b
ollama list
ollama ps
```

Keep the local Ollama service running. After the download, disconnect the network for the offline check. Use a clean workspace and synthetic prompts. Leave microphone access, desktop actions, saved memory and speech output disabled.

## 2. Run a short typed conversation

Save the following example locally as `baseline.py`. It uses the Python standard library and the [Ollama chat API](https://docs.ollama.com/api/chat). This is a new reference example. Only request construction, message history, reset and timing behavior were checked with simulated replies for this guide. The example still needs a live model run on the target machine.

```python
import json
import urllib.request

MODEL = "qwen2.5:3b"
ENDPOINT = "http://127.0.0.1:11434/api/chat"
SYSTEM = (
    "You are Project Test, an AI assistant. Use short, natural Roman Hinglish. "
    "Use aap and feminine grammar for yourself. Follow the user's requested "
    "format. Ask if context is missing. Never invent memories or claim "
    "physical actions. You have no tools in this session."
)
OPTIONS = dict(num_ctx=4096, num_predict=160, seed=42, temperature=0.3,
               top_p=0.9, repeat_penalty=1.1)
local = urllib.request.build_opener(urllib.request.ProxyHandler({}))


def chat(turns):
    body = dict(model=MODEL, messages=turns, options=OPTIONS,
                stream=False, keep_alive="5m")
    request = urllib.request.Request(
        ENDPOINT, data=json.dumps(body).encode("utf-8"),
        headers={"Content-Type": "application/json"})
    with local.open(request, timeout=300) as response:
        result = json.load(response)
    answer = result["message"]["content"].strip()
    if not answer:
        raise ValueError("No visible reply")
    seconds = result.get("total_duration", 0) / 1e9
    ns = result.get("eval_duration", 0)
    speed = round(result["eval_count"] * 1e9 / ns, 2) if ns else None
    print(f"{seconds:.2f} s total | {speed} tokens/s | {result.get('done_reason')}")
    return answer


if __name__ == "__main__":
    session = [{"role": "system", "content": SYSTEM}]
    while True:
        line = input("You > ").strip()
        if line == "/quit":
            break
        if line == "/new":
            del session[1:]
            continue
        if not line:
            continue
        user_turn = {"role": "user", "content": line}
        reply = chat(session + [user_turn])
        print("Project Test >", reply)
        session.extend([user_turn, {"role": "assistant", "content": reply}])
```

Run `py -3 -X utf8 baseline.py`. Start with the DNS question in [T04](EVALUATION.md#run-the-text-checks), then use `/new` before T07. Send T07 one turn at a time. The client should retain the correction within the session. Use `/new` to clear its in-memory turns and `/quit` to exit. It does not save transcripts to a file. Check terminal history and runtime logging separately before using anything sensitive.

Record the first request after loading and the next request separately. The script prints Ollama's total duration and generation speed. A `length` stop reason flags a response that reached its cap. If the model produces empty output, check the selected model and the server response before changing any prompts.

## 3. Isolate problems

| Symptom | Check first | Next action |
| --- | --- | --- |
| Connection refused | Is the local service running? | Start Ollama and retry the same prompt. |
| Model missing | Compare `ollama list` with `MODEL`. | Install the required tag or record an intentional substitution. |
| Fast output, poor Hinglish | Check the model's chat format, the exact system prompt and the output cap. | Test one change with the same prompts. Save the original scores. |
| High RAM use with low GPU use | Compare `ollama ps`, available system memory and GPU memory at the same time. | Stop only the test model with `ollama stop qwen2.5:3b` and measure again. |
| A second copy reports an active session | Check the first terminal and confirm which session owns the running process. | Close the first session normally. Do not delete a lock until its owner is verified inactive. |
| Speech fails after a text reply | Inspect free VRAM, worker state and the WAV validation result. | Keep the text, skip playback and retest speech separately. |

On Windows, take comparable readings before loading the model, during a reply and after idle time. The GPU command requires the NVIDIA utility.

```powershell
[math]::Round((Get-CimInstance Win32_OperatingSystem).FreePhysicalMemory / 1MB, 2)
ollama ps
nvidia-smi --query-gpu=memory.used,memory.free --format=csv
```

The PowerShell expression converts the reported free physical memory from KiB to GiB. Keep background workloads as similar as possible. Consult the [CLI reference](https://docs.ollama.com/cli) and [model parameters](https://docs.ollama.com/modelfile) when changing the setup.

## 4. Restore one capability at a time

| Order | Implement | Check before moving on |
| --- | --- | --- |
| 1 · Text | Keep the identity prompt separate from the model. Use short turns and reset between independent cases. | Complete T01–T12. Keep a score for the unmodified model. |
| 2 · Memory | Store only explicit preferences with review and delete controls. Keep temporary context separate. | Run M01 and M02. Verify a deletion across restart. |
| 3 · Hearing | Add microphone selection and English, Hindi and auto transcription choices. Let the user edit or cancel. | Run V01 with each language setting. |
| 4 · Speech | Prepare a separate spoken version, protect technical words, check the GPU budget and preserve the text if synthesis fails. | Run V02 and V03 with a generic local voice. |
| 5 · Standby | Compare unloading after idle with keeping a warm model. Add a single-instance check. | Run R01 and R02. Compare memory recovery and first-turn delay. |
| 6 · Desktop | Start with a read-only clock or battery query. Keep permitted actions explicit and confirm changes before execution. | Run D01. Verify cancellations independently. |

## 5. When another adapter is justified

Only return to training if the same failure persists on unseen examples after testing the prompt and chat format.

1. Create original, synthetic dialogues. Split by conversation and topic before expanding examples. Deduplicate across splits and keep a count of accepted and rejected records.
2. Record the base revision, tokenizer, chat template, quantization settings, adapter targets, rank, learning rate, seed, batch size and package versions. The earlier run did not retain a complete recipe.
3. Check one forward and backward pass, then run a short trial. Compare its responses against the unchanged model before increasing the training budget.
4. Evaluate each saved checkpoint with the same rubric. If identity or factual answers regress, return to the last acceptable build. Keep the training loss alongside conversation scores.

**Handoff for a future session.** Start from this guide, review the experiment log, then make a copy of the blank run sheet. Record the environment and the first failing test before changing the design. Leave any untested capability explicitly marked pending.
