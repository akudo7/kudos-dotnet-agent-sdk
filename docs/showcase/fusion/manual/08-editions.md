# 8. Editions

[Manual](README.md) · Previous: [Settings](07-settings.md) · Next: [Troubleshooting](09-troubleshooting.md)

What you can do depends on the edition of your license. The edition is shown in the pane's header and in **⚙ → About this extension** (see [License](03-license.md)). The evaluation license includes every feature (**Unlimited**) for 14 days.

With the evaluation license, or before a license is installed, the evaluation version shows an advertisement over the pane the first time you open it in each Fusion session; a countdown ("Kudos Agent is ready in 5 s") runs at the bottom, then a **Close** button appears, and the pane can be used once you close the advertisement. Clicking the advertisement opens its page in your browser. Commercial licenses (Basic, Pro and Unlimited) show none. The list of advertisements comes from the project's GitHub repository, at most once a day (a plain download — nothing about you or your license is sent).

![The advertisement over the pane, with Close after the countdown](images/commercial.png)

| | Basic | Pro | Unlimited (and the evaluation) |
|---|:---:|:---:|:---:|
| Read the design and answer, tables, past questions, `/compact` | ✓ | ✓ | ✓ |
| llama.cpp servers and other OpenAI-compatible servers | ✓ | ✓ | ✓ |
| Change the design (scripts that modify it), undo and redo | ✓ | ✓ | ✓ |
| Fix the skill | ✓ | ✓ | ✓ |
| Skills: your own, on / off | ✓ | ✓ | ✓ |
| Bypass mode | ✓ | ✓ | ✓ |
| Attaching images and PDFs | ✓ | ✓ | ✓ |
| Claude, OpenAI and Gemini models | | ✓ | ✓ |
| MCP servers | | ✓ | ✓ |
| Reading simulation reports | | ✓ | ✓ |
| A2A (other agents ask this one) | | | ✓ |
| Two models in one request (one plans, the other builds) | | | ✓ |

A feature your edition does not include is greyed out or marked **Needs Pro** / **Needs Unlimited**; the agent explains it when you ask for it. If the model in use is one your edition does not include, the next question stops before anything loads and says so; press **Use** on another model in ⚙ → **Models**.

![Settings › Models with a Pro license](images/editions-pro.png)

1. **A2A** is greyed out: it needs Unlimited.
2. So is **Use for work**, which chooses the second model of [two models for one request](05-asking.md#two-models-for-one-request).

## Conversations at the same time

The evaluation license allows one conversation at a time. Everything that runs inside one Fusion is part of it: **New chat** (it ends the current conversation and starts the next in its place), **Fix the skill**, the helpers the agent starts for a task, and questions other agents send to it over A2A ([Settings › A2A](07-settings.md#a2a)).

> **Built with the SDK** — editions are the SDK's license levels (Basic = `development`, Pro = `professional` / `enterprise`, Unlimited = `unlimited`). The SDK itself enforces its levels (the vendors' models need `professional` or above); the add-in adds its Fusion features to the same table. See [Licensing — Levels](../../../LICENSING.md#levels).
