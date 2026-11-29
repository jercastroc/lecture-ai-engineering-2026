# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：
- STEP 2 の [tool call]：
- STEP 3 の [tool call]：
- STEP 4 の [tool call]：
- 気づき・疑問：

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：`app/mcp_server.py` の TODO の下に `server.tool()(tools.get_lecture_summary)` を1行足しただけ。`git status` で変わったのはこのファイルだけなのを確認した。エージェント側（`mcp_agent.py` と `mcp_servers.json`）は触っていない。
- 結果：
  - `--list-tools` でツールが2個になり、`glossary_get_lecture_summary` が出た。引数は `lecture`（integer）。
  - `--trace "What do we learn in Lecture 2?"` で `[tool call] glossary_get_lecture_summary({'lecture': 2})` が呼ばれ、第2回の要点（事前学習とファインチューニングの違い、SFT、PEFTとLoRA、QLoRA、Colabでの演習）をもとに答えた。モデルは gemini-3.5-flash-lite、入力 1,274 tokens / 出力 151 tokens、モデル応答 2 回。
  - `uv run pytest -q` は 35 passed。
- 気づき・疑問：サーバー側に1行足すだけで、エージェントは起動のたびに一覧を取りにいくので何も変えずに使えた。ツール名には設定ファイルのキー `glossary` が前につく。英語で聞いたのに日本語で答えたのは、要点のファイルが日本語だからだと思う。
