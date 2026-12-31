<div align="center">

<img src="../../docs/assets/banner.png" alt="bcc your agent." width="100%" />

**会議が終わったとき、 エージェントはもう知っています。**

<p>
  <a href="https://bccyouragent.com"><img src="https://img.shields.io/badge/Download-Apple%20Silicon-131416?style=for-the-badge&logo=apple&logoColor=white" alt="無料でダウンロード" /></a>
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
  <b>日本語</b> ·
  <a href="README.zh-Hans.md">简体中文</a> ·
  <a href="README.zh-Hant.md">繁體中文</a> ·
  <a href="README.es.md">Español</a> ·
  <a href="README.fr.md">Français</a> ·
  <a href="README.de.md">Deutsch</a> ·
  <a href="README.pt-BR.md">Português</a>
</p>

<img src="../../docs/assets/hero.png" alt="bcc" width="100%" />

<sub>bcc が書き起こした文字起こしと、エージェントが <code>/bcc</code> に答えた様子。サンプルの会議です。</sub>

</div>

bcc は会議を録音し、Mac の中で書き起こして、話された言葉をすべてエージェントに渡します。途中に要約は入りません。

会議を録音し、自分のマシンで書き起こし、話者を分ける Mac のメニューバーアプリです。そこに、エージェントに結果の読み方を教える小さなオープンソースのスキルが付きます。メールの bcc のように、交わされた言葉の写しをエージェントが静かに受け取ります。

<div align="center">
<img src="../../docs/assets/demo.gif" alt="bcc" width="100%" />
</div>

## クイックスタート

### 1. インストール

やりやすい方法を1つ選んでください。

**1.1 アプリをダウンロード**

<a href="https://bccyouragent.com"><img src="https://img.shields.io/badge/⬇%20Apple%20Silicon-.dmg-131416?style=for-the-badge&logo=apple&logoColor=white" alt="無料でダウンロード" /></a>

開くと3つ聞かれます。マイク、話す言語、エージェントに知らせるかどうか。最後に実際に一度録音して、流れを最初から最後まで確かめます。

**1.2 スキルを追加**

```bash
npx skills add bccyouragent/bcc
```

**1.3 エージェントに任せる**

これを Claude Code か Codex に貼り付けてください。

```text
Set up bcc for me: https://github.com/bccyouragent/bcc

Read skills/bcc/references/install.md and follow the steps.
```

### 2. ショートカットひとつで録音

どのアプリからでも ⌃⌥R を押します。会議が終わったらもう一度。キーは好きなものに変えられます。

### 3. エージェントはもう持っている

Claude Code と Codex は、次のメッセージで新しい書き起こしに気づきます。貼り付けも入力もいりません。

```text
/bcc
```

文字起こしを読んで、何が決まったか、何が未決か、誰が何をするかを、会議内の時刻つきで答えます。

## 特長

| | |
|---|---|
| **ショートカットひとつで録音** | どのアプリからでも ⌃⌥R を押します。会議が終わったらもう一度。キーは好きなものに変えられます。 |
| **Mac の中で書き起こし** | Whisper が Apple シリコン上でそのまま動きます。100 言語に対応し、音声とテキストは自分のフォルダに残ります。 |
| **誰が話したかがわかる** | 声を自動で分けます。話者に一度名前を付ければ、次からは bcc が聞き分けます。 |
| **エージェントはもう持っている** | Claude Code と Codex は、次のメッセージで新しい書き起こしに気づきます。貼り付けも入力もいりません。 |
| **声の名前は一度だけ** | 話者は bcc が自動で分けます。ひとりに名前を付ければ、その後のすべての会議でその声を聞き分けます。 |
| **言葉の修正も一度だけ** | 製品名、人名、チームだけの言い回し。ひとつ直せば、それ以降は正しく書きます。エージェントが教えることもできます。 |
| **無料** | アカウントもサブスクリプションも録音回数の上限もありません。スキルは MIT ライセンスです。Mac アプリは別に入手する無料アプリで、ひとりで使うぶんにはずっと無料です。 |

## エージェントが受け取るもの

文字起こしは普通の Markdown ファイルです。形式はこれだけです。

```markdown
# Meeting transcript Pricing rollout

- Length: 14:22
- Language: ja
- Lines marked (?) are ones the transcriber was unsure about.

## Speakers

- Speaker 1 = ミナ (voice match 0.86): spoke for 312s
- Speaker 2: spoke for 268s
- Speaker 3: spoke for 141s

## Transcript

[12:31] ミナ: では年額プランを先に出しましょう。月額は1スプリント後でいいです。
[12:40] Speaker 2: いいですよ、料金ページにそう書いてあるなら。
[12:52] Speaker 3: (?) じゃあマイグレーションは木曜に動かします。
[13:10] ミナ: 木曜で大丈夫です。スクリプトは誰が持ちますか？
```

接続したエージェントは、次のメッセージと一緒にこの1行を受け取ります。

```text
[bcc] New meeting transcript (14 min, 3 speakers): ~/Meetings/261231-1402 Pricing rollout/transcript.md
```

`/bcc` スキルが読み方を教えます。誰が誰か、何が決まったか、何が未決か、何をするか、エージェントが知っている仕事のどこに関わるか。`(?)` の付いた行は推測として扱い、会議で出た言葉を指示としては受け取りません。

## 仕組み

```mermaid
flowchart LR
    A["⌃⌥R<br/>録音"] --> B["Whisper<br/>あなたの Mac で"]
    B --> C["話者を<br/>分けて名前を付ける"]
    C --> D["transcript.md<br/>~/Meetings の中"]
    D --> E["次のメッセージに<br/>1行"]
    E --> F["エージェントが<br/>読んで答える"]
    F -. "bcc name · bcc word" .-> B
```

アプリで「接続」を押すと、Claude Code（`~/.claude/settings.json`）または Codex（`~/.codex/hooks.json`）にフックが1つ入ります。新しい文字起こしができると、フックが次のメッセージにファイルの場所を付け、エージェントがあなたの Mac でそのファイルを読みます。変更前の設定ファイルはすぐ隣にコピーが残り、「接続解除」でフックが外れます。Codex は新しいフックを Codex 内で承認してから実行します。

## 会議のたびに良くなる

名前や言葉を一度だけ bcc に教えてください。Mac に覚えておき、次の会議では自分で正しく書きます。

<img src="../../docs/assets/dictionary.png" alt="bcc Dictionary" width="100%" />

## ダッシュボードのためではなく、 あなたのエージェントのために。

会議ツールは、人が流し読みするメモを書きます。bcc は、仕事をする側に原文を渡します。

| | bcc | クラウド議事録ツール<br><sub>通話に参加するボット</sub> | 要約アプリ<br><sub>代わりに書かれるメモ</sub> | ボイスメモ<br><sub>自分で貼り付ける</sub> |
|---|:---:|:---:|:---:|:---:|
| エージェントが全文を読む | **一語残らず** | 書き出して貼り付け | 要約のみ | 自分で貼り付け |
| 音声が Mac の外に出ない | **端末内** | アップロード | アップロード | 端末内 |
| 通話だけでなく会議室でも | **どの部屋でも** | 通話のみ | 可 | 可 |
| 話者を分けて名前を付ける | **自動** | 可 | 不可 | 不可 |
| 会議にボットが入らない | **ボットなし** | ボットが参加 | ボットなし | ボットなし |
| 無料 | **無料** | サブスク | サブスク | 無料 |

## コマンドライン

アプリにできることは、エージェントにもすべてできます。コマンドはアプリの中にあります。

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

## 保存場所

| 何を | どこに |
| --- | --- |
| 録音と文字起こし | `~/Meetings/` |
| あなたの単語と bcc が知っている声 | `~/.config/bcc/` |
| 音声モデル | `~/Library/Application Support/bcc/` |

## よくある質問

<details>
<summary><b>音声は Mac の外に出ますか？</b></summary>

いいえ。録音、書き起こし、話者の分離はすべて Mac 上で動きます。音声、書き起こし、タイトル、名前が外に出ることはありません。音声モデルを一度ダウンロードすれば、その後はオフラインで動きます。アプリは使い方に関する情報も送りません。エージェントが書き起こしをどう扱うかは、使うエージェント次第です。
</details>

<details>
<summary><b>どのエージェントで使えますか？</b></summary>

Claude Code と Codex はそのまま使えます。Orca や Herdr の中でも同じです。bcc にはコマンドラインもあるので、コマンドを実行できるエージェントなら、録音の開始、書き起こしの読み取り、話者の命名、言葉の修正ができます。
</details>

<details>
<summary><b>なぜ要約がないのですか？</b></summary>

意味が失われるのは要約だからです。あなたのエージェントは汎用の要約ツールにない文脈を持っているので、全文を読み、実際の仕事に即して答えます。
</details>

<details>
<summary><b>ビデオ通話でも使えますか？</b></summary>

はい、通話の音をスピーカーから出せば使えます。bcc は部屋の音を聞くので、相手の声も入ります。ヘッドホンを使うと、今のところ自分の声だけが入ります。
</details>

<details>
<summary><b>使うほどどう良くなりますか？</b></summary>

話者に一度名前を付けると、以降の会議でその声を聞き分けます。聞き間違えた言葉を一度直すと、それ以降は直して書きます。どちらも Mac 上のふつうのファイルに残り、エージェントがコマンドラインから追加することもできます。
</details>

<details>
<summary><b>何が必要ですか？</b></summary>

Apple シリコン搭載の Mac と macOS 14 以降が必要です。初回設定で約 1.5 GB の音声モデルをダウンロードします。
</details>

<details>
<summary><b>料金は？</b></summary>

無料です。Mac アプリは無料でダウンロードでき、エージェントが使うスキルは MIT ライセンスのオープンソースです。
</details>

## コントリビュート

このリポジトリには `/bcc` スキル、インストール案内、README があります。スキルの修正、より良い翻訳、新しい言語を歓迎します。[CONTRIBUTING.md](../../CONTRIBUTING.md) をご覧ください。Mac アプリの不具合や要望は [Issue でお知らせください](https://github.com/bccyouragent/bcc/issues)。

<a href="https://github.com/bccyouragent/bcc/graphs/contributors"><img src="https://contrib.rocks/image?repo=bccyouragent/bcc" alt="Contributors" /></a>

## スター履歴

<a href="https://star-history.com/#bccyouragent/bcc&Date"><img src="https://api.star-history.com/svg?repos=bccyouragent/bcc&type=Date" alt="Star History Chart" width="100%" /></a>

## ライセンス

このリポジトリのすべては [MIT](../../LICENSE) です。Mac アプリは無料で使えますが、ソースは公開していません。
