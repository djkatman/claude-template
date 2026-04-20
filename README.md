# claude-template

初心者が Claude Code と一緒に **Web アプリケーション** を 0→1 で作るためのプロジェクトテンプレート。市場調査 → 要件定義 → システム設計 → モックアップ → 実装 の各フェーズをサブエージェントとスラッシュコマンドで支援します。

---

## このテンプレートが提供するもの

- **工程を知らなくても進められるフロー**: `/kickoff` 一発でアイデアから実装タスクまで案内
- **成果物が docs/ に残る**: 調査・要件・設計・モックアップすべてファイル保存。口頭で消えない
- **ブラウザで触れるモックアップ**: HTML + Tailwind CDN で作るので `open` 一発で確認可能
- **実装フェーズの支援**: `/plan` / `/test` / `/review` / `/debug` + 専用サブエージェント

## 使い方

### 1. 新規プロジェクトに複製

```bash
cp -r claude-template/ my-new-project/
cd my-new-project
rm -rf .git                # テンプレの git 履歴が入っていたら消す
git init
```

### 2. CLAUDE.md を埋める

[CLAUDE.md](CLAUDE.md) の空欄（プロジェクト概要・採用技術・よく使うコマンドなど）は最初は空でも OK。`/kickoff` 実行後に `docs/03-design.md` で技術スタックが確定したら転記してください。

### 3. Claude Code を起動して `/kickoff`

```
/kickoff 飲食店の予約管理 SaaS を作りたい
```

以降、各フェーズで立ち止まって確認が入るので、そのまま対話を続けてください。

## ディレクトリ構成

```
.
├── README.md               # このファイル
├── CLAUDE.md               # プロジェクト規約（Claude が毎回読む）
├── SKILLS.md               # ワークフロー索引
├── .claude/
│   ├── settings.json       # 権限設定（WebSearch / 安全な Bash を allow）
│   ├── agents/             # サブエージェント 8 種
│   │   ├── market-researcher.md
│   │   ├── requirements-analyst.md
│   │   ├── architect.md
│   │   ├── ux-designer.md
│   │   ├── code-reviewer.md
│   │   ├── test-runner.md
│   │   ├── debugger.md
│   │   └── security-auditor.md
│   └── commands/           # スラッシュコマンド
│       ├── kickoff.md      /kickoff  — 0→1 一気通貫
│       ├── research.md     /research — 市場調査
│       ├── requirements.md /requirements — 要件定義
│       ├── design.md       /design   — システム設計
│       ├── mockup.md       /mockup   — HTML モックアップ
│       ├── plan.md         /plan     — 実装計画
│       ├── test.md         /test     — テスト実行
│       ├── review.md       /review   — コードレビュー
│       └── debug.md        /debug    — バグ解析
└── docs/                   # フェーズごとの成果物
    ├── README.md
    ├── 01-research.md      # 市場調査
    ├── 02-requirements.md  # 要件定義・画面一覧・ユーザーフロー
    ├── 03-design.md        # システム設計（実装の正）
    ├── 04-backlog.md       # 実装タスク
    └── mockups/
        └── README.md       # HTML モックアップ（UI の正）
```

## ワークフロー全体像

```
 /kickoff <アイデア>
      ↓
 ① 市場調査      → docs/01-research.md
 ② 要件定義      → docs/02-requirements.md
 ③ システム設計  → docs/03-design.md
 ④ モックアップ  → docs/mockups/*.html  ← ブラウザで視覚確認
 ⑤ バックログ    → docs/04-backlog.md
      ↓
 ⑥ 実装フェーズ   /plan → 実装 → /test → /review
```

詳しくは [SKILLS.md](SKILLS.md) を参照。

## モックアップを見る

```bash
open docs/mockups/index.html
# または
python3 -m http.server -d docs/mockups 8000
```

## やらないこと（推奨外）

- 市場調査を飛ばして実装に入る
- モックアップを作らずに UI を実装する
- 設計書を口頭で済ませてファイルに残さない
- MVP に機能を盛り込みすぎる

詳細は [SKILLS.md](SKILLS.md#やらないこと初心者が陥りがちな落とし穴) を参照。

## カスタマイズ

プロジェクト固有のルールは:
- プロジェクト規約 → [CLAUDE.md](CLAUDE.md) の下部「プロジェクト固有のメモ」
- プロジェクト固有の作業手順 → [SKILLS.md](SKILLS.md) の下部「プロジェクト固有のスキル」
- 権限追加 → [.claude/settings.json](.claude/settings.json) の `allow` / `deny`
- 追加のサブエージェント → `.claude/agents/<name>.md` を新規作成
- 追加のスラッシュコマンド → `.claude/commands/<name>.md` を新規作成
