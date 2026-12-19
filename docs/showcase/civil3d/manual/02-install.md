# 2. Installation

[Manual](README.md) · Previous: [Overview](01-overview.md) · Next: [License](03-license.md)

**Coming soon:** the Civil 3D add-in is not available for download yet. Its download and the evaluation license open when its release is published. The installation steps — requirements, `Install.cmd` — are in [INSTALL.md](../INSTALL.md). For a local model on the GPU, also install the **NVIDIA CUDA Toolkit 13** ([how](../INSTALL.md#local-models-on-the-gpu-install-the-nvidia-cuda-toolkit-13)) — the add-in does not include NVIDIA's CUDA libraries. After installing:

1. Start Civil 3D 2027 (the Imperial or the Metric shortcut — the add-in is the same in both) and open a drawing. The **Add-ins** tab has the **Coding Agent** panel.
2. Open the pane with **Add-ins → Coding Agent → kudos** — or type **`KUDOSAGENT`**. Civil 3D loads the add-in at this first click, not at start-up. If Civil 3D asks whether to load `Kudos.Civil3D.Addin.dll`, choose **Always Load** (the add-in is not code-signed yet).

![The Add-ins tab with the Coding Agent panel](images/ribbon-addins.png)

1. The **Add-ins** tab.
2. The **kudos** button.

If the **Add-ins** tab is not shown (some workspaces hide it), right-click an empty part of the ribbon → **Show Tabs** → **Add-ins** — or type `KUDOSAGENT`. If the pane is open when you close Civil 3D, Civil 3D opens it again (and loads the add-in) at the next start.

The add-in loads only in Civil 3D: plain AutoCAD on the same PC does not load it, and Kudos Agent for AutoCAD does not load in Civil 3D.

Without a license the pane says **No valid license** — continue with [License](03-license.md).

## The AutoCAD and Civil 3D .NET API reference

The agent looks up the .NET API before it writes code — AutoCAD's and Civil 3D's. Civil 3D's installation has no descriptions of the API, and the add-in does not include Autodesk's. Get them once — after installing the License Key — in **⚙ → About this extension → API documentation → Get…**: the add-in shows whose license it is (Autodesk's), and after **OK** downloads Autodesk's reference packages from nuget.org — the AutoCAD .NET API and the Civil 3D .NET API (`AeccDbMgd`, `AeccDataShortcutMgd`, `AeccPressurePipesMgd`, `AeccDrainageDesignMgd`) — and keeps only their documentation ([Settings](07-settings.md#api-documentation)). Without it, the agent sees the API's names and types only.

> **Built with the SDK** — the add-in is an ordinary Civil 3D add-in: an Autodesk application bundle (`PackageContents.xml`) that Civil 3D loads from `%AppData%\Autodesk\ApplicationPlugins`. The SDK packages ship inside it as DLLs; nothing is installed system-wide.
