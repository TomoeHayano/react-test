
## 1. 環境構築

### 必要なもの

- Docker Desktop
- VSCode（推奨）
  - 拡張機能：ESLint、Prettierを自動インストール推奨

### Docker起動

1. リポジトリをクローン
   ```bash
   git clone git@github.com:hokutosuzu/ct-react.git
   ```

2. Dockerコンテナを起動
   ```bash
   docker compose up -d --build
   ```

3. コンテナに入る
   ```bash
   docker exec -it web bash
   ```

4. 依存パッケージをインストール（初回のみ）
   ```bash
   cd src
   npm install
   ```

### ローカルサーバー起動

1. コンテナ内で開発サーバーを起動
   ```bash
   npm run start
   ```
   - 開発サーバー停止は `Ctrl + C`

2. ブラウザで確認
   - http://localhost:3000 で起動確認

### VSCodeでの開発

1. VSCodeでプロジェクトを開く
2. 拡張機能のインストール推奨通知が表示されたら「インストール」をクリック
   - ESLint
   - Prettier - Code formatter
3. ファイルを編集して保存すると、自動的にフォーマットされます

## 2. バージョンについて

学習用書籍 [TypeScriptとReact/Next.jsでつくる 実践Webアプリケーション開発](https://gihyo.jp/book/2022/978-4-297-12916-3) に合わせたバージョンを指定。

- Node.js: 16.14.0
- React: 18.2.0

## 3. 学習用書籍の情報

- [サポートページ](https://gihyo.jp/book/2022/978-4-297-12916-3/support)
- 著者が提供しているリポジトリ
  - https://github.com/gihyo-book/ts-nextbook-app/tree/main
  - https://github.com/gihyo-book/ts-nextbook-json/tree/main

## 4. 開発環境とコーディング規約

### コードフォーマッター・リンター

このプロジェクトでは **Prettier** と **ESLint** を使用してコードの品質を保っています。

#### 自動フォーマット

VSCodeで保存時に自動的にコードがフォーマットされます。

#### 手動実行

```bash
# ESLintでコードをチェック
npm run lint

# ESLintで自動修正
npm run lint:fix

# Prettierでフォーマット
npm run format

# Prettierでフォーマットチェック（修正はしない）
npm run format:check
```

#### VSCode拡張機能

プロジェクトを開くと、以下の拡張機能のインストールを推奨する通知が表示されます：

- **ESLint** - コードの問題を検出
- **Prettier** - コードを自動整形

必ずインストールしてください。

### コーディング規約

- **インデント**: 2スペース
- **クォート**: ダブルクォート（`"`）
- **セミコロン**: 必須
- **改行コード**: LF（Unix形式）
- **行の最大文字数**: 80文字

詳細は `.prettierrc` と `.eslintrc.json` を参照してください。

## 5. 参考

### 初期環境構築手順

1. mkdir nextjs

2. cd nextjs

3. Dockerファイルを用意

4. docker compose up -d --build

5. docker exec -it web bash

6. npx create-react-app@latest . --template typescript
    - react のインストール

7. npm install react@18.2.0 react-dom@18.2.0
    - React を 18.2.0 に固定
