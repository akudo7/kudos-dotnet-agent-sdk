# 9. Troubleshooting

[Manual](README.md) · Previous: [Editions](08-editions.md)

| Problem | What to do |
|---|---|
| No **Coding Agent** panel on the **Tools** tab | Inventor blocked the add-in (it is not code-signed), or it is not set to load automatically. **Tools → Add-Ins** → **Kudos Agent** → clear **Block**, check **Loaded/Unloaded** and **Load Automatically** ([Installation](02-install.md)) |
| `Install.cmd` says "Another copy of Kudos Agent is installed" | An older copy of the add-in is in `%AppData%\Autodesk\Inventor 2027\Addins` — remove `Kudos.Inventor.Addin.addin` and the `Kudos.Inventor.Addin` folder there. See [INSTALL.md](../INSTALL.md) |
| The header says **No valid license** | Install the key: ⚙ → **About this extension** → **Install key…** ([License Key](03-license.md)) |
| The key is refused, or its last day has passed | Download the current `kudos-evaluation.license` from the latest release and install it again |
| "No model yet — add one in Settings → Models" | Add a model ([Models](04-models.md)) |
| "Claude, OpenAI, Azure OpenAI, Gemini and Bedrock needs a Pro license or above — this license is Basic …" | The model in use is a vendor's model and your key is Basic. In ⚙ → **Models**, press **Use** on a local model or a llama.cpp server ([Editions](08-editions.md)) |
| "… cannot see images — choose a model with image input" when attaching an image | The model in use is text-only. Set an **Image projector** for a local model, or start the llama.cpp server with one and turn on **Image input** ([Models](04-models.md)). PDFs work with any model |
| A local model's line in **Models** says "runs on the CPU — NVIDIA CUDA Toolkit 13 not found" | Install the CUDA Toolkit 13 ([how](../INSTALL.md#local-models-on-the-gpu-install-the-nvidia-cuda-toolkit-13)) and restart Inventor. If it is installed: `cublas64_13.dll` and `cublasLt64_13.dll` must be together in a folder the add-in looks in — `%CUDA_PATH%\bin\x64` and the others in [Where the Add-in Looks for cuBLAS](../INSTALL.md#where-the-add-in-looks-for-cublas). "no NVIDIA driver": install the driver first |
| The local model does not load (out of GPU memory) | Use a smaller model, a smaller **Context size**, or fewer **GPU layers** — or a llama.cpp server |
| GPU memory stays full after switching local models | The previous local model is freed when the next one loads — on the first question after **Use**. If the memory is still full, restart Inventor |
| A2A: "Could not start: Could not load file or assembly 'Microsoft.AspNetCore …'" | .NET was updated while Inventor was running — restart Inventor |
| A2A does not start next to Kudos Agent for Revit | Both use port 8765 by default — give one of them another **Port** ([Settings](07-settings.md)) |
| An answer stops with "Stopped" | You pressed Stop or Esc. Questions you queued are put back in the input |
| "Attempt 1 of 3 failed — undoing its changes…" | A script failed: the attempt is undone and the question asked again, with a rule from Fix the skill if one is found ([Fix the Skill](06-fix-the-skill.md)). Approve or reject the rule card when it comes |
| "✗ No answer: all 3 attempts stopped at a failed script …" | Every attempt failed; the document is as before the question. Click the ✗ to fix the skill, then **Ask again** — or ask in other words ([Fix the Skill](06-fix-the-skill.md#when-there-is-no-answer)) |
| "■ Stopped after attempt 2: the script failed the same way …" or "■ Stopped: the question took more than 5 minutes" | The question was stopped and the document is as before it. Ask a smaller question, or in other words |
| "■ The attempt's changes cannot be undone: …" | The newest step on Inventor's Undo list is not the agent's (you changed the document meanwhile), or another document is active. The question was not asked again — check the document and use Inventor's **Undo** if needed |
| "The model gave no output for … seconds" | Ask again; if it happens again, restart Inventor |
| "The local model stopped responding and did not stop when asked …" | The graphics card or its driver may have stopped. Save your work and restart Inventor |
| A change should be taken back | Press **Undo** in Inventor, or ask the agent "Undo that change." ([Asking](05-asking.md#undoing-a-change)) |
| A model change has no effect | A model change applies from the next **New chat** |
| Anything else | Report it on [GitHub Issues](https://github.com/akudo7/kudos-dotnet-agent-sdk/issues) — see [Reporting a problem](README.md#reporting-a-problem). The add-in's log is `%LocalAppData%\Kudos\InventorAgent\addin.log`; your settings are in the same folder |

> **Built with the SDK** — every conversation is recorded by the SDK (what the model asked, what ran, what you approved) in the session folder under `%LocalAppData%\Kudos\InventorAgent`. See [Sessions — Rollout recording](../../../SESSIONS.md#rollout-recording).
