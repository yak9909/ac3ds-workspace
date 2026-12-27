---
name: dispatch
description: 司令塔がワーカーに作業を依頼するとき・再試行するときの手順。ワーカーと effort の選び方、依頼文の書き方、再試行、並べてよい条件を示す。
---

# 依頼と再試行

## ワーカーの選び方

- 格付けは `ac3ds-re/meta/models.toml`。`hard` は A 以上、`normal` は B 以上、`easy` は誰でも担当できる。例外として WebChat は B でも `hard` を担当できる。検証の深さは [evaluate](../evaluate/SKILL.md) に従う。
- Codex・Claude・Dot のどれを使うかは、利用者がその都度指示する。指示が無い間は直前の指示を続ける。

| 作業 | Claude の場合 | effort の既定 |
|---|---|---|
| 単純作業（機械的な変換、取り込み、小さな修正） | haiku-5.5 | medium |
| 実装、解析、ゲームの実装に触る作業 | sonnet-5.5 | medium |
| デザインなど利用者が指定した物、Sonnet でも無理な物 | opus-5.6 | high |

- ゲームの実装に触る作業は Sonnet 以上に出す（格付け C の結果は根拠を全部確かめる必要があるため）。番地の表を写すだけのような単純作業は別。
- Codex は `python scripts/orch.py codex <Issue>` で起動する。
- Claude のワーカーは `python scripts/orch.py claude <Issue>` で起動する。サブエージェント（Agent ツール）では起動しない。
  - PowerShell ツールの `run_in_background` で動かし、1 回だけ届く完了の知らせを待つ（Git Bash から起動すると `make` の環境変数が渡らない）。
  - 最後の返答は `.task/report.md` に自動で保存される。`--resume` の時は前の報告の後ろに足す。
  - 実行中のログは `_local/logs/claude_<リポジトリ>_<Issue>_<n>.jsonl`。途中で止まった時（終了コード 3）の続きは `--resume`。
  - 手で止める時は、起動したバックグラウンドのシェルを止める。ワーカーが裏で起動した試験は残ることがあるので確かめる。
- 旧記録の作業（「?」の記録の再解析・消化）は、`workers.toml` の `limits.legacy_work_share` を上限とする。

### ChatGPT Dot

1. `python scripts/orch.py dispatch <Issue> --worker dot` で準備する。派生では各コマンドに `--repo <名前>` を付ける。分担する項目の識別子と作業内容の対応は、Issue の対象欄か `--precheck` の資料に書く。
2. `workspace.local.toml` の `dot_sender` に既存の `dot_once.ps1` の絶対パスを設定する。空いている Dot チャットを開き、例として `python scripts/orch.py dot <Issue> --task-id drop --task-id fruit --task-id card --send` で一度だけ送る。送信時は窓が手前に出てクリップボードを使う。手渡しする場合だけ `--send` を省く。送信する `request.md` は依頼の一文、重要規則、識別子、パスだけとし、詳細と報告手順は同じ試行の `work.md` に置く。識別子の省略時は初回はリポジトリ名と Issue 番号、再開時は前回の一覧を使う。
3. 送信を確認したら、同じターンで `python scripts/orch.py dot <Issue> --wait --timeout 43200` をバックグラウンドで実行し、コマンドの終了を待つ。完了ファイルが届くと自動で回収される。終了コード 3 は時間切れなので、依頼を再送せず待機だけを繰り返す。中断後の再開時は `--status` で未回収かを確かめ、待機を重複させない。回収後は [司令塔のワーカー手順](../orchestrate/SKILL.md#ワーカーに依頼する場合) に戻る。送信が不確かな場合は `--status` とチャットで確かめるまで再送しない。中断する場合は Dot と配下の停止を確認してから `--cancel` する。続きは `dot <Issue> --resume --message-file <補足> --send` で新しい試行を送る。分担が変わる場合は新しい識別子をすべて指定する。
4. 分担内容と成果物を照合し、[orchestrate のワーカー手順](../orchestrate/SKILL.md#ワーカーに依頼する場合) に戻る。分担できなかった場合は理由を確認する。

### codex-bridge のワーカー

- codex-bridge（MCP の道具 `mcp__codex-bridge__*`）は、貸す人の PC の Codex に、この PC の共有フォルダで作業させる。どの貸す人・モデルを使うかは利用者がその都度指示する。
- 流れ: `orch.py issue`・`dispatch`（今までどおり）→ `send_task(lender=…, model=…, effort=…, prompt=依頼文)` → 終わりの知らせ → `get_result` の報告をファイルにして `orch.py report <Issue> --from <ファイル>` → `save`・`stamp`・`verify`。直しは `send_task(continue_task_id=…)`。
- 貸す人の Codex は作業ツリーで起動しないので、依頼文の先頭に作業ツリーの絶対パスと「最初に `<作業ツリー>/AGENTS.md` を読む」を書く。パスは全部絶対パス。依頼文が作業ツリーの外のファイルを指す時は、共有フォルダの中（`_local/worktrees` の下で、作業ツリーの外）に置く。
- `orch.py` が面倒を見ない物: 枠（`list_lenders`・`get_usage` で見る）、ワーカーの Git への書き込みの検出（`stamp` の前に司令塔が `git status`・`git log` を見る）。
- 作業場の作業ツリー（`orch.py ws add`）には本体の `ac3ds-re` へのジャンクションがあるので、出す前にそのパスを codex-bridge で「見せない」にし、片付けの時に外す。
- コマンド実行の承認待ちの知らせは、自分が出したタスクの物だけ判断する。

## 依頼文

- 作業場の `docs/operations.md` 5.1 節の分担に従い、依頼前は同じ Issue や進行中の作業との重複、依頼間の競合を確認する。既知の手がかりだけ、必要なら `--precheck <ファイル>` で渡す。未確認の情報はその旨を添える。派生の Issue の公開範囲は対象の `AGENTS.md` に従う。
- `orch.py dispatch` が共通の `templates/dispatch.md` を使う。目的・完了条件・対象・確かめ方・資料を具体的に書く。利用者が指定した制約を伝え、対象外の変更を一律に禁じる文言は足さない。関連する節や関数は手がかりとして示す。1 依頼は文脈 10 万トークンに収める。
- codex-bridge では参照先が共有範囲にあるか確かめる。読めない節や資料は正本からその都度抜き出して渡す。

## 並べてよい条件

- 互いに独立したタスクだけ。同じアドレスや話題のタスクは同時に出さない。
- 並列は `workers.toml` の `max_parallel` まで。

## 再試行

上限は `workers.toml` の `limits.retry_max`。次の順で進め、上限に達したら利用者に報告する。

1. 指摘と不足していた前提を伝えて直させる。
2. effort を上げる。
3. モデルを上げる（例: haiku-5.5 → sonnet-5.5、sonnet-5.5 → opus-5.6）。

- 直しは、ワーカーの文脈が 5 万トークンを超える時や間が空いた時は、同じセッションでなく新しいセッションで頼む。差分と指摘だけを渡す（`orch.py claude <Issue> --message-file <ファイル>`）。それ以外は `orch.py claude <Issue> --resume --message-file <ファイル>`。
- 最初からやり直すときは、今の PR を理由付きで閉じ、新しいブランチと PR で始める（同じ Issue に結び付ける）。
- 追加調査が必要な場合は、作業場の `docs/operations.md` 6 節「解析を続ける時と司令塔に引き継ぐ時」を参照する。
