# 4. Models

[Manual](README.md) · Previous: [License](03-license.md) · Next: [Asking](05-asking.md)

Open **⚙ → Models**. The **Models** tab lists the models the agent can use and marks the one that answers in new chats (**In use**). **Add model** opens the editor, **Use** on a row switches to that model (from the next **New chat**), **Edit** changes its settings. Without a model, a question gets the answer "No model yet — add one in Settings → Models". **Use for work** marks another model as the **Work model**: it carries out what the model in use has planned when **Two models** is on ([Asking](05-asking.md#two-models-for-one-request) — Unlimited edition).

![A question before a model is added](images/no-model-answer.png)

There are two kinds:

- A. A llama.cpp server — on this or another computer of your network: nothing about your design leaves your network. Every edition can use it.
- B. Claude or another vendor's model — prompts go to the vendor's service (Pro and Unlimited).

The Fusion add-in does not run a model inside its own process (a local model, as the other Kudos Agent add-ins offer): run the model in a llama.cpp server instead.

To make a 3D model from a 2D drawing, we recommend Claude Opus 5.6: the local model Qwen4 35B-A3B does not reach the level this work needs ([Asking](05-asking.md#from-a-2d-part-drawing-to-a-3d-model)).

## A. A llama.cpp server

### Installing llama.cpp on Windows

1. Open the llama.cpp releases page, [github.com/ggml-org/llama.cpp/releases](https://github.com/ggml-org/llama.cpp/releases), and download from the newest release:
   - with NVIDIA graphics cards: `llama-<build>-bin-win-cuda-<version>-x64.zip` **and** `cudart-llama-bin-win-cuda-<version>-x64.zip` (the CUDA runtime — the same `<version>`);
   - with other graphics cards: `llama-<build>-bin-win-vulkan-x64.zip`;
   - without a graphics card: `llama-<build>-bin-win-cpu-x64.zip` (slow).
2. Extract the zip file(s) into one folder, for example `C:\llama.cpp`. `llama-server.exe` is in it.
3. Download a model (GGUF files). We tested the add-in with Qwen4 35B-A3B — two files, 20.5 GB and 11.5 GB, for NVIDIA graphics cards with 48 GB of memory or more: [first file](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF/resolve/main/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf), [second file](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF/resolve/main/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00002-of-00002.gguf). Keep both in one folder, for example `C:\models`.
4. Start the server in a Command Prompt and leave its window open while you use the add-in:

   ```
   cd /d C:\llama.cpp
   llama-server.exe -m C:\models\Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf --host 127.0.0.1 --port 8080 -c 65536 -ngl 999 --jinja
   ```

   `-c` is the context size: at least 65536 — below that the model cannot call the add-in's tools. To use the server from another computer, start it with `--host 0.0.0.0` and allow the port in Windows Firewall.
5. Add it in the pane as below (**Server URL** `http://127.0.0.1:8080/v1/`).

### Adding the server

With the server running (a larger set-up with images and a longer context, for example: `llama-server -m <model>.gguf --mmproj <mmproj>.gguf --host 127.0.0.1 --port 8080 -np 1 -c 1048576 -ctk q4_0 -ctv q4_0 -fa on -ngl 999 --jinja`), add it: **Type** — **llama.cpp server (OpenAI-compatible)**, **Server URL** — the server's address ending in `/v1/`, **Read from server** fills in the model, its context size, its slots and the reasoning levels, then **Save** and **Use**.

![Add model: a llama.cpp server](images/models-add-server.png)

**Save** adds the model to the list, and **Use** on its row makes it the one that answers. The list with the server added and in use:

![Settings › Models after adding a server](images/models-list.png)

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

## B. Claude or another vendor's model

Prompts go to the vendor's service, and the vendor's API key is used. Choose the vendor in **Type** — **Anthropic Claude**, **OpenAI** or **Google Gemini** — and its model. The vendors' models need a Pro or Unlimited key ([Editions](08-editions.md)).

Pick the model id from the list or type it (**Refresh list** asks the vendor which models your key can use); the **API key** field says whether a key is found on this computer and shows the command that registers it (below). Then **Save** and **Use**.

![Add model: Claude](images/models-add-vendor.png)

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

Instead, you can set an environment variable with the same name (for example in **Settings → System → About → Advanced system settings → Environment Variables**). The environment variable is used before the Credential Manager. The add-in reads environment variables when Fusion starts it — restart Fusion after setting one.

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

> **Built with the SDK** — servers and vendors are `Kudos.Agent.Sdk.Providers`. The add-in keeps the list in `models.json` and hands the chosen entry to the SDK. See [Models](../../../MODELS.md).
