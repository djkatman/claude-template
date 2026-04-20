# docs/

このディレクトリは **システム開発の工程ごとの成果物** を置く場所です。Claude と一緒に進めるとき、各フェーズの結論がここに書き残されていきます。

## フェーズと読む順

| # | ファイル | 内容 | 誰が埋めるか |
|---|---------|------|------------|
| 1 | [01-research.md](01-research.md) | 市場調査・競合分析・ポジショニング | `market-researcher` サブエージェント |
| 2 | [02-requirements.md](02-requirements.md) | 誰のどんな課題を / 何で解くか / 画面一覧・ユーザーフロー | `requirements-analyst` サブエージェント + ユーザー |
| 3 | [03-design.md](03-design.md) | アーキテクチャ・技術スタック・データモデル・API 設計 | `architect` サブエージェント |
| ★ | [mockups/](mockups/) | クリック可能な HTML モックアップ（視覚確認用） | `ux-designer` サブエージェント |
| 4 | [04-backlog.md](04-backlog.md) | 実装タスクの優先順位付きリスト | `architect` + ユーザー |

## 進め方

初心者の場合は `/kickoff <作りたいシステムの概要>` を使ってください。順番に全フェーズを案内します。

```
/kickoff 飲食店の予約管理 SaaS を作りたい
    ↓
01-research.md が作成される       ← 市場と競合を調査
    ↓ (ユーザー確認)
02-requirements.md が作成される    ← 要件・画面一覧・フローを整理
    ↓ (ユーザー確認)
03-design.md が作成される          ← アーキテクチャ・API・データモデル
    ↓
mockups/*.html が作成される        ← ブラウザで完成イメージを確認
    ↓ (ユーザー確認: open docs/mockups/index.html)
03-design.md が更新される          ← モックアップ確定を受けて UI 仕様を確定
    ↓
04-backlog.md が作成される         ← 実装タスクに分解
    ↓
実装フェーズへ (/plan, /test, /review)
```

各ドキュメントは後のフェーズが **必ず参照** します。途中で方針が変わったら前のドキュメントを更新してください。ドキュメント間で矛盾が生じたら、後のフェーズで先のフェーズに戻って整合させます。

## 途中から使う

全部を通しで進める必要はありません。フェーズ単位でも使えます。

- `/research <テーマ>` → `01-research.md` だけ更新
- `/requirements` → `02-requirements.md` を対話で作成
- `/design` → `03-design.md` と `04-backlog.md` を生成
- `/mockup` → `docs/mockups/` に HTML モックアップを作成
- `/plan <機能>` → `03-design.md` を参照して実装計画を作成
