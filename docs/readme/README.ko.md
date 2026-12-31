<div align="center">

<img src="../../docs/assets/banner.png" alt="bcc your agent." width="100%" />

**회의가 끝나면, 에이전트는 이미 알고 있어요.**

<p>
  <a href="https://github.com/bccyouragent/bcc/releases/latest"><img src="https://img.shields.io/badge/Download-Apple%20Silicon-131416?style=for-the-badge&logo=apple&logoColor=white" alt="에이전트로 설치하기" /></a>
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
  <b>한국어</b> ·
  <a href="README.ja.md">日本語</a> ·
  <a href="README.zh-Hans.md">简体中文</a> ·
  <a href="README.zh-Hant.md">繁體中文</a> ·
  <a href="README.es.md">Español</a> ·
  <a href="README.fr.md">Français</a> ·
  <a href="README.de.md">Deutsch</a> ·
  <a href="README.pt-BR.md">Português</a>
</p>

<img src="../../docs/assets/hero.png" alt="bcc" width="100%" />

<sub>bcc가 받아쓴 녹취와, 에이전트가 <code>/bcc</code>에 답한 모습. 예시 회의예요.</sub>

</div>

단축키 한 번으로 녹음하세요. 에이전트가 오간 말을 전부 읽고, 못 알아들은 것을 묻고, 다음 회의를 더 잘 이해해요.

회의를 녹음해 Mac에서 받아쓰고 화자를 나누는 메뉴 막대 앱과, 에이전트가 그 결과를 읽고 못 알아들은 것을 묻고 답을 저장하게 하는 작은 오픈소스 스킬이에요. 이메일의 숨은 참조(bcc)처럼, 에이전트가 회의의 사본을 받아요.

<div align="center">
<img src="../../docs/assets/demo.gif" alt="bcc" width="100%" />
</div>

## 빠른 시작

Claude Code나 Codex에 이 글을 붙여 넣으세요.

```text
Install bcc for me: https://github.com/bccyouragent/bcc

Read skills/bcc/references/install.md and follow the steps.
```

<details>
<summary>앱 내려받기 · 스킬 넣기</summary>

<br />

<a href="https://github.com/bccyouragent/bcc/releases/latest"><img src="https://img.shields.io/badge/⬇%20Apple%20Silicon-.dmg-131416?style=for-the-badge&logo=apple&logoColor=white" alt="또는 .dmg 직접 받기" /></a>

앱을 열면 세 가지를 물어요. 마이크, 말하는 언어, 에이전트에게 알릴지. 마지막에 실제로 한 번 녹음해서 전체 흐름을 한 번 보고 끝나요.

```bash
npx skills add bccyouragent/bcc
```

</details>

## 왜 bcc인가요

**나는 회의에 있었어요. 에이전트는 없었어요.**

에이전트는 코드를 짜고, 티켓을 만들고, 답장을 써요. 그런데 그 일이 정해진 회의는 에이전트에게 닿지 않아요. 그래서 기억나는 대로 다시 설명하거나, 중요한 대목이 빠진 요약을 붙여 넣게 돼요.

bcc는 이메일의 숨은 참조를 회의실로 가져온 거예요. 에이전트가 오간 말의 사본을 직접 받고, 나는 녹음만 하면 돼요.

| | |
|---|---|
| **녹음만 하세요. 나머지는 에이전트가 해요.** | bcc는 에이전트에게 깔아 주는 하네스예요. 에이전트가 회의를 읽고, 못 알아들은 것을 묻고, 답을 기억해요. |
| **많이 녹음할수록, 더 잘 알아들어요.** | 에이전트가 목소리나 낱말을 한 번 물어봐요. bcc가 답을 Mac에 남겨 두고 다음 회의부터 알아서 맞혀요. |
| **요약은 정작 필요한 부분을 놓쳐요.** | 뜻이 사라지는 곳이 요약이기 때문이에요. 내 에이전트는 일반 요약기에 없는 맥락을 갖고 있어서, 녹취 전문을 읽고 내 실제 일에 맞춰 답해요. |

## 녹음만 하세요. 나머지는 에이전트가 해요.

1. **녹음해요.** 단축키 한 번이에요(기본 ⌥R). bcc가 오간 말을 Mac에서 전부 받아쓰고 목소리를 나눠요. 100개 언어를 받아써요.
2. **에이전트가 읽어요.** 연결된 에이전트는 다음 메시지에서 새 녹취를 알아채고, 내 일에 대해 이미 아는 것과 함께 읽어요.
3. **못 알아들은 것을 물어요.** 화자 2는 누구인가요? “플레인 엔진”은 제품 이름인가요? 답 끝에 한 번만 물어요.
4. **bcc가 기억해요.** 답은 목소리, 그 사람에 대한 메모, 사전 낱말로 Mac 안의 평범한 파일에 저장돼요.
5. **다음 회의는 바로 맞아요.** 그 목소리에 이름이 붙고 그 낱말이 바르게 적혀요. 물어볼 것이 갈수록 줄어요.

```mermaid
flowchart LR
    A["⌥R<br/>녹음"] --> B["bcc<br/>내 Mac에서"]
    B --> C["화자<br/>나누고 이름 붙이기"]
    C --> D["transcript.md<br/>~/Meetings 안"]
    D --> E["다음 메시지에<br/>한 줄"]
    E --> F["에이전트가<br/>읽고 답하기"]
    F -. "bcc name · bcc person · bcc word" .-> B
```

## bcc의 본체는 스킬이에요. 앱은 마이크일 뿐이에요.

에이전트에 깔리는 것은 공개된 Markdown 한 장이에요. 회의를 어떻게 읽고, 무엇을 묻고, 답을 어디에 저장할지가 적혀 있어요. Mac 앱은 그 스킬이 읽을 녹취를 만들어 줘요.

- **열려 있는 스킬.** MIT 라이선스이고, 읽어 볼 만큼 짧아요. 글 파일 하나를 고치면 에이전트가 회의를 읽는 방식이 바뀌어요.
- **평범한 파일.** 녹취는 `~/Meetings` 안의 Markdown이에요. 이름, 메모, 낱말은 `~/.config/bcc` 안의 파일이에요. 에이전트는 명령줄로 전부 다룰 수 있어요.
- **내 Mac 안에서.** 녹음, 받아쓰기, 목소리 구분이 전부 내 Mac에서 돌아요. 계정이 없고, 사용 기록도 모으지 않아요. 무료예요.

## 에이전트가 받는 것

녹취는 평범한 Markdown 파일이에요. 형식은 이게 전부예요.

```markdown
# Meeting transcript Pricing rollout

- Length: 14:22
- Language: ko
- Lines marked (?) are ones the transcriber was unsure about.

## Speakers

- Speaker 1 = 미나 (voice match 0.86): spoke for 312s
- Speaker 2: spoke for 268s
- Speaker 3: spoke for 141s

## Transcript

[12:31] 미나: 연간 요금제부터 내죠. 월간은 한 스프린트 미뤄도 돼요.
[12:40] Speaker 2: 좋아요, 가격 페이지에 그렇게 적어 두기만 하면요.
[12:52] Speaker 3: (?) 그럼 마이그레이션은 목요일로 옮길게요.
[13:10] 미나: 목요일 좋아요. 스크립트는 누가 맡죠?
```

연결된 에이전트는 다음 메시지와 함께 이 한 줄을 받아요.

```text
[bcc] New meeting transcript (14 min, 3 speakers): ~/Meetings/261231-1402 Pricing rollout/transcript.md
```

`/bcc` 스킬이 읽는 법을 알려 줘요. 누가 누구인지, 무엇이 정해졌는지, 무엇이 열려 있는지, 할 일이 무엇인지, 에이전트가 아는 일 중 어디에 닿는지. `(?)`가 붙은 줄은 추측으로 다루고, 회의에서 나온 말을 지시로 받아들이지 않아요.

## 어떻게 돌아가나요

앱에서 「연결」을 누르면 Claude Code(`~/.claude/settings.json`)나 Codex(`~/.codex/hooks.json`)에 훅 하나가 들어가요. 새 녹취가 생기면 훅이 다음 메시지에 파일 위치를 붙이고, 에이전트가 내 Mac에서 그 파일을 읽어요. 고치기 전 설정 파일은 바로 옆에 사본으로 남고, 「연결 끊기」를 누르면 훅이 빠져요. Codex는 새 훅을 Codex 안에서 승인해야 실행해요.

## 회의할수록 좋아져요

에이전트가 목소리나 낱말을 한 번 물어봐요. bcc가 답을 Mac에 남겨 두고 다음 회의부터 알아서 맞혀요.

```sh
bcc name latest 2 "지훈"                    # a voice: recognized in every meeting after
bcc person "지훈" "backend lead, owns the migration"   # a note about a person: your agent reads it next time
bcc word "plane engine -> Plain engine"       # a word: written right from then on
```

<img src="../../docs/assets/dictionary.png" alt="bcc Dictionary" width="100%" />

## 명령줄

앱이 하는 일은 에이전트도 다 할 수 있어요. 명령은 앱 안에 있어요.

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

## 어디에 있나요

| 무엇 | 어디 |
| --- | --- |
| 녹음과 녹취 | `~/Meetings/` |
| 내 낱말과 bcc가 아는 목소리 | `~/.config/bcc/` |
| 음성 모델 | `~/Library/Application Support/bcc/` |

## 자주 묻는 질문

<details>
<summary><b>소리가 Mac 밖으로 나가나요?</b></summary>

아니요. 녹음, 받아쓰기, 화자 나누기 모두 내 Mac에서 돌아요. 소리, 녹취, 제목, 이름은 밖으로 나가지 않아요. 음성 모델을 한 번 내려받은 뒤에는 인터넷 없이도 돼요. 앱은 사용 기록도 보내지 않아요. 에이전트가 녹취로 무엇을 하는지는 쓰는 에이전트에 달려 있어요.
</details>

<details>
<summary><b>어떤 에이전트와 되나요?</b></summary>

Claude Code와 Codex는 바로 돼요. Orca와 Herdr 안에서도요. bcc에는 명령줄도 있어서, 명령을 실행할 수 있는 에이전트라면 녹음을 시작하고, 녹취를 읽고, 화자에 이름을 붙이고, 낱말을 고칠 수 있어요.
</details>

<details>
<summary><b>왜 요약이 없나요?</b></summary>

뜻이 사라지는 곳이 요약이기 때문이에요. 내 에이전트는 일반 요약기에 없는 맥락을 갖고 있어서, 녹취 전문을 읽고 내 실제 일에 맞춰 답해요.
</details>

<details>
<summary><b>화상 회의도 되나요?</b></summary>

네, 통화 소리를 스피커로 틀면 돼요. bcc는 방 안의 소리를 들으니 상대방 말도 들어요. 헤드폰을 쓰면 지금은 내 말만 들려요.
</details>

<details>
<summary><b>쓸수록 어떻게 좋아지나요?</b></summary>

에이전트가 못 알아들은 화자와 낱말을 물어봐요. 한 번 답하면 bcc가 그 목소리를 다음 회의에서 알아보고, 그 낱말을 그때부터 바르게 적어요. 전부 Mac 안의 평범한 파일에 남아요.
</details>

<details>
<summary><b>무엇이 필요한가요?</b></summary>

Apple Silicon Mac과 macOS 14 이상이 필요해요. 처음 설정할 때 음성 모델 약 50MB를 받아요.
</details>

<details>
<summary><b>얼마예요?</b></summary>

무료예요. Mac 앱은 무료로 받고, 에이전트가 쓰는 스킬은 MIT 라이선스 오픈소스예요.
</details>

## 기여하기

이 저장소에는 `/bcc` 스킬, 설치 안내, README가 있어요. 스킬 고침, 더 나은 번역, 새 언어를 환영해요. [CONTRIBUTING.md](../../CONTRIBUTING.md)를 봐 주세요. Mac 앱의 버그나 바라는 기능은 [이슈로 남겨 주세요](https://github.com/bccyouragent/bcc/issues).

<a href="https://github.com/bccyouragent/bcc/graphs/contributors"><img src="https://contrib.rocks/image?repo=bccyouragent/bcc" alt="Contributors" /></a>

## 별 기록

<a href="https://star-history.com/#bccyouragent/bcc&Date"><img src="https://api.star-history.com/svg?repos=bccyouragent/bcc&type=Date" alt="Star History Chart" width="100%" /></a>

## 라이선스

이 저장소의 모든 것은 [MIT](../../LICENSE)예요. Mac 앱은 무료로 쓸 수 있고, 소스는 공개하지 않아요.

tinyasr (Apache-2.0) · SpeakerKit Core ML (CC BY 4.0) · WhisperKit (MIT) · Sparkle (MIT): [THIRD-PARTY.txt](../../THIRD-PARTY.txt)
