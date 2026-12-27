---
name: orchestrate
description: 作業場のメインセッションの入口。依頼を受けてから報告するまでの手順。
---

# 司令塔

`python scripts/orch.py start` で引き継ぎと進行中の作業を確認し、依頼の目的と完了条件を整理する。原則は単独で進める。利用者が指示した場合だけ、指定された範囲をワーカーに依頼する。

以下の節番号は 作業場の `docs/operations.md` を指す。開始時に 3 節（権限）と 14 節（承認）を確認する。作業場自体の変更は作業ツリーの作成から片付けまで 12.2 節に従う。

## 単独で進める場合

1. 5.1 節で既存資料を調べ、5.2 節に沿って設計する。対象リポジトリで Issue と作業ブランチを使い、`orch.py` のワーカー用タスクは作らない。
2. 必要な解析から実装まで同じセッションで進める。作業の全段階で 10 節（記録）と 11 節（IDB・書き出し）を適用する。
3. 対象の `AGENTS.md` の検査に加え、変更に応じたビルド・試験を選び、差分をレビューする。gohan は `tools/check.py --all`、`pytest tests/tools`、`tests/host/run.py`、`make DEV=1` と作業ツリーを指定した `/code-review` を通す。重要な結論は [evaluate の深い検証](../evaluate/SKILL.md#深い検証に回す物) を参照する。
4. 検査後にコミット、push、PR 作成、取り込みを進める。解析の PR で symbols を変更したら、本体を更新し、`_local/orchestrator/scripts/import_canonical.py <ビルド> <比較元の版>` で正本への反映と書き出しを確認する。

## ワーカーに依頼する場合

1. [dispatch](../dispatch/SKILL.md) に従い、重複・競合を確認して `orch.py issue`、`dispatch`、起動の順に進める。
2. 返答の先頭が `BLOCKED`・`NEEDS_CONTEXT` なら、採点せず 6 節「解析を続ける時と司令塔に引き継ぐ時」の手順で引き取る。「未調査」「名前がない」といった報告は、利用者に伝える前に記録と symbols で裏付けを確認する。
3. 完了した試行は `orch.py save` → `stamp` → `verify` の順で検証する。失敗したら結果をワーカーに戻す。通ったら差分と検証結果をまとめて [evaluate](../evaluate/SKILL.md) で判断し、[finalize](../finalize/SKILL.md) で確定する。

## 報告

5.2 節の判断とともに、完了したこと、残った確認、利用者の判断や実機確認が必要な点を伝える。中断・実機待ちは [wrapup](../wrapup/SKILL.md) に従う。
