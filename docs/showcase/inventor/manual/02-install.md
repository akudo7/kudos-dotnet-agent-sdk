# 2. Installation

[Manual](README.md) · Previous: [Overview](01-overview.md) · Next: [License](03-license.md)

Download the add-in: [KudosAgent-1.0.0-Inventor2027.zip](https://github.com/akudo7/kudos-dotnet-agent-sdk/releases/download/inventor-agent-v1.0.0/KudosAgent-1.0.0-Inventor2027.zip) (from the [release page](https://github.com/akudo7/kudos-dotnet-agent-sdk/releases/tag/inventor-agent-v1.0.0)). The installation steps — requirements, `Install.cmd` — are in [INSTALL.md](../INSTALL.md). For a local model on the GPU, also install the **NVIDIA CUDA Toolkit 13** ([how](../INSTALL.md#local-models-on-the-gpu-install-the-nvidia-cuda-toolkit-13)) — the add-in does not include NVIDIA's CUDA libraries. After installing:

## Unblock the add-in (once)

Inventor blocks an add-in that is not from Autodesk the first time it sees it: it shows **Add-in Manager Security Alert**, and no **Coding Agent** panel appears. At later starts it keeps blocking it **without a message** until you unblock it. Unblock it once:

1. Start Inventor 2027. In the **Add-in Manager Security Alert**, click **Launch Add-in Manager** — or, without the alert, on the **Tools** tab click **Add-Ins** (the Add-In Manager). Select **Kudos Agent**.
2. Under **Load Behavior**, clear **Block** and check **Loaded/Unloaded** — the add-in loads at once.
3. Check **Load Automatically** too — without it, the add-in is not loaded at the next start. Click **OK**.

Inventor keeps these settings in a small file of its own (`%AppData%\Autodesk\Inventor 2027\Addins\Kudos.Inventor.Addin.addin`) — also across updates of the add-in. Leave it there.

## Open the pane

Open a part, assembly or drawing, and click **Add-Ins → Coding Agent → kudos**:

![The Add-Ins tab with the Coding Agent panel](images/ribbon-addins.png)

1. The **Add-Ins** tab.
2. The **kudos** button.

The add-in loads when the first document opens — on Inventor's home screen, before a document is open, there is no **kudos** button yet. If Inventor hides the **Add-Ins** tab, the add-in shows it the first time; a tab you hide later stays hidden (right-click the ribbon → **Show Tabs** → **Add-Ins**).

Without a license the pane says **No valid license** — continue with [License](03-license.md).

> **Built with the SDK** — the add-in is an ordinary Inventor add-in: an Autodesk application bundle with a `.addin` manifest, loaded in its own .NET load context. The SDK packages ship inside it as DLLs; nothing is installed system-wide.
