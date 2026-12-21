# Installing Kudos Agent for Autodesk® Fusion® (Evaluation)

Kudos Agent is an AI agent that works inside **Autodesk Fusion on Windows**: it reads the open design, writes Python against Fusion's API, runs it after you approve it, and reports the result. This page takes you from the download to the first answer.

Version 1.0.0 — for evaluation under the [license agreement](https://github.com/akudo7/kudos-dotnet-agent-sdk/blob/main/LICENSE) (an evaluation license for 14 days, issued for your PC). What data leaves your PC and what we receive: the [privacy policy](https://github.com/akudo7/kudos-dotnet-agent-sdk/blob/main/docs/showcase/common/PRIVACY.md).

After installing, the [user manual](https://github.com/akudo7/kudos-dotnet-agent-sdk/blob/main/docs/showcase/fusion/manual/README.md) explains every screen — it also opens from **⚙ Settings → About this extension → User manual**.

**Coming soon:** the Fusion add-in is not available for download yet. Sections 2 and 3 are filled in when it is.

## 1. What You Need

| | |
|---|---|
| Windows | Windows 10 or 11, 64-bit |
| Fusion | Autodesk Fusion on Windows. **Windows only for now** — a version for Fusion on the Mac is under consideration |
| A model | One of: **a llama.cpp server** (`llama-server`) on this or another computer — with NVIDIA graphics cards for good answers (48 GB of graphics memory in total for Qwen4 35B-A3B; a small model also runs on the CPU, slowly) — or an API key of a model vendor (Claude and others). The add-in does not run a model inside Fusion |
| TPM | The PC's security chip, for the evaluation license's registration code |

No administrator rights are needed for the add-in.

## 2. Download

Coming soon.

## 3. Install

Coming soon.

## 4. First Start

1. Start Fusion. The add-in starts with Fusion; it only adds its button, so Fusion starts as fast as before.
2. Open a design and click **Kudos Agent** in the **Add-Ins** panel of the **Utilities** tab (the **Design** workspace). The **Kudos Agent** palette opens, docked on the right edge of Fusion's window, and the add-in starts its agent process in the background (no window). Drag the palette's edge to make it wider — the add-in keeps the width.
3. On Fusion's Home screen the palette floats; when you open a design it is docked again. Fusion closes palettes when you move between Home and a design: the add-in opens the pane again by itself, and the conversation goes on.

The evaluation version shows an advertisement over the pane the first time you open it in each Fusion session (with the evaluation license, or before a license is installed). After 5 seconds a **Close** button appears; close the advertisement to use the pane. Its list of advertisements comes from the project's GitHub repository, at most once a day — a plain download; nothing about you or your license is sent.

## 5. Get the Evaluation License

1. In the pane, click the **⚙ Settings** button → **About this extension** tab. Under **Evaluation**, click **Request by e-mail**. A message with this PC's registration code opens in your mail program.
2. Send the message without changing it. The evaluation license comes back by e-mail, as an attached file; save it. If it does not arrive, look in your spam folder. Without a mail program on this PC, click **Copy code** and send the code to the address shown there, with the subject shown.
3. Click **Install key…** and choose the file. The header shows the edition (**Unlimited**, evaluation) and the license's last day.

The evaluation license works only on this PC, for 14 days, in Kudos Agent for Revit, Inventor, AutoCAD, Civil 3D and Fusion; a PC can be registered once. It is kept in the Windows Credential Manager of your Windows user — not in the add-in's folder. A PC without a usable TPM cannot make a registration code: the tab shows an address to write to instead. To buy a license, click **Buy a license…** on the same tab and install the file you receive with **Install key…** ([License](manual/03-license.md)).

## 6. Add a Model

The add-in comes without a model, and it does not run one inside Fusion: run the model in a **llama.cpp server** — on this PC or on another computer of your network — or use a model vendor's service.

**A. A llama.cpp server on Windows**

1. Open the llama.cpp releases page, [github.com/ggml-org/llama.cpp/releases](https://github.com/ggml-org/llama.cpp/releases), and download from the newest release:
   - with NVIDIA graphics cards: `llama-<build>-bin-win-cuda-<version>-x64.zip` **and** `cudart-llama-bin-win-cuda-<version>-x64.zip` (the CUDA runtime — the same `<version>`);
   - with other graphics cards: `llama-<build>-bin-win-vulkan-x64.zip`;
   - without a graphics card: `llama-<build>-bin-win-cpu-x64.zip` (slow).
2. Extract the zip file(s) into one folder, for example `C:\llama.cpp`. `llama-server.exe` is in it.
3. Download a model (GGUF files) into a folder, for example `C:\models`:
   - to see how the add-in works: the small **Qwen3.5-0.8B** — [Qwen3.5-0.8B-Q4_K_M.gguf](https://huggingface.co/unsloth/Qwen3.5-0.8B-GGUF/blob/main/Qwen3.5-0.8B-Q4_K_M.gguf) (532 MB), runs on the CPU. It is slow and often gets numbers wrong;
   - for good answers: **Qwen4 35B-A3B**, for NVIDIA graphics cards with 48 GB of memory or more — both files of the `UD-IQ4_XS` folder of [unsloth/Qwen4-35B-A3B-GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF/tree/main/UD-IQ4_XS) (about 32 GB). A model split into several files is chosen by its first file (`…-00001-of-00002.gguf`); keep the others in the same folder.
4. Start the server in a Command Prompt and leave its window open while you use the add-in, for example:

   ```
   cd /d C:\llama.cpp
   llama-server.exe -m C:\models\Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf --host 127.0.0.1 --port 8080 -c 65536 -ngl 999 --jinja
   ```

   For the small model on the CPU: `llama-server.exe -m C:\models\Qwen3.5-0.8B-Q4_K_M.gguf --host 127.0.0.1 --port 8080 -c 65536 --jinja`. `-c` is the context size: at least 65536 — below that the model cannot call the add-in's tools. To use the server from another computer, start it with `--host 0.0.0.0` and allow the port in Windows Firewall.
5. In the pane: **⚙ Settings → Models → Add model**. Type: **llama.cpp server (OpenAI-compatible)**. Server URL: `http://127.0.0.1:8080/v1/` (or the server's address).
6. Click **Read from server**: it fills in the model and its context size. **Save**, then **Use**.

**B. Claude or another vendor's model** — needs that vendor's API key on this computer; the Models tab shows how to register it (Pro and Unlimited).

A model change applies from the next new chat (**New chat** in the pane).

## 7. Ask

Open a design — for example Fusion's sample design BK2-12-ASSEMBLY (**Design Samples**) — and type a question in the pane, for example:

> How many occurrences are placed at the top level of this design? Show them by component in a table.

When the agent wants to change the design or run code in Fusion, it shows an approval card: read it and press **Approve** (or **Reject**). A script that changes the design runs as one Fusion command and is rolled back on an error.

**Undo:** every change of the agent is one step of Fusion's **Undo** (Ctrl+Z), named after the first comment of the script; **Redo** (Ctrl+Y) puts it back. You can also ask the agent: "Undo that change." It undoes only its own changes of the conversation, and refuses when your own work in Fusion is on top of its change.

## 8. Uninstall

If this PC lends its licenses to other PCs, first click **Stop sharing** in ⚙ → **About this extension**: otherwise the license server stays on this PC.

Coming soon: the steps to remove the add-in are filled in with the download.

Your settings, skills and history stay in `%LocalAppData%\Kudos\FusionAgent`, the evaluation license in the Windows Credential Manager (`kudos-dotnet-agent/license-evaluation`) and a commercial license in `%LocalAppData%\Kudos\LicenseServer`; delete them yourself if you no longer need them (Settings → About → **Remove key** removes the license in use).

## 9. Troubleshooting

| Problem | What to do |
|---|---|
| No **Kudos Agent** button in the **Add-Ins** panel | The button is in the **Design** workspace, on the **Utilities** tab. If it is not there, open **Utilities → Add-Ins → Scripts and Add-Ins**, select **KudosAgent** on the **Add-Ins** tab and click **Run** (check **Run on Startup** so it starts with Fusion) |
| The pane floats over Fusion's Home screen | Fusion has no window edge to dock to on Home. Open a design: the add-in opens the pane again, docked on the right edge |
| The pane stays empty, or says it lost the connection | Close the pane and click **Kudos Agent** again. If it stays, restart Fusion; `addin.log` and `host.log` in `%LocalAppData%\Kudos\FusionAgent` say why |
| "Not installed — …" when installing the license | The tab says why: a license for another PC or another product, or one whose last day has passed. An evaluation is once per PC ([License](manual/03-license.md)) |
| "No model yet — add one in Settings → Models" | Add a model ([6. Add a Model](#6-add-a-model)) |
| The model does not answer, or the tools are not called | Check that the llama.cpp server's window is still open and that it was started with `-c 65536` or more; press **Read from server** in the model's editor |
| Dropping a file on the pane does nothing | Fusion does not pass dropped files to the pane: use the 📎 button |
| Anything else | The add-in's logs are `%LocalAppData%\Kudos\FusionAgent\addin.log` and `host.log` — see [Troubleshooting](manual/09-troubleshooting.md) in the manual |

## Third-Party Software

The add-in includes the components listed in `THIRD-PARTY-NOTICES.txt` in the add-in's folder. llama.cpp and the models are not part of the add-in: you download them yourself, under their own licenses.
