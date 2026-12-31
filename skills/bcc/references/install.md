# Set up bcc

Follow these steps for the user. Say what you are about to change before each step that changes something.

1. Check the Mac. bcc needs Apple Silicon (`uname -m` prints `arm64`) and macOS 14 or later (`sw_vers -productVersion`). If either fails, say so and stop.
2. Find the app: `mdfind "kMDItemCFBundleIdentifier == 'com.bccyouragent.bcc'"`. If nothing comes back, ask the user to download bcc from https://github.com/bccyouragent/bcc/releases/latest, move it to Applications and open it once. The app asks for the microphone itself; you cannot grant that for them. Wait until they say it is open.
3. Install this skill for the agents the user has:
   - `npx skills add bccyouragent/bcc`, or
   - by hand: `git clone https://github.com/bccyouragent/bcc ~/.bcc-skill`, then `ln -s ~/.bcc-skill/skills/bcc ~/.claude/skills/bcc` for Claude Code and `ln -s ~/.bcc-skill/skills/bcc ~/.codex/skills/bcc` for Codex. Skip an agent whose folder does not exist.
4. Connect the agents so they hear about new transcripts: `/Applications/bcc.app/Contents/MacOS/bcc connect claude` and `... connect codex`. Each adds one hook and keeps a copy of the settings file from before next to it. Tell the user that Codex asks them to approve the new hook the next time it opens.
5. Check: `/Applications/bcc.app/Contents/MacOS/bcc status` prints what bcc is doing. Then tell the user the record shortcut (⌃⌥R unless they changed it) and that `/bcc` reads the latest meeting.
