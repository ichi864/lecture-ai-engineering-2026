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
- やったこと：`app/mcp_server.py` に `server.tool()(tools.get_lecture_summary)` を追加した。エージェント側は変更せず、ツール一覧を表示し、「第3回の要点を教えて」と質問した。
- 結果：一覧に `glossary_get_lecture_summary` が追加され、質問時に `[tool call] glossary_get_lecture_summary({'lecture': 3})` が表示された。ツールの戻り値に第3回の要点が含まれることも確認した。`uv run pytest tests/test_mcp_server.py -q` も通っていた。
- 気づき・疑問：MCPサーバーがツールを公開すると、エージェント側は接続時に一覧を受け取れていた。エージェントの指示文に利用方法がすでに書かれていれば、サーバー側の追加だけで質問に応じて呼び出せた。
