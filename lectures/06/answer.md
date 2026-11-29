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

- 取り組んだレベル：発展
- やったこと
  - Claude Code における MCP サーバーの設定方法を公式ドキュメントで調べ、演習の `app/mcp_servers.json` と比べた
  - 調べた日付：2026-11-30
  - 参照した公式ドキュメント： https://code.claude.com/docs/en/mcp
  - `claude mcp add --help` の表示で、登録するコマンドと有効範囲の指定を確かめた
  - 演習の `app/mcp_servers.json` を空のディレクトリに `.mcp.json` という名前で置き、`claude mcp list` で Claude Code がどう読むかを試した
- 結果

    | 調べること | Claude Code | 演習の `app/mcp_servers.json` | 違い |
    |---|---|---|---|
    | 設定を書く場所 | `project` の範囲はプロジェクトのルートの `.mcp.json`、`local` と `user` の範囲は `~/.claude.json`。`claude mcp add` のコマンドで登録すると、これらのファイルに書き込まれる | `app/mcp_servers.json` の 1 つだけ（`app/mcp_agent.py` の `MCP_CONFIG` で決まっている）。登録するコマンドはなく、ファイルを手で書く | Claude Code は範囲によって置き場所が変わり、コマンドでも登録できる。演習はファイル 1 つを手で書くだけ |
    | コマンドで起動する書き方 | `"type": "stdio"` と `"command"`・`"args"`・`"env"`。コマンドでは `claude mcp add <名前> -- <コマンド> [引数...]` | `"command"` と `"args"` | キーの名前は同じ。Claude Code は `"type"` を省くと `stdio` とみなすので、演習の `glossary` と `fetch` はそのまま `.mcp.json` で読まれた |
    | URL で接続する書き方 | `"type": "http"` と `"url"`・`"headers"`。コマンドでは `claude mcp add --transport http <名前> <URL>` | `"url"` だけ | Claude Code は URL で接続するときに `"type"` が必要。演習の `aws` をそのまま `.mcp.json` に置くと、`MCP server "aws" has a "url" but no "type"; add "type": "http" (or "sse" / "ws") to this entry` と出て読み飛ばされた。`"type": "http"` を足すと読まれた |
    | 有効になる範囲 | `--scope` で 3 つから選ぶ（既定は `local`）。`local` はこのプロジェクトで自分だけ、`project` は `.mcp.json` を git で共有してチーム全員、`user` は自分のすべてのプロジェクト | このリポジトリで `app.mcp_agent` か `app.agent --mcp` を動かしたときだけ（どちらも同じファイルを読む） | Claude Code は範囲を 3 段階から選べる。演習の範囲は、このリポジトリのエージェントに限られる |

- 気づき・疑問
  - 演習の設定には `type` がなく、`url` があるかどうかで接続方法を決める（`app/mcp_agent.py` の `load_mcp_servers`）。書く量は少ないが、HTTP と SSE のどちらで接続するかを設定に書けない。使っているライブラリ（FastMCP）は、URL のパスが `/sse` で終わるときだけ SSE とみなす（`fastmcp/mcp_config.py` の `infer_transport_type_from_url`）ので、それ以外の URL の SSE サーバーにはつなげない。Claude Code が URL で接続するときに `type` を求めるのは、この区別のためだと考えられる
