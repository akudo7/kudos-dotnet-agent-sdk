# 2. Installation

[Manual](README.md) · Previous: [Overview](01-overview.md) · Next: [License Key](03-license.md)

Download the add-in: [KudosAgent-1.0.0-AutoCAD2027.zip](https://github.com/akudo7/kudos-dotnet-agent-sdk/releases/download/autocad-agent-v1.0.0/KudosAgent-1.0.0-AutoCAD2027.zip) (from the [release page](https://github.com/akudo7/kudos-dotnet-agent-sdk/releases/tag/autocad-agent-v1.0.0)). The installation steps — requirements, `Install.cmd` — are in [INSTALL.md](../INSTALL.md). For a local model on the GPU, also install the **NVIDIA CUDA Toolkit 13** ([how](../INSTALL.md#local-models-on-the-gpu-install-the-nvidia-cuda-toolkit-13)) — the add-in does not include NVIDIA's CUDA libraries. After installing:

1. Start AutoCAD 2027. It loads the add-in at start-up. If AutoCAD asks whether to load `Kudos.AutoCAD.Addin.dll`, choose **Always Load** (the add-in is not code-signed yet).
2. Open a drawing, then open the pane with **Add-ins → Coding Agent → kudos** — or type **`KUDOSAGENT`**.

![The Add-ins tab with the Coding Agent panel](images/ribbon-addins.png)

1. The **Add-ins** tab.
2. The **kudos** button.

Some workspaces hide the Add-ins tab; the add-in shows it when it adds its panel. If you hide it later and want it back, right-click an empty part of the ribbon → **Show Tabs** → **Add-ins** (or type `KUDOSAGENT`).

Without a License Key the pane says **No valid license** — continue with [License Key](03-license.md).

## The AutoCAD .NET API reference

The agent looks up the AutoCAD .NET API before it writes code. AutoCAD's installation has no descriptions of the API, and the add-in does not include Autodesk's. Get them once — after installing the License Key — in **⚙ → About this extension → API documentation → Get…**: the add-in shows whose license it is (Autodesk's), and after **OK** downloads Autodesk's reference packages from nuget.org and keeps only their documentation ([Settings](07-settings.md#api-documentation)). Without it, the agent sees the API's names and types only.

> **Built with the SDK** — the add-in is an ordinary AutoCAD add-in: an Autodesk application bundle (`PackageContents.xml`) that AutoCAD loads from `%AppData%\Autodesk\ApplicationPlugins`. The SDK packages ship inside it as DLLs; nothing is installed system-wide.
