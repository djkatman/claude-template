# docs/mockups/

実装前に完成イメージを確認するための HTML モックアップ置き場です。`ux-designer` サブエージェントが作成・更新します。

## ブラウザで開く

```bash
# そのまま開く（最も簡単）
open docs/mockups/index.html

# ローカルサーバ経由（パス解決の問題が出たら）
python3 -m http.server -d docs/mockups 8000
# → http://localhost:8000 を開く
```

## ファイル構成ルール

```
docs/mockups/
├── README.md             # このファイル
├── index.html            # ハブページ。全画面へのリンクとフロー図
├── <screen-name>.html    # 1 画面 = 1 ファイル（kebab-case）
└── assets/               # 必要なら SVG アイコン等を置く（基本は使わない）
```

## 書き方のルール

- **Tailwind CSS は CDN** (`https://cdn.tailwindcss.com`) のみ使用。ビルド不要。
- **外部画像・外部 API を使わない**。オフラインでも開ける状態を保つ。
- プレースホルダは `<div class="bg-gray-200">` や Unicode 絵文字で代替。
- フォーム送信は `onsubmit="event.preventDefault()"` で止め、画面遷移は `<a href>` で表現。
- `index.html` に全画面へのリンクを必ず貼る。

## モックアップと他ドキュメントの関係

```
docs/02-requirements.md (画面一覧)
          ↓
docs/mockups/*.html  ←→ ユーザーとの視覚確認 / 合意
          ↓
docs/03-design.md (データモデル・API)
          ↓
実装
```

- モックアップで決まった画面構成 / UI フローは **設計書の "画面・UI" セクションの正** になる。
- 実装中に UI を変える場合は、モックアップと設計書の両方を更新する（片方だけ変えない）。

## 現在の画面一覧

<!-- ux-designer が作成した画面をここに列挙する（index.html と二重管理にはなるがドキュメントとして便利） -->

-
