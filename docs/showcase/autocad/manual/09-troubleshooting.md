# 9. Troubleshooting

[Manual](README.md) · Previous: [Editions](08-editions.md)

| Problem | What to do |
|---|---|
| No **Add-ins** tab on the ribbon | Right-click an empty part of the ribbon → **Show Tabs** → **Add-ins** — or type `KUDOSAGENT` |
| No **Coding Agent** panel on the **Add-ins** tab | Type `KUDOSAGENT`. If AutoCAD says the command is unknown, the add-in was not loaded: check that `%AppData%\Autodesk\ApplicationPlugins\KudosAgentAutoCAD.bundle` exists and restart AutoCAD ([INSTALL.md](../INSTALL.md)) |
| AutoCAD asks whether to load `Kudos.AutoCAD.Addin.dll` | Choose **Always Load** — the add-in is not code-signed yet |
| `Install.cmd` says "AutoCAD is running" | Close every AutoCAD window and run it again |
| The header says **No valid license** | Install the key: ⚙ → **About this extension** → **Install key…** ([License Key](03-license.md)) |
| The key is refused, or its last day has passed | Download the current `kudos-evaluation.license` from the latest release and install it again |
| "No model yet — add one in Settings → Models" | Add a model ([Models](04-models.md)) |
| A tool result says "Names and types only: the AutoCAD .NET API reference is not installed" | Get it: ⚙ → **About this extension** → **API documentation** → **Get…** ([Settings](07-settings.md#api-documentation)) |
| **Get…** says "Not installed — …" | The computer could not reach nuget.org (a proxy or firewall), or a package was not the expected one. Try again later — the agent still works without the descriptions |
| "Claude, OpenAI, Azure OpenAI, Gemini and Bedrock needs a Pro license or above — this license is Basic …" | The model in use is a vendor's model and your key is Basic. In ⚙ → **Models**, press **Use** on a local model or a llama.cpp server ([Editions](08-editions.md)) |
| "… cannot see images — choose a model with image input" when attaching an image | The model in use is text-only. Set an **Image projector** for a local model, or start the llama.cpp server with one and turn on **Image input** ([Models](04-models.md)). PDFs work with any model |
| A local model's line in **Models** says "runs on the CPU — NVIDIA CUDA Toolkit 13 not found" | Install the CUDA Toolkit 13 ([how](../INSTALL.md#local-models-on-the-gpu-install-the-nvidia-cuda-toolkit-13)) and restart AutoCAD. If it is installed: `cublas64_13.dll` and `cublasLt64_13.dll` must be together in a folder the add-in looks in — `%CUDA_PATH%\bin\x64` and the others in [Where the Add-in Looks for cuBLAS](../INSTALL.md#where-the-add-in-looks-for-cublas). "no NVIDIA driver": install the driver first |
| The local model does not load (out of GPU memory) | Use a smaller model, a smaller **Context size**, or fewer **GPU layers** — or a llama.cpp server |
| GPU memory stays full after switching local models | The previous local model is freed when the next one loads — on the first question after **Use**. If the memory is still full, restart AutoCAD |
| A2A: "Could not start: Could not load file or assembly 'Microsoft.AspNetCore …'" | .NET was updated while AutoCAD was running — restart AutoCAD |
| A2A does not start next to Kudos Agent for Revit or Inventor | They use port 8765 by default — give each another **Port** ([Settings](07-settings.md)) |
| An answer stops with "Stopped" | You pressed Stop or Esc. Questions you queued are put back in the input |
| "Attempt 1 of 3 failed — undoing its changes…" | A script failed: the attempt is undone and the question asked again, with a rule from Fix the skill if one is found ([Fix the Skill](06-fix-the-skill.md)). Approve or reject the rule card when it comes |
| "✗ No answer: all 3 attempts stopped at a failed script …" | Every attempt failed; the drawing is as before the question. Click the ✗ to fix the skill, then **Ask again** — or ask in other words ([Fix the Skill](06-fix-the-skill.md#when-there-is-no-answer)) |
| "■ Stopped after attempt 2: the script failed the same way …" or "■ Stopped: the question took more than 5 minutes" | The question was stopped and the drawing is as before it. Ask a smaller question, or in other words |
| "■ The attempt's changes cannot be undone: …" | The newest step on AutoCAD's Undo list is not the agent's (you changed the drawing meanwhile), or another drawing is active. The question was not asked again — check the drawing and use AutoCAD's **Undo** if needed |
| "The model gave no output for … seconds" | Ask again; if it happens again, restart AutoCAD |
| "The local model stopped responding and did not stop when asked …" | The graphics card or its driver may have stopped. Save your work and restart AutoCAD |
| A change should be taken back | Press **Undo** in AutoCAD (`U`), or ask the agent "Undo that change." ([Asking](05-asking.md#undoing-a-change)) |
| A model change has no effect | A model change applies from the next **New chat** |
| Anything else | Report it on [GitHub Issues](https://github.com/akudo7/kudos-dotnet-agent-sdk/issues) — see [Reporting a problem](README.md#reporting-a-problem). The add-in's log is `%LocalAppData%\Kudos\AutoCADAgent\addin.log`; your settings are in the same folder |

> **Built with the SDK** — every conversation is recorded by the SDK (what the model asked, what ran, what you approved) in the session folder under `%LocalAppData%\Kudos\AutoCADAgent`. See [Sessions — Rollout recording](../../../SESSIONS.md#rollout-recording).
