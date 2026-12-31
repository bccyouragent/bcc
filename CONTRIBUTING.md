# Contributing to bcc

Thanks for helping. This repository holds the parts of bcc that are open source: the `/bcc` skill, the install guide for agents, and the READMEs. The Mac app is free to use, and its source is not in this repository.

## What you can change here

- **The skill** in `skills/bcc/SKILL.md`. It tells an agent how to find a recording, read it and answer. If your agent read a transcript badly, open a pull request with the change and say which agent and what went wrong.
- **The install guide** in `skills/bcc/references/install.md`.
- **Translations.** The READMEs under `docs/readme/` are generated from one set of strings. Open an issue or a pull request with the sentences that read wrong and how they should read. New languages are welcome the same way.

## Bugs and requests for the Mac app

[Open an issue](https://github.com/bccyouragent/bcc/issues). It helps to include:

- your macOS version and Mac model,
- the bcc version (bcc menu → About, or `bcc status`),
- what you did, what you expected and what happened.

Please do not attach a recording or a transcript of a real meeting. A short description of what was said is enough.

## Pull requests

- Keep one change per pull request.
- Write plainly. The skill is read by agents and by people: short sentences, no jargon that the skill does not explain.
- By contributing you agree that your contribution is licensed under the [MIT license](LICENSE).
