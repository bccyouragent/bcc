<div align="center">

<img src="../../docs/assets/banner.png" alt="bcc your agent." width="100%" />

**会議が終わったとき、 エージェントはもう知っています。**

<p>
  <a href="https://github.com/bccyouragent/bcc/releases/latest"><img src="https://img.shields.io/badge/Download-Apple%20Silicon-131416?style=for-the-badge&logo=apple&logoColor=white" alt="エージェントでインストール" /></a>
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

ショートカットひとつで録音。エージェントがすべての言葉を読み、聞き取れなかったことを尋ね、次の会議をもっとよく理解します。

会議を録音し、Mac 上で書き起こして話者を分けるメニューバーアプリと、エージェントにその結果を読ませ、分からなかったことを尋ねさせ、答えを保存させる小さなオープンソースのスキルです。メールの bcc のように、エージェントが会議の写しを受け取ります。

<div align="center">
<img src="../../docs/assets/demo.gif" alt="bcc" width="100%" />
</div>

## クイックスタート

これを Claude Code か Codex に貼り付けてください。

```text
Install bcc for me: https://github.com/bccyouragent/bcc

Read skills/bcc/references/install.md and follow the steps.
```

<details>
<summary>アプリをダウンロード · スキルを追加</summary>

<br />

<a href="https://github.com/bccyouragent/bcc/releases/latest"><img src="https://img.shields.io/badge/⬇%20Apple%20Silicon-.dmg-131416?style=for-the-badge&logo=apple&logoColor=white" alt="または .dmg を自分でダウンロード" /></a>

開くと3つ聞かれます。マイク、話す言語、エージェントに知らせるかどうか。最後に実際に一度録音して、流れを最初から最後まで確かめます。

```bash
npx skills add bccyouragent/bcc
```

</details>

## なぜ bcc か

**あなたは会議にいました。 エージェントはいませんでした。**

エージェントはコードを書き、チケットを作り、返信を下書きします。でも、その仕事が決まった会議はエージェントに届きません。だから記憶を頼りに説明し直すか、肝心なところが抜けた要約を貼り付けることになります。

bcc は、メールの bcc を会議室に持ち込んだものです。エージェントが会話の写しを自分で受け取り、あなたは録音するだけです。

| | |
|---|---|
| **録音するだけ。 あとはエージェントがやります。** | bcc はエージェントのためのハーネスです。エージェントが会議を読み、聞き取れなかったことを尋ね、答えを覚えます。 |
| **録音すればするほど、 よく聞き取れるようになります。** | エージェントが声や言葉について一度だけ尋ねます。bcc は答えを Mac に残し、次の会議からは自分で正しく書きます。 |
| **要約は、必要だった部分を落とします。** | 意味が失われるのは要約だからです。あなたのエージェントは汎用の要約ツールにない文脈を持っているので、全文を読み、実際の仕事に即して答えます。 |

## 録音するだけ。 あとはエージェントがやります。

1. **録音する.** ショートカット1回(初期設定は ⌥R)。bcc が Mac 上ですべての発言を書き起こし、声を分けます。100言語に対応。
2. **エージェントが読む.** 接続したエージェントは次のメッセージで新しい文字起こしに気づき、あなたの仕事についてすでに知っていることと合わせて読みます。
3. **分からなかったことを尋ねる.** 話者2は誰ですか？「プレーンエンジン」は製品名ですか？答えの最後に一度だけ尋ねます。
4. **bcc が覚える.** 答えは、声、その人についてのメモ、辞書の言葉として、Mac 内の普通のファイルに保存されます。
5. **次の会議は正しくなる.** その声には名前が付き、その言葉は正しく書かれます。質問は回を重ねるごとに減ります。

```mermaid
flowchart LR
    A["⌥R<br/>録音"] --> B["bcc<br/>あなたの Mac で"]
    B --> C["話者を<br/>分けて名前を付ける"]
    C --> D["transcript.md<br/>~/Meetings の中"]
    D --> E["次のメッセージに<br/>1行"]
    E --> F["エージェントが<br/>読んで答える"]
    F -. "bcc name · bcc person · bcc word" .-> B
```

## bcc の本体はスキルです。 アプリはマイクにすぎません。

エージェントに入れるのは、公開された Markdown 1枚です。会議の読み方、何を尋ねるか、答えをどこに保存するかが書いてあります。Mac アプリは、そのスキルが読む書き起こしを作ります。

- **オープンなスキル.** MIT ライセンスで、読み切れる長さです。テキストファイルを1つ直せば、エージェントの会議の読み方が変わります。
- **普通のファイル.** 書き起こしは `~/Meetings` の Markdown です。名前、メモ、単語は `~/.config/bcc` のファイルです。エージェントはコマンドラインですべて操作できます。
- **あなたの Mac の中で.** 録音、書き起こし、話者の区別はすべて Mac 上で動きます。アカウントは不要で、利用データも集めません。無料です。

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

アプリで「接続」を押すと、Claude Code（`~/.claude/settings.json`）または Codex（`~/.codex/hooks.json`）にフックが1つ入ります。新しい文字起こしができると、フックが次のメッセージにファイルの場所を付け、エージェントがあなたの Mac でそのファイルを読みます。変更前の設定ファイルはすぐ隣にコピーが残り、「接続解除」でフックが外れます。Codex は新しいフックを Codex 内で承認してから実行します。

## 会議のたびに良くなる

エージェントが声や言葉について一度だけ尋ねます。bcc は答えを Mac に残し、次の会議からは自分で正しく書きます。

```sh
bcc name latest 2 "ジフン"                    # a voice: recognized in every meeting after
bcc person "ジフン" "backend lead, owns the migration"   # a note about a person: your agent reads it next time
bcc word "plane engine -> Plain engine"       # a word: written right from then on
```

<img src="../../docs/assets/dictionary.png" alt="bcc Dictionary" width="100%" />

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

エージェントが、分からなかった話者や言葉について尋ねます。一度答えれば、bcc はその声を次の会議で認識し、その言葉を以後正しく書きます。すべて Mac 内の普通のファイルに残ります。
</details>

<details>
<summary><b>何が必要ですか？</b></summary>

Apple シリコン搭載の Mac と macOS 14 以降が必要です。初回設定で約 50 MB の音声モデルをダウンロードします。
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

tinyasr (Apache-2.0) · SpeakerKit Core ML (CC BY 4.0) · WhisperKit (MIT) · Sparkle (MIT): [THIRD-PARTY.txt](../../THIRD-PARTY.txt)
