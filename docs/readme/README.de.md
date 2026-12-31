<div align="center">

<img src="../../docs/assets/banner.png" alt="bcc your agent." width="100%" />

**Wenn das Meeting endet, weiß dein Agent schon Bescheid.**

<p>
  <a href="https://bccyouragent.com"><img src="https://img.shields.io/badge/Download-Apple%20Silicon-131416?style=for-the-badge&logo=apple&logoColor=white" alt="Kostenlos laden" /></a>
  <a href="https://bccyouragent.com"><img src="https://img.shields.io/badge/Website-bccyouragent.com-E5503A?style=for-the-badge" alt="bccyouragent.com" /></a>
  <a href="../../LICENSE"><img src="https://img.shields.io/badge/License-MIT-3DA639?style=for-the-badge" alt="MIT" /></a>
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

bcc nimmt den Raum auf, transkribiert auf deinem Mac und gibt deinem Agenten jedes Wort. Ohne Zusammenfassung dazwischen.

Eine Menüleisten-App für den Mac, die ein Meeting aufnimmt, es auf deinem Rechner transkribiert und die Sprecher trennt, dazu ein kleiner Open-Source-Skill, der deinem Agenten beibringt, das Ergebnis zu lesen. Wie die Blindkopie (bcc) einer E-Mail bekommt dein Agent still eine Kopie dessen, was gesagt wurde.

<div align="center">
<img src="../../docs/assets/demo.gif" alt="bcc" width="100%" />
</div>

## Schnellstart

### 1. Installieren

Nimm, was für dich passt.

**1.1 App herunterladen**

<a href="https://bccyouragent.com"><img src="https://img.shields.io/badge/⬇%20Apple%20Silicon-.dmg-131416?style=for-the-badge&logo=apple&logoColor=white" alt="Kostenlos laden" /></a>

Beim Öffnen fragt die Einrichtung drei Dinge: das Mikrofon, deine Sprache und ob deine Agenten Bescheid bekommen sollen. Sie endet mit einer echten Aufnahme, damit du den ganzen Ablauf einmal siehst.

**1.2 Skill hinzufügen**

```bash
npx skills add bccyouragent/bcc
```

**1.3 Oder lass es deinen Agenten einrichten**

Füge das in Claude Code oder Codex ein:

```text
Set up bcc for me: https://github.com/bccyouragent/bcc

Read skills/bcc/references/install.md and follow the steps.
```

### 2. Ein Kürzel zum Aufnehmen

Drück ⌃⌥R in jeder App. Drück es noch einmal, wenn das Meeting endet. Nimm die Tasten, die dir gefallen.

### 3. Dein Agent hat es schon

Claude Code und Codex erfahren in ihrer nächsten Nachricht vom neuen Transkript. Nichts einzufügen. Nichts zu tippen.

```text
/bcc
```

Er liest das Transkript und sagt dir, was entschieden wurde, was offen ist und wer was macht, mit der Zeit jedes Punkts.

## Highlights

| | |
|---|---|
| **Ein Kürzel zum Aufnehmen** | Drück ⌃⌥R in jeder App. Drück es noch einmal, wenn das Meeting endet. Nimm die Tasten, die dir gefallen. |
| **Auf deinem Mac transkribiert** | Whisper läuft lokal auf Apple Silicon, in 100 Sprachen. Audio und Text bleiben in einem Ordner, der dir gehört. |
| **Weiß, wer was gesagt hat** | Stimmen werden automatisch getrennt. Benenne einen Sprecher einmal, und bcc erkennt ihn beim nächsten Mal. |
| **Dein Agent hat es schon** | Claude Code und Codex erfahren in ihrer nächsten Nachricht vom neuen Transkript. Nichts einzufügen. Nichts zu tippen. |
| **Eine Stimme einmal benennen** | bcc trennt Sprecher von selbst. Gib einem einen Namen, und es kennt diese Stimme in jedem späteren Meeting. |
| **Ein Wort einmal korrigieren** | Produktnamen, Personen, Team-Jargon. Korrigiere eines, und bcc schreibt es von da an richtig. Dein Agent kann es ihm auch beibringen. |
| **Kostenlos** | Kein Konto, kein Abo, kein Aufnahmelimit. Der Skill steht unter MIT-Lizenz. Die Mac-App ist ein separater, kostenloser Download. Allein genutzt bleibt sie kostenlos. |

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

```mermaid
flowchart LR
    A["⌃⌥R<br/>aufnehmen"] --> B["Whisper<br/>auf deinem Mac"]
    B --> C["Sprecher<br/>getrennt und benannt"]
    C --> D["transcript.md<br/>in ~/Meetings"]
    D --> E["Eine Zeile<br/>in deiner nächsten Nachricht"]
    E --> F["Agent liest es<br/>und antwortet"]
    F -. "bcc name · bcc word" .-> B
```

„Verbinden“ in der App fügt Claude Code (`~/.claude/settings.json`) oder Codex (`~/.codex/hooks.json`) einen Hook hinzu. Gibt es ein neues Transkript, hängt der Hook den Dateipfad an deine nächste Nachricht, und der Agent liest die Datei auf deinem Mac. Eine Kopie der vorherigen Einstellungsdatei bleibt daneben liegen, und „Trennen“ entfernt den Hook. Codex führt einen neuen Hook erst aus, nachdem du ihn in Codex genehmigt hast.

## Wird mit jedem Meeting besser

Sag bcc einen Namen oder ein Wort ein einziges Mal. Es merkt es sich auf deinem Mac und schreibt es im nächsten Meeting von selbst richtig.

<img src="../../docs/assets/dictionary.png" alt="bcc Dictionary" width="100%" />

## Gebaut für deinen Agenten, nicht für ein Dashboard.

Meeting-Tools schreiben Notizen zum Überfliegen. bcc gibt die Quelle an den weiter, der deine Arbeit macht.

| | bcc | Cloud-Notizdienste<br><sub>Bots, die deinen Calls beitreten</sub> | Zusammenfassungs-Apps<br><sub>Notizen, für dich geschrieben</sub> | Sprachmemos<br><sub>und selbst einfügen</sub> |
|---|:---:|:---:|:---:|:---:|
| Dein Agent liest das ganze Transkript | **Jedes Wort** | Exportieren und einfügen | Nur Zusammenfassung | Selbst einfügen |
| Audio verlässt deinen Mac nie | **Auf dem Gerät** | Hochgeladen | Hochgeladen | Auf dem Gerät |
| Funktioniert im Raum, nicht nur in Calls | **Jeder Raum** | Nur Calls | Ja | Ja |
| Sprecher getrennt und benannt | **Automatisch** | Ja | Nein | Nein |
| Kein Bot im Meeting | **Kein Bot** | Ein Bot tritt bei | Kein Bot | Kein Bot |
| Kostenlos | **Kostenlos** | Abo | Abo | Kostenlos |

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
bcc transcribe <audio file> [--language xx] [--speakers N]
bcc name <id|latest> <speaker number> <name>    name a voice; bcc recognizes it next time
bcc title <id|latest> <title>   rename a recording
bcc word "<term>"               teach a word bcc keeps getting wrong
bcc word "<wrong> -> <right>"   fix a word every time it is misheard
bcc words                       print the dictionary
bcc people                      voices bcc recognizes
bcc connect|disconnect claude|codex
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

Benenne einen Sprecher einmal, und bcc erkennt diese Stimme in späteren Meetings. Korrigiere ein falsch gehörtes Wort einmal, und es ist von da an korrigiert. Beides liegt in einfachen Dateien auf deinem Mac, und dein Agent kann über die Kommandozeile ergänzen.
</details>

<details>
<summary><b>Was brauche ich dafür?</b></summary>

Einen Mac mit Apple Silicon und macOS 14 oder neuer. Bei der ersten Einrichtung werden etwa 1,5 GB Sprachmodelle geladen.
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
