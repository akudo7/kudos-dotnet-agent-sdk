# 9. Troubleshooting

[Manual](README.md) · Previous: [Editions](08-editions.md)

| Problem | What to do |
|---|---|
| No **Coding Agent** panel on the **Add-Ins** tab | Revit did not load the add-in. If you chose *Do Not Load* at the first start, run `Install.cmd` again and choose **Always Load** at the next start. See [INSTALL.md](../INSTALL.md) |
| The header says **No valid license** | Install the key: ⚙ → **About this extension** → **Install key…** ([License Key](03-license.md)) |
| The key is refused, or its last day has passed | Download the current `kudos-evaluation.license` from the latest release and install it again |
| "No model yet — add one in Settings → Models" | Add a model ([Models](04-models.md)) |
| "Claude, OpenAI, Azure OpenAI, Gemini and Bedrock needs a Pro license or above — this license is Basic …" | The model in use is a vendor's model and your key is Basic (for example, you installed a Basic key after choosing Claude with another key). In ⚙ → **Models**, press **Use** on a local model or a llama.cpp server ([Editions](08-editions.md)) |
| "… cannot see images — choose a model with image input" when attaching an image | The model in use is text-only. Set an **Image projector** for a local model, or start the llama.cpp server with one and turn on **Image input** ([Models](04-models.md)). PDFs work with any model |
| The local model does not load (out of GPU memory) | Use a smaller model, a smaller **Context size**, or fewer **GPU layers** — or a llama.cpp server |
| GPU memory stays full after switching local models | A model that was in use stays loaded until Revit closes — restart Revit after switching to another local model |
| An answer stops with "Stopped" | You pressed Stop or Esc. Questions you queued are put back in the input |
| A script failed (✗) | Click the ✗ to let the agent fix its skill ([Fix the Skill](06-fix-the-skill.md)), then ask again in a **New chat** |
| A model change has no effect | A model change applies from the next **New chat** |
| Anything else | Report it on [GitHub Issues](https://github.com/akudo7/kudos-dotnet-agent-sdk/issues) — see [Reporting a problem](README.md#reporting-a-problem). The add-in's log is `%LocalAppData%\Kudos\RevitAgent\addin.log`; your settings are in the same folder |

> **Built with the SDK** — every conversation is recorded by the SDK (what the model asked, what ran, what you approved) in the session folder under `%LocalAppData%\Kudos\RevitAgent`. See [Sessions — Rollout recording](../../../SESSIONS.md#rollout-recording).
