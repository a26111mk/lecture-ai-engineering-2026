# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：[search_materials]
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Amazon S3 versioning overview'})
- 気づき・疑問：ツール名は fetch_fetch のようにサーバー名とツール名の組み合わせになる点が興味深かった。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：MCPサーバーの設定方法と、ツールが外部の処理を実行できる仕組みを調べた。
- 結果：サーバーを設定し、MCPクライアントからツール一覧を確認できた。
- 気づき・疑問：自分で用意したツールだけでなく、既存の MCP サーバーを設定ファイルに追加するだけで利用できる点が便利だった。一方、サーバー名がツール名の接頭辞になる仕組みは衝突を防ぐ一方、ツールが増えたときにモデルへの説明文やトークン数が増える影響を気にする必要があると感じた。
