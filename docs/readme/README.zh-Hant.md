<div align="center">

<img src="../../docs/assets/banner.png" alt="bcc your agent." width="100%" />

**會議一結束， 你的代理已經知道了。**

<p>
  <a href="https://github.com/bccyouragent/bcc/releases/latest"><img src="https://img.shields.io/badge/Download-Apple%20Silicon-131416?style=for-the-badge&logo=apple&logoColor=white" alt="讓代理來安裝" /></a>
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
  <b>繁體中文</b> ·
  <a href="README.es.md">Español</a> ·
  <a href="README.fr.md">Français</a> ·
  <a href="README.de.md">Deutsch</a> ·
  <a href="README.pt-BR.md">Português</a>
</p>

<img src="../../docs/assets/hero.png" alt="bcc" width="100%" />

<sub>bcc 寫下的逐字稿，以及代理對 <code>/bcc</code> 的回答。範例會議。</sub>

</div>

一個快捷鍵開始錄音。你的代理讀完每一句話，問清楚沒聽懂的地方，下一次會議理解得更好。

一個 Mac 選單列 App，錄下會議、在本機轉寫並區分發言人；再加一個小小的開源技能，讓你的代理讀結果、問清楚沒聽懂的地方並儲存你的回答。就像電子郵件裡的密件副本（bcc），你的代理會收到一份會議的副本。

<div align="center">
<img src="../../docs/assets/demo.gif" alt="bcc" width="100%" />
</div>

## 快速開始

把這段話貼到 Claude Code 或 Codex：

```text
Install bcc for me: https://github.com/bccyouragent/bcc

Read skills/bcc/references/install.md and follow the steps.
```

<details>
<summary>下載 App · 加入技能</summary>

<br />

<a href="https://github.com/bccyouragent/bcc/releases/latest"><img src="https://img.shields.io/badge/⬇%20Apple%20Silicon-.dmg-131416?style=for-the-badge&logo=apple&logoColor=white" alt="或自己下載 .dmg" /></a>

打開後會問三件事：麥克風、你說的語言、要不要告訴你的代理。最後會真的錄一次，讓你把整個流程走一遍。

```bash
npx skills add bccyouragent/bcc
```

</details>

## 為什麼做 bcc

**你在會議上。 你的代理不在。**

代理替你寫程式、開工單、起草回覆。可是決定這些工作的那場會議，它從沒聽到。於是你只能憑記憶再講一遍，或者貼一份漏掉重點的摘要。

bcc 把電子郵件的密件副本（bcc）搬進了會議室。代理自己收到一份會議原話，你只要錄音。

| | |
|---|---|
| **你只管錄音。 其餘的交給代理。** | bcc 是幫代理裝上的一套工具。代理讀會議內容，問清楚它沒聽懂的地方，並記住你的回答。 |
| **錄得越多， 聽得越懂。** | 代理只問一次某個聲音或某個詞。bcc 把你的回答留在 Mac 上，下一次會議自己就能寫對。 |
| **摘要漏掉的，正是你需要的那部分。** | 因為意思正是在摘要裡流失的。你的代理擁有通用摘要工具沒有的脈絡，所以它讀完整的轉寫，並結合你的實際工作來回答。 |

## 你只管錄音。 其餘的交給代理。

1. **你來錄音.** 按一次快速鍵（預設 ⌥R）。bcc 在你的 Mac 上逐字轉寫，並區分不同的聲音，支援 100 種語言。
2. **代理來讀.** 已連接的代理會在下一則訊息裡得知有新的逐字稿，並結合它對你工作的了解來讀。
3. **它會問沒聽懂的地方.** 發言人 2 是誰？「plane engine」是產品名稱嗎？它只在回答的最後問一次。
4. **bcc 記住.** 你的回答會存成聲音、關於這個人的備註或詞典裡的詞，都在你 Mac 上的一般檔案裡。
5. **下一次會議就對了.** bcc 會自己認出那個聲音、寫對那個詞。要問的問題一次比一次少。

```mermaid
flowchart LR
    A["⌥R<br/>錄音"] --> B["bcc<br/>在你的 Mac 上"]
    B --> C["說話者<br/>分開並命名"]
    C --> D["transcript.md<br/>在 ~/Meetings 裡"]
    D --> E["下一則訊息裡<br/>多一行"]
    E --> F["代理<br/>讀完並回答"]
    F -. "bcc name · bcc person · bcc word" .-> B
```

## bcc 的本體是一個技能。 App 只是麥克風。

裝進代理的，是一頁開源的 Markdown：怎麼讀會議、該問什麼、答案存到哪裡。Mac App 負責錄音和轉寫，讓這個技能有內容可讀。

- **開放的技能.** MIT 授權，短到可以讀完。改一個文字檔，就能改變代理讀會議的方式。
- **普通檔案.** 轉寫稿是 `~/Meetings` 裡的 Markdown。名字、備註和詞彙是 `~/.config/bcc` 裡的檔案。代理用命令列就能完成所有操作。
- **在你的 Mac 上.** 錄音、轉寫和聲音辨識都在本機執行。不用帳號，不收集使用資料，免費。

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

在 App 裡按「連接」，會替 Claude Code（`~/.claude/settings.json`）或 Codex（`~/.codex/hooks.json`）加一個 hook。有新逐字稿時，hook 把檔案位置加到你的下一則訊息裡，代理在你的 Mac 上讀這個檔案。修改前的設定檔會在旁邊留一份副本，按「中斷連接」就移除 hook。Codex 要你在 Codex 裡核准後才會執行新的 hook。

## 每開一次會都更好

代理只問一次某個聲音或某個詞。bcc 把你的回答留在 Mac 上，下一次會議自己就能寫對。

```sh
bcc name latest 2 "志勳"                    # a voice: recognized in every meeting after
bcc person "志勳" "backend lead, owns the migration"   # a note about a person: your agent reads it next time
bcc word "plane engine -> Plain engine"       # a word: written right from then on
```

<img src="../../docs/assets/dictionary.png" alt="bcc Dictionary" width="100%" />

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

代理會問你它沒聽懂的發言人和詞。回答一次，bcc 就能在之後的會議裡認出那個聲音，並從此把那個詞寫對。這些都儲存在你 Mac 上的一般檔案裡。
</details>

<details>
<summary><b>執行它需要什麼？</b></summary>

一台 Apple 晶片的 Mac，macOS 14 或以上版本。首次設定會下載約 50 MB 的語音模型。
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

tinyasr (Apache-2.0) · SpeakerKit Core ML (CC BY 4.0) · WhisperKit (MIT) · Sparkle (MIT): [THIRD-PARTY.txt](../../THIRD-PARTY.txt)
