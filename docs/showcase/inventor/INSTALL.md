# Installing Kudos Agent for Autodesk Inventor (Evaluation)

Kudos Agent is an AI agent that runs inside **Autodesk Inventor 2027**: it reads the open part, assembly or drawing, writes Inventor API C# code, runs it after you approve it, and answers with a table. This page takes you from the download to the first answer.

Version 1.0.0 — for evaluation under the [license agreement](https://github.com/akudo7/kudos-dotnet-agent-sdk/blob/main/LICENSE) (30 days from your first use).

## 1. What You Need

| | |
|---|---|
| Windows | Windows 10 or 11, 64-bit |
| Inventor | Autodesk Inventor **2027** |
| A model | One of: **an NVIDIA GPU** for a local model (24 GB of GPU memory for the 27B model; a small model also runs on the CPU), **a llama.cpp server** (`llama-server`) on this or another computer, or an API key of a model vendor (Claude and others) |
| NVIDIA driver | For a local model on the GPU: a driver that supports CUDA 13 |

No administrator rights are needed: the add-in is installed for your Windows user only.

## 2. Download

From the [release page of Kudos Agent for Inventor 1.0.0](https://github.com/akudo7/kudos-dotnet-agent-sdk/releases/tag/inventor-agent-v1.0.0) (the Releases page also lists the Revit versions), download:

- `KudosAgent-1.0.0-Inventor2027.zip` — the add-in
- `kudos-evaluation.license` — the evaluation License Key (its last day is written in the release notes; a new key is posted before it ends). The same key works for Kudos Agent for Revit.

## 3. Install

1. Close Inventor.
2. Right-click the zip file → **Extract All…** (do not run the files from inside the zip).
3. In the extracted folder, double-click **`Install.cmd`**. If Windows shows "Windows protected your PC", choose **More info → Run anyway** (the installer is not code-signed yet).
4. It copies `KudosAgentInventor.bundle` to `%AppData%\Autodesk\ApplicationPlugins\` and says **Done**.

## 4. First Start — Unblock the Add-In

The add-in is not code-signed, so Inventor blocks it the first time **without a message** (no ribbon button appears). Unblock it once:

1. Start Inventor 2027.
2. On the **Tools** tab, click **Add-Ins** (the Add-In Manager) and select **Kudos Agent** in the list.
3. Under **Load Behavior**, clear **Block**, and check **Loaded/Unloaded** (the add-in loads at once) and **Load Automatically** (it loads at every start — without it, the add-in is not loaded the next time). Click **OK**.

Inventor keeps these settings — also after an update of the add-in — in a small file of its own, `%AppData%\Autodesk\Inventor 2027\Addins\Kudos.Inventor.Addin.addin`; leave it there.

Open a part, assembly or drawing. On the **Tools** tab, the **Coding Agent** panel has a **kudos** button: it opens the **Kudos Agent** pane, docked on the right.

The evaluation version shows an advertisement over the pane the first time you open it in each Inventor session (with the evaluation License Key, or before a key is installed). After 5 seconds a **Close** button appears; close the advertisement to use the pane. Its list of advertisements comes from the project's GitHub repository, at most once a day — a plain download; nothing about you or your key is sent.

## 5. Install the License Key

1. In the pane, click the **⚙ Settings** button → **About** tab.
2. Click **Install key…** and choose `kudos-evaluation.license`.
3. The header shows the edition (**Pro**, evaluation) and the last day of the key.

The key is kept in the Windows Credential Manager of your Windows user — not in the add-in's folder. Kudos Agent for Revit reads the same key.

## 6. Add a Model

The add-in starts without a model ("No model yet — add one in Settings → Models"). In **⚙ Settings → Models**, click **Add model**, then choose one:

**A. A local model (runs inside Inventor)**

1. Download a GGUF model file, for example Qwen3.8 27B (Q4_K_XL — about 17 GB, needs a 24 GB GPU) or a small one such as Qwen3.5 0.8B (Q4_K_M — runs on the CPU).
2. Type: **Local model (GGUF, runs in Inventor)**. **Model file (.gguf)**: the full path of the file.
3. **Save**, then **Use** next to it in the list.

A larger **Context size** needs more GPU memory.

**B. A llama.cpp server**

1. Start `llama-server` with your model (for example `llama-server -m <model>.gguf --host 127.0.0.1 --port 8080 -c 65536 -ngl 999 --jinja`).
2. Type: **llama.cpp server (OpenAI-compatible)**. Server URL: `http://127.0.0.1:8080/v1/` (or the server's address).
3. Click **Read from server**: it fills in the model and its context size.
4. **Save**, then **Use**.

**C. Claude or another vendor's model** — needs that vendor's API key on this computer; the Models tab shows how to register it.

A model change applies from the next new chat (**New chat** in the pane).

## 7. Ask

Open an assembly and type a question in the pane, for example:

> How many components of each part number does the open assembly have? Show a table.

When the agent wants to change the document or run code in Inventor, it shows an approval card: read it and press **Approve** (or **Reject**). A script that changes the document runs in one transaction and is rolled back on an error.

**Undo:** Inventor's **Undo** undoes one change of the agent (one approved script or one parameter change); **Redo** brings it back. You can also ask the agent: "Undo that change."

The [user manual](https://github.com/akudo7/kudos-dotnet-agent-sdk/blob/main/docs/showcase/inventor/manual/README.md) covers the rest: the pane, approvals, settings, skills, A2A and more.

## 8. Uninstall

Close Inventor and run **`Uninstall.cmd`** from the extracted folder (or delete `%AppData%\Autodesk\ApplicationPlugins\KudosAgentInventor.bundle`).

Your settings, skills and history stay in `%LocalAppData%\Kudos\InventorAgent`, and the License Key in the Windows Credential Manager (`kudos-dotnet-agent/license` — shared with Kudos Agent for Revit); delete them yourself if you no longer need them (Settings → About → **Remove key** removes the key).

## 9. Troubleshooting

| Problem | What to do |
|---|---|
| `Install.cmd` says "Inventor is running" | Close every Inventor window and run it again |
| `Install.cmd` says "Another copy of Kudos Agent is installed" | An older copy of the add-in itself is in `%AppData%\Autodesk\Inventor 2027\Addins` (a `Kudos.Inventor.Addin.addin` that names the DLL, with a `Kudos.Inventor.Addin` folder) — remove both there |
| No **Coding Agent** panel on the Tools tab | The add-in is still blocked, or not set to load automatically: in the Add-In Manager (section 4) clear **Block** and check **Loaded/Unloaded** and **Load Automatically** |
| "Not installed — …" when installing the key | The key has ended: download the current `kudos-evaluation.license` from the latest release |
| The local model does not load (out of GPU memory) | Use a smaller model, a smaller context, or fewer GPU layers in the model's settings — or a llama.cpp server |
| GPU memory stays full after switching local models | A model that was in use stays loaded until Inventor closes — restart Inventor after switching to another local model |
| A2A: "Could not start: Could not load file or assembly 'Microsoft.AspNetCore …'" | .NET was updated while Inventor was running — restart Inventor |
| Anything else | The add-in's log is `%LocalAppData%\Kudos\InventorAgent\addin.log` |

## Third-Party Software

The add-in includes NVIDIA cuBLAS (`cublas64_13.dll`, `cublasLt64_13.dll` — redistributed under the NVIDIA CUDA Toolkit license, included next to the files) and the components listed in `THIRD-PARTY-NOTICES.txt` in the add-in's folder.
