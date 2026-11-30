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
- やったこと：app/mcp_server.py に `server.tool()(tools.get_lecture_summary)` を1行追加し、get_lecture_summary を MCP ツールとして公開した。
- 結果：--list-tools でモデルに見えるツールが 1個 → 2個 に増えた（glossary_get_lecture_summary が追加）。--trace "第2回では何を学びますか？" では、AIが glossary_get_lecture_summary({'lecture': 2}) を自分で呼び、第2回の要点を踏まえて回答した。uv run pytest -q は 21 passed だった。
- 気づき・疑問：1行足しただけで、AIが「第N回の要点」を取りに行けるようになった。ツールの説明文や引数の型は、関数の docstring と型ヒントから自動で作られていた。ツール名の前には、サーバー名の glossary_ が付いていた。また、「第2回」という言葉から、AIが自分で lecture=2 を取り出して呼んでいた。疑問は、存在しない回（例：第99回）を聞いたときにAIがどう答えるのか。