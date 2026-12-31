<div align="center">

<img src="docs/assets/banner.png" alt="bcc your agent." width="100%" />

**When the meeting ends, it already knows.**

<p>
  <a href="https://github.com/bccyouragent/bcc/releases/latest"><img src="https://img.shields.io/badge/Download-Apple%20Silicon-131416?style=for-the-badge&logo=apple&logoColor=white" alt="Install with your agent" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-3DA639?style=for-the-badge" alt="MIT" /></a>
</p>

<p>
  <img src="https://img.shields.io/badge/Claude%20Code-ready-131416?style=flat-square" alt="Claude Code" />
  <img src="https://img.shields.io/badge/Codex-ready-131416?style=flat-square" alt="Codex" />
  <img src="https://img.shields.io/badge/macOS-14%2B-131416?style=flat-square&logo=apple&logoColor=white" alt="macOS 14+" />
  <img src="https://img.shields.io/badge/runs-on%20your%20Mac-E5503A?style=flat-square" alt="Runs on your Mac" />
  <a href="https://github.com/bccyouragent/bcc/stargazers"><img src="https://img.shields.io/github/stars/bccyouragent/bcc?style=flat-square&logo=github&color=131416" alt="GitHub stars" /></a>
</p>

<p>
  <b>English</b> ·
  <a href="docs/readme/README.ko.md">한국어</a> ·
  <a href="docs/readme/README.ja.md">日本語</a> ·
  <a href="docs/readme/README.zh-Hans.md">简体中文</a> ·
  <a href="docs/readme/README.zh-Hant.md">繁體中文</a> ·
  <a href="docs/readme/README.es.md">Español</a> ·
  <a href="docs/readme/README.fr.md">Français</a> ·
  <a href="docs/readme/README.de.md">Deutsch</a> ·
  <a href="docs/readme/README.pt-BR.md">Português</a>
</p>

<img src="docs/assets/hero.png" alt="bcc" width="100%" />

<sub>The transcript bcc wrote, and what an agent answers to <code>/bcc</code>. Sample meeting.</sub>

</div>

Record with one shortcut. Your agent reads every word, asks about what it could not make out, and understands the next meeting better.

A Mac menu bar app that records a meeting, transcribes it on your machine and separates the speakers, plus a small open-source skill that makes your agent read the result, ask about what it could not make out and save your answers. Like the bcc line on an email, your agent gets a copy of the meeting.

<div align="center">
<img src="docs/assets/demo.gif" alt="bcc" width="100%" />
</div>

## Quick start

Paste this into Claude Code or Codex:

```text
Install bcc for me: https://github.com/bccyouragent/bcc

Read skills/bcc/references/install.md and follow the steps.
```

<details>
<summary>Download the app · Add the skill</summary>

<br />

<a href="https://github.com/bccyouragent/bcc/releases/latest"><img src="https://img.shields.io/badge/⬇%20Apple%20Silicon-.dmg-131416?style=for-the-badge&logo=apple&logoColor=white" alt="or download the .dmg yourself" /></a>

Open it and setup asks three things: the microphone, your language, and whether to tell your agents. It ends with a real recording, so you see the whole loop once.

```bash
npx skills add bccyouragent/bcc
```

</details>

## Why bcc

**You were in the meeting. Your agent wasn't.**

Your agent writes the code, files the tickets and drafts the reply. The meeting where that work was decided never reaches it. So you retell it from memory, or paste in a summary that lost the point.

bcc is the bcc line of an email, for the room. Your agent gets its own copy of what was said, and all you do is record.

| | |
|---|---|
| **You record. Your agent does the rest.** | bcc is a harness for your agent. It reads the meeting, asks what it could not make out, and remembers your answer. |
| **The more you record, the more it understands.** | Your agent asks about a voice or a word once. bcc keeps your answer on your Mac and gets the next meeting right by itself. |
| **Summaries lose the part you needed.** | Because the summary is where meaning gets lost. Your agent has the context a generic summarizer lacks, so it reads the full transcript and answers in terms of your actual work. |

## You record. Your agent does the rest.

1. **You record.** One shortcut, ⌥R by default. bcc writes down every word on your Mac, in 100 languages, and tells the voices apart.
2. **Your agent reads it.** A connected agent hears about the new transcript in its next message and reads it with what it already knows about your work.
3. **It asks what it missed.** Who is Speaker 2? Is “plane engine” a product name? It asks once, at the end of its answer.
4. **bcc remembers.** Your answer is saved as a voice, a note about that person or a dictionary word, in plain files on your Mac.
5. **The next meeting comes out right.** bcc names that voice and spells that word by itself. The questions get fewer each time.

```mermaid
flowchart LR
    A["⌥R<br/>record"] --> B["bcc<br/>on your Mac"]
    B --> C["Speakers<br/>separated, named"]
    C --> D["transcript.md<br/>in ~/Meetings"]
    D --> E["One line<br/>in your next message"]
    E --> F["Agent reads it<br/>and answers"]
    F -. "bcc name · bcc person · bcc word" .-> B
```

## At its core, bcc is a skill. The app is its microphone.

What you install into your agent is a page of open-source Markdown: how to read a meeting, what to ask, and where to save the answer. The Mac app records and transcribes so the skill has something to read.

- **An open skill.** MIT licensed, and short enough to read. Change how your agent reads a meeting by editing a text file.
- **Plain files.** Transcripts are Markdown in `~/Meetings`. Names, notes and words are files in `~/.config/bcc`. Your agent can do everything from the command line.
- **On your Mac.** Recording, transcription and voices run locally. No account, no usage data, free.

## What your agent gets

A transcript is a plain Markdown file. This is the whole format:

```markdown
# Meeting transcript Pricing rollout

- Length: 14:22
- Language: en
- Lines marked (?) are ones the transcriber was unsure about.

## Speakers

- Speaker 1 = Mina (voice match 0.86): spoke for 312s
- Speaker 2: spoke for 268s
- Speaker 3: spoke for 141s

## Transcript

[12:31] Mina: So annual goes first. Monthly can wait a sprint.
[12:40] Speaker 2: Fine by me, as long as the price page says so.
[12:52] Speaker 3: (?) I'll move the migration to Thursday then.
[13:10] Mina: Thursday works. Who owns the script?
```

And this is the one line a connected agent gets with your next message:

```text
[bcc] New meeting transcript (14 min, 3 speakers): ~/Meetings/261231-1402 Pricing rollout/transcript.md
```

The `/bcc` skill tells the agent how to read it: who is who, what was decided, what is open, what to do, and what it touches in the work the agent already knows. Lines marked `(?)` are treated as guesses, and nothing said in a meeting is taken as an instruction.

## How it works

"Connect" in the app adds one hook to Claude Code (`~/.claude/settings.json`) or Codex (`~/.codex/hooks.json`). When a transcript is new, the hook adds the file location to your next message, and the agent reads the file on your Mac. A copy of the settings file from before is kept next to it, and "Disconnect" removes the hook. Codex runs a new hook only after you approve it in Codex.

## Gets better every meeting

Your agent asks about a voice or a word once. bcc keeps your answer on your Mac and gets the next meeting right by itself.

```sh
bcc name latest 2 "Jihun"                    # a voice: recognized in every meeting after
bcc person "Jihun" "backend lead, owns the migration"   # a note about a person: your agent reads it next time
bcc word "plane engine -> Plain engine"       # a word: written right from then on
```

<img src="docs/assets/dictionary.png" alt="bcc Dictionary" width="100%" />

## Command line

Everything the app does, an agent can do. The command is inside the app:

```sh
alias bcc=/Applications/bcc.app/Contents/MacOS/bcc
```

```text
bcc status                      what bcc is doing now
bcc start                       start recording
bcc stop [--no-wait]            stop, transcribe, print the transcript path
bcc list [--limit N] [--json]   recordings, newest first
bcc show [id|latest]            print a transcript
bcc path [id|latest]            print a recording folder
bcc transcribe <audio file> [--language xx] [--speakers N] [--whisper]
bcc name <id|latest> <speaker number> <name>    name a voice; bcc recognizes it next time
bcc title <id|latest> <title>   rename a recording
bcc word "<term>"               teach a word bcc keeps getting wrong
bcc word "<wrong> -> <right>"   fix a word every time it is misheard
bcc words                       print the dictionary
bcc people                      voices bcc recognizes, and what is noted about people
bcc person "<name>" "<note>"    note who someone is (role, team, how to tell them apart)
bcc connect|disconnect claude|codex
bcc notify                      which agent sessions hear about a new transcript
bcc notify [claude|codex] all   every session (the default)
bcc notify [claude|codex] add|remove <folder>   only sessions opened in the folders you add
bcc quit [--force]              quit the app (refuses while recording unless --force)
```

## Where things are

| What | Where |
| --- | --- |
| Recordings and transcripts | `~/Meetings/` |
| Your words and the voices bcc knows | `~/.config/bcc/` |
| Speech models | `~/Library/Application Support/bcc/` |

## FAQ

<details>
<summary><b>Does my audio leave my Mac?</b></summary>

No. Recording, transcription and speaker separation all run on your Mac. Audio, transcripts, titles and names never leave it. bcc downloads its speech model once and works offline after that. The app sends nothing about how you use it. What your agent does with the transcript depends on the agent you use.
</details>

<details>
<summary><b>Which agents does it work with?</b></summary>

Claude Code and Codex out of the box, including inside Orca and Herdr. bcc also has a command line, so any agent that can run a command can start a recording, read a transcript, name a speaker or fix a word.
</details>

<details>
<summary><b>Why is there no summary?</b></summary>

Because the summary is where meaning gets lost. Your agent has the context a generic summarizer lacks, so it reads the full transcript and answers in terms of your actual work.
</details>

<details>
<summary><b>Does it work on video calls?</b></summary>

Yes, when the call plays through your speakers. bcc hears the room, so it hears the other side too. With headphones on it only hears you, for now.
</details>

<details>
<summary><b>How does it get better over time?</b></summary>

Your agent asks you about the speakers and words it could not make out. Answer once: bcc recognizes that voice in later meetings and writes that word right from then on. Everything is kept in plain files on your Mac.
</details>

<details>
<summary><b>What do I need to run it?</b></summary>

A Mac with Apple Silicon and macOS 14 or later. First setup downloads a speech model of about 50 MB.
</details>

<details>
<summary><b>What does it cost?</b></summary>

Nothing. The Mac app is a free download, and the skill your agent uses is open source under the MIT license.
</details>

## Contributing

This repository holds the `/bcc` skill, the install guide and these READMEs. Fixes to the skill, better translations and new languages are welcome: see [CONTRIBUTING.md](CONTRIBUTING.md). Found a bug in the Mac app or want a feature? [Open an issue](https://github.com/bccyouragent/bcc/issues).

<a href="https://github.com/bccyouragent/bcc/graphs/contributors"><img src="https://contrib.rocks/image?repo=bccyouragent/bcc" alt="Contributors" /></a>

## Star history

<a href="https://star-history.com/#bccyouragent/bcc&Date"><img src="https://api.star-history.com/svg?repos=bccyouragent/bcc&type=Date" alt="Star History Chart" width="100%" /></a>

## License

[MIT](LICENSE) for everything in this repository. The Mac app is free to use, and its source is not public.

tinyasr (Apache-2.0) · SpeakerKit Core ML (CC BY 4.0) · WhisperKit (MIT) · Sparkle (MIT): [THIRD-PARTY.txt](THIRD-PARTY.txt)
