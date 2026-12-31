<div align="center">

<img src="../../docs/assets/banner.png" alt="bcc your agent." width="100%" />

**Cuando termina la reunión, tu agente ya lo sabe.**

<p>
  <a href="https://bccyouragent.com"><img src="https://img.shields.io/badge/Download-Apple%20Silicon-131416?style=for-the-badge&logo=apple&logoColor=white" alt="Descargar gratis" /></a>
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
  <b>Español</b> ·
  <a href="README.fr.md">Français</a> ·
  <a href="README.de.md">Deutsch</a> ·
  <a href="README.pt-BR.md">Português</a>
</p>

<img src="../../docs/assets/hero.png" alt="bcc" width="100%" />

<sub>La transcripción que escribió bcc y lo que responde un agente a <code>/bcc</code>. Reunión de ejemplo.</sub>

</div>

bcc graba la sala, la transcribe en tu Mac y le entrega a tu agente cada palabra. Sin resumen de por medio.

Una app para la barra de menús del Mac que graba una reunión, la transcribe en tu equipo y separa a los hablantes, más una pequeña skill de código abierto que enseña a tu agente a leer el resultado. Como la copia oculta (bcc) de un correo, tu agente recibe discretamente una copia de lo que se dijo.

<div align="center">
<img src="../../docs/assets/demo.gif" alt="bcc" width="100%" />
</div>

## Inicio rápido

### 1. Instalar

Elige la forma que te venga mejor.

**1.1 Descarga la app**

<a href="https://bccyouragent.com"><img src="https://img.shields.io/badge/⬇%20Apple%20Silicon-.dmg-131416?style=for-the-badge&logo=apple&logoColor=white" alt="Descargar gratis" /></a>

Al abrirla, la configuración pregunta tres cosas: el micrófono, tu idioma y si avisar a tus agentes. Termina con una grabación real, para que veas el ciclo completo una vez.

**1.2 Añade la skill**

```bash
npx skills add bccyouragent/bcc
```

**1.3 O deja que tu agente lo configure**

Pega esto en Claude Code o Codex:

```text
Set up bcc for me: https://github.com/bccyouragent/bcc

Read skills/bcc/references/install.md and follow the steps.
```

### 2. Un atajo para grabar

Pulsa ⌃⌥R desde cualquier app. Vuelve a pulsarlo cuando termine la reunión. Usa las teclas que quieras.

### 3. Tu agente ya lo tiene

Claude Code y Codex se enteran de la nueva transcripción en su siguiente mensaje. Nada que pegar. Nada que escribir.

```text
/bcc
```

Lee la transcripción y te dice qué se decidió, qué queda abierto y quién hace qué, con la hora de cada punto.

## Lo más destacado

| | |
|---|---|
| **Un atajo para grabar** | Pulsa ⌃⌥R desde cualquier app. Vuelve a pulsarlo cuando termine la reunión. Usa las teclas que quieras. |
| **Transcrito en tu Mac** | Whisper funciona en local sobre Apple Silicon, en 100 idiomas. El audio y el texto se quedan en una carpeta tuya. |
| **Sabe quién dijo qué** | Las voces se separan solas. Pon nombre a un hablante una vez y bcc lo reconoce la próxima. |
| **Tu agente ya lo tiene** | Claude Code y Codex se enteran de la nueva transcripción en su siguiente mensaje. Nada que pegar. Nada que escribir. |
| **Nombra una voz una vez** | bcc separa a los hablantes por sí solo. Ponle nombre a uno y reconocerá esa voz en todas las reuniones siguientes. |
| **Corrige una palabra una vez** | Nombres de producto, personas, jerga del equipo. Corrige una y bcc la escribe bien desde entonces. Tu agente también puede enseñarle. |
| **Gratis** | Sin cuenta, sin suscripción, sin límite de grabaciones. La skill tiene licencia MIT. La app para Mac es una descarga gratuita aparte. Usarla por tu cuenta seguirá siendo gratis. |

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

```mermaid
flowchart LR
    A["⌃⌥R<br/>grabar"] --> B["Whisper<br/>en tu Mac"]
    B --> C["Hablantes<br/>separados y con nombre"]
    C --> D["transcript.md<br/>en ~/Meetings"]
    D --> E["Una línea<br/>en tu siguiente mensaje"]
    E --> F["El agente la lee<br/>y responde"]
    F -. "bcc name · bcc word" .-> B
```

«Conectar» en la app añade un hook a Claude Code (`~/.claude/settings.json`) o Codex (`~/.codex/hooks.json`). Cuando hay una transcripción nueva, el hook añade la ubicación del archivo a tu siguiente mensaje, y el agente lee el archivo en tu Mac. Se guarda al lado una copia del archivo de ajustes anterior, y «Desconectar» quita el hook. Codex solo ejecuta un hook nuevo después de que lo apruebes en Codex.

## Mejora con cada reunión

Dile a bcc un nombre o una palabra una sola vez. Lo recuerda en tu Mac y acierta solo en la siguiente reunión.

<img src="../../docs/assets/dictionary.png" alt="bcc Dictionary" width="100%" />

## Hecho para tu agente, no para un panel.

Las herramientas de reuniones escriben notas para que la gente las hojee. bcc le da la fuente a quien hace tu trabajo.

| | bcc | Tomadores de notas en la nube<br><sub>bots que entran en tus llamadas</sub> | Apps de resumen<br><sub>notas escritas por ti</sub> | Notas de voz<br><sub>y lo pegas tú</sub> |
|---|:---:|:---:|:---:|:---:|
| Tu agente lee la transcripción completa | **Cada palabra** | Exportar y pegar | Solo resumen | Lo pegas tú |
| El audio no sale de tu Mac | **En el equipo** | Se sube | Se sube | En el equipo |
| Funciona en una sala, no solo en llamadas | **Cualquier sala** | Solo llamadas | Sí | Sí |
| Hablantes separados y con nombre | **Automático** | Sí | No | No |
| Sin bot en la reunión | **Sin bot** | Entra un bot | Sin bot | Sin bot |
| Gratis | **Gratis** | Suscripción | Suscripción | Gratis |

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
bcc transcribe <audio file> [--language xx] [--speakers N]
bcc name <id|latest> <speaker number> <name>    name a voice; bcc recognizes it next time
bcc title <id|latest> <title>   rename a recording
bcc word "<term>"               teach a word bcc keeps getting wrong
bcc word "<wrong> -> <right>"   fix a word every time it is misheard
bcc words                       print the dictionary
bcc people                      voices bcc recognizes
bcc connect|disconnect claude|codex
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

Nombra a un hablante una vez y bcc reconocerá esa voz en reuniones posteriores. Corrige una palabra mal oída una vez y quedará corregida desde entonces. Ambas cosas se guardan en archivos de texto en tu Mac, y tu agente puede añadir más desde la línea de comandos.
</details>

<details>
<summary><b>¿Qué necesito para usarla?</b></summary>

Un Mac con Apple Silicon y macOS 14 o posterior. La primera configuración descarga unos 1,5 GB de modelos de voz.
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
