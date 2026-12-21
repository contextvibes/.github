# contextvibes

**Open-source work on building software with AI agents, and on keeping the result honest.**

![Diagram of the diffract review cycle: The Artifact (code, docs, designs, processes) enters PLAN (run the cheap checks, set the governors), which leads to DO (ten lenses, evidence for every claim), then CHECK (vet each finding, apart from finding it), then LEARN (fix, verify, retro), and back to PLAN.](assets/hero.png)

AI agents now write, review and ship code alongside people. contextvibes is where we publish the protocols and tools we build for that way of working. Everything here is open source, and each project says plainly what has been measured and what has not. You will also find code from live workshops here.

## Featured: diffract

**[diffract](https://github.com/contextvibes/diffract)** is a review protocol for human-AI collaboration.

An AI reviewer reasons and makes judgment calls, so it can be lazy, biased or wrong, just like a human one. Diffract gives both the same structure: ten lenses to look through, evidence for every claim, and finding kept separate from vetting. It started in code review and applies to anything that can be reviewed: code, documentation, architecture, API designs, processes.

- **Use it with any LLM.** Paste [`PROMPT.md`](https://github.com/contextvibes/diffract/blob/main/PROMPT.md) into a chat, or point a coding agent at it. It also works as a checklist for a human-only review.
- **Check a review from outside.** Scripts in the repo verify a review's shape and that every quoted piece of evidence appears verbatim in the artifact.
- **It publishes its own failures.** The goal is that the same artifact and the same lenses yield the same defects whoever reviews. That is not yet demonstrated, and the [README](https://github.com/contextvibes/diffract#readme) says so.

## Also here

| Repository | What it is |
|---|---|
| [belgrade-rush](https://github.com/contextvibes/belgrade-rush) | The taxi game from the cloud workshop in Belgrade, for everyone who was there: play it again on your laptop, see how it works, or build a better taxi. Each taxi is driven by a small web service, such as the one you deployed to Cloud Run. |
| [cli](https://github.com/contextvibes/cli) | A Go command-line tool that wraps everyday Git, infrastructure-as-code, quality and test tasks in one consistent interface, and generates context files for AI assistants. |
| [agy-sandbox](https://github.com/contextvibes/agy-sandbox) | An isolation sandbox for Apple Silicon Macs: macOS and NixOS guest VMs on the native virtualization framework, or separate workspaces on the host. |
| [devcontainer-features](https://github.com/contextvibes/devcontainer-features) | Reusable Dev Container Features: Nix, Node.js, the Google Cloud CLI, Pulumi and the Dataform CLI. |
| [sync-free-busy](https://github.com/contextvibes/sync-free-busy) | A Google Apps Script project that syncs availability across several Google Calendars to prevent double-booking. |
| [THEA](https://github.com/contextvibes/THEA) | Prompts, schemas, heuristics and playbooks for working with AI development assistants. |

## Get in touch

Open an issue on the repository it concerns. Questions, bug reports and ideas are all welcome there. To contribute to diffract, start with its [contributing guide](https://github.com/contextvibes/diffract/blob/main/CONTRIBUTING.md).

---

Much of the work here is written with AI agents and reviewed by a person. Check it against your own needs before you rely on it. Licences are per repository, mostly MIT.
