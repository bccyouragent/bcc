<div align="center">

<img src="../../docs/assets/banner.png" alt="bcc your agent." width="100%" />

**Quando a reunião termina, seu agente já sabe.**

<p>
  <a href="https://github.com/bccyouragent/bcc/releases/latest"><img src="https://img.shields.io/badge/Download-Apple%20Silicon-131416?style=for-the-badge&logo=apple&logoColor=white" alt="Instalar com seu agente" /></a>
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
  <a href="README.de.md">Deutsch</a> ·
  <b>Português</b>
</p>

<img src="../../docs/assets/hero.png" alt="bcc" width="100%" />

<sub>A transcrição que o bcc escreveu e o que um agente responde a <code>/bcc</code>. Reunião de exemplo.</sub>

</div>

Grave com um atalho. Seu agente lê cada palavra, pergunta o que não entendeu e entende melhor a próxima reunião.

Um app da barra de menus do Mac que grava uma reunião, transcreve na sua máquina e separa os falantes, mais uma pequena skill de código aberto que faz o seu agente ler o resultado, perguntar o que não entendeu e salvar as suas respostas. Como a linha Cco (bcc) de um e-mail, seu agente recebe uma cópia da reunião.

<div align="center">
<img src="../../docs/assets/demo.gif" alt="bcc" width="100%" />
</div>

## Início rápido

Cole isto no Claude Code ou no Codex:

```text
Install bcc for me: https://github.com/bccyouragent/bcc

Read skills/bcc/references/install.md and follow the steps.
```

<details>
<summary>Baixe o app · Adicione a skill</summary>

<br />

<a href="https://github.com/bccyouragent/bcc/releases/latest"><img src="https://img.shields.io/badge/⬇%20Apple%20Silicon-.dmg-131416?style=for-the-badge&logo=apple&logoColor=white" alt="ou baixe o .dmg você mesmo" /></a>

Ao abrir, a configuração pergunta três coisas: o microfone, o seu idioma e se deve avisar seus agentes. Termina com uma gravação de verdade, para você ver o ciclo completo uma vez.

```bash
npx skills add bccyouragent/bcc
```

</details>

## Por que bcc

**Você estava na reunião. Seu agente, não.**

Seu agente escreve o código, abre os tickets e rascunha a resposta. A reunião em que esse trabalho foi decidido nunca chega até ele. Então você reconta de memória, ou cola um resumo que perdeu o ponto.

O bcc é a cópia oculta de um e-mail, levada para a sala. Seu agente recebe a própria cópia do que foi dito, e você só grava.

| | |
|---|---|
| **Você grava. Seu agente faz o resto.** | O bcc é um harness para o seu agente. Ele lê a reunião, pergunta o que não entendeu e guarda a sua resposta. |
| **Quanto mais você grava, mais ele entende.** | Seu agente pergunta uma vez sobre uma voz ou uma palavra. O bcc guarda a sua resposta no seu Mac e acerta sozinho na próxima reunião. |
| **Resumos perdem justamente a parte de que você precisava.** | Porque é no resumo que o sentido se perde. Seu agente tem o contexto que falta a um resumidor genérico, então lê a transcrição completa e responde em termos do seu trabalho de verdade. |

## Você grava. Seu agente faz o resto.

1. **Você grava.** Um atalho, ⌥R por padrão. O bcc transcreve cada palavra no seu Mac, em 100 idiomas, e separa as vozes.
2. **Seu agente lê.** Um agente conectado fica sabendo da nova transcrição na próxima mensagem e a lê com o que já sabe do seu trabalho.
3. **Ele pergunta o que não entendeu.** Quem é o Falante 2? “plane engine” é nome de produto? Ele pergunta uma vez, no fim da resposta.
4. **O bcc guarda.** Sua resposta é salva como uma voz, uma nota sobre essa pessoa ou uma palavra do dicionário, em arquivos comuns no seu Mac.
5. **A próxima reunião sai certa.** O bcc dá nome a essa voz e escreve essa palavra certo sozinho. As perguntas diminuem a cada vez.

```mermaid
flowchart LR
    A["⌥R<br/>gravar"] --> B["bcc<br/>no seu Mac"]
    B --> C["Falantes<br/>separados e nomeados"]
    C --> D["transcript.md<br/>em ~/Meetings"]
    D --> E["Uma linha<br/>na sua próxima mensagem"]
    E --> F["O agente lê<br/>e responde"]
    F -. "bcc name · bcc person · bcc word" .-> B
```

## No fundo, o bcc é uma skill. O app é só o microfone.

O que você instala no seu agente é uma página de Markdown de código aberto: como ler uma reunião, o que perguntar e onde salvar a resposta. O app de Mac grava e transcreve para que a skill tenha o que ler.

- **Uma skill aberta.** Licença MIT, e curta o bastante para ler. Mude como seu agente lê uma reunião editando um arquivo de texto.
- **Arquivos comuns.** As transcrições são Markdown em `~/Meetings`. Nomes, notas e palavras são arquivos em `~/.config/bcc`. Seu agente faz tudo pela linha de comando.
- **No seu Mac.** Gravação, transcrição e vozes rodam localmente. Sem conta, sem dados de uso, grátis.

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

“Conectar” no app adiciona um hook ao Claude Code (`~/.claude/settings.json`) ou ao Codex (`~/.codex/hooks.json`). Quando há uma transcrição nova, o hook adiciona o local do arquivo à sua próxima mensagem, e o agente lê o arquivo no seu Mac. Uma cópia do arquivo de ajustes anterior fica guardada ao lado, e “Desconectar” remove o hook. O Codex só executa um hook novo depois que você aprova no Codex.

## Melhora a cada reunião

Seu agente pergunta uma vez sobre uma voz ou uma palavra. O bcc guarda a sua resposta no seu Mac e acerta sozinho na próxima reunião.

```sh
bcc name latest 2 "Jihun"                    # a voice: recognized in every meeting after
bcc person "Jihun" "backend lead, owns the migration"   # a note about a person: your agent reads it next time
bcc word "plane engine -> Plain engine"       # a word: written right from then on
```

<img src="../../docs/assets/dictionary.png" alt="bcc Dictionary" width="100%" />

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

Seu agente pergunta sobre os falantes e as palavras que não entendeu. Responda uma vez: o bcc reconhece essa voz nas próximas reuniões e escreve essa palavra certo dali em diante. Tudo fica em arquivos comuns no seu Mac.
</details>

<details>
<summary><b>O que preciso para usar?</b></summary>

Um Mac com Apple Silicon e macOS 14 ou posterior. A primeira configuração baixa um modelo de voz de cerca de 50 MB.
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

tinyasr (Apache-2.0) · SpeakerKit Core ML (CC BY 4.0) · WhisperKit (MIT) · Sparkle (MIT): [THIRD-PARTY.txt](../../THIRD-PARTY.txt)
