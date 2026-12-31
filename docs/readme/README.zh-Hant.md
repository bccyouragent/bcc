<div align="center">

<img src="../../docs/assets/banner.png" alt="bcc your agent." width="100%" />

**會議一結束， 你的代理已經知道了。**

<p>
  <a href="https://bccyouragent.com"><img src="https://img.shields.io/badge/Download-Apple%20Silicon-131416?style=for-the-badge&logo=apple&logoColor=white" alt="免費下載" /></a>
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
  <b>繁體中文</b> ·
  <a href="README.es.md">Español</a> ·
  <a href="README.fr.md">Français</a> ·
  <a href="README.de.md">Deutsch</a> ·
  <a href="README.pt-BR.md">Português</a>
</p>

<img src="../../docs/assets/hero.png" alt="bcc" width="100%" />

<sub>bcc 寫下的逐字稿，以及代理對 <code>/bcc</code> 的回答。範例會議。</sub>

</div>

bcc 錄下會議，在你的 Mac 上轉寫，把每一句話都交給你的代理。中間沒有摘要。

一款 Mac 選單列 App：錄下會議，在你的電腦上轉寫並區分發言人；再加上一個小小的開源技能，教你的代理讀懂結果。就像郵件裡的密件副本（bcc），你的代理悄悄收到一份大家說過的話。

<div align="center">
<img src="../../docs/assets/demo.gif" alt="bcc" width="100%" />
</div>

## 快速開始

### 1. 安裝

選一種順手的方式。

**1.1 下載 App**

<a href="https://bccyouragent.com"><img src="https://img.shields.io/badge/⬇%20Apple%20Silicon-.dmg-131416?style=for-the-badge&logo=apple&logoColor=white" alt="免費下載" /></a>

打開後會問三件事：麥克風、你說的語言、要不要告訴你的代理。最後會真的錄一次，讓你把整個流程走一遍。

**1.2 加入技能**

```bash
npx skills add bccyouragent/bcc
```

**1.3 或者讓代理來裝**

把這段話貼到 Claude Code 或 Codex：

```text
Set up bcc for me: https://github.com/bccyouragent/bcc

Read skills/bcc/references/install.md and follow the steps.
```

### 2. 一個快捷鍵開始錄音

在任何 App 裡按 ⌃⌥R。會議結束再按一次。按鍵可以隨意更換。

### 3. 你的代理已經拿到了

Claude Code 和 Codex 會在下一則訊息裡得知有新的轉寫。不用貼上，也不用輸入。

```text
/bcc
```

它會讀完逐字稿，告訴你決定了什麼、還有什麼沒決定、誰做什麼，每一項都附上會議中的時間。

## 特色

| | |
|---|---|
| **一個快捷鍵開始錄音** | 在任何 App 裡按 ⌃⌥R。會議結束再按一次。按鍵可以隨意更換。 |
| **在你的 Mac 上轉寫** | Whisper 直接在 Apple 晶片上執行，支援 100 種語言。音訊和文字都留在你自己的檔案夾裡。 |
| **知道誰說了什麼** | 自動區分不同的聲音。為發言人命名一次，下次 bcc 就認得出來。 |
| **你的代理已經拿到了** | Claude Code 和 Codex 會在下一則訊息裡得知有新的轉寫。不用貼上，也不用輸入。 |
| **聲音只需命名一次** | bcc 會自己區分發言人。為其中一位取個名字，之後的每場會議它都認得這個聲音。 |
| **詞語只需改一次** | 產品名、人名、團隊裡的行話。更正一次，bcc 之後都會寫對。你的代理也可以教它。 |
| **免費** | 不用註冊，沒有訂閱，錄音次數不限。技能採用 MIT 授權。Mac App 是另外下載的免費 App，個人使用一直免費。 |

## 代理拿到的是什麼

逐字稿是一個普通的 Markdown 檔案。格式就是這些：

```markdown
# Meeting transcript Pricing rollout

- Length: 14:22
- Language: zh
- Lines marked (?) are ones the transcriber was unsure about.

## Speakers

- Speaker 1 = 米娜 (voice match 0.86): spoke for 312s
- Speaker 2: spoke for 268s
- Speaker 3: spoke for 141s

## Transcript

[12:31] 米娜: 那年繳方案先上線。月繳可以晚一個衝刺。
[12:40] Speaker 2: 我沒問題，只要價格頁上寫清楚。
[12:52] Speaker 3: (?) 那我把遷移挪到週四。
[13:10] 米娜: 週四可以。腳本誰來負責？
```

已連接的代理會隨你的下一則訊息收到這一行：

```text
[bcc] New meeting transcript (14 min, 3 speakers): ~/Meetings/261231-1402 Pricing rollout/transcript.md
```

`/bcc` 技能告訴代理怎麼讀：誰是誰、決定了什麼、什麼還沒決定、要做什麼，以及它和代理已經了解的工作有什麼關係。帶 `(?)` 的行會被當作猜測，會議裡說的話不會被當成指令。

## 運作方式

```mermaid
flowchart LR
    A["⌃⌥R<br/>錄音"] --> B["Whisper<br/>在你的 Mac 上"]
    B --> C["說話者<br/>分開並命名"]
    C --> D["transcript.md<br/>在 ~/Meetings 裡"]
    D --> E["下一則訊息裡<br/>多一行"]
    E --> F["代理<br/>讀完並回答"]
    F -. "bcc name · bcc word" .-> B
```

在 App 裡按「連接」，會替 Claude Code（`~/.claude/settings.json`）或 Codex（`~/.codex/hooks.json`）加一個 hook。有新逐字稿時，hook 把檔案位置加到你的下一則訊息裡，代理在你的 Mac 上讀這個檔案。修改前的設定檔會在旁邊留一份副本，按「中斷連接」就移除 hook。Codex 要你在 Codex 裡核准後才會執行新的 hook。

## 每開一次會都更好

名字或詞語只要告訴 bcc 一次。它會記在你的 Mac 上，下次會議自己就能寫對。

<img src="../../docs/assets/dictionary.png" alt="bcc Dictionary" width="100%" />

## 為你的代理而做， 不是為了一塊儀表板。

會議工具寫的是給人掃一眼的筆記。bcc 把原文交給真正替你做事的那一方。

| | bcc | 雲端會議記錄<br><sub>加入通話的機器人</sub> | 摘要 App<br><sub>替你寫好的筆記</sub> | 語音備忘錄<br><sub>自己再貼進去</sub> |
|---|:---:|:---:|:---:|:---:|
| 代理讀到完整轉寫 | **一字不漏** | 匯出再貼上 | 只有摘要 | 自己貼上 |
| 音訊不離開你的 Mac | **在裝置上** | 上傳 | 上傳 | 在裝置上 |
| 不只通話，會議室裡也能用 | **任何房間** | 僅通話 | 可以 | 可以 |
| 區分發言人並命名 | **自動** | 可以 | 不行 | 不行 |
| 會議裡沒有機器人 | **沒有機器人** | 機器人加入 | 沒有機器人 | 沒有機器人 |
| 免費 | **免費** | 訂閱 | 訂閱 | 免費 |

## 命令列

App 能做的，代理都能做。指令就在 App 裡：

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

## 東西放在哪裡

| 什麼 | 在哪裡 |
| --- | --- |
| 錄音和逐字稿 | `~/Meetings/` |
| 你的詞和 bcc 認得的聲音 | `~/.config/bcc/` |
| 語音模型 | `~/Library/Application Support/bcc/` |

## 常見問題

<details>
<summary><b>音訊會離開我的 Mac 嗎？</b></summary>

不會。錄音、轉寫和區分發言人都在你的 Mac 上執行。音訊、轉寫、標題和名字都不會離開它。bcc 只需下載一次語音模型，之後可以離線使用。App 也不會傳送任何使用情況。代理如何處理轉寫，取決於你使用的代理。
</details>

<details>
<summary><b>它支援哪些代理？</b></summary>

Claude Code 和 Codex 開箱即用，在 Orca 和 Herdr 裡也一樣。bcc 還有命令列，所以任何能執行指令的代理都可以開始錄音、讀取轉寫、為發言人命名或更正詞語。
</details>

<details>
<summary><b>為什麼沒有摘要？</b></summary>

因為意思正是在摘要裡流失的。你的代理擁有通用摘要工具沒有的脈絡，所以它讀完整的轉寫，並結合你的實際工作來回答。
</details>

<details>
<summary><b>視訊通話也能用嗎？</b></summary>

可以，只要通話聲音從喇叭播放。bcc 聽的是房間裡的聲音，所以也聽得到對方。戴著耳機時，目前只聽得到你自己。
</details>

<details>
<summary><b>它是怎麼越用越好的？</b></summary>

為發言人命名一次，之後的會議裡 bcc 就認得這個聲音。把聽錯的詞更正一次，之後都會自動改對。兩者都存在你 Mac 上的一般檔案裡，你的代理也可以透過命令列補充。
</details>

<details>
<summary><b>執行它需要什麼？</b></summary>

一台 Apple 晶片的 Mac，macOS 14 或以上版本。首次設定會下載約 1.5 GB 的語音模型。
</details>

<details>
<summary><b>要花多少錢？</b></summary>

不用錢。Mac App 免費下載，代理使用的技能以 MIT 授權開源。
</details>

## 參與貢獻

這個儲存庫裡有 `/bcc` 技能、安裝說明和這些 README。歡迎修正技能、改進翻譯、增加新語言，請看 [CONTRIBUTING.md](../../CONTRIBUTING.md)。發現 Mac App 的問題或想要新功能？[開一個 issue](https://github.com/bccyouragent/bcc/issues)。

<a href="https://github.com/bccyouragent/bcc/graphs/contributors"><img src="https://contrib.rocks/image?repo=bccyouragent/bcc" alt="Contributors" /></a>

## Star 歷史

<a href="https://star-history.com/#bccyouragent/bcc&Date"><img src="https://api.star-history.com/svg?repos=bccyouragent/bcc&type=Date" alt="Star History Chart" width="100%" /></a>

## 授權

本儲存庫的所有內容採用 [MIT](../../LICENSE) 授權。Mac App 可免費使用，原始碼不公開。
