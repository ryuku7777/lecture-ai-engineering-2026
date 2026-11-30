# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：
  aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング 概要'})
  aws_aws___search_documentation({'search_phrase': 'Using versioning in S3 buckets overview docs.aws.amazon.com'})
- 気づき・疑問：`app/mcp_servers.json` に設定を書き足すだけで、ローカルで起動するサーバー（`command` 指定の `glossary` や `fetch`）も外部で動いているリモートサーバー（`url` 指定の `aws`）も、`サーバー名_ツール名` という統一された形式でエージェントに組み込める点が便利だと感じた。一方で、STEP 4 で AWS のサーバーを追加するとツールが7個に増え、各ツールの詳細な説明文や引数の定義が毎回コンテキストに入るため、入力トークン数が STEP 2 の 715 tokens から STEP 4 の 11,149 tokens へと大きく増加した（講義で学んだ「ツール定義の多さにはコンテキスト消費のコストがかかる」という点を実測値でも確認できた）。また、STEP 4 では最初の日本語検索だけでは十分な結果が得られず、モデルが自律的に英語クエリへ切り替えて再検索していた点も印象的だった。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：`app/mcp_server.py` の末尾にある TODO の下に `server.tool()(tools.get_lecture_summary)` の1行を書き足し、第3回で作成した `get_lecture_summary` 関数を MCP サーバー（`glossary`）のツールとして追加公開した。エージェント側の設定（`app/mcp_servers.json`）や本体（`app/mcp_agent.py`）は一切変更していない。
- 結果：
  - `git status`：変更されたファイルが `app/mcp_server.py`（および演習で変更した `app/mcp_servers.json`）のみであることを確認した。
  - `uv run python -m app.mcp_agent --list-tools`：エージェント側のコードを変えずに、モデルに見えているツールが7個から8個に増え、`[glossary_get_lecture_summary]`（引数 `{"lecture": {"title": "Lecture", "type": "integer"}}`）が新たに表示された。
  - `uv run python -m app.mcp_agent --trace "第2回では何を学びますか?"`：`[tool call] glossary_get_lecture_summary({'lecture': 2})` が呼び出され（入力 5,942 tokens / 出力 227 tokens / モデル応答 2 回）、第2回講義「ファインチューニングとLoRA」の要点を正確に回答できた。
  - `uv run pytest -q`：`21 passed in 4.44s` となり、すべてのテストが通過した。
- 気づき・疑問：MCP クライアント（エージェント）は起動時にサーバーへツール一覧を動的に問い合わせる仕組みになっているため、サーバー側の公開定義を1行追加するだけでエージェント側を改修せずに新ツールが使える疎結合な設計のメリットを実感した。ツール提供側とエージェント開発側を分離して保守・再利用できるため、複数人でシステムを開発する際にも非常に有効だと感じた。