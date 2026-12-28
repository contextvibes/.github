# contextvibes

**ContextVibes helps people who build with AI keep their own judgement.**

AI can write the code. You still have to decide what to build, and see when the AI is wrong. Here you find a way to practise that, and tools that help with parts of it. Everything here is open source, and we say plainly what has been measured and what has not.

## The Thinking Loop

Eight questions to work through with an AI. Your own part is in the middle: start with your own view, find something to disagree with, and end with a conclusion you can explain yourself.

<img src="assets/thinking-loop.png" width="540" alt="A metro map titled: Is the thinking still mine? AI works for me. I don't work for AI. Eight questions are stations on a loop, clockwise: reframe, find out, options, see, test, decide, try, learn. Each has a line to one central station, My part: start with my own view, find something to disagree with, end with a conclusion I can explain myself.">

*The map shows one person's own set of tools. An image model, Nano Banana Pro, drew it.*

| Question | What helps |
|---|---|
| 1. **Reframe:** what is the real problem? | No public tool yet |
| 2. **Find out:** what do we know, or only assume? | The deep research mode of your AI assistant |
| 3. **Options:** what else could we do? | No fixed tool yet |
| 4. **See:** how does it fit together? | [depict](https://github.com/contextvibes/depict) |
| 5. **Test:** is it right, and what's missing? | [diffract](https://github.com/contextvibes/diffract), and the [Elephant-Goldfish Model](https://github.com/google/elephant-goldfish-model) by others |
| 6. **Decide:** what do we choose, and give up? | No public tool yet |
| 7. **Try:** does it work in practice? | No fixed tool yet |
| 8. **Learn:** what do we keep, change or drop? | No public tool yet |

**We have not tested the loop as a whole.** To try it, write down your own view before you ask an AI about something that matters. Then start with the question you usually skip.

## The tools

### diffract

![Diagram of the diffract review cycle: The Artifact (code, docs, designs, processes) enters PLAN (run the cheap checks, set the governors), which leads to DO (ten lenses, evidence for every claim), then CHECK (vet each finding, apart from finding it), then LEARN (fix, verify, retro), and back to PLAN.](assets/hero.png)

**[diffract](https://github.com/contextvibes/diffract)** is a review protocol for human-AI collaboration.

An AI reviewer reasons and makes judgment calls, so it can be lazy, biased or wrong, just like a human one. Diffract gives both the same structure: ten lenses to look through, evidence for every claim, and finding kept separate from vetting. It started in code review and applies to anything that can be reviewed: code, documentation, architecture, API designs, processes.

- **Use it with any LLM.** Paste [`PROMPT.md`](https://github.com/contextvibes/diffract/blob/main/PROMPT.md) into a chat, or point a coding agent at it. It also works as a checklist for a human-only review.
- **Check a review from outside.** Scripts in the repo verify a review's shape and that every quoted piece of evidence appears verbatim in the artifact.
- **It publishes its own failures.** The goal is that the same artifact and the same lenses yield the same defects whoever reviews. That is not yet demonstrated, and the [README](https://github.com/contextvibes/diffract#readme) says so.

### depict

**[depict](https://github.com/contextvibes/depict)** is one prompt that helps an AI draw diagrams you can act on and disagree with. Paste it into a chat together with your text. You get the diagram, a list to check it against, and a prompt for an image model if you want a version with more finish.

## Built this way

**[belgrade-rush](https://github.com/contextvibes/belgrade-rush)** is the taxi game from the cloud workshop in Belgrade. AI wrote all of the code. The person's work was deciding what to build and why. You can play it again on your laptop, see how it works, or build a better taxi.

## Other code

| Repository | What it is |
|---|---|
| [cli](https://github.com/contextvibes/cli) | A Go command-line tool that wraps everyday Git, infrastructure-as-code, quality and test tasks in one consistent interface, and generates context files for AI assistants. |
| [agy-sandbox](https://github.com/contextvibes/agy-sandbox) | An isolation sandbox for Apple Silicon Macs: macOS and NixOS guest VMs on the native virtualization framework, or separate workspaces on the host. |
| [devcontainer-features](https://github.com/contextvibes/devcontainer-features) | Reusable Dev Container Features: Nix, Node.js, the Google Cloud CLI, Pulumi and the Dataform CLI. |
| [sync-free-busy](https://github.com/contextvibes/sync-free-busy) | A Google Apps Script project that syncs availability across several Google Calendars to prevent double-booking. |
| [THEA](https://github.com/contextvibes/THEA) | Prompts, schemas, heuristics and playbooks for working with AI development assistants. |

## Get in touch

Open an issue on the repository it concerns. Questions, bug reports and ideas are all welcome there. To contribute to diffract, start with its [contributing guide](https://github.com/contextvibes/diffract/blob/main/CONTRIBUTING.md).

---

Much of the work here is written with AI agents and reviewed by a person. Check it against your own needs before you rely on it. Licences are per repository, mostly MIT.
