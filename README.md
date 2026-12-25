# MYskills

Skills for Claude. [中文](#中文) · [Español](#español) · [English](#english)

| Skill | |
|---|---|
| [`exam-preparation`](plugins/myskills/skills/exam-preparation/SKILL.md) | Turns your course materials into one connected textbook that teaches the course from zero, then answers your questions about it |
| [`teach-me`](plugins/myskills/skills/teach-me/SKILL.md) | Teaches you anything in the chat, one small piece at a time, with or without your own materials, and changes the explanation until it works |
| [`consolidate-ideas`](plugins/myskills/skills/consolidate-ideas/SKILL.md) | Draws a solid idea out of a spark or loose thoughts, with questions and criticism, until you see how to do it. Then makes it |
| [`understand-me`](plugins/myskills/skills/understand-me/SKILL.md) | Questions you, and doubts itself, until you both understand a complex task, then makes the product |

## 中文

**exam-preparation**：把课件、笔记和往年题变成一本从零教起、前后连贯的教材，之后可以在同一个 chat 里随时提问。讲解用你的语言，答题示范用考试的语言。必须有课程资料才能使用。

**teach-me**：想学什么都行，有没有资料都可以。它在 chat 里一小块一小块地教，文字讲不清的地方才配图、动画或互动；每一块之后由你选：没懂、自己讲一遍、让它考你，或直接继续。只在输入 `/teach-me` 时启动。

**understand-me**：用于复杂、专业的任务。先让你把想法全部说出来，再一轮轮提问核心问题；你自己也没想清楚的地方，它用例子和对比帮你找到真正想要的，然后用小 demo 核对，直到双方都理解、你也满意，然后才做成品。只在输入 `/understand-me` 时启动。

**consolidate-ideas**：用于还没成形的想法，哪怕只是灵光一闪。它不直接给方案，而是用提问和批判把你的想法勾出来，直到你自己看清想要什么、怎么做、下一步干什么，然后做成品。只在输入 `/consolidate-ideas` 时启动。

**怎么选**：知道要什么，怕 Claude 没懂，用 `understand-me`；想法还没长好，用 `consolidate-ideas`；两个一起打，就先理清想法，再确认要求。

**安装（Claude 网页或桌面版）**：打开 [Plugins](https://claude.ai/plugins)，点 **Add › Add marketplace**，填 `haokangyang/MYskills`，再安装插件。还需要在 Settings › Capabilities 里打开代码执行和文件创建。

**使用**：给出课件，然后说"帮我准备这门课的考试"；或者输入 `/understand-me`，再说你想做什么。

## Español

**exam-preparation**: convierte tus apuntes, diapositivas y exámenes anteriores en un libro que enseña la asignatura desde cero y con continuidad. Después puedes preguntar lo que quieras en el mismo chat. Explica en tu idioma y da las respuestas modelo en el idioma del examen. Necesita materiales del curso.

**teach-me**: para aprender lo que quieras, con materiales propios o sin ellos. Enseña en el chat, por partes pequeñas, y usa dibujos, animaciones o piezas interactivas solo cuando el texto no basta. Después de cada parte eliges: no lo entiendo, lo explico yo, ponme a prueba o seguimos. Se activa únicamente con `/teach-me`.

**understand-me**: para tareas complejas o profesionales. Primero te deja contar toda la idea; después pregunta por rondas lo importante, te ayuda con ejemplos y contrastes a descubrir lo que de verdad quieres y te enseña una pequeña demo, hasta que los dos entendéis lo mismo y estás conforme. Solo entonces hace el producto. Se activa únicamente con `/understand-me`.

**consolidate-ideas**: para ideas sin terminar, aunque sean solo una chispa. No te da un plan: con preguntas y críticas saca la idea de ti, hasta que tú mismo ves qué quieres, cómo hacerlo y cuál es el siguiente paso. Después la lleva a cabo. Se activa únicamente con `/consolidate-ideas`.

**Cuál usar**: si sabes lo que quieres y temes que Claude no te entienda, `understand-me`; si la idea aún está verde, `consolidate-ideas`; con las dos a la vez, primero se aclara la idea y luego el encargo.

**Instalación (Claude web o escritorio)**: abre [Plugins](https://claude.ai/plugins), pulsa **Add › Add marketplace**, escribe `haokangyang/MYskills` e instala el plugin. Activa también la ejecución de código y la creación de archivos en Settings › Capabilities.

**Uso**: adjunta los materiales y escribe «ayúdame a preparar el examen de esta asignatura»; o escribe `/understand-me` y cuenta qué quieres hacer.

## English

**exam-preparation**: turns your slides, notes and past exams into a textbook that teaches the course from zero, with each chapter building on the last. You can then ask anything in the same chat. It explains in your language and writes model answers in the exam's language. It needs course materials.

**teach-me**: to learn anything, with or without your own materials. It teaches in the chat, one small piece at a time, and uses drawings, animations or interactive pieces only when text is not enough. After each piece you choose: I'm lost, I'll explain it, test me, or go on. It starts only with `/teach-me`.

**understand-me**: for complex or professional tasks. It lets you tell the whole idea first, asks what matters in rounds, uses examples and contrasts to help you find what you really want, and shows you a small demo, until you both understand the same thing and you are satisfied. Only then does it make the product. It starts only with `/understand-me`.

**consolidate-ideas**: for unfinished ideas, even a spark. It does not hand you a plan: with questions and criticism it draws the idea out of you, until you see what you want, how to do it and what comes next. Then it makes it. It starts only with `/consolidate-ideas`.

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

## License

[MIT](LICENSE)
