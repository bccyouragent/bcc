<div align="center">

<img src="../../docs/assets/banner.png" alt="bcc your agent." width="100%" />

**会议一结束， 你的智能体已经知道了。**

<p>
  <a href="https://bccyouragent.com"><img src="https://img.shields.io/badge/Download-Apple%20Silicon-131416?style=for-the-badge&logo=apple&logoColor=white" alt="免费下载" /></a>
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
  <b>简体中文</b> ·
  <a href="README.zh-Hant.md">繁體中文</a> ·
  <a href="README.es.md">Español</a> ·
  <a href="README.fr.md">Français</a> ·
  <a href="README.de.md">Deutsch</a> ·
  <a href="README.pt-BR.md">Português</a>
</p>

<img src="../../docs/assets/hero.png" alt="bcc" width="100%" />

<sub>bcc 写下的转录，以及智能体对 <code>/bcc</code> 的回答。示例会议。</sub>

</div>

bcc 录下会议，在你的 Mac 上转写，把每一句话都交给你的智能体。中间没有摘要。

一款 Mac 菜单栏应用：录下会议，在你的电脑上转写并区分发言人；再加上一个小小的开源技能，教你的智能体读懂结果。就像邮件里的密送（bcc），你的智能体悄悄收到一份大家说过的话。

<div align="center">
<img src="../../docs/assets/demo.gif" alt="bcc" width="100%" />
</div>

## 快速开始

### 1. 安装

选一种顺手的方式。

**1.1 下载应用**

<a href="https://bccyouragent.com"><img src="https://img.shields.io/badge/⬇%20Apple%20Silicon-.dmg-131416?style=for-the-badge&logo=apple&logoColor=white" alt="免费下载" /></a>

打开后会问三件事：麦克风、你说的语言、要不要告诉你的智能体。最后会真的录一次，让你把整个流程走一遍。

**1.2 添加技能**

```bash
npx skills add bccyouragent/bcc
```

**1.3 或者让智能体来装**

把这段话粘贴到 Claude Code 或 Codex：

```text
Set up bcc for me: https://github.com/bccyouragent/bcc

Read skills/bcc/references/install.md and follow the steps.
```

### 2. 一个快捷键开始录音

在任何应用里按 ⌃⌥R。会议结束再按一次。按键可以随意更换。

### 3. 你的智能体已经拿到了

Claude Code 和 Codex 会在下一条消息里得知有新的转写。不用粘贴，也不用输入。

```text
/bcc
```

它会读完转录，告诉你定了什么、还有什么没定、谁做什么，每一条都带会议中的时间。

## 亮点

| | |
|---|---|
| **一个快捷键开始录音** | 在任何应用里按 ⌃⌥R。会议结束再按一次。按键可以随意更换。 |
| **在你的 Mac 上转写** | Whisper 直接在 Apple 芯片上运行，支持 100 种语言。音频和文字都留在你自己的文件夹里。 |
| **知道谁说了什么** | 自动区分不同的声音。给发言人起一次名字，下次 bcc 就能认出来。 |
| **你的智能体已经拿到了** | Claude Code 和 Codex 会在下一条消息里得知有新的转写。不用粘贴，也不用输入。 |
| **声音只需命名一次** | bcc 会自己区分发言人。给其中一位起个名字，之后的每场会议它都认得这个声音。 |
| **词语只需改一次** | 产品名、人名、团队里的行话。改正一次，bcc 之后都会写对。你的智能体也可以教它。 |
| **免费** | 不用注册，没有订阅，录音次数不限。技能采用 MIT 许可。Mac 应用是单独下载的免费应用，个人使用一直免费。 |

## 智能体拿到的是什么

转录是一个普通的 Markdown 文件。格式就是这些：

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

[12:31] 米娜: 那年付方案先上线。月付可以晚一个迭代。
[12:40] Speaker 2: 我没问题，只要价格页上写清楚。
[12:52] Speaker 3: (?) 那我把迁移挪到周四。
[13:10] 米娜: 周四可以。脚本谁来负责？
```

已连接的智能体会随你的下一条消息收到这一行：

```text
[bcc] New meeting transcript (14 min, 3 speakers): ~/Meetings/261231-1402 Pricing rollout/transcript.md
```

`/bcc` 技能告诉智能体怎么读：谁是谁、定了什么、什么还没定、要做什么，以及它和智能体已经了解的工作有什么关系。带 `(?)` 的行会被当作猜测，会议里说的话不会被当成指令。

## 工作原理

```mermaid
flowchart LR
    A["⌃⌥R<br/>录音"] --> B["Whisper<br/>在你的 Mac 上"]
    B --> C["说话人<br/>分开并命名"]
    C --> D["transcript.md<br/>在 ~/Meetings 里"]
    D --> E["下一条消息里<br/>多一行"]
    E --> F["智能体<br/>读完并回答"]
    F -. "bcc name · bcc word" .-> B
```

在应用里点“连接”，会给 Claude Code（`~/.claude/settings.json`）或 Codex（`~/.codex/hooks.json`）加一个钩子。有新转录时，钩子把文件位置加到你的下一条消息里，智能体在你的 Mac 上读这个文件。修改前的设置文件会在旁边留一份副本，点“断开”就移除钩子。Codex 要你在 Codex 里批准后才会运行新钩子。

## 每开一次会都更好

名字或词语只需告诉 bcc 一次。它会记在你的 Mac 上，下次会议自己就能写对。

<img src="../../docs/assets/dictionary.png" alt="bcc Dictionary" width="100%" />

## 为你的智能体而做， 不是为了一块仪表盘。

会议工具写的是给人扫一眼的笔记。bcc 把原文交给真正替你干活的那一方。

| | bcc | 云端会议记录<br><sub>加入通话的机器人</sub> | 摘要应用<br><sub>替你写好的笔记</sub> | 语音备忘录<br><sub>自己再粘贴进去</sub> |
|---|:---:|:---:|:---:|:---:|
| 智能体读到完整转写 | **一字不落** | 导出再粘贴 | 只有摘要 | 自己粘贴 |
| 音频不离开你的 Mac | **在设备上** | 上传 | 上传 | 在设备上 |
| 不只通话，会议室里也能用 | **任何房间** | 仅通话 | 可以 | 可以 |
| 区分发言人并命名 | **自动** | 可以 | 不行 | 不行 |
| 会议里没有机器人 | **没有机器人** | 机器人加入 | 没有机器人 | 没有机器人 |
| 免费 | **免费** | 订阅 | 订阅 | 免费 |

## 命令行

应用能做的，智能体都能做。命令就在应用里：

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

## 东西放在哪里

| 什么 | 在哪里 |
| --- | --- |
| 录音和转录 | `~/Meetings/` |
| 你的词和 bcc 认识的声音 | `~/.config/bcc/` |
| 语音模型 | `~/Library/Application Support/bcc/` |

## 常见问题

<details>
<summary><b>音频会离开我的 Mac 吗？</b></summary>

不会。录音、转写和区分发言人都在你的 Mac 上运行。音频、转写、标题和名字都不会离开它。bcc 只需下载一次语音模型，之后可以离线使用。应用也不会发送任何使用情况。智能体如何处理转写，取决于你使用的智能体。
</details>

<details>
<summary><b>它支持哪些智能体？</b></summary>

Claude Code 和 Codex 开箱即用，在 Orca 和 Herdr 里也一样。bcc 还有命令行，所以任何能运行命令的智能体都可以开始录音、读取转写、给发言人命名或改正词语。
</details>

<details>
<summary><b>为什么没有摘要？</b></summary>

因为意思正是在摘要里丢失的。你的智能体拥有通用摘要工具没有的上下文，所以它读完整的转写，并结合你的实际工作来回答。
</details>

<details>
<summary><b>视频通话也能用吗？</b></summary>

可以，只要通话声音从扬声器播放。bcc 听的是房间里的声音，所以也能听到对方。戴着耳机时，目前只能听到你自己。
</details>

<details>
<summary><b>它是怎么越用越好的？</b></summary>

给发言人起一次名字，之后的会议里 bcc 就认得这个声音。把听错的词改正一次，之后都会自动改对。两者都保存在你 Mac 上的普通文件里，你的智能体也可以通过命令行补充。
</details>

<details>
<summary><b>运行它需要什么？</b></summary>

一台 Apple 芯片的 Mac，macOS 14 或更高版本。首次设置会下载约 1.5 GB 的语音模型。
</details>

<details>
<summary><b>要花多少钱？</b></summary>

不花钱。Mac 应用免费下载，智能体使用的技能以 MIT 许可开源。
</details>

## 参与贡献

这个仓库里有 `/bcc` 技能、安装说明和这些 README。欢迎修正技能、改进翻译、增加新语言，请看 [CONTRIBUTING.md](../../CONTRIBUTING.md)。发现 Mac 应用的问题或想要新功能？[提一个 issue](https://github.com/bccyouragent/bcc/issues)。

<a href="https://github.com/bccyouragent/bcc/graphs/contributors"><img src="https://contrib.rocks/image?repo=bccyouragent/bcc" alt="Contributors" /></a>

## Star 历史

<a href="https://star-history.com/#bccyouragent/bcc&Date"><img src="https://api.star-history.com/svg?repos=bccyouragent/bcc&type=Date" alt="Star History Chart" width="100%" /></a>

## 许可证

本仓库的所有内容采用 [MIT](../../LICENSE) 许可证。Mac 应用可免费使用，源代码不公开。
