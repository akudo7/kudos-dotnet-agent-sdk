# 9. Troubleshooting

[Manual](README.md) · Previous: [Editions](08-editions.md)

| Problem | What to do |
|---|---|
| No **Coding Agent** panel on the **Add-Ins** tab | Revit did not load the add-in. If you chose *Do Not Load* at the first start, run `Install.cmd` again and choose **Always Load** at the next start. See [INSTALL.md](../INSTALL.md) |
| The header says **No valid license** | Install a license: ⚙ → **About this extension** → **Install key…** ([License](03-license.md)) |
| "The evaluation license does not name this PC." | The license was issued for another PC's registration code. Install it on that PC, or register this PC's code ([License](03-license.md#evaluate-for-14-days)) |
| "… this license is for inventor — not revit" (or another product) | The license is for another Kudos Agent product. Install it there; Kudos Agent for Revit needs its own license |
| "This License Key is no longer accepted. …" | The evaluation key that came with the downloads until December 2026 works only with those versions. Request an evaluation license for this PC ([License](03-license.md#evaluate-for-14-days)) |
| The evaluation license's last day has passed | An evaluation is once per PC: buy a license ([License](03-license.md#buy-a-license)) |
| "Your license's last day has passed. Renew it …" | Renew the license ([Add licenses or renew](03-license.md#add-licenses-or-renew)), then install the new file with **Install key…** |
| "This license file was replaced by a newer one. …" | A newer file was installed on this PC before. Install the newest file you received; it holds every license of the PC ([License](03-license.md#add-licenses-or-renew)) |
| "This server license was issued for another PC." | A license file works only on the PC it was bought for. Install it there; that PC can lend its licenses to this one ([License](03-license.md#licenses-for-several-pcs)) |
| "Your Kudos Agent order was not charged" (e-mail) | No license could be made for the order; the message says why. Order again with **Buy a license…** on the PC the licenses are for ([Order](03-license.md#order)) |
| "Every Pro license of this PC is in use. …" (or another edition) | You chose this edition in **Edition to use**, and all of its licenses are in use. Choose another edition or **Automatic**, then press **New chat** ([Several editions on one PC](08-editions.md#several-editions-on-one-pc)) |
| "Working with Pro — every Unlimited license is in use." | Not an error: the conversation took the next lower edition. **New chat** takes the higher one again when it is free |
| "This PC has no usable TPM, so it cannot be registered for an evaluation." | The PC has no TPM the add-in can use, so no registration code can be made. Write to the address shown |
| "Kudos Agent's license server on this PC does not answer …" | Wait a moment and ask again. If it stays, close every Revit, Inventor and AutoCAD and open the product again — the add-in starts the server again |
| "The license server that shares this PC's licenses does not answer. …" | Wait a moment and ask again. If it stays, click **Set up again** in ⚙ → **About this extension** ([Share with other PCs](03-license.md#share-with-other-pcs)) |
| "Nothing was changed: Windows did not get an administrator's permission." | **Share with other PCs…** and **Stop sharing** need an administrator: click the button again and allow the change within two minutes, or ask your administrator |
| "Your organization's license server (…) does not answer …" | Check that this PC is on your organization's network and that ⚙ → **About this extension** → **License server** names the right PC. If it stays, the PC that lends may be off or asleep, its network may be set to Public in Windows, or TCP port 47800 may be closed to this PC — check on that PC or ask your administrator ([License](03-license.md#licenses-for-several-pcs)) |
| "Your organization's license server (…) has no free seat …" | Every license of your organization is in use on its PCs. Ask again when someone closes their Revit, or ask your administrator for more licenses ([Conversations at the same time](08-editions.md#when-they-are-all-in-use)) |
| "This PC uses your organization's license server (…). A server license is installed on that PC …" | This PC uses the licenses of another PC, so the license file is installed there: with **Install key…** in that PC's add-in, or with `Install-LicenseServer.ps1 -License` on a dedicated server PC. To install a license on this PC instead, clear **License server** and click **Apply** first |
| "Your License Key allows a limited number of conversations at the same time and they are all in use …" | Another Revit on this PC already has a conversation and your license allows no more (one per license — the evaluation license allows one). Close a Revit you no longer use, then ask again — **New chat** does not free one. See [Conversations at the same time](08-editions.md#conversations-at-the-same-time) |
| "No model yet — add one in Settings → Models" | Add a model ([Models](04-models.md)) |
| "The model file of 'Qwen3.5-0.8B' is not on this computer yet: …" | Download the file and put it in the folder the message names, or choose another model ([Models](04-models.md)) |
| "Claude, OpenAI and Gemini needs a Pro license or above — this license is Basic …" | The model in use is a vendor's model and your license is Basic (for example, you installed a Basic license after choosing Claude with another one). In ⚙ → **Models**, press **Use** on a local model or a llama.cpp server ([Editions](08-editions.md)) |
| "… cannot see images — choose a model with image input" when attaching an image | The model in use is text-only. Set an **Image projector** for a local model, or start the llama.cpp server with one and turn on **Image input** ([Models](04-models.md)). PDFs work with any model |
| A local model's line in **Models** says "runs on the CPU — NVIDIA CUDA Toolkit 13 not found" | Install the CUDA Toolkit 13 ([how](../INSTALL.md#local-models-on-the-gpu-install-the-nvidia-cuda-toolkit-13)) and restart Revit. If it is installed: `cublas64_13.dll` and `cublasLt64_13.dll` must be together in a folder the add-in looks in — `%CUDA_PATH%\bin\x64` and the others in [Where the Add-in Looks for cuBLAS](../INSTALL.md#where-the-add-in-looks-for-cublas). "no NVIDIA driver": install the driver first |
| The local model does not load (out of GPU memory) | Use a smaller model, a smaller **Context size**, or fewer **GPU layers** (Advanced) — or a llama.cpp server |
| GPU memory stays full after switching local models | The previous local model is freed when the next one loads — on the first question after **Use**. If the memory is still full, restart Revit |
| An answer stops with "Stopped" | You pressed Stop or Esc. Questions you queued are put back in the input |
| "Attempt 1 of 3 failed — undoing its changes…" | A script failed: the attempt is undone and the question asked again, with a rule from Fix the skill if one is found ([Fix the Skill](06-fix-the-skill.md)). Approve or reject the rule card when it comes |
| "✗ No answer: all 3 attempts stopped at a failed script …" | Every attempt failed; the model is as before the question. Click the ✗ to fix the skill, then **Ask again** — or ask in other words ([Fix the Skill](06-fix-the-skill.md#when-there-is-no-answer)) |
| "■ Stopped after attempt 2: the script failed the same way …" or "■ Stopped: the question took more than 5 minutes" | The question was stopped and the model is as before it. Ask a smaller question, or in other words |
| "■ The attempt's changes cannot be undone: …" | The newest step on Revit's Undo list is not the agent's (you changed the model meanwhile), or another model is active. The question was not asked again — check the model and use Revit's **Undo** if needed |
| "The model gave no output for … seconds" | Ask again; if it happens again, restart Revit |
| "The local model did not stop when asked …" | Without a graphics card the model may still be reading a long question: wait a few minutes and ask again — the add-in uses the model again once it stops. If the message comes back, the graphics card or its driver may have stopped: save your work and restart Revit |
| A change should be taken back | Press **Undo** in Revit, or ask the agent "Undo that change." ([Asking](05-asking.md#undoing-a-change)) |
| A model change has no effect | A model change applies from the next **New chat** |
| Anything else | Report it on [GitHub Issues](https://github.com/akudo7/kudos-dotnet-agent-sdk/issues) — see [Reporting a problem](README.md#reporting-a-problem). The add-in's log is `%LocalAppData%\Kudos\RevitAgent\addin.log`; your settings are in the same folder |

> **Built with the SDK** — every conversation is recorded by the SDK (what the model asked, what ran, what you approved) in the session folder under `%LocalAppData%\Kudos\RevitAgent`. See [Sessions — Rollout recording](../../../SESSIONS.md#rollout-recording).
