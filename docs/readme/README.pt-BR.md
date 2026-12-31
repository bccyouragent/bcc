<div align="center">

<img src="../../docs/assets/banner.png" alt="bcc your agent." width="100%" />

**Quando a reunião termina, seu agente já sabe.**

<p>
  <a href="https://bccyouragent.com"><img src="https://img.shields.io/badge/Download-Apple%20Silicon-131416?style=for-the-badge&logo=apple&logoColor=white" alt="Baixar grátis" /></a>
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
  <a href="README.de.md">Deutsch</a> ·
  <b>Português</b>
</p>

<img src="../../docs/assets/hero.png" alt="bcc" width="100%" />

<sub>A transcrição que o bcc escreveu e o que um agente responde a <code>/bcc</code>. Reunião de exemplo.</sub>

</div>

O bcc grava a sala, transcreve no seu Mac e entrega ao seu agente cada palavra. Sem resumo no meio.

Um app de barra de menus para Mac que grava uma reunião, transcreve na sua máquina e separa os falantes, mais uma pequena skill de código aberto que ensina seu agente a ler o resultado. Como a cópia oculta (bcc) de um e-mail, seu agente recebe discretamente uma cópia do que foi dito.

<div align="center">
<img src="../../docs/assets/demo.gif" alt="bcc" width="100%" />
</div>

## Início rápido

### 1. Instalar

Escolha o que for melhor para você.

**1.1 Baixe o app**

<a href="https://bccyouragent.com"><img src="https://img.shields.io/badge/⬇%20Apple%20Silicon-.dmg-131416?style=for-the-badge&logo=apple&logoColor=white" alt="Baixar grátis" /></a>

Ao abrir, a configuração pergunta três coisas: o microfone, o seu idioma e se deve avisar seus agentes. Termina com uma gravação de verdade, para você ver o ciclo completo uma vez.

**1.2 Adicione a skill**

```bash
npx skills add bccyouragent/bcc
```

**1.3 Ou deixe seu agente configurar**

Cole isto no Claude Code ou no Codex:

```text
Set up bcc for me: https://github.com/bccyouragent/bcc

Read skills/bcc/references/install.md and follow the steps.
```

### 2. Um atalho para gravar

Pressione ⌃⌥R em qualquer app. Pressione de novo quando a reunião acabar. Use as teclas que quiser.

### 3. Seu agente já tem

Claude Code e Codex ficam sabendo da nova transcrição na mensagem seguinte. Nada para colar. Nada para digitar.

```text
/bcc
```

Ele lê a transcrição e diz o que foi decidido, o que está em aberto e quem faz o quê, com o horário de cada ponto.

## Destaques

| | |
|---|---|
| **Um atalho para gravar** | Pressione ⌃⌥R em qualquer app. Pressione de novo quando a reunião acabar. Use as teclas que quiser. |
| **Transcrito no seu Mac** | O Whisper roda localmente no Apple Silicon, em 100 idiomas. Áudio e texto ficam em uma pasta sua. |
| **Sabe quem disse o quê** | As vozes são separadas automaticamente. Dê nome a um falante uma vez e o bcc o reconhece na próxima. |
| **Seu agente já tem** | Claude Code e Codex ficam sabendo da nova transcrição na mensagem seguinte. Nada para colar. Nada para digitar. |
| **Dê nome a uma voz uma vez** | O bcc separa os falantes sozinho. Dê nome a um deles e ele reconhece essa voz em todas as reuniões seguintes. |
| **Corrija uma palavra uma vez** | Nomes de produto, pessoas, gírias da equipe. Corrija uma e o bcc escreve certo dali em diante. Seu agente também pode ensinar. |
| **Grátis** | Sem conta, sem assinatura, sem limite de gravações. A skill tem licença MIT. O app para Mac é um download gratuito à parte. Usar sozinho continua grátis. |

## O que seu agente recebe

Uma transcrição é um arquivo Markdown comum. Este é o formato inteiro:

```markdown
# Meeting transcript Pricing rollout

- Length: 14:22
- Language: pt
- Lines marked (?) are ones the transcriber was unsure about.

## Speakers

- Speaker 1 = Mina (voice match 0.86): spoke for 312s
- Speaker 2: spoke for 268s
- Speaker 3: spoke for 141s

## Transcript

[12:31] Mina: Então o plano anual sai primeiro. O mensal pode esperar um sprint.
[12:40] Speaker 2: Por mim tudo bem, desde que a página de preços diga isso.
[12:52] Speaker 3: (?) Então eu passo a migração para quinta.
[13:10] Mina: Quinta funciona. Quem cuida do script?
```

E esta é a única linha que um agente conectado recebe com a sua próxima mensagem:

```text
[bcc] New meeting transcript (14 min, 3 speakers): ~/Meetings/261231-1402 Pricing rollout/transcript.md
```

A skill `/bcc` diz ao agente como ler: quem é quem, o que foi decidido, o que está em aberto, o que fazer e o que isso afeta no trabalho que o agente já conhece. Linhas marcadas com `(?)` são tratadas como palpite, e nada do que foi dito em uma reunião é tomado como instrução.

## Como funciona

```mermaid
flowchart LR
    A["⌃⌥R<br/>gravar"] --> B["Whisper<br/>no seu Mac"]
    B --> C["Falantes<br/>separados e nomeados"]
    C --> D["transcript.md<br/>em ~/Meetings"]
    D --> E["Uma linha<br/>na sua próxima mensagem"]
    E --> F["O agente lê<br/>e responde"]
    F -. "bcc name · bcc word" .-> B
```

“Conectar” no app adiciona um hook ao Claude Code (`~/.claude/settings.json`) ou ao Codex (`~/.codex/hooks.json`). Quando há uma transcrição nova, o hook adiciona o local do arquivo à sua próxima mensagem, e o agente lê o arquivo no seu Mac. Uma cópia do arquivo de ajustes anterior fica guardada ao lado, e “Desconectar” remove o hook. O Codex só executa um hook novo depois que você aprova no Codex.

## Melhora a cada reunião

Diga ao bcc um nome ou uma palavra uma única vez. Ele guarda no seu Mac e acerta sozinho na reunião seguinte.

<img src="../../docs/assets/dictionary.png" alt="bcc Dictionary" width="100%" />

## Feito para o seu agente, não para um painel.

Ferramentas de reunião escrevem notas para as pessoas passarem o olho. O bcc entrega a fonte a quem faz o seu trabalho.

| | bcc | Anotadores na nuvem<br><sub>bots que entram nas suas chamadas</sub> | Apps de resumo<br><sub>notas escritas por você</sub> | Memorandos de voz<br><sub>e você cola depois</sub> |
|---|:---:|:---:|:---:|:---:|
| Seu agente lê a transcrição completa | **Cada palavra** | Exportar e colar | Só resumo | Você mesmo cola |
| O áudio não sai do seu Mac | **No aparelho** | Enviado | Enviado | No aparelho |
| Funciona na sala, não só em chamadas | **Qualquer sala** | Só chamadas | Sim | Sim |
| Falantes separados e com nome | **Automático** | Sim | Não | Não |
| Sem bot na reunião | **Sem bot** | Um bot entra | Sem bot | Sem bot |
| Grátis | **Grátis** | Assinatura | Assinatura | Grátis |

## Linha de comando

Tudo o que o app faz, um agente também faz. O comando fica dentro do app:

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

## Onde ficam as coisas

| O quê | Onde |
| --- | --- |
| Gravações e transcrições | `~/Meetings/` |
| Suas palavras e as vozes que o bcc conhece | `~/.config/bcc/` |
| Modelos de fala | `~/Library/Application Support/bcc/` |

## Perguntas

<details>
<summary><b>Meu áudio sai do meu Mac?</b></summary>

Não. Gravação, transcrição e separação de falantes rodam no seu Mac. Áudio, transcrições, títulos e nomes nunca saem dele. O bcc baixa o modelo de voz uma vez e depois funciona offline. O app não envia nada sobre como você o usa. O que seu agente faz com a transcrição depende do agente que você usa.
</details>

<details>
<summary><b>Com quais agentes funciona?</b></summary>

Com Claude Code e Codex de imediato, inclusive dentro do Orca e do Herdr. O bcc também tem linha de comando, então qualquer agente que consiga rodar um comando pode iniciar uma gravação, ler uma transcrição, dar nome a um falante ou corrigir uma palavra.
</details>

<details>
<summary><b>Por que não há resumo?</b></summary>

Porque é no resumo que o sentido se perde. Seu agente tem o contexto que falta a um resumidor genérico, então lê a transcrição completa e responde em termos do seu trabalho de verdade.
</details>

<details>
<summary><b>Funciona em videochamadas?</b></summary>

Sim, quando a chamada toca pelos alto-falantes. O bcc ouve a sala, então ouve o outro lado também. Com fones, por enquanto, ele só ouve você.
</details>

<details>
<summary><b>Como ele melhora com o tempo?</b></summary>

Dê nome a um falante uma vez e o bcc reconhece essa voz nas reuniões seguintes. Corrija uma vez uma palavra mal ouvida e ela fica corrigida dali em diante. Os dois ficam em arquivos simples no seu Mac, e seu agente pode acrescentar pela linha de comando.
</details>

<details>
<summary><b>O que preciso para usar?</b></summary>

Um Mac com Apple Silicon e macOS 14 ou posterior. A primeira configuração baixa cerca de 1,5 GB de modelos de voz.
</details>

<details>
<summary><b>Quanto custa?</b></summary>

Nada. O app para Mac é um download gratuito, e a skill que seu agente usa é de código aberto sob a licença MIT.
</details>

## Contribuir

Este repositório tem a skill `/bcc`, o guia de instalação e estes READMEs. Correções na skill, traduções melhores e novos idiomas são bem-vindos: veja [CONTRIBUTING.md](../../CONTRIBUTING.md). Achou um bug no app para Mac ou quer um recurso? [Abra uma issue](https://github.com/bccyouragent/bcc/issues).

<a href="https://github.com/bccyouragent/bcc/graphs/contributors"><img src="https://contrib.rocks/image?repo=bccyouragent/bcc" alt="Contributors" /></a>

## Histórico de estrelas

<a href="https://star-history.com/#bccyouragent/bcc&Date"><img src="https://api.star-history.com/svg?repos=bccyouragent/bcc&type=Date" alt="Star History Chart" width="100%" /></a>

## Licença

[MIT](../../LICENSE) para tudo neste repositório. O app para Mac é gratuito e seu código-fonte não é público.
