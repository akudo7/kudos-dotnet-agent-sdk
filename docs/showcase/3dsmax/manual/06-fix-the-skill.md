# 6. Fix the Skill

[Manual](README.md) · Previous: [Asking](05-asking.md) · Next: [Settings](07-settings.md)

The agent answers only from an attempt in which no script failed. When a script it wrote fails — it does not compile, or it stops with an error in 3ds Max — the agent does not go on from there:

1. The attempt stops at the failed script. The status line says **Attempt 1 of 3 failed — undoing its changes…**
2. Its changes are undone in 3ds Max: the scene is back to the state before your question. Your own work is never undone.
3. **Fix the skill** looks for the right way, in a separate conversation: it may run test scripts, whose changes are always taken back (you approve each — its row says **(Fix the skill's test)**; the status line shows **Fixing the skill**). Then it shows the rule it wants to add to your skill — **Add this rule to the skill?** — with the check it ran. Rules are written in English, whatever language you ask in. **Approve** gives the rule to the next attempt; **Reject** asks **Ask again without a new rule?** (**Reject** there stops the question).
4. The same question is asked again with the rule — up to **3** attempts per question.
5. When an attempt answers without a failed script, the answer says so (**✓ Answered without failed scripts (attempt 2)**), names what was undone, and **the rule is saved** to your skill — a rule is saved only after it worked.

![The card of a new rule, after the first attempt stopped](images/fix-proposal.png)

When the next attempt answers, the pane says what happened before:

![The answer after a stopped attempt (shown in Revit)](../../revit/manual/images/fix-answered.png)

1. What stopped the first attempt, and the rule that was added.
2. The answer.

Each script language has its own learned skill: `3dsmax-csharp-learned`, `3dsmax-maxscript-learned` or `3dsmax-python-learned`. The next conversations in that language use the saved rule, so the same mistake is not made again. The rules are in **⚙ → Skills** ([Settings](07-settings.md#skills)); **/clear-learned-skill** clears them (a copy is kept).

Inside an approved plan it is different: only the failed step is written again, and the steps before it stay ([Asking](05-asking.md#building-something-in-several-steps)).

## When there is no answer

If every attempt stops, the pane says **✗ No answer: all 3 attempts stopped at a failed script…**, lists each attempt's error and what was undone — the scene is as it was before the question.

![No answer: what each of the three attempts failed at, and that the model is as it was (shown in Revit)](../../revit/manual/images/no-answer.png)

A question also stops early:

- **■ Stopped after attempt 2: the script failed the same way …** — the same failure again and no new rule was found.
- **■ Stopped: the question took more than 5 minutes.** — the limit is **Time per question** in **Settings** › **Agent**; the time the cards wait for you, Fix the skill takes and a picture renders is not counted.
- **■ Stopped: the attempt reached 40 tool calls.** — the model kept calling tools without coming to an answer. The rows of calls whose result had not come yet show **–**. Ask for less at a time, or choose a larger model.
- **■ Stopped: … failed 3 times in a row (last error: …).** — one of the add-in's own tools (not a script) got an argument it could not use three times running, for example the name of an object that does not exist. Fix the skill is only for scripts; ask again with the exact name.
- **■ Not asked again: the rule was rejected and you chose to stop.**

The failed script's **✗** is a button: click it to run Fix the skill yourself. When it saved a rule, **Ask again** undoes the attempt's changes (you approve it) and asks the question again.

## Settings

In **⚙ → Agent** ([Settings](07-settings.md#agent)): **Attempts per question** (1–5, default 3), **Fix the skill automatically** (off = the next attempt starts at once without looking for a rule; the ✗ still fixes), **Fix the skill steps** (the test scripts the fix may run) and the **Fix the skill request**.

> **Built with the SDK** — skills are the SDK's `SKILL.md` skills, loaded by the agent when a task needs them (`load_skill`); the fix runs as a second SDK session with its own instructions, and the undo uses the add-in's record of each change it made. See [Skills guide](../../../SKILLS-GUIDE.md).
