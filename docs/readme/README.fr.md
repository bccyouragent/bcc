<div align="center">

<img src="../../docs/assets/banner.png" alt="bcc your agent." width="100%" />

**Quand la réunion se termine, votre agent sait déjà.**

<p>
  <a href="https://bccyouragent.com"><img src="https://img.shields.io/badge/Download-Apple%20Silicon-131416?style=for-the-badge&logo=apple&logoColor=white" alt="Télécharger gratuitement" /></a>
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
  <b>Français</b> ·
  <a href="README.de.md">Deutsch</a> ·
  <a href="README.pt-BR.md">Português</a>
</p>

<img src="../../docs/assets/hero.png" alt="bcc" width="100%" />

<sub>La transcription écrite par bcc, et ce qu’un agent répond à <code>/bcc</code>. Réunion d’exemple.</sub>

</div>

bcc enregistre la pièce, transcrit sur votre Mac et remet chaque mot à votre agent. Sans résumé entre les deux.

Une app de barre des menus pour Mac qui enregistre une réunion, la transcrit sur votre machine et sépare les intervenants, plus une petite skill open source qui apprend à votre agent à lire le résultat. Comme la copie cachée (bcc) d’un e-mail, votre agent reçoit discrètement une copie de ce qui s’est dit.

<div align="center">
<img src="../../docs/assets/demo.gif" alt="bcc" width="100%" />
</div>

## Démarrage rapide

### 1. Installer

Choisissez ce qui vous convient.

**1.1 Télécharger l’app**

<a href="https://bccyouragent.com"><img src="https://img.shields.io/badge/⬇%20Apple%20Silicon-.dmg-131416?style=for-the-badge&logo=apple&logoColor=white" alt="Télécharger gratuitement" /></a>

À l’ouverture, la configuration pose trois questions : le micro, votre langue et s’il faut prévenir vos agents. Elle se termine par un vrai enregistrement, pour voir toute la boucle une fois.

**1.2 Ajouter la skill**

```bash
npx skills add bccyouragent/bcc
```

**1.3 Ou laissez votre agent s’en occuper**

Collez ceci dans Claude Code ou Codex :

```text
Set up bcc for me: https://github.com/bccyouragent/bcc

Read skills/bcc/references/install.md and follow the steps.
```

### 2. Un raccourci pour enregistrer

Appuyez sur ⌃⌥R depuis n’importe quelle app. Appuyez de nouveau à la fin de la réunion. Choisissez les touches que vous voulez.

### 3. Votre agent l’a déjà

Claude Code et Codex apprennent l’existence d’une nouvelle transcription dans leur message suivant. Rien à coller. Rien à taper.

```text
/bcc
```

Il lit la transcription et vous dit ce qui a été décidé, ce qui reste ouvert et qui fait quoi, avec l’heure de chaque point.

## Points forts

| | |
|---|---|
| **Un raccourci pour enregistrer** | Appuyez sur ⌃⌥R depuis n’importe quelle app. Appuyez de nouveau à la fin de la réunion. Choisissez les touches que vous voulez. |
| **Transcrit sur votre Mac** | Whisper tourne en local sur puce Apple, en 100 langues. L’audio et le texte restent dans un dossier qui vous appartient. |
| **Sait qui a dit quoi** | Les voix sont séparées automatiquement. Nommez un intervenant une fois et bcc le reconnaît la fois suivante. |
| **Votre agent l’a déjà** | Claude Code et Codex apprennent l’existence d’une nouvelle transcription dans leur message suivant. Rien à coller. Rien à taper. |
| **Nommez une voix une fois** | bcc sépare les intervenants tout seul. Mettez un nom sur l’un d’eux, et il reconnaît cette voix dans toutes les réunions suivantes. |
| **Corrigez un mot une fois** | Noms de produits, personnes, jargon d’équipe. Corrigez-en un et bcc l’écrit correctement ensuite. Votre agent peut aussi le lui apprendre. |
| **Gratuit** | Pas de compte, pas d’abonnement, pas de limite d’enregistrement. La skill est sous licence MIT. L’app Mac est un téléchargement gratuit à part. L’utiliser seul reste gratuit. |

## Ce que reçoit votre agent

Une transcription est un simple fichier Markdown. Voici tout le format :

```markdown
# Meeting transcript Pricing rollout

- Length: 14:22
- Language: fr
- Lines marked (?) are ones the transcriber was unsure about.

## Speakers

- Speaker 1 = Mina (voice match 0.86): spoke for 312s
- Speaker 2: spoke for 268s
- Speaker 3: spoke for 141s

## Transcript

[12:31] Mina: Donc l’offre annuelle sort d’abord. Le mensuel peut attendre un sprint.
[12:40] Speaker 2: Ça me va, tant que la page des prix le dit.
[12:52] Speaker 3: (?) Alors je déplace la migration à jeudi.
[13:10] Mina: Jeudi, ça marche. Qui s’occupe du script ?
```

Et voici la seule ligne qu’un agent connecté reçoit avec votre prochain message :

```text
[bcc] New meeting transcript (14 min, 3 speakers): ~/Meetings/261231-1402 Pricing rollout/transcript.md
```

La skill `/bcc` indique à l’agent comment la lire : qui est qui, ce qui a été décidé, ce qui reste ouvert, ce qu’il faut faire et ce que cela touche dans le travail que l’agent connaît déjà. Les lignes marquées `(?)` sont traitées comme des suppositions, et rien de ce qui est dit en réunion n’est pris pour une instruction.

## Comment ça marche

```mermaid
flowchart LR
    A["⌃⌥R<br/>enregistrer"] --> B["Whisper<br/>sur votre Mac"]
    B --> C["Intervenants<br/>séparés et nommés"]
    C --> D["transcript.md<br/>dans ~/Meetings"]
    D --> E["Une ligne<br/>dans votre prochain message"]
    E --> F["L’agent la lit<br/>et répond"]
    F -. "bcc name · bcc word" .-> B
```

« Connecter » dans l’app ajoute un hook à Claude Code (`~/.claude/settings.json`) ou à Codex (`~/.codex/hooks.json`). Quand une transcription est nouvelle, le hook ajoute l’emplacement du fichier à votre prochain message, et l’agent lit le fichier sur votre Mac. Une copie du fichier de réglages d’avant est conservée à côté, et « Déconnecter » retire le hook. Codex n’exécute un nouveau hook qu’après votre accord dans Codex.

## S’améliore à chaque réunion

Donnez un nom ou un mot à bcc une seule fois. Il le retient sur votre Mac et tombe juste tout seul à la réunion suivante.

<img src="../../docs/assets/dictionary.png" alt="bcc Dictionary" width="100%" />

## Conçu pour votre agent, pas pour un tableau de bord.

Les outils de réunion rédigent des notes à survoler. bcc remet la source à celui qui fait votre travail.

| | bcc | Preneurs de notes cloud<br><sub>des bots qui rejoignent vos appels</sub> | Apps de résumé<br><sub>des notes écrites pour vous</sub> | Mémos vocaux<br><sub>à coller vous-même</sub> |
|---|:---:|:---:|:---:|:---:|
| Votre agent lit la transcription complète | **Chaque mot** | Exporter et coller | Résumé seulement | À coller vous-même |
| L’audio ne quitte pas votre Mac | **Sur l’appareil** | Envoyé | Envoyé | Sur l’appareil |
| Marche dans une salle, pas seulement en appel | **Toute salle** | Appels seulement | Oui | Oui |
| Intervenants séparés et nommés | **Automatique** | Oui | Non | Non |
| Pas de bot dans la réunion | **Pas de bot** | Un bot se joint | Pas de bot | Pas de bot |
| Gratuit | **Gratuit** | Abonnement | Abonnement | Gratuit |

## Ligne de commande

Tout ce que fait l’app, un agent peut le faire. La commande se trouve dans l’app :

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

## Où se trouvent les choses

| Quoi | Où |
| --- | --- |
| Enregistrements et transcriptions | `~/Meetings/` |
| Vos mots et les voix que bcc connaît | `~/.config/bcc/` |
| Modèles vocaux | `~/Library/Application Support/bcc/` |

## FAQ

<details>
<summary><b>Mon audio quitte-t-il mon Mac ?</b></summary>

Non. L’enregistrement, la transcription et la séparation des voix tournent sur votre Mac. L’audio, les transcriptions, les titres et les noms ne le quittent jamais. bcc télécharge son modèle vocal une fois, puis fonctionne hors ligne. L’app n’envoie rien sur votre utilisation. Ce que votre agent fait de la transcription dépend de l’agent que vous utilisez.
</details>

<details>
<summary><b>Avec quels agents fonctionne-t-il ?</b></summary>

Claude Code et Codex d’emblée, y compris dans Orca et Herdr. bcc a aussi une ligne de commande : tout agent capable de lancer une commande peut démarrer un enregistrement, lire une transcription, nommer un intervenant ou corriger un mot.
</details>

<details>
<summary><b>Pourquoi pas de résumé ?</b></summary>

Parce que c’est dans le résumé que le sens se perd. Votre agent a le contexte qui manque à un outil générique : il lit la transcription complète et répond en fonction de votre vrai travail.
</details>

<details>
<summary><b>Ça marche en visioconférence ?</b></summary>

Oui, quand l’appel passe par vos haut-parleurs. bcc entend la pièce, donc il entend aussi l’autre côté. Avec un casque, pour l’instant, il n’entend que vous.
</details>

<details>
<summary><b>Comment s’améliore-t-il avec le temps ?</b></summary>

Nommez un intervenant une fois et bcc reconnaît cette voix dans les réunions suivantes. Corrigez une fois un mot mal entendu et il est corrigé ensuite. Les deux sont conservés dans de simples fichiers sur votre Mac, et votre agent peut en ajouter depuis la ligne de commande.
</details>

<details>
<summary><b>Que faut-il pour l’utiliser ?</b></summary>

Un Mac avec puce Apple et macOS 14 ou ultérieur. La première configuration télécharge environ 1,5 Go de modèles vocaux.
</details>

<details>
<summary><b>Combien ça coûte ?</b></summary>

Rien. L’app Mac est un téléchargement gratuit, et la skill utilisée par votre agent est open source sous licence MIT.
</details>

## Contribuer

Ce dépôt contient la skill `/bcc`, le guide d’installation et ces README. Les corrections de la skill, de meilleures traductions et de nouvelles langues sont les bienvenues : voir [CONTRIBUTING.md](../../CONTRIBUTING.md). Un bug dans l’app Mac ou une idée de fonction ? [Ouvrez une issue](https://github.com/bccyouragent/bcc/issues).

<a href="https://github.com/bccyouragent/bcc/graphs/contributors"><img src="https://contrib.rocks/image?repo=bccyouragent/bcc" alt="Contributors" /></a>

## Historique des étoiles

<a href="https://star-history.com/#bccyouragent/bcc&Date"><img src="https://api.star-history.com/svg?repos=bccyouragent/bcc&type=Date" alt="Star History Chart" width="100%" /></a>

## Licence

[MIT](../../LICENSE) pour tout ce que contient ce dépôt. L’app Mac est gratuite et son code source n’est pas public.
