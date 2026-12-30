# 4. Models

[Manual](README.md) · Previous: [License](03-license.md) · Next: [Asking](05-asking.md)

Kudos Agent comes with two models already set up, but not their files: **Qwen3.5-0.8B**, a small model that runs on the CPU (532 MB — in use at first), and **Qwen4-35B-A3B**, a large model that runs on the GPU (two files, about 32 GB — needs two NVIDIA GPUs with 24 GB each and the NVIDIA CUDA Toolkit 13). Until the file is in place, **Qwen3.5-0.8B-Q4_K_M · file missing** shows under the input, and a question gets this answer:

![A question before the model's file is in place](images/no-model-answer.png)

1. The answer says which file is missing and the folder it belongs in (the picture hides the user name in the path) — or choose another model in **Settings → Models**.
2. The line under the input shows the model and **file missing** until the file is there.

Open **⚙ → Models**. To use it, download `Qwen3.5-0.8B-Q4_K_M.gguf` from [unsloth/Qwen3.5-0.8B-GGUF](https://huggingface.co/unsloth/Qwen3.5-0.8B-GGUF/blob/main/Qwen3.5-0.8B-Q4_K_M.gguf) (Hugging Face, Apache-2.0) and put it in `%LOCALAPPDATA%\Kudos\models\` — type that path in File Explorer's address bar (create the `models` folder first). The next question uses it. Being so small, it shows that the agent works on any computer, but it often gets numbers wrong: for real work, use Qwen4-35B-A3B on a computer with the GPUs above, or add an AI service below. To make Civil 3D objects from a 2D drawing, we recommend Claude Opus 5.6: Qwen4-35B-A3B does not reach the level this work needs ([Asking](05-asking.md#from-a-2d-civil-drawing-to-civil-3d-objects)).

For **Qwen4-35B-A3B**, download both files of its `UD-IQ4_XS` folder — `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` and `Qwen4-35B-A3B-UD-IQ4_XS-00002-of-00002.gguf` — from [unsloth/Qwen4-35B-A3B-GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF/tree/main/UD-IQ4_XS) (Hugging Face, Apache-2.0) into the same `%LOCALAPPDATA%\Kudos\models\` folder, then click **Use** on its line. Without the GPUs it runs on the CPU and is far too slow.

The list shows the two models at first; Qwen3.5-0.8B is in use.

![Settings › Models with the model that comes with the add-in](images/models-empty.png)

1. **Add model** opens the editor. The **Models** tab lists the model that answers in new chats, and its settings.

## A. A local model (runs inside Civil 3D)

The model runs inside the Civil 3D process: nothing about your model leaves the computer. The example in this chapter, Qwen4 35B-A3B (IQ4_XS — two files, about 30 GB), needs two NVIDIA GPUs with 24 GB of memory each and the NVIDIA CUDA Toolkit 13 ([installing it](../INSTALL.md#local-models-on-the-gpu-install-the-nvidia-cuda-toolkit-13)) — without the toolkit the model runs on the CPU and the model's line in the list says "runs on the CPU"; a small model also runs on the CPU (set **Run on** to **CPU**). A new model starts at a 1,048,576-token **Context size** — Qwen4's own — with **KV cache type** q4_0 (under **Advanced**): so Qwen4 35B-A3B with its image projector fits two 24 GB GPUs (about 44 GB of their 48 GB). A larger context needs more GPU memory; with the f16 cache (**Default**) a 1,048,576-token context does not fit. For a smaller model, or one on the CPU, set a smaller **Context size** — at most the model's own — before you save it.

![Add model: a local GGUF model](images/models-add-local.png)

1. **Type** — **Local model (GGUF, runs in Civil 3D)**.
2. **Model file (.gguf)** — the full path of the GGUF file you downloaded.
3. **Image projector** (optional) — the model's `mmproj` file lets it look at images you attach and at the view.
4. **Context size** — how much conversation the model keeps (1,048,576 for a new model). Next to it, **Run on** — **GPU** (all of the model on the GPU, fastest) or **CPU** (slower, works on every PC); the number of layers on the GPU is **GPU layers** under **Advanced**.
5. **Save**.

All the fields of a local model:

| Field | What it sets |
|---|---|
| **Model file (.gguf)** | The full path of the model's GGUF file. A model split into several files (`…-00001-of-00002.gguf`) is chosen by its first file; keep the others in the same folder |
| **Image projector (.gguf, optional)** | The model's `mmproj` file. With it the model looks at images you attach and at the view (`capture_view`); empty = text only |
| **Context size (tokens)** | How much conversation the model holds (a new model starts at 1,048,576 — Qwen4's own context, with the q4_0 KV cache below). Long chats are compressed to fit it. More needs more GPU memory. At least 65,536 — a smaller value is raised, because below 64k the model cannot call tools |
| **Run on** | **GPU** or **CPU**. Without an NVIDIA GPU and the NVIDIA CUDA Toolkit 13, only CPU can be chosen, and a model set to GPU runs on the CPU — the line under the input says where the model runs (for example **· CPU**, **· GPU** or **· CPU — no CUDA Toolkit**) |
| **GPU layers** (Advanced) | How much of the model runs on the GPU: 999 = all (fastest), 0 = CPU only — **Run on** sets it. Shown only when **Run on** is **GPU** |
| **Temperature** | 0 – 2 (default 0.2). Lower = steadier, more repeatable answers |
| **Max tokens per answer** | The longest answer, the model's thinking included (a new model starts with 8,192, a Claude model with 32,000; empty = 32,768). An answer that reaches it is thrown away and asked for again once, in a smaller part (**Retry an answer that was cut off** in the [Agent tab](07-settings.md#limits-for-answers-and-attached-files) turns that off). Raise it when answers are cut off |
| **Speculative decoding (MTP)** | **Auto** (default) = on when the model has an MTP head. The answers are the same, only faster. **Off** if you see a problem |
| **Reasoning effort** | How long the model thinks before answering. The choices are read from the model file when you pick it — Qwen4: **xhigh**, **high** (default), **low**, **off**. **xhigh** thinks much longer and may use up the answer's tokens |
| **Work in parallel** | Off (default): the parts of a request are done one after the other. On: the agent may work on several at the same time ([Asking](05-asking.md#several-parts-at-the-same-time)): 2 with 5 **Sequences** (under **Advanced**), 3 with 6, 4 with 7 or more. With fewer than 5 it cannot be turned on |
| **Name (optional)** | The name in the list. Empty = the file name. Give one to keep two set-ups of the same file apart |

**Advanced** (open it under the fields — usually left as they are):

| Field | What it sets |
|---|---|
| **Main GPU** | The index of the GPU that holds the model (default 0 — the first GPU). Shown only when **Run on** is **GPU** |
| **Sequences** | How many conversations the model holds at once, 1 – 256 (default 1); they share the **Context size**. With 1, a message you send while the agent works waits for the work; with 2 or more it is answered at once ([Asking](05-asking.md#asking-while-the-agent-works)). **Work in parallel** needs 5 or more |
| **Threads** | CPU threads the model uses while it writes, 1 – 256. Empty = the number of CPU cores, at most 8. With the model on the GPU it changes the speed little; fewer threads leave more of the CPU to the product |
| **Batch threads** | CPU threads the model uses while it reads the conversation. Empty = the same as **Threads** |
| **KV cache type (keys)** / **KV cache type (values)** | How the conversation is kept in GPU memory: **Default** = f16; **q8_0** needs about half of it and **q4_0** about a quarter, so a longer **Context size** fits. A new model starts at **q4_0** (the 1,048,576 context fits two 24 GB GPUs only so). Types other than f16 need **Flash attention** |
| **Flash attention** | **Auto** (default) = llama.cpp decides; **On** is faster with less memory. A q8_0 / q4_0 cache needs it — leave **Auto** or set **On**, not **Off** |
| **Ubatch size** | Tokens the GPU reads in one step (default 512). Larger reads long conversations faster and needs more GPU memory |
| **Tensor placement** | Keeps parts of the model on a chosen device: `pattern=device` items separated by `;` — for example `per_layer_token_embd=CPU`. Empty (default) = llama.cpp decides |
| **Image min tokens** / **Image max tokens** | How many tokens one image becomes (defaults 1,024 / 1,500): smaller images are scaled up, larger ones down. More = finer detail and more context used |
| **Stop after repeats** | Stops an answer that writes the same line this many times in a row (default 12; 0 = off) — a safeguard against a model stuck in a loop |
| **Stop after same-shape lines** | The same for lines of the same shape inside a tool call, such as a script (default 0 = off) |
| **Context window (tokens)** | The window the conversation is compressed against. Empty = the **Context size** |
| **Input types** | What the model takes, such as `text, image`. Empty = the default (text, and images when an **Image projector** is set) |
| **Shared context (unified KV cache)** | With several **Sequences**, one conversation may use the whole context (default on) |

A model you save is added to the list; the one in use stays until you click **Use** on another row. In the picture, a llama.cpp server (section B) was added and **Use** was clicked on it:

![Settings › Models after adding a model](images/models-list.png)

1. The model, marked **In use** — new chats use it. **Use** on another row switches; the change applies from the next **New chat**. **Edit** changes its settings. **Use for work** marks another model as the **Work model**: it carries out what the model in use has planned when **Two models** is on ([Asking](05-asking.md#two-models-for-one-request) — Unlimited edition).
2. **Add model** adds another one.

### Reference: the product on one GPU, the model on others

Tested on 2026-12-21. This is a reference, not a requirement. Civil 3D 2027 ran in a Windows 11 Hyper-V virtual machine that had three of the host's GPUs through GPU partitioning: an AMD Radeon 780M (integrated) and two NVIDIA GeForce RTX 3090. The local model was Qwen4-35B-A3B (IQ4_XS), with all of it on the GPU and a context size of 65,536. It ran on both NVIDIA GPUs, about 10–11 GB on each, and the first answer took 75–125 seconds, model loading included. Civil 3D kept drawing normally while the model answered.

How Civil 3D was set to draw on the AMD GPU:

1. In Windows, *Settings → System → Display → Graphics*: `acad.exe` (Civil 3D's program) set to *Power saving* (the AMD GPU).
2. With that choice, Civil 3D turned hardware acceleration off by itself and drew in software. Type `GRAPHICSCONFIG` and switch *Hardware Acceleration* on. Civil 3D then draws with DirectX 12 on the AMD GPU.
3. Close Civil 3D normally afterwards. It saves this setting when it exits, so after a crash or a forced close it starts in software again.

In this virtual machine, the AMD GPU had to be added after the two NVIDIA GPUs. When the AMD GPU was added first, all three GPUs failed in Device Manager (Code 43).

## B. A llama.cpp server

Run `llama-server` on this or another computer (for example `llama-server -m <model>.gguf --mmproj <mmproj>.gguf --host 127.0.0.1 --port 8080 -np 1 -c 1048576 -ctk q4_0 -ctv q4_0 -fa on -ngl 999 --jinja`), then add it:

![Add model: a llama.cpp server](../../revit/manual/images/models-add-server.png)

1. **Type** — **llama.cpp server (OpenAI-compatible)**.
2. **Server URL** — the server's address, ending in `/v1/`.
3. **Read from server** fills in the model, its context size, its slots and the reasoning levels it takes from the server.
4. **Save**, then **Use**.

All the fields of a llama.cpp server:

| Field | What it sets |
|---|---|
| **Server URL (required)** | The server's address, ending in `/v1/` — for example `http://localhost:8080/v1/`, or another computer's address. `http://` works only for this computer and your own network; any other address needs `https://` |
| **Read from server** | Asks the server for its model, context size, slots and reasoning levels and fills the fields below |
| **Model (as the server names it)** | The model name the server reports (filled by **Read from server**) |
| **Context size of the server (tokens)** | The context of one request — the server's `--ctx-size` divided by its `--parallel` (a new model starts at 1,048,576 — set the server's own, or press **Read from server**). Filled by **Read from server**; long chats are compressed to fit it |
| **Slots of the server** | How many conversations the server holds at once — its `--parallel` (a new model starts with 1). Filled by **Read from server**. It decides how much runs at the same time: the work, the messages you send meanwhile and the agent's tasks. With 1 a message is still answered while the agent works, but the server may have to read the work's conversation again, which takes time. **Work in parallel** needs 5 or more |
| **Image input** | Turn it on when the server was started with `--mmproj` (for Qwen-VL models also `--image-min-tokens 1024`). Then you can attach images |
| **Temperature** | 0 – 2 (default 0.2). Lower = steadier answers |
| **Max tokens per answer** | The longest answer, the model's thinking included (a new model starts with 8,192, a Claude model with 32,000; empty = 32,768). Raise it when answers are cut off, for example to 32,000 for building from drawings |
| **Reasoning effort** | How long the model thinks before answering. **Default** (the default) sends nothing: the server uses its own `--reasoning-effort`. **Read from server** lists the levels the server's model takes (Qwen4: **xhigh**, **high**, **low**, **off**) — a level the model does not take is not sent. Higher levels think longer and may use up the answer's tokens |
| **Work in parallel** | Off (default): the parts of a request are done one after the other. On: the agent may work on several at the same time ([Asking](05-asking.md#several-parts-at-the-same-time)): 2 with 5 **Slots of the server**, 3 with 6, 4 with 7 or more. With fewer than 5 it cannot be turned on |

![Edit on a server's model: its slots, and the switch Work in parallel (shown in AutoCAD)](../../autocad/manual/images/models-server-parallel.png)

1. **Slots of the server** — here 5.
2. **Work in parallel** — the text under it says how many tasks run at the same time with these slots, here 2.

**Advanced**:

| Field | What it sets |
|---|---|
| **Timeout (seconds)** | How long one request may take before it is given up. Empty = 1,800 |
| **Retries** | How many times a failed request is sent again. Empty = the default |

A llama.cpp server needs no API key. If yours was started with `--api-key`, register that key as `OPENAI_API_KEY` (see the API key steps in C).

## C. Claude or another vendor's model

Prompts go to the vendor's service, and the vendor's API key is used. Choose the vendor in **Type** — **Anthropic Claude**, **OpenAI** or **Google Gemini** — and its model. The vendors' models need a Pro or Unlimited key ([Editions](08-editions.md)).

![Add model: Claude](../../revit/manual/images/models-add-vendor.png)

1. **Type** — the vendor, here **Anthropic Claude**.
2. **Claude model id** — pick one from the list or type it. **Refresh list** asks the vendor which models your key can use.
3. **API key** — whether a key is found on this computer, and the command that registers it (below).
4. **Save**, then **Use**.

### Registering the API key

The key is never typed into the add-in and never saved in its files. It is kept in the **Windows Credential Manager** of your Windows user, or in an environment variable. Every model of the same vendor uses the same key.

| Type | Key name |
|---|---|
| Anthropic Claude | `ANTHROPIC_API_KEY` |
| OpenAI | `OPENAI_API_KEY` |
| Google Gemini | `GEMINI_API_KEY` |

To register a key in the Windows Credential Manager, open **Command Prompt** (or PowerShell) as yourself — not as administrator — and run the command the editor shows, with the key name of your vendor:

```
cmdkey /generic:kudos-dotnet-agent/ANTHROPIC_API_KEY /user:kudos-dotnet-agent /pass
```

`cmdkey` asks for the password: paste the API key there (nothing is shown while you type) and press Enter. The key appears in **Control Panel → Credential Manager → Windows Credentials** as `kudos-dotnet-agent/ANTHROPIC_API_KEY`; remove it there, or with `cmdkey /delete:kudos-dotnet-agent/ANTHROPIC_API_KEY`.

![The key in the Windows Credential Manager](../../revit/manual/images/credential-manager.png)

1. Choose **Windows Credentials**.
2. The key, under **Generic Credentials**. Click it to open it, for example to remove it.

Instead, you can set an environment variable with the same name (for example in **Settings → System → About → Advanced system settings → Environment Variables**). The environment variable is used before the Credential Manager. Civil 3D reads environment variables when it starts — restart Civil 3D after setting one.

Open the model in the editor again: the **API key** field says "✓ … is registered in Windows Credential Manager" or "✓ … is set in the environment".

![The API key field after the key was registered (shown in AutoCAD)](../../autocad/manual/images/api-key-registered.png)

All the fields of a vendor's model (which ones show depends on the vendor):

| Field | What it sets |
|---|---|
| **Model id** (**Claude model id**) | The vendor's name of the model — for example `claude-sonnet-5-6`, `gpt-6-astra` or `gemini-3.6-flash`. `claude-opus-5-6` needs 30-day data retention at Anthropic: an organization with zero data retention gets an error unless Anthropic has approved it — use `claude-opus-5-5` |
| **Refresh list** (Claude, OpenAI, Gemini) | Lists the models your key can use |
| **Endpoint** (OpenAI, Gemini) | Empty = the vendor's own service. Set it for a proxy or a private endpoint. For OpenAI, the proxy must support the Responses API (`/v1/responses`). |
| **Temperature** (not Claude) | 0 – 2 (default 0.2). Lower = steadier answers. Claude takes none |
| **Max tokens per answer** | The longest answer, the model's thinking included (a new model starts with 8,192, a Claude model with 32,000; empty = 32,768). Raise it when answers are cut off, for example to 32,000 for building from drawings |
| **Reasoning effort** (Claude, OpenAI, Gemini) | How long the model thinks before answering: **low**, **medium**, **high**, **xhigh** — higher is slower and more careful. **Default** = the vendor's own (Claude Opus 5.6 and Sonnet 5.6: medium; Claude Sonnet 5.5: high) |
| **Work in parallel** | Off (default): the parts of a request are done one after the other. On: the agent may work on several at the same time, up to 4 ([Asking](05-asking.md#several-parts-at-the-same-time)). Every task uses tokens of its own |
| **API key** | Whether the key is found, and the command that registers it (above). |

**Advanced**:

| Field | What it sets |
|---|---|
| **Timeout (seconds)** | How long one request may take before it is given up. Empty = 1,800 |
| **Retries** | How many times a failed request is sent again. Empty = the vendor's default |
| **Context window (tokens)** | The window the conversation is compressed against. Empty = 1,000,000 for Claude Opus 5.6 and 262,144 for other models — set the model's real context if it is smaller |
| **Input types** | What the model takes, such as `text, image`. Empty = what the vendor's models take by default |

> **Built with the SDK** — local models are the SDK's in-process llama.cpp engine (`Kudos.Agent.Sdk.LlamaSharp`, with incremental reuse of the model's cache so follow-up questions are fast); servers and vendors are `Kudos.Agent.Sdk.Providers`. The add-in keeps the list in `models.json` and hands the chosen entry to the SDK. See [Models](../../../MODELS.md).
