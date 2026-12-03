# 2. Installation

[Manual](README.md) · Previous: [Overview](01-overview.md) · Next: [License Key](03-license.md)

Download the add-in: [KudosAgent-1.0.0-Inventor2027.zip](https://github.com/akudo7/kudos-dotnet-agent-sdk/releases/download/inventor-agent-v1.0.0/KudosAgent-1.0.0-Inventor2027.zip) (from the [release page](https://github.com/akudo7/kudos-dotnet-agent-sdk/releases/tag/inventor-agent-v1.0.0)). The installation steps — requirements, `Install.cmd` — are in [INSTALL.md](../INSTALL.md). For a local model on the GPU, also install the **NVIDIA CUDA Toolkit 13** ([how](../INSTALL.md#local-models-on-the-gpu-install-the-nvidia-cuda-toolkit-13)) — the add-in does not include NVIDIA's CUDA libraries. After installing:

## Unblock the add-in (once)

The add-in is not code-signed, so Inventor blocks it the first time **without a message**: no **Coding Agent** panel appears. Unblock it once:

1. Start Inventor 2027. On the **Tools** tab, click **Add-Ins** (the Add-In Manager) and select **Kudos Agent**.
2. Under **Load Behavior**, clear **Block** and check **Loaded/Unloaded** — the add-in loads at once.
3. Check **Load Automatically** too — without it, the add-in is not loaded at the next start. Click **OK**.

Inventor keeps these settings in a small file of its own (`%AppData%\Autodesk\Inventor 2027\Addins\Kudos.Inventor.Addin.addin`) — also across updates of the add-in. Leave it there.

## Open the pane

Open a part, assembly or drawing, and click **Tools → Coding Agent → kudos**:

![The Tools tab with the Coding Agent panel](images/ribbon-tools.png)

1. The **Tools** tab.
2. The **kudos** button.

Without a License Key the pane says **No valid license** — continue with [License Key](03-license.md).

> **Built with the SDK** — the add-in is an ordinary Inventor add-in: an Autodesk application bundle with a `.addin` manifest, loaded in its own .NET load context. The SDK packages ship inside it as DLLs; nothing is installed system-wide.
