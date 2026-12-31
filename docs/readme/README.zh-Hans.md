<div align="center">

<img src="../../docs/assets/banner.png" alt="bcc your agent." width="100%" />

**会议一结束， 你的智能体已经知道了。**

<p>
  <a href="https://github.com/bccyouragent/bcc/releases/latest"><img src="https://img.shields.io/badge/Download-Apple%20Silicon-131416?style=for-the-badge&logo=apple&logoColor=white" alt="让智能体来安装" /></a>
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

一个快捷键开始录音。你的智能体读完每一句话，问清没听懂的地方，下一次会议理解得更好。

一个 Mac 菜单栏应用，录下会议、在本机转写并区分发言人；再加一个小小的开源技能，让你的智能体读结果、问清没听懂的地方并保存你的回答。就像邮件里的密送（bcc），你的智能体会收到一份会议的副本。

<div align="center">
<img src="../../docs/assets/demo.gif" alt="bcc" width="100%" />
</div>

## 快速开始

把这段话粘贴到 Claude Code 或 Codex：

```text
Install bcc for me: https://github.com/bccyouragent/bcc

Read skills/bcc/references/install.md and follow the steps.
```

<details>
<summary>下载应用 · 添加技能</summary>

<br />

<a href="https://github.com/bccyouragent/bcc/releases/latest"><img src="https://img.shields.io/badge/⬇%20Apple%20Silicon-.dmg-131416?style=for-the-badge&logo=apple&logoColor=white" alt="或自己下载 .dmg" /></a>

打开后会问三件事：麦克风、你说的语言、要不要告诉你的智能体。最后会真的录一次，让你把整个流程走一遍。

```bash
npx skills add bccyouragent/bcc
```

</details>

## 为什么做 bcc

**你在会议上。 你的智能体不在。**

智能体替你写代码、建工单、起草回复。可决定这些工作的那场会议，它从没听到。于是你只能凭记忆再讲一遍，或者贴一份丢了重点的摘要。

bcc 把邮件里的密送（bcc）搬进了会议室。智能体自己收到一份会议原话，你只管录音。

| | |
|---|---|
| **你只管录音。 其余的交给智能体。** | bcc 是给智能体装上的一套工具。智能体读会议内容，问清它没听懂的地方，并记住你的回答。 |
| **录得越多， 听得越懂。** | 智能体只问一次某个声音或某个词。bcc 把你的回答留在 Mac 上，下一次会议自己就能写对。 |
| **摘要丢掉的，正是你需要的那部分。** | 因为意思正是在摘要里丢失的。你的智能体拥有通用摘要工具没有的上下文，所以它读完整的转写，并结合你的实际工作来回答。 |

## 你只管录音。 其余的交给智能体。

1. **你来录音.** 按一次快捷键（默认 ⌥R）。bcc 在你的 Mac 上逐字转写，并区分不同的声音，支持 100 种语言。
2. **智能体来读.** 已连接的智能体会在下一条消息里得知有新的转写，并结合它对你工作的了解来读。
3. **它会问没听懂的地方.** 发言人 2 是谁？“plane engine”是产品名吗？它只在回答的最后问一次。
4. **bcc 记住.** 你的回答会存成声音、关于这个人的备注或词典里的词，都在你 Mac 上的普通文件里。
5. **下一次会议就对了.** bcc 会自己认出那个声音、写对那个词。要问的问题一次比一次少。

```mermaid
flowchart LR
    A["⌥R<br/>录音"] --> B["bcc<br/>在你的 Mac 上"]
    B --> C["说话人<br/>分开并命名"]
    C --> D["transcript.md<br/>在 ~/Meetings 里"]
    D --> E["下一条消息里<br/>多一行"]
    E --> F["智能体<br/>读完并回答"]
    F -. "bcc name · bcc person · bcc word" .-> B
```

## bcc 的本体是一个技能。 应用只是麦克风。

装进智能体的，是一页开源的 Markdown：怎么读会议、该问什么、答案存到哪里。Mac 应用负责录音和转写，让这个技能有内容可读。

- **开放的技能.** MIT 许可，短到可以读完。改一个文本文件，就能改变智能体读会议的方式。
- **普通文件.** 转写稿是 `~/Meetings` 里的 Markdown。名字、备注和词汇是 `~/.config/bcc` 里的文件。智能体用命令行就能完成所有操作。
- **在你的 Mac 上.** 录音、转写和声音识别都在本机运行。不用账号，不收集使用数据，免费。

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

在应用里点“连接”，会给 Claude Code（`~/.claude/settings.json`）或 Codex（`~/.codex/hooks.json`）加一个钩子。有新转录时，钩子把文件位置加到你的下一条消息里，智能体在你的 Mac 上读这个文件。修改前的设置文件会在旁边留一份副本，点“断开”就移除钩子。Codex 要你在 Codex 里批准后才会运行新钩子。

## 每开一次会都更好

智能体只问一次某个声音或某个词。bcc 把你的回答留在 Mac 上，下一次会议自己就能写对。

```sh
bcc name latest 2 "志勋"                    # a voice: recognized in every meeting after
bcc person "志勋" "backend lead, owns the migration"   # a note about a person: your agent reads it next time
bcc word "plane engine -> Plain engine"       # a word: written right from then on
```

<img src="../../docs/assets/dictionary.png" alt="bcc Dictionary" width="100%" />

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

智能体会问你它没听懂的发言人和词。回答一次，bcc 就能在之后的会议里认出那个声音，并从此把那个词写对。这些都保存在你 Mac 上的普通文件里。
</details>

<details>
<summary><b>运行它需要什么？</b></summary>

一台 Apple 芯片的 Mac，macOS 14 或更高版本。首次设置会下载约 50 MB 的语音模型。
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

tinyasr (Apache-2.0) · SpeakerKit Core ML (CC BY 4.0) · WhisperKit (MIT) · Sparkle (MIT): [THIRD-PARTY.txt](../../THIRD-PARTY.txt)
