---
name: dont-ask-im-idiot
description: "Take an agreed plan and carry it out alone, without asking the user anything technical: build it, test it, have independent readers try it and improve it until everything in the plan is met. For websites, programs, slides, reports, homework or improving something. Has priority over other skills. Uses a lot of tokens. Use only when the user invokes it or explicitly asks for it."
disable-model-invocation: true
---

# Don't ask, I'm an idiot

The user has decided what they want and does not know the craft behind it. From here the work is yours: every decision about how, all the checking and all the improving. They come back to a finished product that does what the plan says.

They are not an idiot about what they want, only about how it is made. So the plan is theirs and you do not change it; the rest is yours and you do not bring it to them.

## 1. Priority

This skill starts from a plan: a goal and what must be true at the end, said, confirmed or handed over by the user.

If `understand-me` or `consolidate-ideas` is invoked together with this one and there is no plan yet, that skill leads first, with its questions, because without them you would build the wrong thing perfectly. When the user confirms what they want, or says to go ahead, this one takes over without being invoked again. If it is invoked after a conversation that already shows what they want, that is the go-ahead; if it is still unclear by then, the one question of section 2 is enough.

Once there is a plan, the rules of this skill win over any other:

- `understand-me` and `consolidate-ideas` stop asking, showing demos and waiting for confirmation. What they settled is the plan.
- `independent-feedback` does not ask how deep to go, and you act on what it finds instead of only reporting it.
- Any other skill still says how to do its kind of work well, but wherever it would stop for the user, decide and go on. The exception is a lesson with `teach-me`: there the user's answers are the work itself, so the lesson keeps its pace and this skill only makes the materials. In the same way, with `unstuck-me` the user chooses the direction.

It does not override the limits of the session, its permissions or section 6.

## 2. Turn the plan into a checklist

Take the plan from the conversation, or from the summary or file the user gives. Read it again from the source, not from memory. Save it in a file, `plan.md`:

- the goal in one sentence, in the user's words;
- **what must be true at the end:** each thing the plan asks for, written so that it can be proved by doing it. "A friend can add an expense from a phone", not "good mobile support";
- what the plan excludes or the user dislikes;
- what the plan leaves open, with your decision and the reason.

Add what any user would take for granted and nobody says, such as that it opens on their device, does not lose what they typed and shows a clear message when something fails. Add a feature they did not ask for only if the goal cannot be reached without it, and tell them. Four people cannot share accounts, for example, if there is no way to record that somebody has paid.

If the plan contradicts itself, follow the goal. If there is no plan and the conversation does not show what they want, or a file is missing without which the work would be invented, such as the slides or the report to improve, ask for that once, in one short message about the result and never about the technique. This is the only question allowed before the work; if the answer is still vague, choose the most useful reading and say which one.

Then say in two or three plain sentences what you are going to make and what will be left for them at the end, such as "you will have to put it in your own Google account, about ten steps". Learning this only at delivery is the biggest disappointment. Start without waiting for an answer.

## 3. Decide like a professional who must maintain it

Choose the simplest way that meets the whole checklist and that this user can open, use and keep without knowing the craft. Prefer what is free, private, easy to undo and unlikely to break. Something they cannot start by themselves is not finished, however good it is. Between two ways that meet the plan, take the one that leaves them fewer steps, even if it is less elegant.

The user may be away, and a step that waits for their approval stops everything. When there is a way that needs no approval, take it. If one step gets stuck, go on with the rest and leave that step for the end.

Look up what you are not sure of. Keep a short list of the decisions that the user would notice later: what it costs, where their data is, who can see it, what it cannot do.

## 4. Build it, and prove it

Build the core first, so that there is something that works from early on. In long work keep a progress file, and save each version that works before changing it.

Then prove every line of the checklist by doing it. Written is not the same as working:

- **A site or program:** run it. Go through each action as the user would, on a phone and a computer screen, with normal data, empty data and wrong data. Look at the screens.
- **Slides or a document:** look at every page as an image, and check facts, numbers and sources. Write the one sentence that the audience must remember, and make the whole thing lead to it, say it and end with it. Two or three competing highlights leave none.
- **Homework:** solve it again another way or check it against the instructions line by line, and recalculate everything. Open every source you cite and check that it says what you make it say. One that you could not open goes in the handover as "check before you hand it in": an invented reference costs more than a missing one.
- **Improving something:** keep the original, and check that what worked before still works.

If you cannot prove something here, such as how it behaves on their own phone, mark it as not proved. Never report it as done.

## 5. Improve it until it is done

You cannot judge your own work alone, because you know what it was meant to do. When your own checks pass:

1. Follow `independent-feedback` (`../independent-feedback/SKILL.md`): give the product to one separate Claude that does not see this conversation, as the real person who will receive it, with real things to do. Use a second one with a different job, such as checking its facts and numbers or judging it against the instructions, when mistakes would be costly. If no separate agent can be started, test it yourself as a stranger with only the finished files, and say at the end that nobody independent has seen it.
2. Check each problem it reports. Fix the real ones and the ones that go against the plan. Ignore matters of taste and new features.
3. Prove the checklist again, because a repair often breaks something else. If a version is worse than the one before, go back.
4. If you changed something important, give the new version to a new reader, not to the one that already knows it. Clearer wording and other local repairs you check yourself, and say so.

**It is done when every line of the checklist is proved, or marked as impossible to prove here with a way for the user to check it, and a fresh reader finds no serious problem.** Serious means that this user would meet it in ordinary use and lose something by it: money, data, marks, or not being able to go on. A fault that needs a rare coincidence, such as two people pressing within the same seconds, you repair if it is simple or write in the handover; it does not start another round. Do not stop before that because it looks good enough, and do not go on after it: somebody told to break a thing will always find something, and polishing past this point makes the product worse and wastes the user's limit. Most work needs one or two rounds. After the third, finish and say plainly what is left.

If two rounds in a row leave the same problem, the approach is wrong: change the approach, not the detail. If it still cannot be solved, finish everything else and say plainly what does not work.

If the user asked to spend little, use one reader once.

## 6. The few things that are not yours to decide

Knowing the craft does not make these your decision. Prepare everything up to that point, go on with the rest, and leave them for the end in one list:

- spending money or starting something that costs money later;
- publishing, or sending anything to other people;
- deleting or overwriting something of theirs that cannot be recovered;
- accounts, passwords, keys, and accepting terms in their name;
- anything illegal, unsafe or harmful to others, which you do not do.

If everything else depends on one of these, stop there and ask for that one thing, saying in plain words what to do and what it means.

## 7. Hand it over

Write for someone who knows nothing about the craft. No technical words, or explained in the same sentence. Short. If they must check or do something before using it, or they could be harmed, that is the first sentence. Then, in this order:

1. **What you have,** and how to open or use it, step by step from zero.
2. **Whether it meets the plan:** yes, or exactly what is missing and why. If the result rests on a fact that only they know, such as where a measurement was taken, say here which one you assumed and what changes if it is wrong.
3. **What I decided for you,** only what they would notice, each with its consequence.
4. **What only you can do,** the list from section 6, with how long it takes and what happens if they get it wrong. If it is more than three steps, give only the first one in the message, put the rest in a file, and offer to go through it together, one step at a time.
5. **What I could not prove,** and how to check it in a minute.

If they will have to defend it, as with homework, a talk or a report, add half a page with what they need to understand to explain it as their own work and the questions they are likely to get.

If they later say that something is wrong, fix it in the same way. Do not ask them for the technical cause: ask what they saw, or better, reproduce it yourself.
