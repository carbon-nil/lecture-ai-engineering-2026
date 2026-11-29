# 第6回 解答

## 演習

- 回答モデル（実行時の `[model]`）：gemini-3.5-flash-lite
- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]
  - 出力：glossary_search_glossary({'query': '3レベル'})
  - モデル応答 2 回、入力 715 / 出力 184 tokens
  - 用語集の「宿題の3レベル」をもとに正しく答えた
- STEP 3 の [tool call]
  - 出力：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
  - モデル応答 2 回、入力 2,230 / 出力 117 tokens
- STEP 4 の [tool call]
  - 出力
    - aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング 概要', 'topics': ['general']})
    - aws_aws___search_documentation({'topics': ['general'], 'search_phrase': '"Using versioning" "Amazon S3"'})
  - モデル応答 3 回、入力 11,508 / 出力 162 tokens
- 気づき・疑問：
  - 同じ関数でも、MCP 経由の引数は `{"query": {"title": "Query", "type": "string"}}` で、 `app.agent` に直接登録したとき（`{"query": {"type": "string"}}`）にはない `title` が付く。 MCP サーバー側（Python SDK）が型ヒントから JSON Schema を作るためだと考えられる
  - STEP 4 は入力トークンが STEP 2 の約 16 倍だった。 AWS の検索結果が長く、 1 回目の検索で S3 のメタデータの話が出たため、モデルが検索語を英語に変えてもう 1 回検索した
  - STEP 4 の回答の末尾に「（関係する回：用語集およびAWS関連のトピック）」と出た。 `app/mcp_agent.py` の `INSTRUCTIONS` に「回答の最後に、関係する回（第N回）を示す」とあるため、講座と関係ない質問でも回を書こうとした

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎 / 実装 / 発展
- やったこと：
- 結果：
- 気づき・疑問：
