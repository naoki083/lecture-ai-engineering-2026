# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})、glossary_search_glossary({'query': 'MCP'})
- STEP 4 の [tool call]：aws_aws___search_documentation({'search_phrase': 'Amazon S3 versioning overview', 'topics': ['general']})
- 気づき・疑問：MCPを使うと、エージェント本体を変更しなくても、設定ファイルに接続先を追加するだけで外部ツールを利用できると分かった。また、ローカルで動くfetchサーバーと、URLで接続するAWSのサーバーでは、接続方法が異なることが理解できた

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎 
- やったこと：app/mcp_server.pyにserver.tool()(tools.get_lecture_summary)を1行追加し、MCPサーバーで新しいツールを公開した。エージェント側のコードや設定は変更していない。
- 結果：--list-toolsでツールが2個表示され、新たにglossary_get_lecture_summaryが追加されたことを確認した。「第2回では何を学びますか？」と質問すると、glossary_get_lecture_summary({'lecture': 2})が呼び出され、第2回「ファインチューニングとLoRA」の概要を取得できた。また、uv run pytest -qでは22件すべてのテストが成功した。
- 気づき・疑問：サーバー側に1行追加するだけで、エージェント側を変更せずに新しい機能が使えるようになったことが印象的だった。MCPを使えば、複数のエージェントで同じツールを共有しやすいと感じた。