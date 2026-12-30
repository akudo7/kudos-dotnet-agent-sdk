# Installing Kudos Agent for Autodesk® 3ds Max®

Kudos Agent is an AI agent that works inside **Autodesk 3ds Max 2027 on Windows**: it reads the open scene, writes a script (C#, MAXScript or Python), runs it after you approve it, and reports the result. Its bundled skills are made for AEC — architecture, engineering and construction. This page takes you from the download to the first answer.

Version 1.0.0 — for evaluation under the [license agreement](https://github.com/akudo7/kudos-dotnet-agent-sdk/blob/main/LICENSE) (an evaluation license for 14 days, issued for your PC). What data leaves your PC and what we receive: the [privacy policy](https://github.com/akudo7/kudos-dotnet-agent-sdk/blob/main/docs/showcase/common/PRIVACY.md).

After installing, the [user manual](https://github.com/akudo7/kudos-dotnet-agent-sdk/blob/main/docs/showcase/3dsmax/manual/README.md) explains every screen — it also opens from **⚙ Settings → About this extension → User manual**.

## 1. What You Need

| | |
|---|---|
| Windows | Windows 10 or 11, 64-bit |
| 3ds Max | Autodesk 3ds Max 2027. Other versions do not load the add-in. Tested with 3ds Max 2027.3 |
| A model | One of: **a local model** (a GGUF file — on NVIDIA graphics cards for good answers: two GPUs with 24 GB each for Qwen4 35B-A3B; a small model also runs on the CPU, slowly), **a llama.cpp server** on this or another computer, or an API key of a model vendor (Claude and others). To make a 3D model from a 2D drawing, we recommend Claude Opus 5.6 |
| NVIDIA CUDA Toolkit | For a local model on the GPU: **CUDA Toolkit 13** — see below. Not needed for a llama.cpp server, a vendor's model, or a local model on the CPU |
| TPM | The PC's security chip, for the evaluation license's registration code |

No administrator rights are needed: the add-in is installed for your Windows user only.

### Local Models on the GPU: Install the NVIDIA CUDA Toolkit 13

The add-in does not include NVIDIA's CUDA libraries. A local model runs on the GPU with the cuBLAS library of the NVIDIA CUDA Toolkit installed on this computer; without it, local models run on the CPU (much slower — the **Models** tab then says "runs on the CPU").

1. Install or update the **NVIDIA driver** from [NVIDIA's driver page](https://www.nvidia.com/drivers) (a driver that supports CUDA 13). Since CUDA 13.1 the toolkit's installer does not include the driver.
2. Download the **CUDA Toolkit 13** from [NVIDIA's download page](https://developer.nvidia.com/cuda-downloads): **Windows → x86_64 → your Windows version → exe (local)**.
3. Run it (it needs administrator rights) and accept NVIDIA's license. **Express** installs everything; with **Custom** the add-in needs only the **cuBLAS** library.
4. The installer puts `cublas64_13.dll` and `cublasLt64_13.dll` in the toolkit's `bin\x64` folder and sets the `CUDA_PATH` environment variable to the toolkit's folder (for example `C:\Program Files\NVIDIA GPU Computing Toolkit\CUDA\v13.1`). Restart 3ds Max if it was running — the add-in looks for the files when you open its pane for the first time.

To check: in **⚙ Settings → Models**, a local model's line no longer says "runs on the CPU"; the add-in's log (`addin.log`) has a line starting with `llama backend: cuda` that names the GPU and the folder the cuBLAS files came from.

#### Where the Add-in Looks for cuBLAS

The add-in needs **both** `cublas64_13.dll` and `cublasLt64_13.dll` (CUDA 13 — `cublas64_12.dll` and other versions are not used) in the same folder. When you open the pane for the first time in a 3ds Max session, it looks in these folders, in this order, and uses the first one that has both files:

| # | Folder | Notes |
|---|---|---|
| 1 | The add-in's own folder, where `llama.dll` is (under `%AppData%\Autodesk\ApplicationPlugins\KudosAgent3dsMax.bundle\Contents\2027\Agent`) | The zip does not put cuBLAS there. Files you copy there are deleted when you install the add-in again (an update) or uninstall it — use `CUDA_PATH` instead |
| 2 | `%CUDA_PATH%\bin\x64`, then `%CUDA_PATH%\bin` | `CUDA_PATH` names the folder that **contains** `bin` — not `bin` itself |
| 3 | The same for every `CUDA_PATH_V13_<n>` variable (`CUDA_PATH_V13_1`, `CUDA_PATH_V13_2` …), the highest `<n>` first | The toolkit's installer sets one for each CUDA 13 version — they are used when `CUDA_PATH` names another CUDA version (for example 12) |

The variables can be system or user environment variables (**Settings → System → About → Advanced system settings → Environment Variables**). The `PATH` variable is not searched — a cuBLAS that is only on the `PATH` is not used.

#### Without the Full Toolkit

NVIDIA also publishes the cuBLAS library alone. Download the newest `libcublas-windows-x86_64-13.<version>-archive.zip` from [NVIDIA's cuBLAS download folder](https://developer.download.nvidia.com/compute/cuda/redist/libcublas/windows-x86_64/) (its license is NVIDIA's [CUDA license](https://developer.download.nvidia.com/compute/cuda/redist/libcublas/LICENSE.txt)), extract it to a folder of your own (for example `C:\NVIDIA\libcublas-13`) — it holds `bin\x64\cublas64_13.dll` and `bin\x64\cublasLt64_13.dll` — and add a **user** environment variable `CUDA_PATH` = that folder (the one that contains `bin`; if `CUDA_PATH` already names another CUDA version, name the variable `CUDA_PATH_V13_0` instead). Then restart 3ds Max. The NVIDIA driver (step 1) is still needed.

## 2. Download

Coming soon: the 3ds Max add-in is not available for download yet. The add-in is one zip file, `KudosAgent-1.0.0-3dsMax2027.zip`.

## 3. Install

1. Close 3ds Max.
2. Right-click the zip file → **Extract All…** (do not run the files from inside the zip).
3. In the extracted folder, double-click **`Install.cmd`**. If Windows shows "Windows protected your PC", choose **More info → Run anyway** (the installer is not code-signed yet).
4. It copies `KudosAgent3dsMax.bundle` to `%AppData%\Autodesk\ApplicationPlugins\` and says **Done**. It installs for your Windows user only; no administrator rights are needed.

## 4. First Start

1. Start 3ds Max. At the start the add-in only adds its menu.
2. Choose **Kudos Agent** in the **Kudos Agent** menu of the main menu bar (before **Help**). The **Kudos Agent** pane opens, docked on the right side of 3ds Max's window, and the agent starts. You can dock the pane elsewhere or let it float; choosing the menu item again hides it.

![3ds Max: the Kudos Agent menu (1) and the pane (2)](manual/images/3dsmax-window.png)

The evaluation version shows an advertisement over the pane the first time you open it in each 3ds Max session (with the evaluation license, or before a license is installed). After 5 seconds a **Close** button appears; close the advertisement to use the pane. Its list of advertisements comes from the project's GitHub repository, at most once a day — a plain download; nothing about you or your license is sent.

## 5. Get the Evaluation License

1. In the pane, click the **⚙ Settings** button → **About this extension** tab. Under **Evaluation**, click **Request by e-mail**. A message with this PC's registration code opens in your mail program.
2. Send the message without changing it. The evaluation license comes back by e-mail, as an attached file; save it. If it does not arrive, look in your spam folder. Without a mail program on this PC, click **Copy code** and send the code to the address shown there, with the subject shown.
3. Click **Install key…** and choose the file. The header shows the edition (**Unlimited**, evaluation) and the license's last day.

![The header of the pane without a license](manual/images/license-none.png)

The evaluation license works only on this PC, for 14 days, in Kudos Agent for Revit, Inventor, AutoCAD, Civil 3D, Fusion, Navisworks and 3ds Max; a PC can be registered once. It is kept in the Windows Credential Manager of your Windows user — not in the add-in's folder. A PC without a usable TPM cannot make a registration code: the tab shows an address to write to instead. To buy a license, click **Buy a license…** on the same tab and install the file you receive with **Install key…** ([License](manual/03-license.md)).

## 6. Add a Model

The add-in comes with **Qwen3.5-0.8B** set up, a small model that runs on the CPU, but not its file: download `Qwen3.5-0.8B-Q4_K_M.gguf` (532 MB) from [unsloth/Qwen3.5-0.8B-GGUF](https://huggingface.co/unsloth/Qwen3.5-0.8B-GGUF/blob/main/Qwen3.5-0.8B-Q4_K_M.gguf) and put it in `%LOCALAPPDATA%\Kudos\models\`. It shows that the agent works, but often gets numbers wrong. It also comes with **Qwen4-35B-A3B** set up for the GPU (two NVIDIA GPUs with 24 GB each and the NVIDIA CUDA Toolkit 13): download both files of the `UD-IQ4_XS` folder of [unsloth/Qwen4-35B-A3B-GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF/tree/main/UD-IQ4_XS) (about 32 GB) into the same folder, then click **Use** on its line in **⚙ Settings → Models**. For another model, click **Add model** there, then choose one:

**A. A local model (runs on this computer, inside 3ds Max)**

1. Download a GGUF model file. A model split into several files is chosen by its first file (`…-00001-of-00002.gguf`); keep the others in the same folder.
2. Type: **Local model (GGUF, runs in 3ds Max)**. **Model file (.gguf)**: the full path of the file. **Image projector**: the full path of the model's `mmproj` file (optional — the model then looks at images you attach and at the viewport).
3. **Save**, then **Use** next to it in the list.

**B. A llama.cpp server**

1. Start `llama-server` with your model (for example `llama-server -m <model>.gguf --host 127.0.0.1 --port 8080 -c 65536 -ngl 999 --jinja` — `-c` at least 65536, or the model cannot call the add-in's tools).
2. Type: **llama.cpp server (OpenAI-compatible)**. Server URL: `http://127.0.0.1:8080/v1/` (or the server's address).
3. Click **Read from server**: it fills in the model and its context size.
4. **Save**, then **Use**.

![Add model: a llama.cpp server](manual/images/models-add-server.png)

**C. Claude or another vendor's model** — needs that vendor's API key on this computer; the Models tab shows how to register it (Pro and Unlimited).

![Add model: Claude](manual/images/models-add-vendor.png)

A model change applies from the next new chat (**New chat** in the pane).

## 7. Ask

Open a scene and type a question in the pane, for example:

> What is in this scene? Show a table of the objects by type, with how many there are of each.

When the agent wants to run code in 3ds Max or change the scene, it shows an approval card: read it and press **Approve** (or **Reject**). You approve work in several steps once, as a plan; its steps then run without a card each, except those named in the [manual](manual/05-asking.md#building-something-in-several-steps). A script that changes the scene runs as one step of 3ds Max's Undo and is taken back on an error. Save the scene before you ask for large changes.

![An approval card in 3ds Max](manual/images/approval-card.png)

**Undo:** every change of the agent is one step of 3ds Max's **Undo** (Ctrl+Z), named after the first comment of the script; **Redo** (Ctrl+Y) puts it back. You can also ask the agent: "Undo that change." It undoes only its own changes of the conversation, and refuses when your own work in 3ds Max is on top of its change.

More examples — buildings from a floor plan, materials of a model from Revit, pictures — are in [Asking](manual/05-asking.md).

## 8. Uninstall

If this PC lends its licenses to other PCs, first click **Stop sharing** in ⚙ → **About this extension**: otherwise the license server stays on this PC.

Close 3ds Max and run **`Uninstall.cmd`** from the extracted folder (or delete `%AppData%\Autodesk\ApplicationPlugins\KudosAgent3dsMax.bundle`).

Your settings, skills and history stay in `%LocalAppData%\Kudos\3dsMaxAgent`, the models in `%LocalAppData%\Kudos\models`, the evaluation license in the Windows Credential Manager (`kudos-dotnet-agent/license-evaluation`) and a commercial license in `%LocalAppData%\Kudos\LicenseServer`; delete them yourself if you no longer need them (Settings → About → **Remove key** removes the license in use).

## 9. Troubleshooting

| Problem | What to do |
|---|---|
| No **Kudos Agent** menu | The add-in loads in 3ds Max 2027 only. Check that `KudosAgent3dsMax.bundle` is in `%AppData%\Autodesk\ApplicationPlugins\` and restart 3ds Max |
| "The add-in failed to start: …" or "Kudos Agent failed to start: …" | The message says why. Restart 3ds Max; if it stays, `addin.log` in `%LocalAppData%\Kudos\3dsMaxAgent` has more |
| "Not installed — …" when installing the license | The tab says why: a license for another PC or another product, or one whose last day has passed. An evaluation is once per PC ([License](manual/03-license.md)) |
| **file missing** next to the model | Put the model's file in `%LOCALAPPDATA%\Kudos\models\` ([6. Add a Model](#6-add-a-model)) |
| A local model is slow and says "runs on the CPU" | Install the NVIDIA CUDA Toolkit 13 ([above](#local-models-on-the-gpu-install-the-nvidia-cuda-toolkit-13)) and restart 3ds Max |
| The model does not answer, or the tools are not called | For a llama.cpp server: check that its window is still open and that it was started with `-c 65536` or more; press **Read from server** in the model's editor |
| Anything else | The add-in's log is `%LocalAppData%\Kudos\3dsMaxAgent\addin.log` — see [Troubleshooting](manual/09-troubleshooting.md) in the manual |

## Third-Party Software

The add-in includes the components listed in `THIRD-PARTY-NOTICES.txt` in the add-in's folder. llama.cpp and the models are not part of the add-in: you download them yourself, under their own licenses.
