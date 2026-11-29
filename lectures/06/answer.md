# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：`glossary_search_glossary`
- STEP 2 の [tool call]：`[tool call]   glossary_search_glossary({'query': '3レベル'})`
- STEP 3 の [tool call]：`[tool call]   fetch_fetch({'url': 'https://modelcontextprotocol.io/'})`
- STEP 4 の [tool call]：`[tool call]   aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Amazon S3 versioning overview'})`
- 気づき・疑問：

  - モデルに見えるツールは、用語集だけのときは1個、fetch をローカルで起動すると2個だった。AWS Knowledge に URL で接続すると、AWS のツールが5個加わって合計7個になった。
  - STEP 2〜4 のモデル応答はいずれも2回で、入力トークン数は順に 709、2,224、6,353 だった。モデルに渡すツール定義が増えたほか、質問とツールの戻り値（用語の定義、Web ページの本文、AWS の検索結果）も異なるため、このログだけではツール定義を追加した分の増加量は切り分けられない。
  - `fetch_fetch` の説明文には、このツールでインターネットにアクセスできるようになったとモデルに伝える一節があった。サーバーの作者が書いた指示も説明文を通じてモデルに届くことから、追加前に提供元を確認する理由が分かった。
  - STEP 4 では、日本語の質問からモデルが英語の検索語を組み立てて AWS の検索ツールに渡した。S3 について答えたあとに「講座の用語集および回には該当しません」と付け加えており、関係する回を回答の最後に示すよう求めるエージェントの指示が、講座外の質問にも表れていた。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：`app/mcp_server.py` に `server.tool()(tools.get_lecture_summary)` を追加した。エージェント側は既存のコードと接続設定のまま、`--list-tools` でツール一覧を確認し、`--trace` を付けて「第2回では何を学びますか？」と質問した。最後に `uv run pytest -q` を実行した。
- 結果：

  - `--list-tools` に `glossary_get_lecture_summary` が表示され、モデルに見えるツールは演習時の7個から8個に増えた。追加したツールの引数は整数の `lecture` だった。
  - 質問すると、`[tool call]   glossary_get_lecture_summary({'lecture': 2})` が記録された。ツールは第2回の要点を返し、回答ではファインチューニング、SFT、PEFT と LoRA、QLoRA、Google Colab での演習が紹介された。
  - 最初のテスト実行では、マージで `make_quiz` の定義が失われていたため、関連する2件が `AttributeError` で失敗した。関数を復元して再実行すると、53件すべてが通過した。

- 気づき・疑問：サーバー側の登録を1行追加するだけで、再起動したエージェントの一覧にツールの説明文と引数の型まで表示された。ツール名には接続設定のサーバー名 `glossary` が付くので、fetch や AWS のツールも並ぶ一覧や実行ログで、どのサーバーが提供したツールかを見分けられた。
