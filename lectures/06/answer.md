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
## 宿題

- 取り組んだレベル：実装
- やったこと：
  - 第3回で作った make_quiz をもとに、app/mcp_server.py に `@server.tool()` 付きの make_quiz(lecture: int) を追加し、用語集サーバーのツールとして公開した。第5回で講座の更新を取り込んだ際に app/tools.py から外れていたため、サーバー側に書き直した。エージェント側（mcp_agent.py・mcp_servers.json）は変えていない。
  - 範囲外を2種類に分け、どちらも「クイズを作れる回」を添えて返すようにした。（1）存在しない回（第1〜13回の外。例：第99回）、（2）回はあるが用語集に用語がない回（第5回）。docstring には「1〜13の整数」と範囲を書いた。
  - 範囲外の伝え方を QUIZ_ERROR_STYLE で切り替えられるようにし、return で返す／ToolError を raise／ValueError を raise の3通りを、同じ質問で比べた。提出版は return。
- 結果：
  - 一覧：エージェント側を変えずに `glossary_make_quiz` が増えた。uv run pytest -q は 21 passed。

| 質問 | 伝え方 | [tool call] | モデルに届いた内容 | 回答 | 応答回数 | 入力／出力tokens |
|---|---|---|---|---|---|---|
| 第2回の確認問題 | ― | glossary_make_quiz({'lecture': 2}) | [tool return] QLoRA の問題と答えのJSON | 答えを伏せて問題だけ出し、「答えを知りたいときは教えて」と添えた | 2 | 5,621／81 |
| 第99回 | return | なし | ― | ツールを呼ばず「第1回から第13回までの構成。いずれかを指定して」と回答 | 1 | 2,738／70 |
| 第99回 | ToolError | なし | ― | 同上 | 1 | 2,738／73 |
| 第99回 | ValueError | なし | ― | 同上 | 1 | 2,738／67 |
| 第5回 | return | glossary_make_quiz({'lecture': 5}) | [tool return] 第5回の用語は、まだ用語集にありません。クイズを作れる回: 第1回、第2回、第3回、第4回、第6回 | 作れる回を示し「どの回で作りましょうか」と提案 | 2 | 5,546／92 |
| 第5回 | ToolError | glossary_make_quiz({'lecture': 5}) | [tool error] Error executing tool make_quiz: 第5回の用語は、まだ用語集にありません。クイズを作れる回: … | return と同じく作れる回を示して案内（呼び直しなし） | 2 | 5,559／81 |
| 第5回 | ValueError | glossary_make_quiz({'lecture': 5})（2回） | Error executing tool make_quiz のみ（理由は届かない） | 回答なし。モデルが同じ呼び出しを繰り返し、`exceeded max retries count of 1`（UnexpectedModelBehavior）で停止 | ― | ― |

- 気づき・疑問：
  - 第99回は、伝え方に関係なくツールが呼ばれなかった。docstring に「1〜13の整数」と書いたため、モデルが呼ぶ前に範囲外と判断した。範囲外の多くは説明文で防げるが、範囲内でもデータがない場合（第5回）は、サーバーが伝えるしかない。
  - MCP の Python SDK は、ToolError 以外の例外を「想定外」として中身を隠す。ValueError で丁寧に書いたメッセージは、サーバーのログにしか残らず、モデルには「失敗した」ことしか届かなかった。理由が分からないモデルは同じ呼び出しを繰り返し、リトライ上限で処理が止まった。想定できる失敗は return か ToolError で、理由と次の選択肢を添えて返すべきだと分かった。
  - return と ToolError は、今回はどちらも同じ回答になった。違いは「成功」と「エラー」のどちらとして届くかで、ToolError の場合はモデルが呼び直す前提で扱われる。呼び直しても結果が変わらない今回のような失敗は、return で案内まで返すほうが素直だと感じた。
  - ツールの返り値も、モデルへの入力の一部である。第5回の「入力の性質が出力の性質になる」のとおり、返すメッセージに作れる回を添えると、利用者への案内までつながった。
  - 疑問：第3回の宿題で試した「保存前の承認」を MCP のツールでやる場合、承認が必要かどうかをサーバー側とクライアント側のどちらで決めるのがよいか。
