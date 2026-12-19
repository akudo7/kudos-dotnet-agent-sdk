# Installing Kudos Agent for Autodesk® Civil 3D® (Evaluation)

Kudos Agent is an AI agent that runs inside **Autodesk Civil 3D 2027**: it reads the open drawing, writes Civil 3D and AutoCAD .NET API C# code, runs it after you approve it, and reports the result. This page takes you from the download to the first answer.

Version 1.0.0 — for evaluation under the [license agreement](https://github.com/akudo7/kudos-dotnet-agent-sdk/blob/main/LICENSE) (an evaluation license for 14 days, issued for your PC). What data leaves your PC and what we receive: the [privacy policy](https://github.com/akudo7/kudos-dotnet-agent-sdk/blob/main/docs/showcase/common/PRIVACY.md).

After installing, the [user manual](https://github.com/akudo7/kudos-dotnet-agent-sdk/blob/main/docs/showcase/civil3d/manual/README.md) explains every screen — it also opens from **⚙ Settings → About this extension → User manual**. **F1** on the ribbon button (point at the button, wait for its tooltip, press F1) opens this page in Civil 3D's Help window; the manual is the link above.

## 1. What You Need

| | |
|---|---|
| Windows | Windows 11, 64-bit |
| Civil 3D | Autodesk Civil 3D **2027** (Windows only). For plain AutoCAD 2027, use Kudos Agent for AutoCAD — this add-in does not load in AutoCAD, and the AutoCAD add-in does not load in Civil 3D |
| A model | One of: **an NVIDIA GPU** for a local model (two 24 GB GPUs for Qwen4 35B-A3B; a small model also runs on the CPU), **a llama.cpp server** (`llama-server`) on this or another computer, or an API key of a model vendor (Claude and others) |
| NVIDIA driver | For a local model on the GPU: a driver that supports CUDA 13 |
| NVIDIA CUDA Toolkit | For a local model on the GPU: **CUDA Toolkit 13** — see below. Not needed for a llama.cpp server, a vendor's model, or a local model on the CPU |

No administrator rights are needed: the add-in is installed for your Windows user only.

### Local Models on the GPU: Install the NVIDIA CUDA Toolkit 13

The add-in does not include NVIDIA's CUDA libraries. A local model runs on the GPU with the cuBLAS library of the NVIDIA CUDA Toolkit installed on this computer; without it, local models run on the CPU (much slower — the **Models** tab then says "runs on the CPU").

1. Install or update the **NVIDIA driver** from [NVIDIA's driver page](https://www.nvidia.com/drivers) (a driver that supports CUDA 13). Since CUDA 13.1 the toolkit's installer does not include the driver.
2. Download the **CUDA Toolkit 13** from [NVIDIA's download page](https://developer.nvidia.com/cuda-downloads): **Windows → x86_64 → your Windows version → exe (local)**.
3. Run it (it needs administrator rights) and accept NVIDIA's license. **Express** installs everything; with **Custom** the add-in needs only the **cuBLAS** library.
4. The installer puts `cublas64_13.dll` and `cublasLt64_13.dll` in the toolkit's `bin\x64` folder and sets the `CUDA_PATH` environment variable to the toolkit's folder (for example `C:\Program Files\NVIDIA GPU Computing Toolkit\CUDA\v13.1`). Restart Civil 3D if it was running — the add-in looks for the files when Civil 3D starts.

To check: in **⚙ Settings → Models**, a local model's line no longer says "runs on the CPU"; the add-in's log (`addin.log`) has a line starting with `llama backend: cuda` that names the GPU and the folder the cuBLAS files came from.

#### Where the Add-in Looks for cuBLAS

The add-in needs **both** `cublas64_13.dll` and `cublasLt64_13.dll` (CUDA 13 — `cublas64_12.dll` and other versions are not used) in the same folder. When Civil 3D starts, it looks in these folders, in this order, and uses the first one that has both files:

| # | Folder | Notes |
|---|---|---|
| 1 | The add-in's own folder, where `llama.dll` is (`%AppData%\Autodesk\ApplicationPlugins\KudosAgentCivil3D.bundle\Contents`) | The zip does not put cuBLAS there. Files you copy there are deleted when you install the add-in again (an update) or uninstall it — use `CUDA_PATH` instead |
| 2 | `%CUDA_PATH%\bin\x64`, then `%CUDA_PATH%\bin` | `CUDA_PATH` names the folder that **contains** `bin` — not `bin` itself |
| 3 | The same for every `CUDA_PATH_V13_<n>` variable (`CUDA_PATH_V13_1`, `CUDA_PATH_V13_2` …), the highest `<n>` first | The toolkit's installer sets one for each CUDA 13 version — they are used when `CUDA_PATH` names another CUDA version (for example 12) |

The variables can be system or user environment variables (**Settings → System → About → Advanced system settings → Environment Variables**). The `PATH` variable is not searched — a cuBLAS that is only on the `PATH` is not used.

#### Without the Full Toolkit

NVIDIA also publishes the cuBLAS library alone. Download the newest `libcublas-windows-x86_64-13.<version>-archive.zip` from [NVIDIA's cuBLAS download folder](https://developer.download.nvidia.com/compute/cuda/redist/libcublas/windows-x86_64/) (its license is NVIDIA's [CUDA license](https://developer.download.nvidia.com/compute/cuda/redist/libcublas/LICENSE.txt)), extract it to a folder of your own (for example `C:\NVIDIA\libcublas-13`) — it holds `bin\x64\cublas64_13.dll` and `bin\x64\cublasLt64_13.dll` — and add a **user** environment variable `CUDA_PATH` = that folder (the one that contains `bin`; if `CUDA_PATH` already names another CUDA version, name the variable `CUDA_PATH_V13_0` instead). Then restart Civil 3D. The NVIDIA driver (step 1) is still needed.

## 2. Download

**Coming soon:** the Civil 3D add-in is not available for download yet. Its download and the evaluation license open when its release is published. Then, from the release page of Kudos Agent for Civil 3D 1.0.0 (the Releases page also lists the Revit, Inventor and AutoCAD versions), download:

- `KudosAgent-1.0.0-Civil3D2027.zip` — the add-in

## 3. Install

1. Close Civil 3D (and AutoCAD, if it is running).
2. Right-click the zip file → **Extract All…** (do not run the files from inside the zip).
3. In the extracted folder, double-click **`Install.cmd`**. If Windows shows "Windows protected your PC", choose **More info → Run anyway** (the installer is not code-signed yet).
4. It copies `KudosAgentCivil3D.bundle` to `%AppData%\Autodesk\ApplicationPlugins\` and says **Done**.

The bundle is marked for Civil 3D only: plain AutoCAD on the same PC does not load it, and Kudos Agent for AutoCAD, if it is also installed, does not load in Civil 3D.

## 4. First Start

1. Start Civil 3D 2027 — with either shortcut, **Civil 3D 2027 Imperial** or **Civil 3D 2027 Metric**; the add-in is the same in both. It reads the bundle from `%AppData%\Autodesk\ApplicationPlugins`: the **Add-ins** tab gets the **Coding Agent** panel with a **kudos** button. The add-in itself is not loaded at start-up — Civil 3D loads it the first time you click **kudos** (or type **`KUDOSAGENT`**), so Civil 3D starts as fast as without it.
2. Open a drawing and click **kudos** (or type the command **`KUDOSAGENT`**): it opens the **Kudos Agent** palette, docked on the right. If the palette is open when you close Civil 3D, Civil 3D opens it again — and loads the add-in — at the next start.

The evaluation version shows an advertisement over the pane the first time you open it in each Civil 3D session (with the evaluation license, or before a license is installed). After 5 seconds a **Close** button appears; close the advertisement to use the pane. Its list of advertisements comes from the project's GitHub repository, at most once a day — a plain download; nothing about you or your license is sent.

## 5. Get the Evaluation License

1. In the pane, click the **⚙ Settings** button → **About** tab. Under **Evaluation**, click **Request by e-mail**. A message with this PC's registration code opens in your mail program.
2. Send the message without changing it. The evaluation license comes back by e-mail, as an attached file; save it. If it does not arrive, look in your spam folder. Without a mail program on this PC, click **Copy code** and send the code to the address shown there, with the subject shown.
3. Click **Install key…** and choose the file. The header shows the edition (**Unlimited**, evaluation) and the license's last day.

The evaluation license works only on this PC, for 14 days, in Kudos Agent for Revit, Inventor, AutoCAD and Civil 3D; a PC can be registered once. It is kept in the Windows Credential Manager of your Windows user — not in the add-in's folder. A PC without a usable TPM cannot make a registration code: the tab shows an address to write to instead. To buy a license, click **Buy a license…** on the same tab and install the file you receive with **Install key…** ([License](manual/03-license.md#buy-a-license)). Kudos Agent for Revit, Inventor and AutoCAD read the same key.


### Licenses for Several PCs

One PC can lend the licenses bought for it to other PCs: click **Share with other PCs…** in its ⚙ → **About this extension**, then enter that PC's name on the other PCs under **License server**. On a server without Revit, Inventor, AutoCAD and Civil 3D, an administrator runs `Install-LicenseServer.ps1` from `KudosAgentCivil3D.bundle\Contents\LicenseServer` in the extracted zip instead. The steps: [User manual › License › Licenses for several PCs](manual/03-license.md#licenses-for-several-pcs).

## 6. Add a Model

The add-in comes with **Qwen3.5-0.8B** set up, a small model that runs on the CPU, but not its file: download `Qwen3.5-0.8B-Q4_K_M.gguf` (532 MB) from [unsloth/Qwen3.5-0.8B-GGUF](https://huggingface.co/unsloth/Qwen3.5-0.8B-GGUF/blob/main/Qwen3.5-0.8B-Q4_K_M.gguf) and put it in `%LOCALAPPDATA%\Kudos\models\`. It shows that the agent works, but often gets numbers wrong. It also comes with **Qwen4-35B-A3B** set up for the GPU (two NVIDIA GPUs with 24 GB each and the NVIDIA CUDA Toolkit 13): download both files of the `UD-IQ4_XS` folder of [unsloth/Qwen4-35B-A3B-GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF/tree/main/UD-IQ4_XS) (about 32 GB) into the same folder, then click **Use** on its line in **⚙ Settings → Models**. For another model, click **Add model** there, then choose one:

**A. A local model (runs inside Civil 3D)**

1. Download a GGUF model file, for example Qwen4 35B-A3B (IQ4_XS — two files, about 30 GB, needs two 24 GB GPUs), with its image projector (the model's `mmproj` file) or a small one such as Qwen3.5 0.8B (Q4_K_M — runs on the CPU). A model split into several files is chosen by its first file (`…-00001-of-00002.gguf`); keep the others in the same folder.
2. Type: **Local model (GGUF, runs in Civil 3D)**. **Model file (.gguf)**: the full path of the file. **Image projector**: the full path of the `mmproj` file (optional — the model then looks at images you attach and at the view).
3. **Save**, then **Use** next to it in the list.

A new model starts at a 1,048,576-token **Context size** with **KV cache type** q4_0 (under **Advanced**): Qwen4 35B-A3B with its image projector then uses about 44 GB of two 24 GB GPUs. A larger context needs more GPU memory; with the f16 cache a 1,048,576-token context does not fit. For a smaller model, or one on the CPU, set a smaller **Context size** — at most the model's own — before you save it.

**B. A llama.cpp server**

1. Start `llama-server` with your model (for example `llama-server -m <model>.gguf --mmproj <mmproj>.gguf --host 127.0.0.1 --port 8080 -np 1 -c 1048576 -ctk q4_0 -ctv q4_0 -fa on -ngl 999 --jinja`).
2. Type: **llama.cpp server (OpenAI-compatible)**. Server URL: `http://127.0.0.1:8080/v1/` (or the server's address).
3. Click **Read from server**: it fills in the model and its context size.
4. **Save**, then **Use**.

**C. Claude or another vendor's model** — needs that vendor's API key on this computer; the Models tab shows how to register it.

A model change applies from the next new chat (**New chat** in the pane).

**Recommended: the AutoCAD and Civil 3D .NET API reference.** When the agent writes code, it looks up the .NET API. Civil 3D's installation has no API descriptions, and the add-in does not include Autodesk's: in **⚙ Settings → About → API documentation**, click **Get…**, read Autodesk's license (**Its license**) and click **OK**. The add-in downloads Autodesk's packages `AutoCAD.NET`, `AutoCAD.NET.Core` and `AutoCAD.NET.Model` 26.0.0 and `Civil3D.NET` 13.9.628 (the Civil 3D API: `AeccDbMgd`, `AeccDataShortcutMgd`, `AeccPressurePipesMgd`, `AeccDrainageDesignMgd`) from nuget.org, checks them, and keeps only their documentation in `%LocalAppData%\Kudos\Civil3DAgent\apidocs`. Without it, the agent sees the API's names and types only.

## 7. Ask

Open a drawing — for example Civil 3D's tutorial drawing `Intro-1.dwg` — and type a question in the pane, for example:

> List the alignments in this drawing with their length and station range. Show a table.

When the agent wants to change the drawing or run code in Civil 3D, it shows an approval card: read it and press **Approve** (or **Reject**). A script that changes the drawing runs in one transaction and is rolled back on an error.

**Undo:** Civil 3D's **Undo** (`U`) undoes one change of the agent (one approved script or one inserted block); **Redo** brings it back. You can also ask the agent: "Undo that change."
## 8. Uninstall

If this PC lends its licenses to other PCs, first click **Stop sharing** in ⚙ → **About this extension**: otherwise the license server stays on this PC.

Close Civil 3D and run **`Uninstall.cmd`** from the extracted folder (or delete `%AppData%\Autodesk\ApplicationPlugins\KudosAgentCivil3D.bundle`).

Your settings, skills, history and the API documentation (if you got it) stay in `%LocalAppData%\Kudos\Civil3DAgent`, the evaluation license in the Windows Credential Manager (`kudos-dotnet-agent/license-evaluation`) and a commercial license in `%LocalAppData%\Kudos\LicenseServer`; delete them yourself if you no longer need them (Settings → About → **Remove key** removes the license in use).

## 9. Troubleshooting

| Problem | What to do |
|---|---|
| `Install.cmd` says "AutoCAD or Civil 3D is running" | Close every Civil 3D and AutoCAD window and run it again |
| No **Add-ins** tab on the ribbon | Right-click an empty part of the ribbon → **Show Tabs** → **Add-ins** — or type `KUDOSAGENT` |
| No **Coding Agent** panel on the Add-ins tab | Type `KUDOSAGENT`. If Civil 3D says the command is unknown, the add-in was not loaded: check that `%AppData%\Autodesk\ApplicationPlugins\KudosAgentCivil3D.bundle` exists and restart Civil 3D |
| Civil 3D asks whether to load `Kudos.Civil3D.Addin.dll` (a security message — the first time you click **kudos**) | Choose to load it (**Always Load**) — the add-in is not code-signed yet |
| `KUDOSAGENT` is unknown in plain AutoCAD | This add-in loads only in Civil 3D. For AutoCAD, install Kudos Agent for AutoCAD |
| "Not installed — …" when installing the license | The tab says why: a license for another PC or another product, or one whose last day has passed. An evaluation is once per PC — after it, buy a license ([License](manual/03-license.md)) |
| The Models tab says "runs on the CPU — NVIDIA CUDA Toolkit 13 not found" | Install the CUDA Toolkit 13 ([Local Models on the GPU](#local-models-on-the-gpu-install-the-nvidia-cuda-toolkit-13)) and restart Civil 3D. If it is installed, check that `cublas64_13.dll` and `cublasLt64_13.dll` are together in one of the folders of [Where the Add-in Looks for cuBLAS](#where-the-add-in-looks-for-cublas) — for example that `CUDA_PATH` names the folder that contains `bin`. "no NVIDIA driver": install the driver first |
| The local model does not load (out of GPU memory) | Use a smaller model, a smaller context, or fewer GPU layers in the model's settings — or a llama.cpp server |
| GPU memory stays full after switching local models | The previous local model is freed when the next one loads — on the first question after **Use**. If the memory is still full, restart Civil 3D |
| **Get…** says "Not installed — …" | The computer could not reach nuget.org (a proxy or firewall), or a package was not the expected one — try again later; the agent still works without the descriptions |
| Anything else | The add-in's log is `%LocalAppData%\Kudos\Civil3DAgent\addin.log` |

## Third-Party Software

The add-in includes the components listed in `THIRD-PARTY-NOTICES.txt` in the add-in's folder. It does not include NVIDIA's CUDA libraries (you install the CUDA Toolkit yourself — [Local Models on the GPU](#local-models-on-the-gpu-install-the-nvidia-cuda-toolkit-13)).
