# 距離・配送料金計算用 API エンドポイント - [English](README.md) | [日本語](README.jp.md)

本リポジトリには、Wolt のインターンシップ申請の課題で開発したバックエンド API エンドポイントが含まれています。この API エンドポイントは、複数の内部 API からデータを取得し、緯度・経度に基づく配達距離を計算して、あらかじめ定義された料金計算要素に基づいて配送料金を算出します。

エンドポイントの仕様については[こちら(英語のみ)](https://github.com/emarkula24/backend-internship-2025)をご覧ください。

**使用技術**
- TypeScript
- Node.js
- Mocha（テストフレームワーク）
- Chai（アサーションライブラリ）

## 必要環境

- Node.js v18 以降

## インストール・実行方法

依存パッケージをインストールします。

```bash
npm install
```

開発サーバーを起動します。

```bash
npm run dev
```

リクエスト例

```text
http://localhost:8000/api/v1/delivery-order-price?venue_slug=home-assignment-venue-helsinki&cart_value=1000&user_lat=60.17094&user_lon=24.93087
```

## テストの実行

テストを実行する前に、サーバーが起動していることを確認してください。

```bash
npm run test
```
