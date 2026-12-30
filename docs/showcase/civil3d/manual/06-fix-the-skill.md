# 6. Fix the Skill

[Manual](README.md) · Previous: [Asking](05-asking.md) · Next: [Settings](07-settings.md)

The agent answers only from an attempt in which no script failed. When a script it wrote fails — it does not compile, or it stops with an error in Civil 3D — the agent does not go on from there:

1. The attempt stops at the failed script. The status line says **Attempt 1 of 3 failed — undoing its changes…**
2. Its changes are undone in Civil 3D: the drawing is back to the state before your question. Your own work is never undone.
3. **Fix the skill** looks for the right way, in a separate conversation: it looks up the AutoCAD and Civil 3D .NET API on your computer and may run test scripts, whose changes are always taken back (you approve each — its row says **(Fix the skill's test)**; the status line shows **Fixing the skill** with the time and the characters written). Then it shows the rule it wants to add to your skill:

   ![Fix the skill proposes a rule](images/fix-proposal.png)

   1. **Add this rule to the skill?** — the rule for your own skill (`civil3d-csharp-learned` — the learned part of the bundled C# skill `civil3d-csharp`), with the check it ran. Rules are written in English, like the built-in skill, whatever language you ask in.
   2. **Approve** gives the rule to the next attempt; **Reject** asks **Ask again without a new rule?** (**Reject** there stops the question).

4. The same question is asked again with the rule — up to **3** attempts per question.
5. When an attempt answers without a failed script, the answer says so, names what was undone, and **the rule is saved** to your skill — a rule is saved only after it worked:

   ![The answer after a stopped attempt](images/fix-answered.png)

   1. **✓ Answered without failed scripts (attempt 2)** — what the stopped attempt had changed, undone before asking again (nothing here), and the rule added to `civil3d-csharp-learned`.
   2. The answer.

The next conversations use the saved rule, so the same mistake is not made again. The rules are in **⚙ → Skills**, in your own skill next to the built-in one ([Settings](07-settings.md)); **/clear-learned-skill** clears them (a copy is kept).

## When there is no answer

If every attempt stops, the pane says **✗ No answer: all 3 attempts stopped at a failed script…**, lists each attempt's error and what was undone — the drawing is as it was before the question.

![No answer: what each of the three attempts failed at, and that the model is as it was (shown in Revit)](../../revit/manual/images/no-answer.png)

A question also stops early:

- **■ Stopped after attempt 2: the script failed the same way …** — the same failure again and no new rule was found.
- **■ Stopped: the question took more than 5 minutes.** — the limit is **Time per question** in **Settings** › **Agent**; the time the cards wait for you and Fix the skill takes is not counted. A plan you approved has 5 minutes for each step and 30 in all ([Asking](05-asking.md#building-something-in-several-steps)).
- **■ Stopped: the attempt reached 40 tool calls.** — the model kept calling tools without coming to an answer. The rows of calls whose result had not come yet show **–**. Ask for less at a time, or choose a larger model.
- **■ Stopped: … failed 3 times in a row (last error: …).** — one of the add-in's own tools (not a script) got an argument it could not use three times running, for example a category name that does not exist. Fix the skill is only for scripts; ask again with the exact name (the error suggests the closest ones).
- **■ Not asked again: the rule was rejected and you chose to stop.**

The failed script's **✗** is a button: click it to run Fix the skill yourself. When it saved a rule, **Ask again** undoes the attempt's changes (you approve it) and asks the question again.

## Settings

In **⚙ → Agent** ([Settings](07-settings.md#agent)): **Attempts per question** (1–5, default 3), **Fix the skill automatically** (off = the next attempt starts at once without looking for a rule; the ✗ still fixes), **Fix the skill steps** (the API lookups and test scripts the fix may run) and the **Fix the skill request**.

> **Built with the SDK** — skills are the SDK's `SKILL.md` skills, loaded by the agent when a task needs them (`load_skill`); the fix runs as a second SDK session with its own instructions, and the undo uses the add-in's record of each change it made. See [Skills guide](../../../SKILLS-GUIDE.md).
