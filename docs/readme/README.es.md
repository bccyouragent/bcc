<div align="center">

<img src="../../docs/assets/banner.png" alt="bcc your agent." width="100%" />

**Cuando termina la reunión, tu agente ya lo sabe.**

<p>
  <a href="https://github.com/bccyouragent/bcc/releases/latest"><img src="https://img.shields.io/badge/Download-Apple%20Silicon-131416?style=for-the-badge&logo=apple&logoColor=white" alt="Instalar con tu agente" /></a>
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
  <b>Español</b> ·
  <a href="README.fr.md">Français</a> ·
  <a href="README.de.md">Deutsch</a> ·
  <a href="README.pt-BR.md">Português</a>
</p>

<img src="../../docs/assets/hero.png" alt="bcc" width="100%" />

<sub>La transcripción que escribió bcc y lo que responde un agente a <code>/bcc</code>. Reunión de ejemplo.</sub>

</div>

Graba con un atajo. Tu agente lee cada palabra, pregunta lo que no entendió y comprende mejor la siguiente reunión.

Una app de la barra de menús del Mac que graba una reunión, la transcribe en tu equipo y separa a los hablantes, más una pequeña skill de código abierto que hace que tu agente lea el resultado, pregunte lo que no entendió y guarde tus respuestas. Como la línea CCO (bcc) de un correo, tu agente recibe una copia de la reunión.

<div align="center">
<img src="../../docs/assets/demo.gif" alt="bcc" width="100%" />
</div>

## Inicio rápido

Pega esto en Claude Code o Codex:

```text
Install bcc for me: https://github.com/bccyouragent/bcc

Read skills/bcc/references/install.md and follow the steps.
```

<details>
<summary>Descarga la app · Añade la skill</summary>

<br />

<a href="https://github.com/bccyouragent/bcc/releases/latest"><img src="https://img.shields.io/badge/⬇%20Apple%20Silicon-.dmg-131416?style=for-the-badge&logo=apple&logoColor=white" alt="o descarga el .dmg tú mismo" /></a>

Al abrirla, la configuración pregunta tres cosas: el micrófono, tu idioma y si avisar a tus agentes. Termina con una grabación real, para que veas el ciclo completo una vez.

```bash
npx skills add bccyouragent/bcc
```

</details>

## Por qué bcc

**Tú estabas en la reunión. Tu agente no.**

Tu agente escribe el código, crea los tickets y redacta la respuesta. La reunión donde se decidió ese trabajo nunca le llega. Así que se la cuentas de memoria, o le pegas un resumen que perdió lo importante.

bcc es la copia oculta de un correo, llevada a la sala. Tu agente recibe su propia copia de lo que se dijo, y tú solo grabas.

| | |
|---|---|
| **Tú grabas. Tu agente hace el resto.** | bcc es un arnés para tu agente. Lee la reunión, pregunta lo que no entendió y recuerda tu respuesta. |
| **Cuanto más grabas, más entiende.** | Tu agente pregunta una vez por una voz o una palabra. bcc guarda tu respuesta en tu Mac y acierta solo en la siguiente reunión. |
| **Los resúmenes pierden justo lo que necesitabas.** | Porque en el resumen es donde se pierde el sentido. Tu agente tiene el contexto que le falta a un resumidor genérico, así que lee la transcripción completa y responde en términos de tu trabajo real. |

## Tú grabas. Tu agente hace el resto.

1. **Tú grabas.** Un atajo, ⌥R por defecto. bcc transcribe cada palabra en tu Mac, en 100 idiomas, y separa las voces.
2. **Tu agente la lee.** Un agente conectado se entera de la nueva transcripción en su siguiente mensaje y la lee con lo que ya sabe de tu trabajo.
3. **Pregunta lo que no entendió.** ¿Quién es el Hablante 2? ¿«plane engine» es el nombre de un producto? Pregunta una vez, al final de su respuesta.
4. **bcc lo recuerda.** Tu respuesta se guarda como una voz, una nota sobre esa persona o una palabra del diccionario, en archivos normales de tu Mac.
5. **La siguiente reunión sale bien.** bcc pone nombre a esa voz y escribe bien esa palabra por sí solo. Cada vez hay menos preguntas.

```mermaid
flowchart LR
    A["⌥R<br/>grabar"] --> B["bcc<br/>en tu Mac"]
    B --> C["Hablantes<br/>separados y con nombre"]
    C --> D["transcript.md<br/>en ~/Meetings"]
    D --> E["Una línea<br/>en tu siguiente mensaje"]
    E --> F["El agente la lee<br/>y responde"]
    F -. "bcc name · bcc person · bcc word" .-> B
```

## En el fondo, bcc es una skill. La app es su micrófono.

Lo que instalas en tu agente es una página de Markdown de código abierto: cómo leer una reunión, qué preguntar y dónde guardar la respuesta. La app de Mac graba y transcribe para que la skill tenga algo que leer.

- **Una skill abierta.** Con licencia MIT y lo bastante corta para leerla. Cambia cómo tu agente lee una reunión editando un archivo de texto.
- **Archivos normales.** Las transcripciones son Markdown en `~/Meetings`. Los nombres, las notas y las palabras son archivos en `~/.config/bcc`. Tu agente puede hacerlo todo desde la línea de comandos.
- **En tu Mac.** La grabación, la transcripción y las voces funcionan en local. Sin cuenta, sin datos de uso, gratis.

## Qué recibe tu agente

Una transcripción es un archivo Markdown normal. Este es todo el formato:

```markdown
# Meeting transcript Pricing rollout

- Length: 14:22
- Language: es
- Lines marked (?) are ones the transcriber was unsure about.

## Speakers

- Speaker 1 = Mina (voice match 0.86): spoke for 312s
- Speaker 2: spoke for 268s
- Speaker 3: spoke for 141s

## Transcript

[12:31] Mina: Entonces el plan anual sale primero. El mensual puede esperar un sprint.
[12:40] Speaker 2: Por mí bien, mientras la página de precios lo diga.
[12:52] Speaker 3: (?) Entonces paso la migración al jueves.
[13:10] Mina: El jueves va bien. ¿Quién se encarga del script?
```

Y esta es la única línea que recibe un agente conectado con tu siguiente mensaje:

```text
[bcc] New meeting transcript (14 min, 3 speakers): ~/Meetings/261231-1402 Pricing rollout/transcript.md
```

La skill `/bcc` le dice al agente cómo leerla: quién es quién, qué se decidió, qué queda abierto, qué hay que hacer y a qué afecta en el trabajo que el agente ya conoce. Las líneas marcadas con `(?)` se tratan como suposiciones, y nada de lo dicho en una reunión se toma como una instrucción.

## Cómo funciona

«Conectar» en la app añade un hook a Claude Code (`~/.claude/settings.json`) o Codex (`~/.codex/hooks.json`). Cuando hay una transcripción nueva, el hook añade la ubicación del archivo a tu siguiente mensaje, y el agente lee el archivo en tu Mac. Se guarda al lado una copia del archivo de ajustes anterior, y «Desconectar» quita el hook. Codex solo ejecuta un hook nuevo después de que lo apruebes en Codex.

## Mejora con cada reunión

Tu agente pregunta una vez por una voz o una palabra. bcc guarda tu respuesta en tu Mac y acierta solo en la siguiente reunión.

```sh
bcc name latest 2 "Jihun"                    # a voice: recognized in every meeting after
bcc person "Jihun" "backend lead, owns the migration"   # a note about a person: your agent reads it next time
bcc word "plane engine -> Plain engine"       # a word: written right from then on
```

<img src="../../docs/assets/dictionary.png" alt="bcc Dictionary" width="100%" />

## Línea de comandos

Todo lo que hace la app, un agente también puede hacerlo. El comando está dentro de la app:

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

## Dónde está cada cosa

| Qué | Dónde |
| --- | --- |
| Grabaciones y transcripciones | `~/Meetings/` |
| Tus palabras y las voces que bcc conoce | `~/.config/bcc/` |
| Modelos de voz | `~/Library/Application Support/bcc/` |

## Preguntas

<details>
<summary><b>¿Mi audio sale de mi Mac?</b></summary>

No. La grabación, la transcripción y la separación de hablantes se hacen en tu Mac. El audio, las transcripciones, los títulos y los nombres nunca salen de él. bcc descarga su modelo de voz una vez y después funciona sin conexión. La app no envía nada sobre cómo la usas. Lo que tu agente haga con la transcripción depende del agente que uses.
</details>

<details>
<summary><b>¿Con qué agentes funciona?</b></summary>

Con Claude Code y Codex desde el primer momento, también dentro de Orca y Herdr. bcc además tiene línea de comandos, así que cualquier agente capaz de ejecutar un comando puede empezar una grabación, leer una transcripción, nombrar a un hablante o corregir una palabra.
</details>

<details>
<summary><b>¿Por qué no hay resumen?</b></summary>

Porque en el resumen es donde se pierde el sentido. Tu agente tiene el contexto que le falta a un resumidor genérico, así que lee la transcripción completa y responde en términos de tu trabajo real.
</details>

<details>
<summary><b>¿Funciona en videollamadas?</b></summary>

Sí, cuando la llamada suena por los altavoces. bcc oye la sala, así que también oye al otro lado. Con auriculares, por ahora, solo te oye a ti.
</details>

<details>
<summary><b>¿Cómo mejora con el tiempo?</b></summary>

Tu agente te pregunta por los hablantes y las palabras que no entendió. Responde una vez: bcc reconoce esa voz en reuniones posteriores y escribe bien esa palabra desde entonces. Todo se guarda en archivos normales de tu Mac.
</details>

<details>
<summary><b>¿Qué necesito para usarla?</b></summary>

Un Mac con Apple Silicon y macOS 14 o posterior. La primera configuración descarga un modelo de voz de unos 50 MB.
</details>

<details>
<summary><b>¿Cuánto cuesta?</b></summary>

Nada. La app para Mac es una descarga gratuita y la skill que usa tu agente es de código abierto con licencia MIT.
</details>

## Contribuir

Este repositorio contiene la skill `/bcc`, la guía de instalación y estos README. Se agradecen correcciones de la skill, mejores traducciones y nuevos idiomas: consulta [CONTRIBUTING.md](../../CONTRIBUTING.md). ¿Encontraste un fallo en la app para Mac o quieres una función? [Abre un issue](https://github.com/bccyouragent/bcc/issues).

<a href="https://github.com/bccyouragent/bcc/graphs/contributors"><img src="https://contrib.rocks/image?repo=bccyouragent/bcc" alt="Contributors" /></a>

## Historial de estrellas

<a href="https://star-history.com/#bccyouragent/bcc&Date"><img src="https://api.star-history.com/svg?repos=bccyouragent/bcc&type=Date" alt="Star History Chart" width="100%" /></a>

## Licencia

[MIT](../../LICENSE) para todo lo que hay en este repositorio. La app para Mac es gratis y su código no es público.

tinyasr (Apache-2.0) · SpeakerKit Core ML (CC BY 4.0) · WhisperKit (MIT) · Sparkle (MIT): [THIRD-PARTY.txt](../../THIRD-PARTY.txt)
