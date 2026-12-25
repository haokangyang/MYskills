# MYskills

Skills for Claude. The instructions are in English; Claude answers in your own language.

| Skill | |
|---|---|
| [`exam-preparation`](plugins/myskills/skills/exam-preparation/SKILL.md) | Turns your course materials into one connected textbook that teaches the course from zero, then answers your questions about it |
| [`teach-me`](plugins/myskills/skills/teach-me/SKILL.md) | Teaches you anything in the chat, one small piece at a time, with or without your own materials, and changes the explanation until it works |
| [`consolidate-ideas`](plugins/myskills/skills/consolidate-ideas/SKILL.md) | Draws a solid idea out of a spark or loose thoughts, with questions and criticism, until you see how to do it. Then makes it |
| [`understand-me`](plugins/myskills/skills/understand-me/SKILL.md) | Questions you, and doubts itself, until you both understand a complex task, then makes the product |
| [`independent-feedback`](plugins/myskills/skills/independent-feedback/SKILL.md) | Separate Claudes, which have not seen your conversation, test your work as your teacher, user or client would and tell you what fails. Uses a lot of tokens |

**exam-preparation**: turns your slides, notes and past exams into a textbook that teaches the course from zero, with each chapter building on the last. You can then ask anything in the same chat. It explains in your language and writes model answers in the exam's language. It needs course materials.

**teach-me**: to learn anything, with or without your own materials. It teaches in the chat, one small piece at a time, and uses drawings, animations or interactive pieces only when text is not enough. After each piece you choose: I'm lost, I'll explain it, test me, or go on. It starts only with `/teach-me`.

**understand-me**: for complex or professional tasks. It lets you tell the whole idea first, asks what matters in rounds, uses examples and contrasts to help you find what you really want, and shows you a small demo, until you both understand the same thing and you are satisfied. Only then does it make the product. It starts only with `/understand-me`.

**consolidate-ideas**: for unfinished ideas, even a spark. It does not hand you a plan: with questions and criticism it draws the idea out of you, until you see what you want, how to do it and what comes next. Then it makes it. It starts only with `/consolidate-ideas`.

**independent-feedback**: for finished work, such as homework, slides or a web page. You choose how deep to go, from one to three separate Claudes that know nothing about how it was made. Each has a different job: to use it as the real person would, to judge it against the standard, or to try to break its content. You get the real problems, checked and in order; it does not change your work. It uses a lot of tokens and starts only with `/independent-feedback`.

**Which one**: if you know what you want and fear that Claude has not understood, `understand-me`; if the idea is still raw, `consolidate-ideas`; with both, the idea is cleared up first and then the task.

**Install (Claude web or desktop)**: open [Plugins](https://claude.ai/plugins), select **Add › Add marketplace**, enter `haokangyang/MYskills` and install the plugin. Also turn on code execution and file creation in Settings › Capabilities.

**Use**: attach your materials and say "help me prepare for this exam"; or type `/understand-me` and say what you want to make.

## Claude Code

```
/plugin marketplace add haokangyang/MYskills
/plugin install myskills@myskills
```

## Credits

`understand-me` and `consolidate-ideas` were written from scratch, with ideas from:

- Skills: [grilling](https://github.com/mattpocock/skills) by Matt Pocock, [brainstorming](https://github.com/obra/superpowers) from Superpowers, [office-hours](https://github.com/garrytan/gstack) from gstack, [advanced elicitation](https://github.com/bmad-code-org/BMAD-METHOD) from BMAD and [discovery-interview](https://github.com/parcadei/Continuous-Claude-v3).
- Research: [DiscoverLLM](https://arxiv.org/abs/2602.03429) on wishes that are not formed yet, [criteria drift](https://arxiv.org/abs/2404.12272), [generative task elicitation](https://arxiv.org/abs/2310.11589), [active task disambiguation](https://proceedings.iclr.cc/paper_files/paper/2025/file/5e07476b6bd2497e1fbd11b8f0b2de3c-Paper-Conference.pdf), [the construction of preference](https://scholarsbank.uoregon.edu/items/8bfbe1ef-a008-470a-a730-625bfc00c192), [criticism in group creativity](https://escholarship.org/uc/item/4k70n7v8), [parallel prototyping](https://hci.stanford.edu/publications/2010/parallel-prototyping/ParallelPrototyping2010-submitted.pdf) and [AI ideas and diversity](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC11244532/).

`independent-feedback` draws on [CheckEval](https://arxiv.org/abs/2403.18771) and [TICK](https://arxiv.org/abs/2410.03608) on questions instead of marks, [DIAGPaper](https://arxiv.org/abs/2601.07611) on checking and ranking criticism, and studies of the limits of [AI reviewers](https://arxiv.org/abs/2605.20668) and [simulated users](https://arxiv.org/abs/2605.18302).

## License

[MIT](LICENSE)
