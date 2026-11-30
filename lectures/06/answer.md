# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前： glossary_search_glossary MCP サーバー（app/mcp_servers.json）
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング 概要', 'topics': ['general']})
- 気づき・疑問：
  - MCP サーバーは「ローカルコマンド」「uvx パッケージ」「リモートURL」の3方式で接続でき、
    設定ファイル（mcp_servers.json）を書き換えるだけでエージェントの能力を拡張できるのが便利。
  - 一方で、AWS サーバーを追加した途端に入力トークンが急増した。
    ツール定義自体がコンテキストを消費するので、不要なサーバーは外す運用が重要だと感じた。
  - fetch ツールの説明文に「このツールはあなたにインターネットアクセスを付与する」といった
    モデルへの指示が含まれており、ツール説明がプロンプトの一部として機能することに気づいた。
    信頼できないMCPサーバーを繋ぐとプロンプトインジェクションのリスクがありそう。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：
  app/mcp_server.py に `mcp.tool()(get_lecture_summary)` を1行追加し、
  get_lecture_summary を MCP ツールとして公開した。

- 結果：
  --list-tools でツール数が 1 → 2 に増え、
  glossary_get_lecture_summary が表示された。
  「第3回の講義の概要を教えて」という質問に対し、
  エージェントが get_lecture_summary を呼び出して回答できた。

- 気づき・疑問：
  - MCPサーバーに関数を公開するのは1行で済み、
    tools.py にある関数を再利用できる点が便利。
  - サーバー側に関数を追加するだけで、クライアント（エージェント）側は
    設定を変えずに新しいツールが使えるようになる疎結合な構成が良いと感じた。
