# skills

[English README](README.md)

このリポジトリは yuzolabs の個人的な Agent Skills の保管場所です。

## Agent Skills

このリポジトリには以下の Agent Skills が含まれています。

### fetch-github-copilot-reviews

GitHub Copilot が生成した Pull Request レビューを取得するスキルです。
GitHub Copilot によるレビューは通常の `gh pr` コマンドでは取得できないため、内部的に GitHub API を直接呼び出してレビューを取得します。

**主な機能：**

- PR 番号またはフル URL をサポート
- Copilot によるレビューのフィルタリング（Bot 検出パターンを使用）
- レビュー本文とインラインコメントの取得
- 構造化された JSON 出力

### markdown-format

markdownlint-cli2と textlint を繰り返し実行して、Markdown ファイルをフォーマットするスキルです。

**主な機能：**

- Markdown 構文エラーの自動修正
- 日本語スタイルの校正
- 手動修正が必要な問題の特定

## 開発

### 前提条件

- Git
- Bun
- uv
- Pi

Pi はホスト上で直接動作し、隔離用のコンテナは提供しません。外部通信やファイル操作の制限は Pi 側の権限設定で行います。

### セットアップ

```bash
bun install --frozen-lockfile
uv sync --locked
uv run prek install
```

### 検証

- `bun run check`: `lint:md`、`lint:docs`、`test` を順に実行します。
- `bun run lint:md`: markdownlint-cli2 で Markdown 全体を検査します。
- `bun run lint:docs`: textlint で `README.md`、`AGENTS.md`、`docs/**/*.md` を検査します。
- `bun run test`: `.github/tests` の Python テストを実行します。
- `uv run prek run --all-files`: Git フック（gitleaks、Semgrep、zizmor など）を全ファイルに実行します。

AI エージェント向けの作業手順は [AGENTS.md](AGENTS.md) を参照してください。

### 開発用スキル

公開用のスキルは `skills/` にあり、このリポジトリの開発用スキルは `.agents/skills/` にあります。

`.agents/skills/` には次の 4 つのスキルがあります。

- `agent-browser`: `agent-browser` CLI を用いたブラウザ操作スキルです。[vercel-labs/agent-browser](https://github.com/vercel-labs/agent-browser) のコミット `4720bc3dd73f2c8f7c84f415adfa560330b924c4`（2026-11-13、Apache-2.0）から `skills/agent-browser/SKILL.md` と `LICENSE` を変更せずに取り込んだものです。
- `skill-creator`: 新しいスキルの作成と検証を支援するスキルです。[anthropics/skills](https://github.com/anthropics/skills) のコミット `1ed29a03dc852d30fa6ef2ca53a67dc2c2c2c563`（2026-02-06、Apache-2.0、`LICENSE.txt` 同梱）から `skills/skill-creator/` を変更せずに取り込んだものです。上流の最新版は評価用スクリプトが Claude Code（`.claude/commands` と `claude -p`）を前提にしているため、Pi 前提のこのリポジトリではこの版に固定しています。
- `markdown-format`: Markdown の構文チェックと日本語を校正する、このリポジトリ独自のスキルです。
- `pr-description`: ブランチの差分から `pr.md` を生成する、このリポジトリ独自のスキルです。

上流から取り込んだ 2 つのスキルは本文を編集しないでください。同期するときは、上流の対象コミットからファイルを取得して上書きし、この README の取り込み元コミットを更新します。

`agent-browser` を使う場合は、ホストに `agent-browser`（0.26.0 以降）とブラウザ本体が必要です。`npm install -g agent-browser` の後に `agent-browser install` で導入します（macOS では `brew install agent-browser` も利用できます。Linux でシステム依存パッケージも入れる場合は `agent-browser install --with-deps` を実行します）。既存の Chrome や Chromium を使う場合は、環境変数 `AGENT_BROWSER_EXECUTABLE_PATH` または `--executable-path` で指定します。

### セキュリティスキャン

Semgrep（SAST）、gitleaks（シークレット）、zizmor（GitHub Actions の静的解析）を導入しています。版は `.pre-commit-config.yaml` を正とし、`.github/tests/test_security_scanner_versions.py` が CI（`.github/workflows/security-scan.yml`）との一致を検査します。

ステージ済みの変更だけでなく、取得済みの全履歴を検査するには次のコマンドを実行します。

```bash
uv run prek run --all-files --hook-stage manual
```

履歴の誤検知は `.gitleaksignore` に fingerprint で登録します（現在の 4 件は skill の API 例にある `Bearer YOUR-TOKEN` というプレースホルダーです）。

### 依存関係の自動更新

`.github/dependabot.yml` で `bun`、`uv`、`github-actions`、`pre-commit` を毎週確認します。ワークフローの Action はリリースタグで参照し、`.github/workflows/actions.lock` でコミットを固定しています。`uses:` を変更したら `gh actions-lock` を実行してください。

運用方針、自動マージ、GitHub 側の設定手順は [docs/dependabot.md](docs/dependabot.md) を参照してください。
