# 8. Editions

[Manual](README.md) · Previous: [Settings](07-settings.md) · Next: [Troubleshooting](09-troubleshooting.md)

What you can do depends on the edition of your License Key. The edition is shown in the pane's header and in **⚙ → About this extension** (see [License Key](03-license.md)). The evaluation key is **Pro** for 30 days.

With the evaluation key, or before a key is installed, the evaluation version shows an advertisement over the pane the first time you open it in each Revit session; after 5 seconds a **Close** button appears, and the pane can be used once you close the advertisement. Commercial keys (Basic, Pro and Unlimited) show none. The list of advertisements comes from the project's GitHub repository, at most once a day (a plain download — nothing about you or your key is sent).

| | Basic | Pro (and the evaluation) | Unlimited |
|---|:---:|:---:|:---:|
| Read the model and answer, tables, past questions, `/compact` | ✓ | ✓ | ✓ |
| The local model inside Revit and llama.cpp servers | ✓ | ✓ | ✓ |
| Change the model (scripts that modify it, creating columns) | | ✓ | ✓ |
| Look at the active view as an image | | ✓ | ✓ |
| Fix the skill | | ✓ | ✓ |
| Skills: your own, on / off | | ✓ | ✓ |
| Bypass mode | | ✓ | ✓ |
| Claude, OpenAI, Azure OpenAI, Gemini and Bedrock models | | ✓ | ✓ |
| MCP servers | | ✓ | ✓ |
| Attaching images and PDFs | | ✓ | ✓ |
| A2A (other agents ask this one) | | | ✓ |

A feature your edition does not include is greyed out or marked **Needs Pro** / **Needs Unlimited**; the agent explains it when you ask for it.

> **Built with the SDK** — editions are the SDK's license levels (Basic = `development`, Pro = `professional` / `enterprise`, Unlimited = `unlimited`). The SDK itself enforces its levels (vendor models, MCP and images need `professional` or above); the add-in adds its Revit features to the same table. See [Licensing — Levels](../../../LICENSING.md#levels).
