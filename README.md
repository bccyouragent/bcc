<div align="center">

<img src="docs/assets/banner.png" alt="bcc your agent." width="100%" />

**When the meeting ends, it already knows.**

<p>
  <a href="https://bccyouragent.com"><img src="https://img.shields.io/badge/Download-Apple%20Silicon-131416?style=for-the-badge&logo=apple&logoColor=white" alt="Download for free" /></a>
  <a href="https://bccyouragent.com"><img src="https://img.shields.io/badge/Website-bccyouragent.com-E5503A?style=for-the-badge" alt="bccyouragent.com" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-3DA639?style=for-the-badge" alt="MIT" /></a>
</p>

<p>
  <img src="https://img.shields.io/badge/Claude%20Code-ready-131416?style=flat-square" alt="Claude Code" />
  <img src="https://img.shields.io/badge/Codex-ready-131416?style=flat-square" alt="Codex" />
  <img src="https://img.shields.io/badge/macOS-14%2B-131416?style=flat-square&logo=apple&logoColor=white" alt="macOS 14+" />
  <img src="https://img.shields.io/badge/price-free-E5503A?style=flat-square" alt="Free" />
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

bcc records the room, transcribes it on your Mac, and hands your agent every word. No summary in between.

A Mac menu bar app that records a meeting, transcribes it on your machine and separates the speakers, plus a small open-source skill that teaches your agent to read the result. Like the bcc line on an email, your agent quietly gets a copy of what people said.

<div align="center">
<img src="docs/assets/demo.gif" alt="bcc" width="100%" />
</div>

## Quick start

### 1. Install

Pick whichever fits.

**1.1 Download the app**

<a href="https://bccyouragent.com"><img src="https://img.shields.io/badge/⬇%20Apple%20Silicon-.dmg-131416?style=for-the-badge&logo=apple&logoColor=white" alt="Download for free" /></a>

Open it and setup asks three things: the microphone, your language, and whether to tell your agents. It ends with a real recording, so you see the whole loop once.

**1.2 Add the skill**

```bash
npx skills add bccyouragent/bcc
```

**1.3 Or let your agent set it up**

Paste this into Claude Code or Codex:

```text
Set up bcc for me: https://github.com/bccyouragent/bcc

Read skills/bcc/references/install.md and follow the steps.
```

### 2. One shortcut to record

Press ⌃⌥R from any app. Press it again when the meeting ends. Use any keys you like.

### 3. Your agent already has it

Claude Code and Codex hear about a new transcript in their next message. Nothing to paste. Nothing to type.

```text
/bcc
```

It reads the transcript and tells you what was decided, what is open and who does what, with the time of each point.

## Highlights

| | |
|---|---|
| **One shortcut to record** | Press ⌃⌥R from any app. Press it again when the meeting ends. Use any keys you like. |
| **Transcribed on your Mac** | Whisper runs locally on Apple Silicon, in 100 languages. Audio and text stay in a folder you own. |
| **Knows who said what** | Voices are separated automatically. Name a speaker once and bcc recognizes them next time. |
| **Your agent already has it** | Claude Code and Codex hear about a new transcript in their next message. Nothing to paste. Nothing to type. |
| **Name a voice once** | bcc separates speakers by itself. Put a name on one, and it knows that voice in every meeting after. |
| **Fix a word once** | Product names, people, team slang. Correct one and bcc writes it right from then on. Your agent can teach it too. |
| **Free** | No account, no subscription, no recording limit. The skill is MIT licensed. The Mac app is a separate, free download. Using it on your own stays free. |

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

```mermaid
flowchart LR
    A["⌃⌥R<br/>record"] --> B["Whisper<br/>on your Mac"]
    B --> C["Speakers<br/>separated, named"]
    C --> D["transcript.md<br/>in ~/Meetings"]
    D --> E["One line<br/>in your next message"]
    E --> F["Agent reads it<br/>and answers"]
    F -. "bcc name · bcc word" .-> B
```

"Connect" in the app adds one hook to Claude Code (`~/.claude/settings.json`) or Codex (`~/.codex/hooks.json`). When a transcript is new, the hook adds the file location to your next message, and the agent reads the file on your Mac. A copy of the settings file from before is kept next to it, and "Disconnect" removes the hook. Codex runs a new hook only after you approve it in Codex.

## Gets better every meeting

Tell bcc a name or a word once. It remembers on your Mac and gets the next meeting right by itself.

<img src="docs/assets/dictionary.png" alt="bcc Dictionary" width="100%" />

## Built for your agent, not for a dashboard.

Meeting tools write notes for people to skim. bcc hands the source to the thing that does your work.

| | bcc | Cloud notetakers<br><sub>bots that join your calls</sub> | Summary apps<br><sub>notes written for you</sub> | Voice memos<br><sub>and paste it in yourself</sub> |
|---|:---:|:---:|:---:|:---:|
| Your agent reads the full transcript | **Every word** | Export and paste | Summary only | Paste it yourself |
| Audio never leaves your Mac | **On device** | Uploaded | Uploaded | On device |
| Works in a room, not only on calls | **Any room** | Calls only | Yes | Yes |
| Speakers separated and named | **Automatic** | Yes | No | No |
| No bot in the meeting | **No bot** | A bot joins | No bot | No bot |
| Free | **Free** | Subscription | Subscription | Free |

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
bcc transcribe <audio file> [--language xx] [--speakers N]
bcc name <id|latest> <speaker number> <name>    name a voice; bcc recognizes it next time
bcc title <id|latest> <title>   rename a recording
bcc word "<term>"               teach a word bcc keeps getting wrong
bcc word "<wrong> -> <right>"   fix a word every time it is misheard
bcc words                       print the dictionary
bcc people                      voices bcc recognizes
bcc connect|disconnect claude|codex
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

Name a speaker once and bcc recognizes that voice in later meetings. Fix a misheard word once and it is corrected from then on. Both are kept in plain files on your Mac, and your agent can add to them from the command line.
</details>

<details>
<summary><b>What do I need to run it?</b></summary>

A Mac with Apple Silicon and macOS 14 or later. First setup downloads about 1.5 GB of speech models.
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
