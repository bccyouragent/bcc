<div align="center">

<img src="../../docs/assets/banner.png" alt="bcc your agent." width="100%" />

**Quand la réunion se termine, votre agent sait déjà.**

<p>
  <a href="https://github.com/bccyouragent/bcc/releases/latest"><img src="https://img.shields.io/badge/Download-Apple%20Silicon-131416?style=for-the-badge&logo=apple&logoColor=white" alt="Installer avec votre agent" /></a>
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
  <b>Français</b> ·
  <a href="README.de.md">Deutsch</a> ·
  <a href="README.pt-BR.md">Português</a>
</p>

<img src="../../docs/assets/hero.png" alt="bcc" width="100%" />

<sub>La transcription écrite par bcc, et ce qu’un agent répond à <code>/bcc</code>. Réunion d’exemple.</sub>

</div>

Enregistrez d’un raccourci. Votre agent lit chaque mot, demande ce qu’il n’a pas compris et comprend mieux la réunion suivante.

Une app de la barre des menus du Mac qui enregistre une réunion, la transcrit sur votre machine et sépare les intervenants, plus une petite skill open source qui fait lire le résultat à votre agent, lui fait demander ce qu’il n’a pas compris et enregistrer vos réponses. Comme le champ Cci (bcc) d’un e-mail, votre agent reçoit une copie de la réunion.

<div align="center">
<img src="../../docs/assets/demo.gif" alt="bcc" width="100%" />
</div>

## Démarrage rapide

Collez ceci dans Claude Code ou Codex :

```text
Install bcc for me: https://github.com/bccyouragent/bcc

Read skills/bcc/references/install.md and follow the steps.
```

<details>
<summary>Télécharger l’app · Ajouter la skill</summary>

<br />

<a href="https://github.com/bccyouragent/bcc/releases/latest"><img src="https://img.shields.io/badge/⬇%20Apple%20Silicon-.dmg-131416?style=for-the-badge&logo=apple&logoColor=white" alt="ou téléchargez le .dmg vous-même" /></a>

À l’ouverture, la configuration pose trois questions : le micro, votre langue et s’il faut prévenir vos agents. Elle se termine par un vrai enregistrement, pour voir toute la boucle une fois.

```bash
npx skills add bccyouragent/bcc
```

</details>

## Pourquoi bcc

**Vous étiez à la réunion. Votre agent, non.**

Votre agent écrit le code, crée les tickets et rédige la réponse. La réunion où ce travail a été décidé ne lui parvient jamais. Alors vous la lui racontez de mémoire, ou vous collez un résumé qui a perdu l’essentiel.

bcc, c’est la copie cachée d’un e-mail, appliquée à la salle de réunion. Votre agent reçoit sa propre copie de ce qui s’est dit, et vous n’avez qu’à enregistrer.

| | |
|---|---|
| **Vous enregistrez. Votre agent fait le reste.** | bcc est un harnais pour votre agent. Il lit la réunion, demande ce qu’il n’a pas compris et retient votre réponse. |
| **Plus vous enregistrez, mieux il comprend.** | Votre agent demande une fois pour une voix ou un mot. bcc garde votre réponse sur votre Mac et tombe juste tout seul à la réunion suivante. |
| **Les résumés perdent la partie dont vous aviez besoin.** | Parce que c’est dans le résumé que le sens se perd. Votre agent a le contexte qui manque à un outil générique : il lit la transcription complète et répond en fonction de votre vrai travail. |

## Vous enregistrez. Votre agent fait le reste.

1. **Vous enregistrez.** Un raccourci, ⌥R par défaut. bcc transcrit chaque mot sur votre Mac, dans 100 langues, et sépare les voix.
2. **Votre agent la lit.** Un agent connecté apprend l’arrivée de la transcription dans son message suivant et la lit avec ce qu’il sait déjà de votre travail.
3. **Il demande ce qui lui a échappé.** Qui est l’Intervenant 2 ? « plane engine » est-il un nom de produit ? Il demande une fois, à la fin de sa réponse.
4. **bcc retient.** Votre réponse est enregistrée comme une voix, une note sur cette personne ou un mot du dictionnaire, dans de simples fichiers sur votre Mac.
5. **La réunion suivante est juste.** bcc nomme cette voix et écrit ce mot correctement tout seul. Les questions se font plus rares à chaque fois.

```mermaid
flowchart LR
    A["⌥R<br/>enregistrer"] --> B["bcc<br/>sur votre Mac"]
    B --> C["Intervenants<br/>séparés et nommés"]
    C --> D["transcript.md<br/>dans ~/Meetings"]
    D --> E["Une ligne<br/>dans votre prochain message"]
    E --> F["L’agent la lit<br/>et répond"]
    F -. "bcc name · bcc person · bcc word" .-> B
```

## Au fond, bcc est une skill. L’app n’est que son micro.

Ce que vous installez dans votre agent, c’est une page de Markdown open source : comment lire une réunion, quoi demander et où enregistrer la réponse. L’app Mac enregistre et transcrit pour que la skill ait quelque chose à lire.

- **Une skill ouverte.** Sous licence MIT, et assez courte pour être lue. Changez la façon dont votre agent lit une réunion en modifiant un fichier texte.
- **De simples fichiers.** Les transcriptions sont du Markdown dans `~/Meetings`. Les noms, les notes et les mots sont des fichiers dans `~/.config/bcc`. Votre agent peut tout faire en ligne de commande.
- **Sur votre Mac.** L’enregistrement, la transcription et les voix tournent en local. Pas de compte, pas de données d’usage, gratuit.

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

« Connecter » dans l’app ajoute un hook à Claude Code (`~/.claude/settings.json`) ou à Codex (`~/.codex/hooks.json`). Quand une transcription est nouvelle, le hook ajoute l’emplacement du fichier à votre prochain message, et l’agent lit le fichier sur votre Mac. Une copie du fichier de réglages d’avant est conservée à côté, et « Déconnecter » retire le hook. Codex n’exécute un nouveau hook qu’après votre accord dans Codex.

## S’améliore à chaque réunion

Votre agent demande une fois pour une voix ou un mot. bcc garde votre réponse sur votre Mac et tombe juste tout seul à la réunion suivante.

```sh
bcc name latest 2 "Jihun"                    # a voice: recognized in every meeting after
bcc person "Jihun" "backend lead, owns the migration"   # a note about a person: your agent reads it next time
bcc word "plane engine -> Plain engine"       # a word: written right from then on
```

<img src="../../docs/assets/dictionary.png" alt="bcc Dictionary" width="100%" />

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

Votre agent vous interroge sur les intervenants et les mots qu’il n’a pas compris. Répondez une fois : bcc reconnaît cette voix dans les réunions suivantes et écrit ce mot correctement désormais. Tout est conservé dans de simples fichiers sur votre Mac.
</details>

<details>
<summary><b>Que faut-il pour l’utiliser ?</b></summary>

Un Mac avec puce Apple et macOS 14 ou ultérieur. La première configuration télécharge un modèle vocal d’environ 50 Mo.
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

tinyasr (Apache-2.0) · SpeakerKit Core ML (CC BY 4.0) · WhisperKit (MIT) · Sparkle (MIT): [THIRD-PARTY.txt](../../THIRD-PARTY.txt)
