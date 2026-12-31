<div align="center">

<img src="docs/assets/banner.png" alt="bcc your agent. When the meeting ends, it already knows." width="100%" />

**Record a meeting on your Mac. When it ends, your agent already has every word.**

<p>
  <a href="https://bccyouragent.com"><img src="https://img.shields.io/badge/Download-Apple%20Silicon-131416?style=for-the-badge&logo=apple&logoColor=white" alt="Download for Apple Silicon" /></a>
  <a href="https://bccyouragent.com"><img src="https://img.shields.io/badge/Website-bccyouragent.com-E5503A?style=for-the-badge" alt="Website" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-3DA639?style=for-the-badge" alt="MIT license" /></a>
</p>

<p>
  <img src="https://img.shields.io/badge/Claude%20Code-ready-131416?style=flat-square" alt="Works with Claude Code" />
  <img src="https://img.shields.io/badge/Codex-ready-131416?style=flat-square" alt="Works with Codex" />
  <img src="https://img.shields.io/badge/macOS-14%2B-131416?style=flat-square&logo=apple&logoColor=white" alt="macOS 14 or later" />
  <img src="https://img.shields.io/badge/price-free-E5503A?style=flat-square" alt="Free" />
  <img src="https://img.shields.io/badge/runs-on%20your%20Mac-E5503A?style=flat-square" alt="Runs on your Mac" />
</p>

<p>
  <b>English</b> ·
  <a href="README.ko.md">한국어</a>
</p>

<img src="docs/assets/hero.png" alt="The bcc app showing a transcript of a pricing meeting with three speakers, next to an agent answering /bcc with what was decided, what is open and what to do, each with its time in the meeting." width="100%" />

<sub>The transcript bcc wrote, and what an agent answers to <code>/bcc</code>. Sample meeting.</sub>

</div>

bcc is a small Mac app and one skill. Press a shortcut to record a meeting, press it again when it ends. Your Mac writes down what was said and who said it, then tells Claude Code or Codex where the transcript is. Your next message to the agent already has the meeting behind it.

Like the bcc line on an email, your agent quietly gets a copy of what people said. Not a summary: every word, with speakers and times, so the agent that knows your code and your tickets can work out what the meeting means for them.

## Quick start

### 1. Install

Pick whichever fits.

**1.1 Download the app**

<a href="https://bccyouragent.com"><img src="https://img.shields.io/badge/⬇%20Apple%20Silicon-.dmg-131416?style=for-the-badge&logo=apple&logoColor=white" alt="Download bcc for Apple Silicon" /></a>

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

### 2. Record a meeting

Press **⌃⌥R** from any app. A small pill shows the timer. Press it again when the meeting ends. You can change the shortcut in Settings.

### 3. Ask your agent

Send your agent any message, or type:

```text
/bcc
```

It reads the transcript and tells you what was decided, what is open and who does what, with the time of each point.

## Highlights

| | |
|---|---|
| **One shortcut** | No bot to invite, no window to keep open. A mark in the menu bar and a shortcut that works from any app. |
| **Transcribed on your Mac** | Whisper runs locally on Apple Silicon, in 100 languages. Audio and text stay in a folder you own. Nothing is uploaded. |
| **Knows who said what** | Voices are separated automatically. Name a speaker once and bcc recognizes that voice in every meeting after. |
| **Your agent already has it** | Claude Code and Codex hear about a new transcript in their next message. Nothing to paste. |
| **Gets better every meeting** | Fix a misheard word once and it stays fixed. Your agent can teach bcc too, from the command line. |
| **Everything is a command** | Start, stop, list, read, name, fix. Whatever the app does, an agent can do with `bcc`. |
| **Free** | No account, no subscription, no limit on recordings. |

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
    D --> E["One hook line<br/>in your next message"]
    E --> F["Agent reads it<br/>and answers"]
    F -. "bcc name · bcc word" .-> B
```

"Connect" in the app adds one hook to Claude Code (`~/.claude/settings.json`) or Codex (`~/.codex/hooks.json`). When a transcript is new, the hook adds the file location to your next message, and the agent reads the file on your Mac. A copy of the settings file from before is kept next to it, and "Disconnect" removes the hook. Codex runs a new hook only after you approve it in Codex.

It works the same inside Orca and Herdr, since they run Claude Code and Codex.

## Gets better every meeting

<img src="docs/assets/dictionary.png" alt="The Dictionary screen in bcc: a list of words such as Hono and Supabase, and fixes written as wrong -> right." width="100%" />

- **Name a voice once.** bcc separates speakers by itself. Put a name on one and it knows that voice next time. When your agent works out who a speaker is and you confirm it, the agent can save the name for you.
- **Fix a word once.** Product names, people, team slang. Write `plane engine -> Plain engine` and every later transcript has it right.
- **Both are plain files** in `~/.config/bcc/`, on your Mac.

## bcc and the other ways

Meeting tools write notes for people to skim. bcc hands the source to the thing that does your work.

| | bcc | Cloud notetakers<br><sub>bots that join your calls</sub> | Summary apps<br><sub>notes written for you</sub> | Voice memos<br><sub>and paste it in yourself</sub> |
|---|:---:|:---:|:---:|:---:|
| Your agent reads the full transcript | ✓ | Export and paste | Summary only | Paste it yourself |
| Audio never leaves your Mac | ✓ | — | — | ✓ |
| Works in a room, not only on calls | ✓ | — | ✓ | ✓ |
| Speakers separated and named | ✓ | ✓ | — | — |
| No bot in the meeting | ✓ | — | ✓ | ✓ |
| Free | ✓ | — | — | ✓ |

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

Recording, transcription and speaker separation all run on your Mac. Audio, transcripts, titles and names never leave it, and the app sends nothing about how you use it. What your agent does with a transcript depends on the agent you use.

## Questions

<details>
<summary><b>Does it work on video calls?</b></summary>

Yes, when the call plays through your speakers. bcc hears the room, so it hears the other side too. With headphones on it only hears you, for now.
</details>

<details>
<summary><b>Why is there no summary?</b></summary>

Because the summary is where meaning gets lost. A summary made without context gets your team's words and conclusions wrong. Your agent has the context a generic summarizer lacks, so it reads the full transcript and answers in terms of your actual work.
</details>

<details>
<summary><b>Which agents does it work with?</b></summary>

Claude Code and Codex out of the box, including inside Orca and Herdr. bcc also has a command line, so any agent that can run a command can start a recording, read a transcript, name a speaker or fix a word.
</details>

<details>
<summary><b>How long does transcription take?</b></summary>

The first recording after installing or updating takes a minute or two, because your Mac tunes the speech model for its own chip. After that, an hour of talk takes a few minutes.
</details>

<details>
<summary><b>What do I need to run it?</b></summary>

A Mac with Apple Silicon and macOS 14 or later. First setup downloads about 1.5 GB of speech models.
</details>

<details>
<summary><b>What is open source here?</b></summary>

This repository: the skill, the install guide and this README, under the MIT license. The Mac app is free to use, and its source is not public.
</details>

## License

[MIT](LICENSE) for everything in this repository.
