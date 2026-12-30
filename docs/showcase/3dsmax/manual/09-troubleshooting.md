# 9. Troubleshooting

[Manual](README.md) · Previous: [Editions](08-editions.md) · Next: [Test Results](10-test-results.md)

| Problem | What to do |
|---|---|
| No **Kudos Agent** menu in 3ds Max | The add-in loads in 3ds Max 2027 only. Check that `KudosAgent3dsMax.bundle` is in `%AppData%\Autodesk\ApplicationPlugins\` and restart 3ds Max |
| The pane is closed or hidden | Choose **Kudos Agent** in the **Kudos Agent** menu: the pane opens again, and the conversation goes on |
| "The add-in failed to start: …" or "Kudos Agent failed to start: …" | The message says why. Restart 3ds Max; if it stays, `addin.log` in `%LocalAppData%\Kudos\3dsMaxAgent` has more |
| "Waiting: a dialog of 3ds Max is open" (or 3ds Max is in the middle of an operation, or is rendering) | Close the dialog, or finish the operation; the agent then goes on by itself |
| The header says **No valid license** | Install a license: ⚙ → **About this extension** → **Install key…** ([License](03-license.md)) |
| "The evaluation license does not name this PC." | The license was issued for another PC's registration code. Install it on that PC, or register this PC's code ([License](03-license.md#evaluate-for-14-days)) |
| "This License Key is not for 3ds Max." | The license is for other Kudos Agent products only — for example an evaluation license issued before 3ds Max was one of its products. Request the evaluation license again ([License](03-license.md#evaluate-for-14-days)) |
| The evaluation license's last day has passed | An evaluation is once per PC; commercial licenses for 3ds Max are coming soon — write to us ([Contact](README.md#contact)) |
| "This PC has no usable TPM, so it cannot be registered for an evaluation." | The PC has no TPM the add-in can use, so no registration code can be made. Write to the address shown |
| "Your License Key allows a limited number of conversations at the same time and they are all in use …" | Another conversation on this PC already uses the license and the key allows no more (the evaluation key allows one). Close it, then ask again — **New chat** does not free one |
| **No model** under the input | No model is set up yet: add one in ⚙ → **Models** ([Models](04-models.md)) |
| **file missing** next to the model under the input | The model's file is not where the model's settings say — put it there, correct **Model file (.gguf)**, or use another model ([Models](04-models.md)) |
| A local model is slow, and its line says "runs on the CPU" | The NVIDIA CUDA Toolkit 13 is not installed, or no NVIDIA GPU was found ([installing it](../../navisworks/INSTALL.md#local-models-on-the-gpu-install-the-nvidia-cuda-toolkit-13)). `addin.log` has a line starting with `llama backend:` |
| "Claude, OpenAI and Gemini needs a Pro license or above — this license is Basic …" | The model in use is a vendor's model and your license is Basic. In ⚙ → **Models**, press **Use** on a local model or a llama.cpp server ([Editions](08-editions.md)) |
| "The model's provider declined this question: …" | The vendor's safety check stopped the answer, so there is none. Ask in other words, or choose another model ([Models](04-models.md)) |
| "… cannot see images — choose a model with image input" when attaching an image | The model in use is text-only. Give a local model its **Image projector**, or start the llama.cpp server with `--mmproj` and turn on **Image input** ([Models](04-models.md)). PDFs work with any model |
| A2A does not start next to another Kudos Agent product | They use port 8765 by default — give each another **Port** ([Settings](07-settings.md#a2a)) |
| An answer stops with "Stopped" | You pressed Stop or Esc. Questions you queued are put back in the input |
| A tool's row shows "–" and "(no result — …)" | The question or its attempt was stopped before the tool's result came; the row says why. Nothing to fix — ask again, or ask a smaller question |
| "Attempt 1 of 3 failed — undoing its changes…" | A script failed: the attempt is undone and the question asked again, with a rule from Fix the skill if one is found ([Fix the Skill](06-fix-the-skill.md)). Approve or reject the rule card when it comes |
| "✗ No answer: all 3 attempts stopped at a failed script …" | Every attempt failed; the scene is as before the question. Click the ✗ to fix the skill, then **Ask again** — or ask in other words ([Fix the Skill](06-fix-the-skill.md#when-there-is-no-answer)) |
| "■ Stopped after attempt 2: the script failed the same way …", "■ Stopped: the question took more than 5 minutes" or "■ Stopped: the attempt reached 40 tool calls" | The question was stopped and the scene is as before it. Ask a smaller question, or in other words; for the time limit, raise **Time per question** in **Settings** › **Agent** |
| "■ The attempt's changes cannot be undone: …" | The newest step on 3ds Max's Undo list is not the agent's (you changed the scene meanwhile), or another scene is open. The question was not asked again — check the scene and use 3ds Max's **Undo** if needed |
| A change should be taken back | Press **Undo** in 3ds Max (Ctrl+Z), or ask the agent "Undo that change." ([Asking](05-asking.md#undoing-a-change)) |
| A drawing (DWG) is refused | Only DXF is read. Save the drawing as DXF, for example in AutoCAD with **Save As** ([Asking](05-asking.md#from-a-2d-floor-plan-to-a-3d-model)) |
| An object looks black in the viewport | Its material needs light, and the scene has none yet. Ask the agent to add a sun and a sky ([Asking](05-asking.md#pictures-of-a-building)) |
| A model from Revit renders grey | Its Autodesk Materials have to be converted: ask "Convert the materials of this model so that they render." ([Asking](05-asking.md#materials-of-a-model-from-revit)) |
| A picture takes very long | Rendering can take many minutes; 3ds Max cannot be used meanwhile. Ask for a smaller size or a lower quality first |
| A model change has no effect | A model change applies from the next **New chat** |
| "http:// is allowed only for this PC and your own network. Use https:// for …" | The address of an MCP server, a model's server or a license server is on the internet and starts with `http://`, which is not encrypted. Enter its `https://` address |
| Anything else | Report it on [GitHub Issues](https://github.com/akudo7/kudos-dotnet-agent-sdk/issues) — see [Reporting a problem](README.md#reporting-a-problem). The add-in's log is `%LocalAppData%\Kudos\3dsMaxAgent\addin.log`; your settings are in the same folder |

> **Built with the SDK** — every conversation is recorded by the SDK (what the model asked, what ran, what you approved) in the session folder under `%LocalAppData%\Kudos\3dsMaxAgent`. See [Sessions — Rollout recording](../../../SESSIONS.md#rollout-recording).
