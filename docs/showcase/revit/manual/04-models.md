# 4. Models

[Manual](README.md) · Previous: [License Key](03-license.md) · Next: [Asking](05-asking.md)

Kudos Agent does not include a model. Until you add one, a question gets this answer:

![A question before any model is set](images/no-model-answer.png)

1. The pane tells you where to add a model.

Open **⚙ → Models**. The list is empty at first.

![Settings › Models with no model yet](images/models-empty.png)

1. **Models** — the model that answers in new chats, and its settings.
2. **Add model** opens the editor.

## A. A local model (runs inside Revit)

The model runs inside the Revit process: nothing about your model leaves the computer. A 27B model needs an NVIDIA GPU with about 24 GB of memory; a small model also runs on the CPU (set **GPU layers** to 0). A larger **Context size** needs more GPU memory: the 27B model with a 248K context uses about 38 GB, on two 24 GB GPUs.

![Add model: a local GGUF model](images/models-add-local.png)

1. **Type** — **Local model (GGUF, runs in Revit)**.
2. **Model file (.gguf)** — the full path of the GGUF file you downloaded.
3. **Context size** and **GPU layers** — how much conversation the model keeps and how much of it runs on the GPU (999 = all).

   **Image projector** (optional) — the model's `mmproj` file lets it look at images you attach and at the view.
4. **Save**.

The first model you save becomes the one in use:

![Settings › Models after adding a model](images/models-list.png)

1. **In use** — new chats use this model. **Use** on another row switches; the change applies from the next **New chat**.
2. **Edit** changes its settings.

## B. A llama.cpp server

Run `llama-server` on this or another computer (for example `llama-server -m <model>.gguf --host 127.0.0.1 --port 8080 -c 65536 -ngl 999 --jinja`), then add it:

![Add model: a llama.cpp server](images/models-add-server.png)

1. **Type** — **llama.cpp server (OpenAI-compatible)**.
2. **Server URL** — the server's address, ending in `/v1/`.
3. **Read from server** fills in the model and its context size from the server.
4. **Save**, then **Use**.

## C. Claude or another vendor's model

Choose the vendor in **Type** and its model. The API key is not typed here: it is registered once on the computer (the editor shows how and whether one is found). Prompts then go to the vendor's service.

> **Built with the SDK** — local models are the SDK's in-process llama.cpp engine (`Kudos.Agent.Sdk.LlamaSharp`, with incremental reuse of the model's cache so follow-up questions are fast); servers and vendors are `Kudos.Agent.Sdk.Providers`. The add-in keeps the list in `models.json` and hands the chosen entry to the SDK. See [Models](../../../MODELS.md).
