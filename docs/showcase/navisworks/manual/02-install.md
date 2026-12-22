# 2. Installation

[Manual](README.md) · Previous: [Overview](01-overview.md) · Next: [License](03-license.md)

**Coming soon:** the Navisworks add-in is not available for download yet. This chapter describes the first start after installing.

## Requirements

- Windows 10 or 11 (64-bit) with Autodesk Navisworks Manage 2027 or Navisworks Simulate 2027. Navisworks Freedom does not load add-ins.
- A TPM (the PC's security chip) for the evaluation license's registration code ([License](03-license.md#the-registration-code)).
- A model: a local model, a llama.cpp server, or a vendor's service (Claude, OpenAI, Gemini) ([Models](04-models.md)). A local model on the GPU needs NVIDIA graphics cards and the NVIDIA CUDA Toolkit 13 ([installing it](../INSTALL.md#local-models-on-the-gpu-install-the-nvidia-cuda-toolkit-13)).

## First start

1. Start Navisworks. The add-in starts with Navisworks; it only adds its button, so Navisworks starts as fast as before.
2. Click **Kudos Agent** on the **Tool add-ins 1** tab. The pane opens on the right edge of the window, and the add-in starts its agent process in the background (no window). The first start can take up to a minute while the agent looks for the GPU.

   ![The Tool add-ins 1 tab with the Kudos Agent button](images/ribbon-tool-addins.png)

3. In the evaluation version the pane first shows an advertisement: close it after 5 seconds.

Without a license the pane says **No valid license** — continue with [License](03-license.md).

## The add-in's files

The add-in keeps your settings, conversations and logs in `%LocalAppData%\Kudos\NavisworksAgent` — type that path in File Explorer's address bar. `plugin.log` is the log of the add-in inside Navisworks, `host.log` the log of its agent process.

> **Built with the SDK** — the add-in is a Navisworks plugin (.NET Framework 4.8) that starts a .NET 10 process with the SDK inside and connects the HTML pane to it over this computer only (`127.0.0.1`, with a token). The SDK packages ship inside it as DLLs; nothing is installed system-wide.
