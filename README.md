# MYskills

Seven skills for [Claude](https://claude.ai). A skill is a set of instructions that Claude follows for one kind of work, so that you do not have to explain it every time. You install them once and get all seven.

The instructions are in English; Claude answers in your own language.

| If you want to... | Type |
|---|---|
| **Prepare an exam.** Turns your slides, notes and past exams into one textbook that teaches the course from zero, then answers your questions | `/exam-preparation` |
| **Learn anything.** Teaches in the chat, one small piece at a time, and changes the explanation until it works | `/teach-me` |
| **Work out an idea you do not have clear yet.** Asks and criticises until you see what you want and how to do it, then makes it | `/consolidate-ideas` |
| **Get going again when you are stuck halfway.** Looks at what you have, finds why it is stuck and gives you a few very different directions; the work stays yours | `/unstuck-me` |
| **Get a complex task done right.** You know what you want; it makes sure that Claude has understood it before starting | `/understand-me` |
| **Have the plan done for you.** You agreed what you want but do not know how it is made; it decides, builds, tests and improves alone until the plan is met | `/dont-ask-im-idiot` |
| **Know if your work is good.** Separate Claudes read it as your teacher or client would, and tell you what fails | `/independent-feedback` |

## Install

On a computer, in the Claude website or desktop app:

1. Open [claude.ai/plugins](https://claude.ai/plugins).
2. Select **Add › Add marketplace** and enter `haokangyang/MYskills`.
3. Find **Myskills** and install it. All seven skills come with it.
4. In **Settings › Capabilities**, turn on code execution and file creation. Claude needs it to make files such as PDFs.

To check that it worked, type `/teach-me` in a new chat: it should appear in the list.

If you use Claude through a company or university, an administrator may have to allow it.

## Try it

- `/teach-me` How do noise-cancelling headphones work?
- Attach your slides and past exams, then: "Help me prepare for this exam"
- `/consolidate-ideas` I want to do a presentation about the environment
- `/understand-me` I need a sales report for a restaurant
- Attach something half done, or just describe it, then: `/unstuck-me`
- When the plan is clear, in the same chat: `/dont-ask-im-idiot`
- Attach your finished work, then: `/independent-feedback` My teacher will read this

## Good to know

- **Usage.** These skills do long, careful work, so they use up your Claude limit faster than a normal question. The heaviest are `dont-ask-im-idiot`, which works until everything is met, `exam-preparation`, which writes a whole book, and `independent-feedback`, which asks first how deep to go.
- **exam-preparation** needs your course materials. Model answers are written in the language of the exam. It is the only one that can also start without its command, when you ask for help with an exam.
- **teach-me** works with or without your own materials. After each piece you choose: I'm lost, I'll explain it, test me, or go on.
- **consolidate-ideas and understand-me** can be used together: type both commands. The idea is worked out first, and then the details of the task.
- **From idea to product:** `/consolidate-ideas`, then `/understand-me`, then `/dont-ask-im-idiot`. It stops asking you about the technique, but not about money, publishing, deleting or your accounts.
- **unstuck-me** gives inspiration only. It does not change your file or make the next part.
- **independent-feedback** does not change your work, and its readers are not real people. It is good at finding what is unclear or wrong, not at predicting your mark.

## Claude Code

Only if you use Claude in the terminal:

```
/plugin marketplace add haokangyang/MYskills
/plugin install myskills@myskills
```

## Credits

`understand-me` and `consolidate-ideas` were written from scratch, with ideas from:

- Skills: [grilling](https://github.com/mattpocock/skills) by Matt Pocock, [brainstorming](https://github.com/obra/superpowers) from Superpowers, [office-hours](https://github.com/garrytan/gstack) from gstack, [advanced elicitation](https://github.com/bmad-code-org/BMAD-METHOD) from BMAD and [discovery-interview](https://github.com/parcadei/Continuous-Claude-v3).
- Research: [DiscoverLLM](https://arxiv.org/abs/2602.03429) on wishes that are not formed yet, [criteria drift](https://arxiv.org/abs/2404.12272), [generative task elicitation](https://arxiv.org/abs/2310.11589), [active task disambiguation](https://proceedings.iclr.cc/paper_files/paper/2025/file/5e07476b6bd2497e1fbd11b8f0b2de3c-Paper-Conference.pdf), [the construction of preference](https://scholarsbank.uoregon.edu/items/8bfbe1ef-a008-470a-a730-625bfc00c192), [criticism in group creativity](https://escholarship.org/uc/item/4k70n7v8), [parallel prototyping](https://hci.stanford.edu/publications/2010/parallel-prototyping/ParallelPrototyping2010-submitted.pdf) and [AI ideas and diversity](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC11244532/).

`independent-feedback` draws on [CheckEval](https://arxiv.org/abs/2403.18771) and [TICK](https://arxiv.org/abs/2410.03608) on questions instead of marks, [DIAGPaper](https://arxiv.org/abs/2601.07611) on checking and ranking criticism, and studies of the limits of [AI reviewers](https://arxiv.org/abs/2605.20668) and [simulated users](https://arxiv.org/abs/2605.18302).

`unstuck-me` takes the idea of naming the obvious ideas first from [brainstorming](https://github.com/jwynia/agent-skills) by jwynia, and draws on research on [when inspiration helps designers](https://codesign.berkeley.edu/pdfs/papers/kwon-inspirationalstimuli-desstudies.pdf) and on [how alike AI ideas are](https://arxiv.org/abs/2402.01727).

## License

[MIT](LICENSE)
