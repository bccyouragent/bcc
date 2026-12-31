# bcc

**bcc your agent.** Record a meeting on your Mac. When it ends, your agent already has the transcript.

bcc is a small Mac app. Press one shortcut to record, press it again to stop. Your Mac writes down what was said and who said it, then tells Claude Code or Codex where the transcript is. Nothing is uploaded.

- **Free.** No account, no limit on recordings.
- **Runs on your Mac.** Recording, transcription and speaker separation all happen locally. bcc sends nothing about how you use it.
- **Gets better as you use it.** Name a voice once and bcc knows that person in every meeting after. Fix a word once and it stays fixed.
- **100 languages.** The app itself is in English, 한국어, 日本語, 简体中文, 繁體中文, Español, Français, Deutsch and Português.

한국어 안내는 [README.ko.md](README.ko.md)에 있어요.

## Install

1. Download bcc from [bccyouragent.com](https://bccyouragent.com) and move it to Applications.
2. Open it. Setup asks for the microphone, your language, and whether to tell your agents. It ends with a real recording.
3. Add the `/bcc` skill to your agent:

```sh
git clone https://github.com/bccyouragent/bcc ~/.bcc-skill
ln -s ~/.bcc-skill/skills/bcc ~/.claude/skills/bcc     # Claude Code
ln -s ~/.bcc-skill/skills/bcc ~/.codex/skills/bcc      # Codex
```

Needs a Mac with Apple Silicon and macOS 14 or later. First setup downloads about 1.5 GB of speech models.

## Use

| You do | What happens |
| --- | --- |
| Press the record shortcut (⌃⌥R, change it in Settings) | A small pill shows the timer. Press again to stop. |
| Wait a moment | The transcript lands in `~/Meetings/<id title>/transcript.md`. |
| Send your agent any message, or type `/bcc` | It reads the transcript and tells you what was decided, what is open, and who does what. |

The first recording after installing or updating takes a minute or two, because your Mac tunes the speech model for its own chip. After that, an hour of talk takes a few minutes.

## How your agent hears about it

"Connect" in the app adds one hook to Claude Code (`~/.claude/settings.json`) or Codex (`~/.codex/hooks.json`). When a transcript is new, the hook adds one line with the file location to your next message. The agent reads the file on your Mac. A copy of the settings file from before is kept next to it, and "Disconnect" removes the hook. Codex runs a new hook only after you approve it in Codex.

It works the same inside Orca and Herdr, since they run Claude Code and Codex.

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

## Questions

**Does it record video calls?** It records what your microphone hears. Play the call through your speakers and both sides are in the recording.

**Does it summarize?** No. A summary made without context gets your team's words and conclusions wrong. bcc hands over what was actually said, and the agent that knows your work reads it.

**What is open source here?** This repository: the skill, the install guide and this README, under the MIT license. The Mac app is free to use, and its source is not public.
