# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：
  - aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Amazon S3 バージョニング 概要'})
  - aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Using versioning Amazon S3 developer guide'})
- 気づき・疑問：
  - 第5回までのエージェントと同じ「名前・説明文・引数」の形で、別プログラムのMCPサーバーからツールが届いていた。ツール名は「設定ファイルのサーバー名_関数名」になる（aws は aws_aws___search_documentation と二重に付いていた）。
  - 設定ファイルに数行足すだけで、fetch（自分のCodespacesで起動）と AWS（URLで接続）のツールが使えた。STEP 4 では、モデルが日本語の検索語で1回検索したあと、英語の検索語で検索し直していた（ツールを2回呼び、モデル応答は3回）。
  - 入力トークンは STEP 2 の 715 から、STEP 3 で 2,230、STEP 4 で 11,047 に増えた。サーバーを足すたびにツール一覧が長くなることに加えて、取得したページやドキュメントの本文も入力に入るためと考えられる。
  - aws は質問の内容が AWS に送られ、fetch は README で内部ネットワークにアクセスできるリスクが書かれている。業務で使うなら、提供元と送る内容を確認してから足す必要がある。
  - 疑問：サーバーやツールが増えたとき、モデルが使うツールを正しく選べるか。不要なツール一覧で入力が増えるのを、どう抑えるのがよいか。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎 / 実装 / 発展
- やったこと：
- 結果：
- 気づき・疑問：
