<div align="center">

<a href="README.md">English</a> · <a href="README.zh-CN.md">简体中文</a> · <strong>日本語</strong> · <a href="README.ko.md">한국어</a> · <a href="README.vi.md">Tiếng Việt</a> · <a href="README.th.md">ไทย</a>

<p><a href="https://mangaflow.cn"><img src="assets/brand.svg" width="226" alt="MangaFlow"></a></p>

<h1>いつものエージェントに、ひと言。そこから始まる連続ドラマ制作。</h1>

<strong>Any Agent. One Prompt. An Entire Series.</strong>

<a href="https://mangaflow.cn/cli/install"><img alt="MangaFlow CLI" src="https://img.shields.io/badge/MangaFlow-CLI-1685e6"></a> <a href="https://agentskills.io/specification"><img alt="Agent Skills" src="https://img.shields.io/badge/Agent-Skills-087e82"></a> <a href="https://github.com/mangaflow-duanju/mangaflow-cli-skills/commits/main/"><img alt="GitHub · main" src="https://img.shields.io/github/last-commit/mangaflow-duanju/mangaflow-cli-skills"></a>

<a href="#start">はじめに</a> · <a href="#architecture">仕組み</a> · <a href="#studio">制作ツール</a> · <a href="#agents">エージェント設定</a> · <a href="#examples">指示の例</a> · <a href="#faq">よくある質問</a> · <a href="#community">参加方法</a>

</div>

MangaFlow は、縦型ショートドラマやモーションコミックをシリーズで制作するための AI 映像制作プラットフォームです。この Skill を使えば、手元のエージェントに脚本を渡し、絵コンテ作成からテスト撮影、編集可能な初稿の受け取りまで進められます。テイクの採用と予算は制作者が決めます。

<p align="center">
  <a href="https://github.com/mangaflow-duanju/mangaflow-cli-skills/releases/download/media-v1/series-demo.mp4"><img src="https://github.com/mangaflow-duanju/mangaflow-cli-skills/releases/download/media-v1/series-preview.gif" alt="脚本から絵コンテ、音声、映像ができるまで" width="640"></a><br>
  <a href="https://github.com/mangaflow-duanju/mangaflow-cli-skills/releases/download/media-v1/series-demo.mp4"><strong>↓ デモ動画をダウンロード</strong></a> · 29 秒 · 中国語 · MP4
</p>

<a name="start"></a>

## はじめに

### 1. CLI と Skill をインストール

Node.js 20.18.1 以上と npm を用意します。Codex の場合は空のフォルダーで公式スクリプトをダウンロードし、内容を確認してから実行します。CLI はグローバルにインストールされ、指定先の同名 Skill は置き換わります。他のエージェントやリポジトリ版を使う方は先に設定ガイドをご覧ください。 [公式インストール手順](https://mangaflow.cn/cli/install) · [対応表](docs/agents.md)

**macOS / Linux / PowerShell 7+** · Windows PowerShell 5.1 → `curl.exe`

```sh
curl -fsSL https://tos.taojinseek.com/mangaflow-cli/releases/install.cjs -o install.cjs
```

```sh
node install.cjs --channel production
mangaflow --version
mangaflow auth status
```

エージェントを再起動します。未ログインなら `mangaflow login web` を実行してブラウザーで認証し、同じワークスペースで `mangaflow capabilities` を確認します。トークンをチャットに貼らないでください。

### 2. 各話の脚本をフォルダーまたは手元で展開できる ZIP で渡し、次のように依頼します

```text
MangaFlow Skill のワークフローで、この脚本を連続ショートドラマにしてください。
人物の外見、衣装、画風を統一し、現在の料金を比較して作品に合うモデルを選んでください。
キャラクターと背景の設定、絵コンテ、映像、セリフ、音楽、効果音、自動編集までお願いします。
作業範囲、合計の見積もり、金額が未確定の項目を示し、有料処理は私の承認を待ってください。
各話を MP4 で納品し、可能なら剪映（Jianying）の編集用プロジェクトも付けてください。
```

> 一度の依頼でも工程ごとに課金される場合があります。クラウドは商用サービスです。開始時の確認額が 0 ポイントでも、実行時にかかる費用を確認してください。

<a name="architecture"></a>

## 長編でも、会話に全カットを抱え込まない仕組み

複数の生成 API を自分でつなぐと、モデルの比較、プロンプト調整、失敗時の復旧に時間がかかります。MangaFlow では候補モデル、共通素材、処理履歴をプロジェクトにまとめ、リテイクを含む採用カットあたりの費用を比較できます。

![会話履歴とクラウドに保存されるジョブの比較](assets/architecture.svg)

一つの会話に脚本や修正履歴を積み重ねると、話数に応じて参照する情報も増えます。**Workflow as a Tool** では、外部エージェントが承認済みの範囲を渡し、クラウド側の複数のエージェントとジョブ管理機構が各工程を進めます。手元には ID を残し、例外と保存結果を確認します。

ツールを呼び出せる軽量モデルでも同じ手順を使えます。100 話、500 話、1,000 話という規模は設計上の目標であり、負荷試験の実績値ではありません。

<a name="studio"></a>

## 制作ツール

### ワークフロー · 各話の脚本から映像へ

登場人物、ロケーション、小道具を抽出し、設定画を共有して声を割り当てます。構図を確認したら、対応環境では登録済みの複数話をまとめてカット生成まで進められます。自動編集は別工程です。

![絵コンテと参照素材](https://github.com/mangaflow-duanju/mangaflow-cli-skills/releases/download/media-v1/storyboards.webp)

[Workflow ↗](docs/workflow-batch.md) · [画面一覧](docs/gallery.md)

### 無限キャンバス · 演出を試す

画像生成で衣装や照明を比べ、選んだ画像を動画ノードに接続します。カメラ位置や役者の動きを変えてテイクを比較し、右側のエージェントパネルとキャンバスで保存結果を確認します。

![画像ノードと右側のエージェントパネル](https://github.com/mangaflow-duanju/mangaflow-cli-skills/releases/download/media-v1/canvas.png)

[Canvas ↗](skills/mangaflow-cli/commands/canvas-pipeline.md) · [画面一覧](docs/gallery.md)

### 編集 · 納品までの仕上げ

選択したカットをつなぎ、利用可能な字幕、音楽、効果音を加えます。タイムラインで声質を変えたり、読み間違えた一語だけを録り直したりできます。カットを差し替え、AI チェック後に MP4 や対応する剪映プロジェクトを出力します。焼き込み字幕の除去にはキャンバスの専用ツールを使います。

![映像プレビューとマルチトラック編集](https://github.com/mangaflow-duanju/mangaflow-cli-skills/releases/download/media-v1/timeline.png)

[Editing ↗](skills/mangaflow-cli/commands/film-center.md) · [画面一覧](docs/gallery.md)

### モデル選びと演出

MiniMax H3 などが利用できる場合は、同じ設定画で静かな会話とアクションを一つずつ試します。表情の連続性、間、カメラワークと費用を比べ、気になるカットだけを再生成します。対応モデルと料金はプロジェクトの一覧と最新の見積もりで確認します。

<a name="agents"></a>

## エージェント設定

ローカルコマンドの実行、素材の読み取り、外部通信が必要です。Codex と Claude Code は配置先が異なり、WorkBuddy には専用コネクターがあります。各環境の検証範囲は対応表をご覧ください。

[対応表](docs/agents.md) · [公式インストール手順](https://mangaflow.cn/cli/install) · [コマンドガイド](skills/mangaflow-cli/SKILL.md)

<a name="examples"></a>

## 雨の駅を舞台にした指示の例

> 人物設定｜黄色いレインコートの配達員を、ホームの照明の下で二案。生成前に見積もりをください。

> 動画｜選んだ顔立ちを維持して、濡れた封筒を開く手元からゆっくり寄り、顔を上げたところで止めて。まず一カットの見積もりを。

> 自動編集｜選んだ三カットをつないで、汽笛を次のカットまで残し、字幕を入れて。先に費用を教えて。

> 部分修正｜第 2 話の最後のセリフで、地名だけを読み直して。映像はそのままで、反映前に試聴したい。

<a name="faq"></a>

## よくある質問

**一話だけでも使えますか？**

新規の一話は標準でキャンバスを使います。モードの指定や既存の作業があればそちらを優先します。

**途中で接続が切れたら？**

元の実行 ID で保存結果と課金状況を確認します。待機がタイムアウトしてもクラウドの処理は続く場合があります。

**公開範囲は？**

ここで公開しているのは Skill と使用例です。CLI は別配布で、クラウド生成にはアカウントが必要です。ポイントを消費する場合があります。独立したオープンソースライセンスは付属しません。

<a name="community"></a>

## 参加方法

不具合の報告にはエージェント名、OS、CLI のバージョン、期待する動作、機密情報を除いたログを添えてください。再現例つきの修正も歓迎します。トークン、未公開の脚本、限定共有リンクは掲載しないでください。

[問題を報告](https://github.com/mangaflow-duanju/mangaflow-cli-skills/issues) · [リリースノート](docs/release.md) · [MangaFlow](https://mangaflow.cn)
