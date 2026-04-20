# 03. システム設計（Web アプリケーション）

> `architect` サブエージェントが [01-research.md](01-research.md) と [02-requirements.md](02-requirements.md) を踏まえて埋めます。**必ずこのファイルに保存** され、実装フェーズ（`/plan` / `/mockup` / 個別機能開発）は必ずこのファイルを参照します。

---

## アーキテクチャ概要
<!-- 1 段落でシステム全体像。ブラウザ / フロント / API / DB / 外部サービスの関係 -->

## コンポーネント図
<!-- テキストで OK。必要なら Mermaid を使う -->
```
[Browser]
   ↓ HTTP(S)
[Frontend (SPA or SSR)] ──→ [Backend API] ──→ [DB]
                                  ↓
                           [External Services]
                           (Auth / Payment / Email)
```

## 技術スタック選定

### フロントエンド
- 候補: React / Vue / Svelte / Next.js / Remix など
- 採用:
- 理由（初心者にもわかるよう 2〜3 行で）:
- レンダリング方式: SPA / SSR / SSG / ISR のどれを使うか

### バックエンド
- 候補: Node(Express/NestJS/Hono) / Python(FastAPI/Django) / Go / Rails など
- 採用:
- 理由:
- API 形式: REST / GraphQL / tRPC

### データベース
- 候補: PostgreSQL / MySQL / SQLite / Firestore / DynamoDB など
- 採用:
- 理由:

### 認証
- 採用: 自前 JWT / Auth0 / Clerk / Supabase Auth / NextAuth など
- 理由:

### インフラ / デプロイ
- フロント: Vercel / Netlify / Cloudflare Pages / 自社インフラ
- バック: Railway / Render / AWS / GCP / Fly.io
- DB: マネージド (RDS / Neon / Supabase) / 自前
- CI/CD:

### その他（決済 / 通知 / ストレージ / 監視）

## データモデル（主要エンティティ）
<!-- テーブル / コレクションの骨格。関係も書く -->

### User
| 項目 | 型 | 説明 |
|-----|---|------|
| id  | uuid | 主キー |
| email | string | ユニーク |
| ... | | |

### ...

### ER 図（テキストでも可）
```
User 1 ─── N Post
Post N ─── N Tag (via PostTag)
```

## 画面・UI 設計
<!-- モックアップ docs/mockups/ と整合させる。矛盾が出たら先にどちらかを更新 -->

### 画面一覧
| ID | 画面名 | URL | 認証要否 | 対応モックアップ |
|----|-------|-----|---------|----------------|
| S1 | | / | 不要 | [mockups/home.html](mockups/home.html) |
| S2 | | /signup | 不要 | [mockups/signup.html](mockups/signup.html) |
| S3 | | /dashboard | 必要 | [mockups/dashboard.html](mockups/dashboard.html) |

### 共通 UI 仕様
- ナビゲーション構造（ヘッダー/サイドバー/タブ）:
- デザイントークン（色・タイポ・間隔）:
- コンポーネントライブラリ（shadcn/ui / MUI / 自作 など）:
- レスポンシブブレークポイント:

## 主要ユースケース（シーケンス）

### ユースケース 1: <名前>
1. User が画面 S1 で X を入力
2. Frontend が `POST /api/y` を呼ぶ
3. Backend が入力を検証
4. DB に保存
5. 201 Created を返す
6. Frontend が画面 S3 に遷移

### ユースケース 2: ...

## API 設計
<!-- エンドポイント一覧。REST なら表、GraphQL なら主要 Query/Mutation -->

| Method | Path | 概要 | 認証 | リクエスト | レスポンス |
|--------|------|------|-----|-----------|-----------|
| POST | /api/auth/signup | 新規登録 | 不要 | {email, password} | {userId, token} |
| GET | /api/me | 自分の情報 | 必要 | - | User |
| ... | | | | | |

詳細スキーマは OpenAPI (`docs/api.yaml`) に切り出してもよい。

## ディレクトリ構成（実装開始時の想定）
```
src/
  app/            # Next.js App Router / Express ルートなど
  components/     # UI コンポーネント
  lib/            # ドメインロジック・API クライアント
  server/         # サーバ側（API / DB アクセス）
tests/
docs/
```

## セキュリティ設計
- 認証方式:
- 認可（誰がどのリソースを操作できるか）:
- セッション / トークン管理（有効期限・失効・refresh）:
- 秘密情報の管理（環境変数 / Secret Manager）:
- 入力検証の方針（ライブラリ: zod / yup / pydantic 等）:
- CSRF / XSS / SQL Injection 対策:
- 個人情報・決済情報の取り扱い:

## 運用・監視
- ログ（構造化ログの採用可否・保管先）:
- メトリクス / アラート:
- エラー追跡（Sentry 等）:
- バックアップ（頻度・保管期間）:
- インシデント対応方針:

## パフォーマンス方針
- ページロード目標（LCP / TTFB）:
- キャッシュ戦略（CDN / DB クエリキャッシュ）:
- 画像最適化:

## リスクと代替案
<!-- 設計上の懸念と、ダメだった場合のプラン B -->

## 未決事項
<!-- モックアップ確認後に確定する項目など -->
