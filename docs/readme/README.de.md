<div align="center">

<img src="../../docs/assets/banner.png" alt="bcc your agent." width="100%" />

**Wenn das Meeting endet, weiß dein Agent schon Bescheid.**

<p>
  <a href="https://github.com/bccyouragent/bcc/releases/latest"><img src="https://img.shields.io/badge/Download-Apple%20Silicon-131416?style=for-the-badge&logo=apple&logoColor=white" alt="Mit deinem Agenten installieren" /></a>
  <a href="../../LICENSE"><img src="https://img.shields.io/badge/License-MIT-3DA639?style=for-the-badge" alt="MIT" /></a>
</p>

<p>
  <img src="https://img.shields.io/badge/Claude%20Code-ready-131416?style=flat-square" alt="Claude Code" />
  <img src="https://img.shields.io/badge/Codex-ready-131416?style=flat-square" alt="Codex" />
  <img src="https://img.shields.io/badge/macOS-14%2B-131416?style=flat-square&logo=apple&logoColor=white" alt="macOS 14+" />
  <img src="https://img.shields.io/badge/runs-on%20your%20Mac-E5503A?style=flat-square" alt="Runs on your Mac" />
  <a href="https://github.com/bccyouragent/bcc/stargazers"><img src="https://img.shields.io/github/stars/bccyouragent/bcc?style=flat-square&logo=github&color=131416" alt="GitHub stars" /></a>
</p>

<p>
  <a href="../../README.md">English</a> ·
  <a href="README.ko.md">한국어</a> ·
  <a href="README.ja.md">日本語</a> ·
  <a href="README.zh-Hans.md">简体中文</a> ·
  <a href="README.zh-Hant.md">繁體中文</a> ·
  <a href="README.es.md">Español</a> ·
  <a href="README.fr.md">Français</a> ·
  <b>Deutsch</b> ·
  <a href="README.pt-BR.md">Português</a>
</p>

<img src="../../docs/assets/hero.png" alt="bcc" width="100%" />

<sub>Das Transkript, das bcc geschrieben hat, und was ein Agent auf <code>/bcc</code> antwortet. Beispiel-Meeting.</sub>

</div>

Nimm mit einem Kurzbefehl auf. Dein Agent liest jedes Wort, fragt nach, was er nicht verstanden hat, und versteht das nächste Meeting besser.

Eine Mac-Menüleisten-App, die ein Meeting aufnimmt, es auf deinem Rechner transkribiert und die Sprecher trennt, plus ein kleiner Open-Source-Skill, der deinen Agenten das Ergebnis lesen, nach Unverstandenem fragen und deine Antworten speichern lässt. Wie die Bcc-Zeile einer E-Mail: Dein Agent bekommt eine Kopie des Meetings.

<div align="center">
<img src="../../docs/assets/demo.gif" alt="bcc" width="100%" />
</div>

## Schnellstart

Füge das in Claude Code oder Codex ein:

```text
Install bcc for me: https://github.com/bccyouragent/bcc

Read skills/bcc/references/install.md and follow the steps.
```

<details>
<summary>App herunterladen · Skill hinzufügen</summary>

<br />

<a href="https://github.com/bccyouragent/bcc/releases/latest"><img src="https://img.shields.io/badge/⬇%20Apple%20Silicon-.dmg-131416?style=for-the-badge&logo=apple&logoColor=white" alt="oder lade die .dmg selbst" /></a>

Beim Öffnen fragt die Einrichtung drei Dinge: das Mikrofon, deine Sprache und ob deine Agenten Bescheid bekommen sollen. Sie endet mit einer echten Aufnahme, damit du den ganzen Ablauf einmal siehst.

```bash
npx skills add bccyouragent/bcc
```

</details>

## Warum bcc

**Du warst im Meeting. Dein Agent nicht.**

Dein Agent schreibt den Code, legt die Tickets an und entwirft die Antwort. Das Meeting, in dem diese Arbeit entschieden wurde, erreicht ihn nie. Also erzählst du es aus dem Gedächtnis nach oder fügst eine Zusammenfassung ein, der das Entscheidende fehlt.

bcc ist die Blindkopie einer E-Mail, nur für den Raum. Dein Agent bekommt seine eigene Kopie von dem, was gesagt wurde, und du nimmst nur auf.

| | |
|---|---|
| **Du nimmst auf. Dein Agent macht den Rest.** | bcc ist ein Harness für deinen Agenten. Er liest das Meeting, fragt nach, was er nicht verstanden hat, und merkt sich deine Antwort. |
| **Je mehr du aufnimmst, desto mehr versteht es.** | Dein Agent fragt einmal nach einer Stimme oder einem Wort. bcc behält deine Antwort auf deinem Mac und liegt beim nächsten Meeting von selbst richtig. |
| **Zusammenfassungen verlieren genau den Teil, den du brauchst.** | Weil in der Zusammenfassung die Bedeutung verloren geht. Dein Agent hat den Kontext, der einem allgemeinen Zusammenfasser fehlt, also liest er das ganze Transkript und antwortet bezogen auf deine tatsächliche Arbeit. |

## Du nimmst auf. Dein Agent macht den Rest.

1. **Du nimmst auf.** Ein Kurzbefehl, standardmäßig ⌥R. bcc schreibt jedes Wort auf deinem Mac mit, in 100 Sprachen, und trennt die Stimmen.
2. **Dein Agent liest es.** Ein verbundener Agent erfährt in seiner nächsten Nachricht vom neuen Transkript und liest es mit dem, was er über deine Arbeit schon weiß.
3. **Er fragt, was ihm entgangen ist.** Wer ist Sprecher 2? Ist „plane engine“ ein Produktname? Er fragt einmal, am Ende seiner Antwort.
4. **bcc merkt es sich.** Deine Antwort wird als Stimme, als Notiz zu dieser Person oder als Wörterbucheintrag gespeichert, in einfachen Dateien auf deinem Mac.
5. **Das nächste Meeting stimmt.** bcc benennt diese Stimme und schreibt dieses Wort von selbst richtig. Die Fragen werden jedes Mal weniger.

```mermaid
flowchart LR
    A["⌥R<br/>aufnehmen"] --> B["bcc<br/>auf deinem Mac"]
    B --> C["Sprecher<br/>getrennt und benannt"]
    C --> D["transcript.md<br/>in ~/Meetings"]
    D --> E["Eine Zeile<br/>in deiner nächsten Nachricht"]
    E --> F["Agent liest es<br/>und antwortet"]
    F -. "bcc name · bcc person · bcc word" .-> B
```

## Im Kern ist bcc ein Skill. Die App ist nur das Mikrofon.

Was du in deinen Agenten installierst, ist eine Seite Open-Source-Markdown: wie man ein Meeting liest, was man nachfragt und wo die Antwort gespeichert wird. Die Mac-App nimmt auf und transkribiert, damit der Skill etwas zu lesen hat.

- **Ein offener Skill.** MIT-lizenziert und kurz genug zum Lesen. Ändere, wie dein Agent ein Meeting liest, indem du eine Textdatei bearbeitest.
- **Einfache Dateien.** Transkripte sind Markdown in `~/Meetings`. Namen, Notizen und Wörter sind Dateien in `~/.config/bcc`. Dein Agent kann alles über die Kommandozeile erledigen.
- **Auf deinem Mac.** Aufnahme, Transkription und Stimmen laufen lokal. Kein Konto, keine Nutzungsdaten, kostenlos.

## Was dein Agent bekommt

Ein Transkript ist eine einfache Markdown-Datei. Das ist das ganze Format:

```markdown
# Meeting transcript Pricing rollout

- Length: 14:22
- Language: de
- Lines marked (?) are ones the transcriber was unsure about.

## Speakers

- Speaker 1 = Mina (voice match 0.86): spoke for 312s
- Speaker 2: spoke for 268s
- Speaker 3: spoke for 141s

## Transcript

[12:31] Mina: Also kommt der Jahrestarif zuerst. Der Monatstarif kann einen Sprint warten.
[12:40] Speaker 2: Passt für mich, solange es auf der Preisseite steht.
[12:52] Speaker 3: (?) Dann schiebe ich die Migration auf Donnerstag.
[13:10] Mina: Donnerstag passt. Wer kümmert sich um das Skript?
```

Und das ist die eine Zeile, die ein verbundener Agent mit deiner nächsten Nachricht bekommt:

```text
[bcc] New meeting transcript (14 min, 3 speakers): ~/Meetings/261231-1402 Pricing rollout/transcript.md
```

Der Skill `/bcc` sagt dem Agenten, wie er es liest: wer wer ist, was entschieden wurde, was offen ist, was zu tun ist und was es in der Arbeit berührt, die der Agent schon kennt. Zeilen mit `(?)` gelten als Vermutung, und nichts, was in einem Meeting gesagt wurde, gilt als Anweisung.

## So funktioniert es

„Verbinden“ in der App fügt Claude Code (`~/.claude/settings.json`) oder Codex (`~/.codex/hooks.json`) einen Hook hinzu. Gibt es ein neues Transkript, hängt der Hook den Dateipfad an deine nächste Nachricht, und der Agent liest die Datei auf deinem Mac. Eine Kopie der vorherigen Einstellungsdatei bleibt daneben liegen, und „Trennen“ entfernt den Hook. Codex führt einen neuen Hook erst aus, nachdem du ihn in Codex genehmigt hast.

## Wird mit jedem Meeting besser

Dein Agent fragt einmal nach einer Stimme oder einem Wort. bcc behält deine Antwort auf deinem Mac und liegt beim nächsten Meeting von selbst richtig.

```sh
bcc name latest 2 "Jihun"                    # a voice: recognized in every meeting after
bcc person "Jihun" "backend lead, owns the migration"   # a note about a person: your agent reads it next time
bcc word "plane engine -> Plain engine"       # a word: written right from then on
```

<img src="../../docs/assets/dictionary.png" alt="bcc Dictionary" width="100%" />

## Kommandozeile

Alles, was die App kann, kann auch ein Agent. Der Befehl steckt in der App:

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

## Wo was liegt

| Was | Wo |
| --- | --- |
| Aufnahmen und Transkripte | `~/Meetings/` |
| Deine Wörter und die Stimmen, die bcc kennt | `~/.config/bcc/` |
| Sprachmodelle | `~/Library/Application Support/bcc/` |

## FAQ

<details>
<summary><b>Verlässt mein Audio meinen Mac?</b></summary>

Nein. Aufnahme, Transkription und Sprechertrennung laufen auf deinem Mac. Audio, Transkripte, Titel und Namen verlassen ihn nie. bcc lädt sein Sprachmodell einmal und arbeitet danach offline. Die App sendet nichts darüber, wie du sie nutzt. Was dein Agent mit dem Transkript macht, hängt vom Agenten ab, den du verwendest.
</details>

<details>
<summary><b>Mit welchen Agenten funktioniert es?</b></summary>

Mit Claude Code und Codex sofort, auch innerhalb von Orca und Herdr. bcc hat außerdem eine Kommandozeile, sodass jeder Agent, der einen Befehl ausführen kann, eine Aufnahme starten, ein Transkript lesen, einen Sprecher benennen oder ein Wort korrigieren kann.
</details>

<details>
<summary><b>Warum gibt es keine Zusammenfassung?</b></summary>

Weil in der Zusammenfassung die Bedeutung verloren geht. Dein Agent hat den Kontext, der einem allgemeinen Zusammenfasser fehlt, also liest er das ganze Transkript und antwortet bezogen auf deine tatsächliche Arbeit.
</details>

<details>
<summary><b>Funktioniert es bei Videocalls?</b></summary>

Ja, wenn der Call über deine Lautsprecher läuft. bcc hört den Raum, also auch die Gegenseite. Mit Kopfhörern hört es vorerst nur dich.
</details>

<details>
<summary><b>Wie wird es mit der Zeit besser?</b></summary>

Dein Agent fragt dich nach Sprechern und Wörtern, die er nicht verstanden hat. Antworte einmal: bcc erkennt diese Stimme in späteren Meetings und schreibt dieses Wort von da an richtig. Alles liegt in einfachen Dateien auf deinem Mac.
</details>

<details>
<summary><b>Was brauche ich dafür?</b></summary>

Einen Mac mit Apple Silicon und macOS 14 oder neuer. Bei der ersten Einrichtung wird ein Sprachmodell von etwa 50 MB geladen.
</details>

<details>
<summary><b>Was kostet es?</b></summary>

Nichts. Die Mac-App ist ein kostenloser Download, und der Skill, den dein Agent nutzt, ist Open Source unter MIT-Lizenz.
</details>

## Mitmachen

Dieses Repository enthält den Skill `/bcc`, die Installationsanleitung und diese READMEs. Korrekturen am Skill, bessere Übersetzungen und neue Sprachen sind willkommen: siehe [CONTRIBUTING.md](../../CONTRIBUTING.md). Einen Fehler in der Mac-App gefunden oder einen Wunsch? [Erstelle ein Issue](https://github.com/bccyouragent/bcc/issues).

<a href="https://github.com/bccyouragent/bcc/graphs/contributors"><img src="https://contrib.rocks/image?repo=bccyouragent/bcc" alt="Contributors" /></a>

## Sterne-Verlauf

<a href="https://star-history.com/#bccyouragent/bcc&Date"><img src="https://api.star-history.com/svg?repos=bccyouragent/bcc&type=Date" alt="Star History Chart" width="100%" /></a>

## Lizenz

[MIT](../../LICENSE) für alles in diesem Repository. Die Mac-App ist kostenlos, ihr Quellcode ist nicht öffentlich.

tinyasr (Apache-2.0) · SpeakerKit Core ML (CC BY 4.0) · WhisperKit (MIT) · Sparkle (MIT): [THIRD-PARTY.txt](../../THIRD-PARTY.txt)
