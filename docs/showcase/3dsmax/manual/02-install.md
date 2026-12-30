# 2. Installation

[Manual](README.md) · Previous: [Overview](01-overview.md) · Next: [License](03-license.md)

**Coming soon:** the 3ds Max add-in is not available for download yet; the steps to install it are in [Installation](../INSTALL.md). This chapter describes the first start after installing.

## Requirements

- Windows 10 or 11 (64-bit) with Autodesk 3ds Max 2027. Other versions of 3ds Max do not load the add-in. We tested it with 3ds Max 2027.3.
- A TPM (the PC's security chip) for the evaluation license's registration code ([License](03-license.md#the-registration-code)).
- A model: a local model, a llama.cpp server, or a vendor's service (Claude, OpenAI, Gemini) ([Models](04-models.md)). A local model on the GPU needs NVIDIA graphics cards and the NVIDIA CUDA Toolkit 13 ([installing it](../INSTALL.md#local-models-on-the-gpu-install-the-nvidia-cuda-toolkit-13)).
- For pictures: Arnold, the renderer the agent's skills use.

## First start

1. Start 3ds Max. At the start the add-in only adds its menu.
2. Choose **Kudos Agent** in the **Kudos Agent** menu of the main menu bar (left of **Help**). The pane opens on the right side of the window, and the agent starts now — not when 3ds Max starts.
3. In the evaluation version the pane first shows an advertisement: close it after 5 seconds.

![The Kudos Agent menu, opened](images/ribbon-addins.png)

1. The **Kudos Agent** menu.
2. **Kudos Agent** in it opens the pane.

The pane beside the scene:

![3ds Max with the Kudos Agent menu and the pane](images/3dsmax-window.png)

1. The **Kudos Agent** menu.
2. The pane.

Without a license the pane says **No valid license** — continue with [License](03-license.md).

## The add-in's files

The add-in keeps your settings, skills, conversations and its log in `%LocalAppData%\Kudos\3dsMaxAgent` — type that path in File Explorer's address bar. `addin.log` is the log.

> **Built with the SDK** — the add-in is a 3ds Max plug-in (.NET 10) with the SDK inside 3ds Max's own process; there is no second program to start. The SDK packages ship inside it as DLLs; nothing is installed system-wide.
