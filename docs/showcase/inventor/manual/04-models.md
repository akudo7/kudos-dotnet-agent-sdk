# 4. Models

[Manual](README.md) · Previous: [License Key](03-license.md) · Next: [Asking](05-asking.md)

Kudos Agent does not include a model. Until you add one, a question gets this answer:

![A question before any model is set](images/no-model-answer.png)

1. The pane tells you where to add a model.

Open **⚙ → Models**. The list is empty at first.

![Settings › Models with no model yet](images/models-empty.png)

1. **Add model** opens the editor. The **Models** tab lists the model that answers in new chats, and its settings.

## A. A local model (runs inside Inventor)

The model runs inside the Inventor process: nothing about your model leaves the computer. The example in this chapter, Qwen4 35B-A3B (IQ4_XS — two files, about 30 GB), needs two NVIDIA GPUs with 24 GB of memory each and the NVIDIA CUDA Toolkit 13 ([installing it](../INSTALL.md#local-models-on-the-gpu-install-the-nvidia-cuda-toolkit-13)) — without the toolkit the model runs on the CPU and the model's line in the list says "runs on the CPU"; a small model also runs on the CPU (set **GPU layers** to 0). A new model starts at a 1,048,576-token **Context size** — Qwen4's own — with **KV cache type** q4_0 (under **Advanced**): so Qwen4 35B-A3B with its image projector fits two 24 GB GPUs (about 44 GB of their 48 GB). A larger context needs more GPU memory; with the f16 cache (**Default**) a 1,048,576-token context does not fit. For a smaller model, or one on the CPU, set a smaller **Context size** — at most the model's own — before you save it.

![Add model: a local GGUF model](images/models-add-local.png)

1. **Type** — **Local model (GGUF, runs in Inventor)**.
2. **Model file (.gguf)** — the full path of the GGUF file you downloaded.
3. **Image projector** (optional) — the model's `mmproj` file lets it look at images you attach and at the view.
4. **Context size** — how much conversation the model keeps (1,048,576 for a new model). Next to it, **GPU layers** — how much of the model runs on the GPU (999 = all).
5. **Save**.

All the fields of a local model:

| Field | What it sets |
|---|---|
| **Model file (.gguf)** | The full path of the model's GGUF file. A model split into several files (`…-00001-of-00002.gguf`) is chosen by its first file; keep the others in the same folder |
| **Image projector (.gguf, optional)** | The model's `mmproj` file. With it the model looks at images you attach and at the view (`capture_view`); empty = text only |
| **Context size (tokens)** | How much conversation the model holds (a new model starts at 1,048,576 — Qwen4's own context, with the q4_0 KV cache below). Long chats are compressed to fit it. More needs more GPU memory |
| **GPU layers** | How much of the model runs on the GPU: 999 = all (fastest), 0 = CPU only |
| **Temperature** | 0 – 2 (default 0.2). Lower = steadier, more repeatable answers |
| **Max tokens per answer** | The longest answer (default 8,192). An answer that reaches it is written again once (the **Agent** tab can turn that off) |
| **Speculative decoding (MTP)** | **Auto** (default) = on when the model has an MTP head. The answers are the same, only faster. **Off** if you see a problem |
| **Reasoning effort** | How long the model thinks before answering. The choices are read from the model file when you pick it — Qwen4: **xhigh**, **high** (default), **low**, **off**. **xhigh** thinks much longer and may use up the answer's tokens |
| **Name (optional)** | The name in the list. Empty = the file name. Give one to keep two set-ups of the same file apart |

**Advanced** (open it under the fields — usually left as they are):

| Field | What it sets |
|---|---|
| **Main GPU** | The index of the GPU that holds the model (default 0 — the first GPU) |
| **Sequences** | How many conversations the model holds at once, 1 – 256 (default 1). More only helps when several conversations run together |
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

The first model you save becomes the one in use:

![Settings › Models after adding a model](images/models-list.png)

1. The model, marked **In use** — new chats use it. **Use** on another row switches; the change applies from the next **New chat**. **Edit** changes its settings.
2. **Add model** adds another one.

## B. A llama.cpp server

Run `llama-server` on this or another computer (for example `llama-server -m <model>.gguf --mmproj <mmproj>.gguf --host 127.0.0.1 --port 8080 -np 1 -c 1048576 -ctk q4_0 -ctv q4_0 -fa on -ngl 999 --jinja`), then add it:

![Add model: a llama.cpp server](images/models-add-server.png)

1. **Type** — **llama.cpp server (OpenAI-compatible)**.
2. **Server URL** — the server's address, ending in `/v1/`.
3. **Read from server** fills in the model and its context size from the server.
4. **Save**, then **Use**.

All the fields of a llama.cpp server:

| Field | What it sets |
|---|---|
| **Server URL (required)** | The server's address, ending in `/v1/` — for example `http://localhost:8080/v1/`, or another computer's address |
| **Read from server** | Asks the server for its model and context size and fills the two fields below |
| **Model (as the server names it)** | The model name the server reports (filled by **Read from server**) |
| **Context size of the server (tokens)** | The context of one request — the server's `--ctx-size` divided by its `--parallel` (a new model starts at 1,048,576 — set the server's own, or press **Read from server**). Filled by **Read from server**; long chats are compressed to fit it |
| **Image input** | Turn it on when the server was started with `--mmproj` (for Qwen-VL models also `--image-min-tokens 1024`). Then you can attach images |
| **Temperature** | 0 – 2 (default 0.2). Lower = steadier answers |
| **Max tokens per answer** | The longest answer (default 8,192) |
| **Reasoning effort** | How long the model thinks before answering: **low**, **medium** (default), **xhigh** — sent with every request. **xhigh** thinks much longer and may use up the answer's tokens |

**Advanced**:

| Field | What it sets |
|---|---|
| **Timeout (seconds)** | How long one request may take before it is given up. Empty = 1,800 |
| **Retries** | How many times a failed request is sent again. Empty = the default |

A llama.cpp server needs no API key. If yours was started with `--api-key`, register that key as `OPENAI_API_KEY` (see the API key steps in C).

## C. Claude or another vendor's model

Prompts go to the vendor's service, and the vendor's API key is used. Choose the vendor in **Type** — **Anthropic Claude**, **OpenAI**, **Azure OpenAI**, **Google Gemini** or **Amazon Bedrock** — and its model. The vendors' models need a Pro or Unlimited key ([Editions](08-editions.md)).

![Add model: Claude](images/models-add-vendor.png)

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
| Azure OpenAI | `AZURE_OPENAI_API_KEY` (and the endpoint in **Endpoint**, or `AZURE_OPENAI_ENDPOINT`) |
| Google Gemini | `GEMINI_API_KEY` |
| Amazon Bedrock | No key here: Bedrock uses this computer's AWS credentials (the `AWS_ACCESS_KEY_ID` / `AWS_SECRET_ACCESS_KEY` variables or the AWS profile) |

To register a key in the Windows Credential Manager, open **Command Prompt** (or PowerShell) as yourself — not as administrator — and run the command the editor shows, with the key name of your vendor:

```
cmdkey /generic:kudos-dotnet-agent/ANTHROPIC_API_KEY /user:kudos-dotnet-agent /pass
```

`cmdkey` asks for the password: paste the API key there (nothing is shown while you type) and press Enter. The key appears in **Control Panel → Credential Manager → Windows Credentials** as `kudos-dotnet-agent/ANTHROPIC_API_KEY`; remove it there, or with `cmdkey /delete:kudos-dotnet-agent/ANTHROPIC_API_KEY`.

Instead, you can set an environment variable with the same name (for example in **Settings → System → About → Advanced system settings → Environment Variables**). The environment variable is used before the Credential Manager. Inventor reads environment variables when it starts — restart Inventor after setting one.

Open the model in the editor again: the **API key** field says "✓ … is registered in Windows Credential Manager" or "✓ … is set in the environment".

All the fields of a vendor's model (which ones show depends on the vendor):

| Field | What it sets |
|---|---|
| **Model id** (**Claude model id**, **Deployment name** for Azure OpenAI, **Model or inference profile id** for Bedrock) | The vendor's name of the model — for example `claude-sonnet-5-5`, `gpt-6-astra`, `gemini-3.6-flash`, `global.anthropic.claude-sonnet-5-5`, or your Azure deployment's name |
| **Refresh list** (Claude, OpenAI, Gemini) | Lists the models your key can use |
| **Endpoint** (OpenAI, Azure OpenAI, Gemini, Bedrock) | Empty = the vendor's own service. Set it for a proxy or a private endpoint. Azure OpenAI needs your resource's endpoint here (for example `https://my-resource.openai.azure.com/openai/v1/`) or in `AZURE_OPENAI_ENDPOINT` |
| **AWS region** (Bedrock) | The region of the model. Empty = the `AWS_REGION` variable, then `AWS_DEFAULT_REGION` |
| **Temperature** (not Claude) | 0 – 2 (default 0.2). Lower = steadier answers. Claude takes none |
| **Max tokens per answer** | The longest answer (default 8,192) |
| **Reasoning effort** (Claude, OpenAI, Azure OpenAI, Gemini) | How long the model thinks before answering: **low**, **medium**, **high**, **xhigh** — higher is slower and more careful. **Default** = the vendor's own |
| **API key** | Whether the key is found, and the command that registers it (above). Bedrock shows that it uses the AWS credentials |

**Advanced**:

| Field | What it sets |
|---|---|
| **Timeout (seconds)** | How long one request may take before it is given up. Empty = 1,800 |
| **Retries** | How many times a failed request is sent again. Empty = the vendor's default |
| **Context window (tokens)** | The window the conversation is compressed against. Empty = 262,144 — set the model's real context if it is smaller |
| **Input types** | What the model takes, such as `text, image`. Empty = what the vendor's models take by default |

> **Built with the SDK** — local models are the SDK's in-process llama.cpp engine (`Kudos.Agent.Sdk.LlamaSharp`, with incremental reuse of the model's cache so follow-up questions are fast); servers and vendors are `Kudos.Agent.Sdk.Providers`. The add-in keeps the list in `models.json` and hands the chosen entry to the SDK. See [Models](../../../MODELS.md).
