---
description: HTML モックアップを作成・更新してブラウザで完成イメージを確認する
argument-hint: "[対象画面 or 修正指示]"
---

モックアップフェーズを実行します。

指示: ${ARGUMENTS:-MVP の主要画面を一通り作成}

手順:
1. `docs/02-requirements.md` と `docs/03-design.md` が存在することを確認（無ければ `/requirements` や `/design` を先に提案）
2. `docs/mockups/` の既存ファイルを Glob で確認
3. `ux-designer` サブエージェントを起動
4. サブエージェントが:
   - 画面一覧をユーザーと合意
   - 共通仕様（色・タイポ・ナビ）を決定
   - 各画面の HTML（Tailwind CDN）を生成
   - `docs/mockups/index.html` をハブとして整備
   - 画面間リンクでクリック可能なフローを作る
5. ユーザーにブラウザで確認してもらう:
   ```
   open docs/mockups/index.html
   ```
6. フィードバックを受けて修正。大きな構成変更は再度合意を取る
7. モックアップ確定後、`docs/03-design.md` との矛盾があれば設計書を更新

**ルール**:
- モックアップは実装コードではない。静的 HTML + Tailwind CDN のみ使用
- 実装が始まったらモックアップは参照資料になる。UI 変更はモックアップと実装の両方を更新
