# Set up bcc

Follow these steps for the user. Say what you are about to change before each step that changes something.

1. Check the Mac. bcc needs Apple Silicon (`uname -m` prints `arm64`) and macOS 14 or later (`sw_vers -productVersion`). If either fails, say so and stop.
2. Find the app: `mdfind "kMDItemCFBundleIdentifier == 'com.bccyouragent.bcc'"`. If nothing comes back, install it. The user asked you to, so do not ask again:
   ```bash
   curl -fL -o /tmp/bcc.dmg https://github.com/bccyouragent/bcc/releases/latest/download/bcc.dmg
   hdiutil attach /tmp/bcc.dmg -nobrowse -quiet -mountpoint /tmp/bcc-dmg
   cp -R /tmp/bcc-dmg/bcc.app /Applications/
   hdiutil detach /tmp/bcc-dmg -quiet && rm /tmp/bcc.dmg
   codesign --verify --deep --strict -R='anchor apple generic and certificate leaf[subject.OU] = "KT2D79LRN9"' /Applications/bcc.app && spctl -a -vv /Applications/bcc.app
   ```
   If the download fails, give the user https://github.com/bccyouragent/bcc/releases/latest and wait. The last line checks that the app is intact, signed by the bcc developer and notarized by Apple. If it fails, delete the copy, say so and stop.
3. Open it: `open -a /Applications/bcc.app`. Setup asks the user for the microphone and their language. You cannot grant the microphone for them. Tell them to finish setup in the bcc window and go on with the next steps meanwhile.
4. Install this skill for the agents the user has:
   - `npx skills add bccyouragent/bcc`, or
   - by hand: `git clone https://github.com/bccyouragent/bcc ~/.bcc-skill`, then `ln -s ~/.bcc-skill/skills/bcc ~/.claude/skills/bcc` for Claude Code and `ln -s ~/.bcc-skill/skills/bcc ~/.codex/skills/bcc` for Codex. Skip an agent whose folder does not exist.
5. Connect the agents so they hear about new transcripts: `/Applications/bcc.app/Contents/MacOS/bcc connect claude` and `... connect codex`. Each adds one hook and keeps a copy of the settings file from before next to it. Tell the user that Codex asks them to approve the new hook the next time it opens.
6. Check: `/Applications/bcc.app/Contents/MacOS/bcc status` prints what bcc is doing. Then tell the user the record shortcut (⌃⌥R unless they changed it) and that after a meeting their agent hears about the transcript by itself, so they can just ask about it.
