# サムネ制作ツール（Mac版）の入れ方 — AI 向け

このページは、AI（Claude Code など）が読んで、利用者の Mac に「サムネ制作ツール（Mac版）」を入れるための手順です。
利用者から「このページを読んで、サムネ制作ツールを入れて」と頼まれたら、下の進め方で最後まで案内してください。

## 進め方（AI へ）

- 1回に1手ずつ進めてください。結果（出た文やエラー）を見てから次へ進みます。
- 利用者の Mac でコマンドを動かせるなら、あなたが動かしてかまいません。動かせないなら、ターミナル（アプリケーション → ユーティリティ → ターミナル）に貼る1行を出し、何が出たら成功かも書いてください。
- 始める前に、どこまで済んでいるかを確かめ（例：`brew --version`、`gh auth status`、`claude --version`、`codex --version`）、済んでいる手順は飛ばしてください。
- パスワードの入力、ブラウザでのログイン、画面のボタンを押す所は、利用者の番です。「ここはあなたの番です」と言って待ってください。
- 利用者に聞く時は、短く1つずつ聞いてください。専門用語はなるべく使わないでください。
- お金がかかる操作（契約の変更など）は、必ず先に聞いてください。
- 止まったら、下の「止まりやすい所」を先に見てください。それでも直らない時は、止まった画面の文と直前の操作を、利用者がモニターのオープンチャットに貼れる形にまとめてください。

## 前提

- Apple シリコンの Mac（M1以降）、macOS 14以降
- Claude の契約（Max 推奨）と、ChatGPT の契約（Codex CLI を使う）。両方要ります。API キーは使いません
- GitHub の組織 thumbnail-monitor への招待を、承諾済み（まだなら、最初に招待メールの「Join @thumbnail-monitor」を押してもらってください。GitHub のアカウントが無い・使ったことが無い時は、先に [GitHub を初めて使う方へ](github-first.md) を一緒に進めてください）
- 空き容量 10GB 以上。全部で30〜60分ほど（回線によっては1時間を超えます）

## 手順（この順で）

1. Homebrew を入れて、brew を使えるようにする（brew.sh の1行 → 表示に出る2行。確かめ：`brew --version`）
2. Command Line Tools を入れる（`xcode-select --install`。「already installed」なら次へ）
3. GitHub CLI を入れて、招待を承諾したアカウントでログイン（`brew install gh` → `gh auth login` で GitHub.com・HTTPS・ブラウザでログイン → `gh auth setup-git`。確かめ：`gh auth status`）
4. アプリを取得する。iCloud Drive などの同期フォルダの外に、ZIP ではなく git clone で（`cd ~` → `git clone https://github.com/thumbnail-monitor/thumbnail-app.git`）
5. Claude Code を入れてログイン（`brew install --cask claude-code` → `claude` で「Claude account with subscription」→ `/exit`。確かめ：`claude auth status` で `"loggedIn": true` と、`"subscriptionType"` に max や pro などの契約の種類が出ること）
6. Codex CLI を入れてログイン（`brew install --cask codex` → `codex` で「Sign in with ChatGPT」。確かめ：`codex login status` で Logged in using ChatGPT）
7. thumbnail-app フォルダの「初回準備.command」を開く（10〜30分）
8. 「環境確認.command」を開く（`"missing_tools": []` と `"local_video_dependencies_present": true` が出れば OK）
9. 「起動.command」を開く。ブラウザのトップ画面で、まず「チャンネルを登録する」で自分のチャンネルを登録（「AIで読み込みを開始」→「方針を確定してAIで探す」→「選択を保存して完了」）→ 使ってよい短い動画をファイルで入れて、完成画面の「この画像を保存」まで（画像は「ダウンロード」フォルダに入ります）

- 4 まで済んだら、thumbnail-app の中の README.md と docs/setup.md も読めるようになります。読めるなら、そちらを正として進めてください。
- 作っている間は、ターミナルを閉じず、Mac のふたも開けたままにしてもらってください。
- 最初の1本は、文字起こし用のデータ（約1.6GB）を取りに行くので、いつもより時間がかかります。

## 止まりやすい所

- 手順4で「Repository not found」→ 招待が未承諾か、別のアカウントでログインしている。承諾したアカウントで `gh auth login` をやり直す
- 手順4でパスワードを聞かれる → `gh auth setup-git` をしてから取り直す
- 「開発元を検証できないため開けません」→ macOS 14：右クリック →「開く」。macOS 15 以降：警告を閉じる（ゴミ箱は押さない）→ システム設定 → プライバシーとセキュリティ →「このまま開く」
- 「Homebrewの導入が必要です」→ 手順1をやり直す
- 「Claude Codeが見つかりません」「Codex CLIが見つかりません」→ 新しいターミナルで `claude --version` / `codex --version` を確かめ、もう一度「初回準備.command」
- 環境確認で「まだログインしていないもの：…」→ Claude Code は `claude` を開いて `/login`、Codex は `codex login`。そのあと、もう一度「環境確認.command」
- 「mlx_whisperが見つかりません」→ もう一度「初回準備.command」。それでも出たら `uv tool dir --bin` の結果を添えて問い合わせ
- 「Claude Codeにログインしていないため、途中で止まりました」→ `claude` でログインし直して、制作画面から再開（Codex なら `codex` で「Sign in with ChatGPT」）
- 「利用上限に達したため…」→ 枠が戻ってから、制作画面で再開
- 「先に「初回準備.command」を開いてください。」→ 手順7が済んでいない
- 起動のたびに「自動で更新されません」→ ZIP で入れている。フォルダを消して手順4で取り直す（作ったデータは消えません）

## 外に送られる物

動画ファイルそのものは、外に送られません。文字起こしや静止画などは、Claude と ChatGPT に送られます（くわしくは、取得後の thumbnail-app/docs/usage.md の「外に送られる物」）。
