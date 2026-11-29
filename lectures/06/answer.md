# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：app.agentのプログラムで見えるツールはsearch_glossary, app.mcp_agentのプログラムで見えるツールはglosaary_search_glossaryとなった．
- STEP 2 の [tool call]：
    ```
    [tool call]   glossary_search_glossary({'query': '3レベル'})
    [tool return] glossary_search_glossary -> [{"term": "宿題の3レベル", "lecture": 1, "definition": "AIE2026の宿題の構成。「基礎（講義内容の確認）」「実装（自分でコードを書く）」「発展（調査や試行）」の3段階があり、どれか1つに取り組…
    [usage] 入力 713 tokens / 出力 124 tokens / モデル応答 2 回
    ```
- STEP 3 の [tool call]：
    ```
    [tool call]   fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
    [tool return] fetch_fetch -> Contents of https://modelcontextprotocol.io/:
    > ## Documentation Index
    > Fetch the complete documentation index at: http…
    [tool call]   glossary_search_glossary({'query': 'MCP'})
    [tool return] glossary_search_glossary -> [{"term": "MCP（Model Context Protocol）", "lecture": 3, "definition": "AIアプリと外部のツールやデータソースをつなぐためのオープンな標準プロトコル。MCPサーバーとして公…
    [usage] 入力 4,244 tokens / 出力 174 tokens / モデル応答 3 回
    ```
- STEP 4 の [tool call]：
    ```
    [tool call]   aws_aws___search_documentation({'search_phrase': 'Amazon S3 versioning overview'})
    [tool return] aws_aws___search_documentation -> {'content': {'result': [{'rank_order': 1, 'title': 'Amazon S3 FAQs', 'context': '#### What is Versioning?\n\nVersioning …
    [usage] 入力 6,353 tokens / 出力 93 tokens / モデル応答 2 回
    ```
- 気づき・疑問：MCPサーバーという共通の仕組みを使うことで，自分が作ったツールだけでなく他の人が作ったツールも簡単に利用できるようになることを学んだ．

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎 / 実装 / 発展
- やったこと：
- 結果：
- 気づき・疑問：
