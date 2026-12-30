# 9. Troubleshooting

[Manual](README.md) · Previous: [Editions](08-editions.md) · Next: [Test Results](10-test-results.md)

| Problem | What to do |
|---|---|
| No **Kudos Agent** button on the **Tool add-ins 1** tab | The add-in loads in Navisworks Manage 2027 and Simulate 2027 only. Check that `KudosAgentNavisworks.bundle` is in `%AppData%\Autodesk\ApplicationPlugins\` and restart Navisworks |
| The pane is closed or hidden | Click **Kudos Agent** on the **Tool add-ins 1** tab: the pane opens again, and the conversation goes on |
| The pane stays empty, or says it lost the connection | The first start can take up to a minute. If it stays, close the pane, click **Kudos Agent** again, or restart Navisworks; `plugin.log` and `host.log` in `%LocalAppData%\Kudos\NavisworksAgent` say why |
| The header says **No valid license** | Install a license: ⚙ → **About this extension** → **Install key…** ([License](03-license.md)) |
| "The evaluation license does not name this PC." | The license was issued for another PC's registration code. Install it on that PC, or register this PC's code ([License](03-license.md#evaluate-for-14-days)) |
| "This License Key is not for Navisworks." | The license is for other Kudos Agent products only — for example an evaluation license issued before Navisworks was one of its products. Request the evaluation license again ([License](03-license.md#evaluate-for-14-days)) |
| The evaluation license's last day has passed | An evaluation is once per PC; commercial licenses for Navisworks are coming soon — write to us ([Contact](README.md#contact)) |
| "This PC has no usable TPM, so it cannot be registered for an evaluation." | The PC has no TPM the add-in can use, so no registration code can be made. Write to the address shown |
| "Your License Key allows a limited number of conversations at the same time and they are all in use …" | Another conversation on this PC already uses the license and the key allows no more (the evaluation key allows one). Close it, then ask again — **New chat** does not free one |
| **file missing** next to the model under the input | The model's file is not in `%LOCALAPPDATA%\Kudos\models\` yet — download it, or use another model ([Models](04-models.md)) |
| A local model is slow, and its line says "runs on the CPU" | The NVIDIA CUDA Toolkit 13 is not installed, or no NVIDIA GPU was found ([installing it](../INSTALL.md#local-models-on-the-gpu-install-the-nvidia-cuda-toolkit-13)). `host.log` has a line starting with `llama backend:` |
| "Claude, OpenAI and Gemini needs a Pro license or above — this license is Basic …" | The model in use is a vendor's model and your license is Basic. In ⚙ → **Models**, press **Use** on a local model or a llama.cpp server ([Editions](08-editions.md)) |
| "The model's provider declined this question: …" | The vendor's safety check stopped the answer, so there is none. Ask in other words, or choose another model ([Models](04-models.md)) |
| "… cannot see images — choose a model with image input" when attaching an image | The model in use is text-only. Give a local model its **Image projector**, or start the llama.cpp server with `--mmproj` and turn on **Image input** ([Models](04-models.md)). PDFs work with any model |
| A2A does not start next to another Kudos Agent product | They use port 8765 by default — give each another **Port** ([Settings](07-settings.md#a2a)) |
| An answer stops with "Stopped" | You pressed Stop or Esc. Questions you queued are put back in the input |
| A tool's row shows "–" and "(no result — …)" | The question or its attempt was stopped before the tool's result came; the row says why. Nothing to fix — ask again, or ask a smaller question |
| "Navisworks is still working on the script — if it shows a window, answer it there…" | Navisworks needs longer than usual, for example to open a large file. The agent waits for it, up to 20 minutes; this time does not count for **Time per question**. If Navisworks shows a window, answer it there. **Stop** ends the waiting, not what Navisworks is doing |
| "Attempt 1 of 3 failed — undoing its changes…" | A script failed: the attempt is undone and the question asked again, with a rule from Fix the skill if one is found ([Fix the Skill](06-fix-the-skill.md)). Approve or reject the rule card when it comes |
| "✗ No answer: all 3 attempts stopped at a failed script …" | Every attempt failed; the model is as before the question. Click the ✗ to fix the skill, then **Ask again** — or ask in other words ([Fix the Skill](06-fix-the-skill.md#when-there-is-no-answer)) |
| "■ Stopped after attempt 2: the script failed the same way …", "■ Stopped: the question took more than 5 minutes" or "■ Stopped: the attempt reached 40 tool calls" | The question was stopped and the model is as before it. Ask a smaller question, or in other words; for the time limit, raise **Time per question** in **Settings** › **Agent** |
| "… stays in the model — Navisworks has no Undo for opening, adding or taking out files." | A script opened or added files, and then the attempt was stopped or a script failed. The other changes were undone; the files named are still there. The agent knows it and does not add them again. To be without them, open your file again without saving |
| "■ The attempt's changes cannot be undone: …" | The newest step on Navisworks' Undo list is not the agent's (you changed the model meanwhile), or another model is open. The question was not asked again — check the model and use Navisworks' **Undo** if needed |
| A change should be taken back | Press **Undo** in Navisworks (Ctrl+Z), or ask the agent "Undo that change." ([Asking](05-asking.md#undoing-a-change)) |
| A model change has no effect | A model change applies from the next **New chat** |
| "http:// is allowed only for this PC and your own network. Use https:// for …" | The address of an MCP server, a model's server or a license server is on the internet and starts with `http://`, which is not encrypted. Enter its `https://` address |
| Anything else | Report it on [GitHub Issues](https://github.com/akudo7/kudos-dotnet-agent-sdk/issues) — see [Reporting a problem](README.md#reporting-a-problem). The add-in's logs are `%LocalAppData%\Kudos\NavisworksAgent\plugin.log` and `host.log`; your settings are in the same folder |

> **Built with the SDK** — every conversation is recorded by the SDK (what the model asked, what ran, what you approved) in the session folder under `%LocalAppData%\Kudos\NavisworksAgent`. See [Sessions — Rollout recording](../../../SESSIONS.md#rollout-recording).
