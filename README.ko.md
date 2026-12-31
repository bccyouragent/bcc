<div align="center">

<img src="docs/assets/banner.png" alt="bcc your agent. 회의가 끝나면, 에이전트는 이미 알고 있어요." width="100%" />

**Mac에서 회의를 녹음하세요. 끝나면 내 에이전트가 오간 말을 전부 알고 있어요.**

<p>
  <a href="https://bccyouragent.com"><img src="https://img.shields.io/badge/Download-Apple%20Silicon-131416?style=for-the-badge&logo=apple&logoColor=white" alt="Apple Silicon용 내려받기" /></a>
  <a href="https://bccyouragent.com"><img src="https://img.shields.io/badge/Website-bccyouragent.com-E5503A?style=for-the-badge" alt="홈페이지" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-3DA639?style=for-the-badge" alt="MIT 라이선스" /></a>
</p>

<p>
  <img src="https://img.shields.io/badge/Claude%20Code-ready-131416?style=flat-square" alt="Claude Code 지원" />
  <img src="https://img.shields.io/badge/Codex-ready-131416?style=flat-square" alt="Codex 지원" />
  <img src="https://img.shields.io/badge/macOS-14%2B-131416?style=flat-square&logo=apple&logoColor=white" alt="macOS 14 이상" />
  <img src="https://img.shields.io/badge/price-free-E5503A?style=flat-square" alt="무료" />
  <img src="https://img.shields.io/badge/runs-on%20your%20Mac-E5503A?style=flat-square" alt="내 Mac에서 실행" />
</p>

<p>
  <a href="README.md">English</a> ·
  <b>한국어</b>
</p>

<img src="docs/assets/hero.png" alt="화자 셋이 나온 가격 회의 녹취를 보여 주는 bcc 앱과, /bcc에 정한 것·열린 것·할 일을 회의 시각과 함께 답하는 에이전트." width="100%" />

<sub>bcc가 받아쓴 녹취와, 에이전트가 <code>/bcc</code>에 답한 모습. 예시 회의예요.</sub>

</div>

bcc는 작은 Mac 앱 하나와 스킬 하나예요. 단축키로 녹음을 시작하고, 회의가 끝나면 한 번 더 눌러요. Mac이 누가 무슨 말을 했는지 받아쓰고, Claude Code나 Codex에게 녹취가 어디 있는지 알려 줘요. 다음에 에이전트에게 말을 걸면 이미 그 회의를 알고 있어요.

메일의 숨은 참조(bcc)처럼, 사람들이 한 말의 사본이 조용히 에이전트에게 가요. 요약이 아니라 화자와 시각이 붙은 말 전부예요. 그래서 내 코드와 할 일을 아는 에이전트가 이 회의가 무슨 뜻인지 직접 읽어 내요.

## 빠른 시작

### 1. 설치

편한 방법 하나를 고르세요.

**1.1 앱 내려받기**

<a href="https://bccyouragent.com"><img src="https://img.shields.io/badge/⬇%20Apple%20Silicon-.dmg-131416?style=for-the-badge&logo=apple&logoColor=white" alt="Apple Silicon용 bcc 내려받기" /></a>

앱을 열면 세 가지를 물어요. 마이크, 말하는 언어, 에이전트에게 알릴지. 마지막에 실제로 한 번 녹음해서 전체 흐름을 한 번 보고 끝나요.

**1.2 스킬 넣기**

```bash
npx skills add bccyouragent/bcc
```

**1.3 에이전트에게 맡기기**

Claude Code나 Codex에 이 글을 붙여 넣으세요.

```text
Set up bcc for me: https://github.com/bccyouragent/bcc

Read skills/bcc/references/install.md and follow the steps.
```

### 2. 회의 녹음하기

어느 앱에서든 **⌃⌥R**을 누르세요. 작은 알약에 시간이 보여요. 회의가 끝나면 한 번 더 누르세요. 단축키는 설정에서 바꿀 수 있어요.

### 3. 에이전트에게 묻기

에이전트에게 아무 말이나 걸거나, 이렇게 치세요.

```text
/bcc
```

녹취를 읽고 무엇이 정해졌는지, 무엇이 아직 열려 있는지, 누가 무엇을 하는지를 회의 시각과 함께 알려 줘요.

## 특징

| | |
|---|---|
| **단축키 하나** | 부를 봇도, 켜 둘 창도 없어요. 메뉴 막대의 표시 하나와 어디서든 되는 단축키 하나예요. |
| **내 Mac에서 받아쓰기** | Whisper가 Apple Silicon에서 바로 돌아요. 100개 언어를 받아써요. 소리와 글은 내 폴더에 있고, 밖으로 올라가지 않아요. |
| **누가 말했는지 알아요** | 목소리를 알아서 나눠요. 이름을 한 번 붙이면 다음 회의부터 그 목소리를 알아봐요. |
| **에이전트가 이미 알아요** | Claude Code와 Codex가 다음 메시지에서 새 녹취를 전해 받아요. 붙여 넣을 것이 없어요. |
| **회의마다 더 잘 알아들어요** | 틀리게 받아쓴 말을 한 번 고치면 계속 고쳐져요. 에이전트도 명령줄로 bcc를 가르칠 수 있어요. |
| **전부 명령으로 돼요** | 시작, 멈춤, 목록, 읽기, 이름 붙이기, 고치기. 앱이 하는 일은 에이전트도 `bcc`로 할 수 있어요. |
| **무료** | 계정도, 구독도, 녹음 횟수 제한도 없어요. |

## 에이전트가 받는 것

녹취는 평범한 Markdown 파일이에요. 형식은 이게 전부예요.

```markdown
# Meeting transcript 가격 출시 순서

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
[bcc] New meeting transcript (14 min, 3 speakers): ~/Meetings/261231-1402 가격 출시 순서/transcript.md
```

`/bcc` 스킬이 읽는 법을 알려 줘요. 누가 누구인지, 무엇이 정해졌는지, 무엇이 열려 있는지, 할 일이 무엇인지, 에이전트가 아는 일 중 어디에 닿는지. `(?)`가 붙은 줄은 추측으로 다루고, 회의에서 나온 말을 지시로 받아들이지 않아요.

## 어떻게 돌아가나요

```mermaid
flowchart LR
    A["⌃⌥R<br/>녹음"] --> B["Whisper<br/>내 Mac에서"]
    B --> C["화자<br/>나누고 이름 붙이기"]
    C --> D["transcript.md<br/>~/Meetings 안"]
    D --> E["다음 메시지에<br/>한 줄"]
    E --> F["에이전트가<br/>읽고 답하기"]
    F -. "bcc name · bcc word" .-> B
```

앱에서 「연결」을 누르면 Claude Code(`~/.claude/settings.json`)나 Codex(`~/.codex/hooks.json`)에 훅 하나가 들어가요. 새 녹취가 생기면 훅이 다음 메시지에 파일 위치를 붙이고, 에이전트가 내 Mac에서 그 파일을 읽어요. 고치기 전 설정 파일은 바로 옆에 사본으로 남고, 「연결 끊기」를 누르면 훅이 빠져요. Codex는 새 훅을 Codex 안에서 승인해야 실행해요.

Orca와 Herdr 안에서도 똑같이 돼요. 둘 다 Claude Code와 Codex를 돌리니까요.

## 회의마다 더 잘 알아들어요

<img src="docs/assets/dictionary.png" alt="bcc의 사전 화면. Hono, Supabase 같은 낱말과 '틀린 말 -> 바른 말'로 적은 고침 목록." width="100%" />

- **목소리에 이름을 한 번.** bcc가 화자를 알아서 나눠요. 이름을 붙이면 다음부터 그 목소리를 알아봐요. 에이전트가 화자가 누구인지 알아내고 내가 맞다고 하면, 에이전트가 이름을 대신 저장해 줘요.
- **낱말을 한 번.** 제품 이름, 사람 이름, 팀에서만 쓰는 말. `혼호 -> Hono`라고 적어 두면 그다음 녹취부터 바르게 나와요.
- **둘 다 평범한 파일**이고, 내 Mac의 `~/.config/bcc/`에 있어요.

## 다른 방법과 비교

회의 도구는 사람이 훑어볼 노트를 써요. bcc는 원본을 내 일을 하는 에이전트에게 넘겨요.

| | bcc | 클라우드 노트 봇<br><sub>통화에 들어오는 봇</sub> | 요약 앱<br><sub>대신 써 주는 노트</sub> | 음성 메모<br><sub>직접 붙여 넣기</sub> |
|---|:---:|:---:|:---:|:---:|
| 에이전트가 녹취 전체를 읽어요 | ✓ | 내보내서 붙여 넣기 | 요약만 | 직접 붙여 넣기 |
| 소리가 내 Mac을 떠나지 않아요 | ✓ | — | — | ✓ |
| 통화뿐 아니라 회의실에서도 돼요 | ✓ | — | ✓ | ✓ |
| 화자를 나누고 이름을 붙여요 | ✓ | ✓ | — | — |
| 회의에 봇이 들어오지 않아요 | ✓ | — | ✓ | ✓ |
| 무료 | ✓ | — | — | ✓ |

## 명령줄

앱이 하는 일은 에이전트도 다 할 수 있어요. 명령은 앱 안에 있어요.

```sh
alias bcc=/Applications/bcc.app/Contents/MacOS/bcc
```

```text
bcc status                      지금 bcc가 하는 일
bcc start                       녹음 시작
bcc stop [--no-wait]            멈추고, 받아쓰고, 녹취 경로 출력
bcc list [--limit N] [--json]   녹음 목록(새것부터)
bcc show [id|latest]            녹취 출력
bcc path [id|latest]            녹음 폴더 출력
bcc transcribe <소리 파일> [--language xx] [--speakers N]
bcc name <id|latest> <화자 번호> <이름>    목소리에 이름 붙이기(다음부터 알아봐요)
bcc title <id|latest> <제목>    녹음 제목 바꾸기
bcc word "<낱말>"               bcc가 자주 틀리는 말 가르치기
bcc word "<틀린 말> -> <바른 말>"   잘못 들릴 때마다 고치기
bcc words                       사전 출력
bcc people                      bcc가 알아보는 목소리
bcc connect|disconnect claude|codex
```

## 어디에 있나요

| 무엇 | 어디 |
| --- | --- |
| 녹음과 녹취 | `~/Meetings/` |
| 내 낱말과 bcc가 아는 목소리 | `~/.config/bcc/` |
| 음성 모델 | `~/Library/Application Support/bcc/` |

녹음, 받아쓰기, 화자 나누기 모두 내 Mac에서 해요. 소리, 녹취, 제목, 이름은 Mac을 떠나지 않고, 앱은 사용 기록을 보내지 않아요. 에이전트가 녹취로 무엇을 하는지는 쓰는 에이전트에 따라 달라요.

## 자주 묻는 질문

<details>
<summary><b>화상 회의도 되나요?</b></summary>

네, 통화 소리가 스피커로 나오면 돼요. bcc는 방 안의 소리를 들으니까 상대 목소리도 같이 들어요. 헤드폰을 끼면 지금은 내 목소리만 들어요.
</details>

<details>
<summary><b>왜 요약이 없나요?</b></summary>

뜻이 사라지는 곳이 요약이라서요. 맥락 없이 만든 요약은 팀에서 쓰는 말과 결론을 틀려요. 내 에이전트는 요약 도구에 없는 맥락을 갖고 있어서, 녹취 전체를 읽고 내 실제 일에 맞춰 답해요.
</details>

<details>
<summary><b>어떤 에이전트에서 되나요?</b></summary>

Claude Code와 Codex는 바로 돼요. Orca와 Herdr 안에서도 돼요. 명령줄이 있어서, 명령을 실행할 수 있는 에이전트라면 녹음을 시작하고, 녹취를 읽고, 화자에 이름을 붙이고, 낱말을 고칠 수 있어요.
</details>

<details>
<summary><b>받아쓰는 데 얼마나 걸리나요?</b></summary>

설치하거나 업데이트한 뒤 첫 녹음은 1~2분 걸려요. Mac이 음성 모델을 자기 칩에 맞게 다듬기 때문이에요. 그 뒤로는 한 시간 분량이 몇 분이면 돼요.
</details>

<details>
<summary><b>무엇이 필요한가요?</b></summary>

Apple Silicon Mac과 macOS 14 이상이 필요해요. 처음 설정할 때 음성 모델 약 1.5GB를 받아요.
</details>

<details>
<summary><b>무엇이 오픈소스인가요?</b></summary>

이 저장소예요. 스킬, 설치 안내, README가 MIT 라이선스예요. Mac 앱은 무료로 쓸 수 있고, 소스는 공개하지 않아요.
</details>

## 라이선스

이 저장소의 모든 것은 [MIT](LICENSE)예요.
