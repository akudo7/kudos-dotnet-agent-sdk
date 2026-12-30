# 8. Editions

[Manual](README.md) · Previous: [Settings](07-settings.md) · Next: [Troubleshooting](09-troubleshooting.md)

What you can do depends on the edition of your license. The edition is shown in the pane's header and in **⚙ → About this extension** (see [License](03-license.md)). The evaluation license includes every feature (**Unlimited**) for 14 days.

With the evaluation license, or before a license is installed, the evaluation version shows an advertisement over the pane the first time you open it in each Inventor session; after 5 seconds a **Close** button appears, and the pane can be used once you close the advertisement. Commercial licenses (Basic, Pro and Unlimited) show none. The list of advertisements comes from the project's GitHub repository, at most once a day (a plain download — nothing about you or your license is sent).

| | Basic | Pro | Unlimited (and the evaluation) |
|---|:---:|:---:|:---:|
| Read the document and answer, tables, past questions, `/compact` | ✓ | ✓ | ✓ |
| The local model inside Inventor and llama.cpp servers | ✓ | ✓ | ✓ |
| Change the document (scripts that modify it, parameter changes) | ✓ | ✓ | ✓ |
| Look at the active view as an image | ✓ | ✓ | ✓ |
| Fix the skill | ✓ | ✓ | ✓ |
| Skills: your own, on / off | ✓ | ✓ | ✓ |
| Bypass mode | ✓ | ✓ | ✓ |
| Attaching images and PDFs | ✓ | ✓ | ✓ |
| Claude, OpenAI and Gemini models | | ✓ | ✓ |
| MCP servers | | ✓ | ✓ |
| Stress analysis and Dynamic Simulation | | ✓ | ✓ |
| A2A (other agents ask this one) | | | ✓ |
| Two models in one request (one plans, the other builds) | | | ✓ |

A feature your edition does not include is greyed out or marked **Needs Pro** / **Needs Unlimited**; the agent explains it when you ask for it. If the model in use is one your edition does not include — for example, you chose Claude with a Pro license and then installed a Basic one — the next question stops before anything loads and says so; press **Use** on another model in ⚙ → **Models**.

![Settings › Models with a Pro license (shown in Revit)](../../revit/manual/images/editions-pro.png)

1. **A2A** is greyed out: it needs Unlimited.
2. So is **Use for work**, which chooses the second model of [two models for one request](05-asking.md#two-models-for-one-request).


## Several editions on one PC

A PC can have licenses of different editions for the same product, for example one Basic and two Pro. **⚙ → About this extension** lists them under **Licenses**, with how many are free and their last days, and **Edition to use** says which one a conversation takes:

![Licenses and Edition to use](images/about-licenses.png)

1. **Licenses** — the licenses for Inventor: edition, number, free ones, last day.
2. **Edition to use** — **Automatic**, or one of the editions you have.

- **Automatic** takes the highest edition that has a free license. When a higher one is in use, the pane says so: "Working with Pro — every Unlimited license is in use." The next **New chat** takes the higher edition when one is free again.
- A chosen edition is never replaced by another one. If all of its licenses are in use, the question stops and says so.
- A conversation keeps its edition until you press **New chat**. A change of **Edition to use** applies from then.

The choice is kept for each product and Windows user. **Edition to use** does not show when you have only one edition for Inventor.

## Conversations at the same time

Each license you buy lets you work with the agent in one Inventor at a time. One license allows one; five licenses allow five. The edition — Basic, Pro or Unlimited — does not change this number, only the features. A license counts for its own product and edition: one for Revit and one for Inventor allow one conversation in each, not two in Revit. The numbers are shown under **Licenses** in **⚙ → About this extension**; the evaluation license allows one.

### What counts as one

- Each Inventor you have started counts as one, from the first question you ask in its pane until you close that Inventor. Start Inventor twice and ask in both, and that is two.
- An Inventor where you have not asked anything yet does not count, even with its pane open.
- Everything that runs inside one Inventor is part of its one: **New chat** (it ends the current conversation and starts the next in its place), **Fix the skill**, the helpers the agent starts for a task, and questions other agents send to it over A2A (Unlimited — [Settings › A2A](07-settings.md#a2a)). There is no separate limit on how many of these run.

### Where it is counted

- On this PC, for your Windows user. A commercial license is counted by Kudos Agent's license server on this PC ([License](03-license.md#buy-a-license)): it lends a license when you ask the first question in an Inventor and takes it back when you close that Inventor. If Inventor ends without closing normally, the license comes back by itself within about 3 minutes.
- The evaluation license counts all products together: it works in Kudos Agent for Revit, Inventor and AutoCAD, so you can ask in Inventor or in AutoCAD, but not in both at the same time.
- With the licenses of another PC ([License](03-license.md#licenses-for-several-pcs)), on every PC that uses them together: the server lends a license to each Inventor on any PC, from its first question until it is closed.

### When they are all in use

A question then stops with "Your License Key allows a limited number of conversations at the same time and they are all in use — finish one (or close another Inventor) first." Nothing has run. Close an Inventor you no longer use and ask again. **New chat** in the same Inventor does not help: that Inventor still counts as one. To work in more Inventor windows at the same time, buy more licenses.

For example, with one license: you ask in the first Inventor — it answers. You start a second Inventor and ask there — the message above appears. You close the first Inventor and ask again in the second — it answers.

With an edition chosen in **Edition to use**, the message names it: "Every Pro license of this PC is in use. Close a product that uses one, or choose another edition …". Choose another edition or **Automatic**, then press **New chat**.

When the licenses come from another PC, the question stops with "Your organization's license server (server01) has no free seat: all of its seats are in use on your organization's PCs. Try again when one of them is closed, or ask your administrator for more seats." The licenses may be in use on other people's PCs: ask again when someone closes an Inventor that uses one, or ask for more licenses.

> **Built with the SDK** — editions are the SDK's license levels (Basic = `development`, Pro = `professional` / `enterprise`, Unlimited = `unlimited`). The SDK itself enforces its levels (the vendors' models need `professional` or above); the add-in adds its Inventor features to the same table. See [Licensing — Levels](../../../LICENSING.md#levels).
