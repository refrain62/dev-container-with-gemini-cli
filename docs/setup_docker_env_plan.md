# Podman/Docker開発環境（Gemini CLI統合）構築プラン

## Objective
Windows 11環境において、VSCode Dev Containersを利用してGemini CLIがプリインストールされたNode.js開発環境を構築する。
`docker-compose` を使用することで、将来的なサービスの追加（データベース等）に柔軟に対応できる構成を採用する。Podman Desktop環境でのボリュームマウントの問題を回避するため、SELinuxコンテキスト（:Zフラグ）やVSCodeのユーザー設定最適化を組み合わせる。

## Key Files & Context
- `.devcontainer/devcontainer.json`: VSCodeのコンテナ設定。`docker-compose.yml` を使用し、Podman互換設定を含む。
- `.devcontainer/docker-compose.yml`: ポート設定、ボリュームマウント、作業ディレクトリの定義。
- `.devcontainer/Dockerfile`: Node.jsベースイメージとGemini CLIのインストール。
- `GEMINI.md`: プロジェクトの構成、セットアップ手順、Podman用のVSCode設定、Zedからの利用方法のドキュメント。

## Implementation Steps

### 1. ディレクトリ構造の作成
- `.devcontainer` フォルダを作成。

### 2. Dockerfileの作成
- `mcr.microsoft.com/devcontainers/javascript-node:20` をベースにする。
- `npm install -g @google/gemini-cli` を実行してGemini CLIをインストール。

### 3. docker-compose.ymlの作成
- `..:/workspaces/container:Z` の形式でマウントし、Podmanでの権限問題を回避。
- ホストの `${HOME:-~}/.gemini` をマウント。
- `working_dir` を `/workspaces/container` に明示。

### 4. devcontainer.jsonの作成
- `dockerComposeFile` を指定。
- **Podman対応**: `"updateRemoteUserUID": true` および `"containerUser": "node"` を設定。
- `"overrideCommand": true` を指定し、Podmanでの起動を安定させる。
- ポート転送設定（3000, 5173）。

### 5. GEMINI.mdの作成
- 環境の概要。
- **Podman専用設定**: VSCodeの `settings.json` の設定手順を詳細に記載。
- セットアップ手順（Reopen in Container）。

## Verification & Testing
1. VSCodeの `settings.json` にPodman用設定を適用。
2. VSCodeで「Dev Containers: Reopen in Container」を実行。
3. `docker-compose` 経由でコンテナが正常に起動することを確認。
4. コンテナ内ターミナルで `gemini chat` が動作することを確認。

