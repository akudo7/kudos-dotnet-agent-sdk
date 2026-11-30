# 6. Fix the Skill

[Manual](README.md) · Previous: [Asking](05-asking.md) · Next: [Settings](07-settings.md)

Sometimes a script the agent wrote fails. The failed script's ✗ is a button: **Fix the skill** lets the agent work out the right way and save it as a rule in your own skill, so the next conversations get it right.

![A failed script and its ✗](images/fix-failed.png)

1. The ✗ on the script that failed — click it to fix the skill.
2. The warning under the answer: the answer may be wrong.

When you click the ✗, the agent finds the right way itself, in a separate conversation: it looks up the Inventor API and proves the rule with one read-only test script (you approve it). Then it shows the rule it wants to add to your skill:

![Fix the skill proposes a rule](images/fix-proposal.png)

1. The fix has started. With a key that allows one conversation at a time (the evaluation key), the current conversation is ended to make room for it.
2. The rule the agent wants to add to your skill (`inventor-csharp-learned`), with the check it ran.
3. **Approve** saves it; **Reject** leaves the skill as it was.

Then press **New chat** and ask the same question again: the new conversation uses the fixed skill.

The rules it saves are in **⚙ → Skills**, in your own skill next to the built-in one ([Settings](07-settings.md)).

> **Built with the SDK** — skills are the SDK's `SKILL.md` skills, loaded by the agent when a task needs them (`load_skill`); the fix runs as a second SDK session with its own instructions. See [Skills guide](../../../SKILLS-GUIDE.md).
