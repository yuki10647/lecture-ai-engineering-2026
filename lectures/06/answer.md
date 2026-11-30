# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：[glossary_search_glossary]
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング 概要', 'topics': ['general']})
- 気づき・疑問：各ステップで加えた関数はしっかり呼び出されていることが確認できた。MCPサーバーを呼び出すと、今までの授業よりも--list-toolsの呼出しが長かったように感じた。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：[glossary_get_lecture_summary]を加える
- 結果：[tool call]   glossary_get_lecture_summary({'lecture': 2})
- 気づき・疑問：加えた関数がしっかり呼び出されることが確認できた。またモデルに見えているツールも8個に増えていることが確認できた。
