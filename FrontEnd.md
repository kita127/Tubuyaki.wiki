# FrontEnd

## 方針

非同期処理を駆使したシームレスなUXのSPAをモットーとする。

## 使用技術

- 言語
  - TypeScript
- フレームワーク
  - Vue3
- フロントエンドツール
  - Vite
- ルーティングライブラリ
  - Vue Router
- テストフレームワーク
  - Vitest

## 構成

`resources`フォルダ以下にフロント関連のファイルを格納。

- js
  - app.ts
    - Vue RouterやトップコンポーネントApp.vueをindex.blade.phpにマウントしている
  - router.ts
    - ルーティングを定義
  - components
    - コンポーネントを格納
  - views
    - 各ルーティング先のviewを格納
- tests
  - テスト関連のファイル
- views
  - index.blade.php
    - `<div id="app"></div>`にVueを埋め込み
