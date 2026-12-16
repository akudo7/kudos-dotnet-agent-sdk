# 2. Installation

[Manual](README.md) · Previous: [Overview](01-overview.md) · Next: [License](03-license.md)

Download the add-in: [KudosAgent-1.0.0-AutoCAD2027.zip](https://github.com/akudo7/kudos-dotnet-agent-sdk/releases/download/autocad-agent-v1.0.0/KudosAgent-1.0.0-AutoCAD2027.zip) (from the [release page](https://github.com/akudo7/kudos-dotnet-agent-sdk/releases/tag/autocad-agent-v1.0.0)). The installation steps — requirements, `Install.cmd` — are in [INSTALL.md](../INSTALL.md). For a local model on the GPU, also install the **NVIDIA CUDA Toolkit 13** ([how](../INSTALL.md#local-models-on-the-gpu-install-the-nvidia-cuda-toolkit-13)) — the add-in does not include NVIDIA's CUDA libraries. After installing:

1. Start AutoCAD 2027 and open a drawing. The **Add-ins** tab has the **Coding Agent** panel.
2. Open the pane with **Add-ins → Coding Agent → kudos** — or type **`KUDOSAGENT`**. AutoCAD loads the add-in at this first click, not at start-up. If AutoCAD asks whether to load `Kudos.AutoCAD.Addin.dll`, choose **Always Load** (the add-in is not code-signed yet).

![The Add-ins tab with the Coding Agent panel](images/ribbon-addins.png)

1. The **Add-ins** tab.
2. The **kudos** button.

If the **Add-ins** tab is not shown (some workspaces hide it), right-click an empty part of the ribbon → **Show Tabs** → **Add-ins** — or type `KUDOSAGENT`. If the pane is open when you close AutoCAD, AutoCAD opens it again (and loads the add-in) at the next start.

Without a license the pane says **No valid license** — continue with [License](03-license.md).

## The AutoCAD .NET API reference

The agent looks up the AutoCAD .NET API before it writes code. AutoCAD's installation has no descriptions of the API, and the add-in does not include Autodesk's. Get them once — after installing the License Key — in **⚙ → About this extension → API documentation → Get…**: the add-in shows whose license it is (Autodesk's), and after **OK** downloads Autodesk's reference packages from nuget.org and keeps only their documentation ([Settings](07-settings.md#api-documentation)). Without it, the agent sees the API's names and types only.

> **Built with the SDK** — the add-in is an ordinary AutoCAD add-in: an Autodesk application bundle (`PackageContents.xml`) that AutoCAD loads from `%AppData%\Autodesk\ApplicationPlugins`. The SDK packages ship inside it as DLLs; nothing is installed system-wide.
