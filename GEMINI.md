# Gemini CLI 開発環境 (Podman / Docker)

このプロジェクトは、Windows 11環境で Podman Desktop または Docker Desktop を使用したシームレスな開発を実現するための設定が含まれています。

## 特徴
- **Gemini CLI プリインストール**: コンテナ内で即座にAIアシスタントを利用可能。
- **APIキー共有**: ホスト側の認証情報をマウントしているため、再ログイン不要。
- **Localhost連携**: コンテナ内のポート（3000, 5173等）はホストのlocalhostに自動転送。

## セットアップ手順（Podman Desktop の場合）

Podman Desktop を使用する場合、VSCode がコンテナランタイムを正しく認識できるようにホスト側の設定が必要です。

### 1. VSCode のユーザー設定を変更する
VSCode の `settings.json`（ユーザー設定）に以下の項目を追加してください。
※参照: [Qiita記事](https://qiita.com/Kamy-dev/items/d993dcdc9e6b4673c8d1)

**設定手順:**
1. VSCode を開く
2. `Ctrl + ,`（または `Cmd + ,`）で Settings を開く
3. 右上のアイコン（紙に矢印が乗ったようなアイコン）から **「Open Settings (JSON)」** をクリック
4. 以下の設定を追加して保存

```json
{
  "dev.containers.dockerPath": "podman",
  "dev.containers.dockerComposePath": "podman-compose",
  "dev.containers.executeInWSLDistro": "podman-machine-default",
  "dev.containers.forwardWSLServices": false,
  "dev.containers.dockerSocketPath": "npipe://\\\\.\\\\pipe\\\\podman-machine-default"
}
```

### 2. 環境の起動
- VSCode でこのフォルダを開く。
- 右下のポップアップ、またはコマンドパレットから **「Dev Containers: Reopen in Container」** を選択。

### 3. 動作確認
- ターミナルで `gemini chat` を実行し、AIと対話できるか確認。

## 認証情報のマウントについて
`.devcontainer/docker-compose.yml` にて、ホストの `~/.gemini` をコンテナの `/home/node/.gemini` にマウントしています。
Podman の場合、マウントしたファイルの権限問題を解決するため、`:Z` フラグを付与しています。

また、本環境は拡張性を考慮して **`docker-compose.yml` を使用する構成** となっています。Podman Desktop 環境でパス解決エラー（ENOENT）が発生する場合は、VSCode の `settings.json` で `dev.containers.dockerComposePath` が正しく `podman-compose` を指しているか、または公式の `docker-compose` が利用可能かを確認してください。

## Zed Editor からの利用
Zed Editorでコンテナ内のファイルを編集する場合、以下の方法が推奨されます：
基本的にはVSCode Dev Containersでコンテナを動かしつつ、Zedではホスト側（`C:\develop\container`）のファイルを直接開いて編集してください。ボリュームマウントにより、変更は即座に同期されます。

## Tips
- コンテナ内で `npm start` したサーバーは、ブラウザから `http://localhost:3000` でアクセスできます。
