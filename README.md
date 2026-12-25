# MYskills

Skills for Claude. [中文](#中文) · [Español](#español) · [English](#english)

| Skill | |
|---|---|
| [`exam-preparation`](plugins/myskills/skills/exam-preparation/SKILL.md) | Turns your course materials into one connected textbook that teaches the course from zero, then answers your questions about it |

## 中文

**exam-preparation**：把课件、笔记和往年题变成一本从零教起、前后连贯的教材，之后可以在同一个 chat 里随时提问。讲解用你的语言，答题示范用考试的语言。必须有课程资料才能使用。

**安装（Claude 网页或桌面版）**：打开 [Plugins](https://claude.ai/plugins)，点 **Add › Add marketplace**，填 `haokangyang/MYskills`，再安装插件。还需要在 Settings › Capabilities 里打开代码执行和文件创建。

**使用**：给出课件，然后说"帮我准备这门课的考试"。

## Español

**exam-preparation**: convierte tus apuntes, diapositivas y exámenes anteriores en un libro que enseña la asignatura desde cero y con continuidad. Después puedes preguntar lo que quieras en el mismo chat. Explica en tu idioma y da las respuestas modelo en el idioma del examen. Necesita materiales del curso.

**Instalación (Claude web o escritorio)**: abre [Plugins](https://claude.ai/plugins), pulsa **Add › Add marketplace**, escribe `haokangyang/MYskills` e instala el plugin. Activa también la ejecución de código y la creación de archivos en Settings › Capabilities.

**Uso**: adjunta los materiales y escribe «ayúdame a preparar el examen de esta asignatura».

## English

**exam-preparation**: turns your slides, notes and past exams into a textbook that teaches the course from zero, with each chapter building on the last. You can then ask anything in the same chat. It explains in your language and writes model answers in the exam's language. It needs course materials.

**Install (Claude web or desktop)**: open [Plugins](https://claude.ai/plugins), select **Add › Add marketplace**, enter `haokangyang/MYskills` and install the plugin. Also turn on code execution and file creation in Settings › Capabilities.

**Use**: attach your materials and say "help me prepare for this exam".

## Claude Code

```
/plugin marketplace add haokangyang/MYskills
/plugin install myskills@myskills
```

## License

[MIT](LICENSE)
