# 9. Troubleshooting

[Manual](README.md) · Previous: [Editions](08-editions.md) · Next: [Test Results](10-test-results.md)

| Problem | What to do |
|---|---|
| No **Kudos Agent** button in the **Add-Ins** panel | The button is in the **Design** workspace, on the **Utilities** tab. If it is not there, open **Utilities → Add-Ins → Scripts and Add-Ins**, select **KudosAgent** on the **Add-Ins** tab and click **Run** (check **Run on Startup** so it starts with Fusion) |
| The pane floats over Fusion's Home screen | Fusion has no window edge to dock to on Home. Open a design: the add-in opens the pane again, docked on the right edge |
| The pane stays empty, or says it lost the connection | Close the pane and click **Kudos Agent** again. If it stays, restart Fusion; `addin.log` and `host.log` in `%LocalAppData%\Kudos\FusionAgent` say why |
| The header says **No valid license** | Install a license: ⚙ → **About this extension** → **Install key…** ([License](03-license.md)) |
| "The evaluation license does not name this PC." | The license was issued for another PC's registration code. Install it on that PC, or register this PC's code ([License](03-license.md#evaluate-for-14-days)) |
| "This License Key is not for Fusion." | The license is for other Kudos Agent products only — for example an evaluation license issued before Fusion was one of its products. Request the evaluation license again ([License](03-license.md#evaluate-for-14-days)) |
| The evaluation license's last day has passed | An evaluation is once per PC; commercial licenses for Fusion are coming soon — write to us ([Contact](README.md#contact)) |
| "This PC has no usable TPM, so it cannot be registered for an evaluation." | The PC has no TPM the add-in can use, so no registration code can be made. Write to the address shown |
| "Your License Key allows a limited number of conversations at the same time and they are all in use …" | Another conversation on this PC already uses the license and the key allows no more (the evaluation key allows one). Close it, then ask again — **New chat** does not free one |
| "No model yet — add one in Settings → Models" | Add a model ([Models](04-models.md)) |
| "Claude, OpenAI and Gemini needs a Pro license or above — this license is Basic …" | The model in use is a vendor's model and your license is Basic. In ⚙ → **Models**, press **Use** on a llama.cpp server ([Editions](08-editions.md)) |
| "The model's provider declined this question: …" | The vendor's safety check stopped the answer, so there is none. Ask in other words, or choose another model ([Models](04-models.md)) |
| "… cannot see images — choose a model with image input" when attaching an image | The model in use is text-only. Start the llama.cpp server with an image projector (`--mmproj`) and turn on **Image input** ([Models](04-models.md)). PDFs work with any model |
| Dropping a file on the pane does nothing | Fusion does not pass dropped files to the pane: use the 📎 button ([Asking](05-asking.md#attaching-images-and-pdfs)) |
| The agent finds no report of a simulation study | Save it as in [Asking](05-asking.md#the-results-of-a-simulation-study), or write in which folder it is. The report has to be of the design that is open |
| The agent says the report's table of results is empty | It was saved without **Show Min** and **Show Max**. Tick both in Fusion's **Report** window and save it again ([Asking](05-asking.md#the-results-of-a-simulation-study)) |
| A2A does not start next to another Kudos Agent product | They use port 8765 by default — give each another **Port** ([Settings](07-settings.md#a2a)) |
| An answer stops with "Stopped" | You pressed Stop or Esc. Questions you queued are put back in the input |
| A tool's row shows "–" and "(no result — …)" | The question or its attempt was stopped before the tool's result came; the row says why. Nothing to fix — ask again, or ask a smaller question |
| "Fusion is still working on the script — if it shows a window, answer it there…" | Fusion needs longer than usual, for example to import a large file. The agent waits for it, up to 20 minutes; this time does not count for **Time per question**. If Fusion shows a window, answer it there. While Fusion is busy, the pane may stand still too |
| A window "Kudos Agent" with a bar opens over Fusion | A script of the agent has run longer than 3 seconds. Wait, or press **Cancel** to end the script and take back what it made ([Asking](05-asking.md#while-a-long-script-runs)) |
| "Attempt 1 of 3 failed — undoing its changes…" | A script failed: the attempt is undone and the question asked again, with a rule from Fix the skill if one is found ([Fix the Skill](06-fix-the-skill.md)). Approve or reject the rule card when it comes |
| "✗ No answer: all 3 attempts stopped at a failed script …" | Every attempt failed; the design is as before the question. Click the ✗ to fix the skill, then **Ask again** — or ask in other words ([Fix the Skill](06-fix-the-skill.md#when-there-is-no-answer)) |
| "■ Stopped after attempt 2: the script failed the same way …", "■ Stopped: the question took more than 5 minutes" or "■ Stopped: the attempt reached 40 tool calls" | The question was stopped and the design is as before it. Ask a smaller question, or in other words; for the time limit, raise **Time per question** in **Settings** › **Agent** |
| "■ The plan … was stopped at step 4 of 9: …" | What was built stays in the design; the message lists it and what is missing. Ask to go on from there, or press **Undo all** ([Asking](05-asking.md#building-something-in-several-steps)) |
| "■ The attempt's changes cannot be undone: …" | The newest step on Fusion's Undo list is not the agent's (you changed the design meanwhile), or another design is active. The question was not asked again — check the design and use Fusion's **Undo** if needed |
| A change should be taken back | Press **Undo** in Fusion (Ctrl+Z), or ask the agent "Undo that change." ([Asking](05-asking.md#undoing-a-change)) |
| A model change has no effect | A model change applies from the next **New chat** |
| "http:// is allowed only for this PC and your own network. Use https:// for …" | The address of an MCP server, a model's server or a license server is on the internet and starts with `http://`, which is not encrypted. Enter its `https://` address |
| Anything else | Report it on [GitHub Issues](https://github.com/akudo7/kudos-dotnet-agent-sdk/issues) — see [Reporting a problem](README.md#reporting-a-problem). The add-in's logs are `%LocalAppData%\Kudos\FusionAgent\addin.log` and `host.log`; your settings are in the same folder |

> **Built with the SDK** — every conversation is recorded by the SDK (what the model asked, what ran, what you approved) in the session folder under `%LocalAppData%\Kudos\FusionAgent`. See [Sessions — Rollout recording](../../../SESSIONS.md#rollout-recording).
