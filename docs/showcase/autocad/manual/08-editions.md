# 8. Editions

[Manual](README.md) · Previous: [Settings](07-settings.md) · Next: [Troubleshooting](09-troubleshooting.md)

What you can do depends on the edition of your License Key. The edition is shown in the pane's header and in **⚙ → About this extension** (see [License Key](03-license.md)). The evaluation key is **Pro** for 30 days.

With the evaluation key, or before a key is installed, the evaluation version shows an advertisement over the pane the first time you open it in each AutoCAD session; after 5 seconds a **Close** button appears, and the pane can be used once you close the advertisement. Commercial keys (Basic, Pro and Unlimited) show none. The list of advertisements comes from the project's GitHub repository, at most once a day (a plain download — nothing about you or your key is sent).

| | Basic | Pro (and the evaluation) | Unlimited |
|---|:---:|:---:|:---:|
| Read the drawing and answer, tables, past questions, `/compact` | ✓ | ✓ | ✓ |
| The local model inside AutoCAD and llama.cpp servers | ✓ | ✓ | ✓ |
| Change the drawing (scripts that modify it, inserting blocks) | ✓ | ✓ | ✓ |
| Look at the active view as an image | ✓ | ✓ | ✓ |
| Fix the skill | ✓ | ✓ | ✓ |
| Skills: your own, on / off | ✓ | ✓ | ✓ |
| Bypass mode | ✓ | ✓ | ✓ |
| MCP servers | ✓ | ✓ | ✓ |
| Attaching images and PDFs | ✓ | ✓ | ✓ |
| Claude, OpenAI, Azure OpenAI, Gemini and Bedrock models | | ✓ | ✓ |
| A2A (other agents ask this one) | | | ✓ |

A feature your edition does not include is greyed out or marked **Needs Pro** / **Needs Unlimited**; the agent explains it when you ask for it. If the model in use is one your edition does not include — for example, you chose Claude with a Pro key and then installed a Basic key — the next question stops before anything loads and says so; press **Use** on another model in ⚙ → **Models**.

The key is shared with Kudos Agent for Revit and for Inventor. A key that allows one conversation at a time (*Sessions* on the About tab — the evaluation key) counts the conversations of all of them.

> **Built with the SDK** — editions are the SDK's license levels (Basic = `development`, Pro = `professional` / `enterprise`, Unlimited = `unlimited`). The SDK itself enforces its levels (the vendors' models need `professional` or above); the add-in adds its AutoCAD features to the same table. See [Licensing — Levels](../../../LICENSING.md#levels).
