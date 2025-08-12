# 宇宙船可視化アプリケーション

このプロジェクトは、宇宙船の軌道データを3Dで可視化するためのWebアプリケーションです。

バックエンドはRust（Axumフレームワーク）、フロントエンドはReact（TypeScript, Vite）で構築されています。データの可視化には`deck.gl`を使用しています。

## 技術スタック

### バックエンド
- [Rust](https://www.rust-lang.org/)
- [Axum](https://github.com/tokio-rs/axum): Webアプリケーションフレームワーク
- [MySQL](https://www.mysql.com/): データベース

### フロントエンド
- [React](https://react.dev/)
- [TypeScript](https://www.typescriptlang.org/)
- [Vite](https://vitejs.dev/): フロントエンド開発環境
- [deck.gl](https://deck.gl/): 大規模データセットの可視化ライブラリ

## 実行方法

### 1. 前提条件
- [Docker](https://www.docker.com/) と [Docker Compose](https://docs.docker.com/compose/)
- [Rust](https://www.rust-lang.org/tools/install) (rustup経由でのインストールを推奨)
- [Node.js](https://nodejs.org/en/) (v18以上を推奨)

### 2. データベースの起動
リポジトリのルートディレクトリで、以下のコマンドを実行してMySQLデータベースを起動します。

```bash
docker-compose up -d
```
これにより、`init.sql`に基づいてデータベースとテーブルが初期化されます。

### 3. バックエンドサーバーの起動
`api-server`ディレクトリに移動し、Rust製のバックエンドサーバーを起動します。

```bash
cd api-server
cargo run
```
サーバーは`http://127.0.0.1:3000`で起動します。

### 4. フロントエンドの起動
別のターミナルを開き、`webapp`ディレクトリに移動して、フロントエンドの開発サーバーを起動します。

```bash
cd webapp
npm install
npm run dev
```

### 5. アプリケーションへのアクセス
ブラウザで以下のURLにアクセスします。
[http://localhost:5173](http://localhost:5173)

## API
APIの仕様については、以下のドキュメントを参照してください。
- [`api-server/API.md`](./api-server/API.md)
