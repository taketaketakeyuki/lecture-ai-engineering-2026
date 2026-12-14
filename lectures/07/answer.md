# 第7回 解答

## 演習

- STEP 3 の plan の最後の行：Plan: 36 to add, 0 to change, 0 to destroy.
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

```text
  # aws_lambda_function.chat will be created
  + resource "aws_lambda_function" "chat" {
      + architectures                  = (known after apply)
      + arn                            = (known after apply)
      + code_sha256                    = (known after apply)
      + filename                       = "./.build/chat_lambda.zip"
      + function_name                  = "simplechat-chat"
      + handler                        = "index.lambda_handler"
      + id                             = (known after apply)
      + invoke_arn                     = (known after apply)
      + last_modified                  = (known after apply)
      + memory_size                    = 128
      + package_type                   = "Zip"
      + publish                        = false
      + qualified_arn                  = (known after apply)
      + qualified_invoke_arn           = (known after apply)
      + region                         = "us-east-1"
      + reserved_concurrent_executions = -1
      + response_streaming_invoke_arn  = (known after apply)
      + role                           = (known after apply)
      + runtime                        = "python3.14"
      + signing_job_arn                = (known after apply)
      + signing_profile_version_arn    = (known after apply)
      + skip_destroy                   = false
      + source_code_hash               = "97za2F2JQ5p2DkQFhVZZKgsRebHPG5rElraaqnXIPoM="
      + source_code_size               = (known after apply)
      + tags_all                       = {
          + "Environment" = "Dev"
          + "ManagedBy"   = "Terraform"
          + "Project"     = "simplechat"
        }
      + timeout                        = 30
      + version                        = (known after apply)

      + environment {
          + variables = {
              + "MODEL_ID"                = "us.amazon.nova-lite-v1:0"
              + "SHARED_BEDROCK_ROLE_ARN" = "arn:aws:iam::<ACCOUNT_ID>:role/simplechat-shared-bedrock"
            }
        }

      + ephemeral_storage (known after apply)

      + logging_config (known after apply)

      + tracing_config (known after apply)
    }
```

- STEP 4 の apply の最後の行：Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`：E15WPFL7JXTU68
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-14T02:57:52.277000+00:00 2026/12/14/[$LATEST]7a645241da27494b88c7b0630b14064e Using model: us.amazon.nova-lite-v1:0
2026-12-14T02:57:53.741000+00:00 2026/12/14/[$LATEST]7a645241da27494b88c7b0630b14064e Bedrock response: {"output": {"message": {"content": [{"text": "RAG（Retrieval-Augmented Generation）は、生成モデルが外部の知識源から情報を検索し、それを使ってより正確で情報に基づいた応答を生成する技術です。これにより、生成モデルは単なる確率的な文脈生成ではなく、具体的な事実や知識を組み合わせて、より信頼性の高い回答を提供することができます。RAGは、チャットボットやコンテンツ生成ツールなどの応用で、情報の正確性と関連性を向上させるために使用されます。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 12, "outputTokens": 119, "totalTokens": 131, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-14T02:57:53.757000+00:00 2026/12/14/[$LATEST]7a645241da27494b88c7b0630b14064e REPORT RequestId: e76a3d96-121d-478a-b14e-8869925f2229    Duration: 3298.76 ms    Billed Duration: 3631 ms       Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 332.11 ms
```

- 気づき・疑問：
  - plan を保存してから apply したので、読んだ内容（作成 36 件のみ、削除・置き換えなし）だけが適用された。


## 宿題

- どこまで進んだか：実装
- やったこと：演習でデプロイしたアプリで基礎の 4 つを記録した。実装として terraform.tfvars の model_id を Nova Lite から Nova Micro に変え、plan で差分を読んでから再デプロイし、同じ質問で前後を比べてから元に戻した。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - 動作：2026-12-14 02:57（UTC）のログで、モデルが us.amazon.nova-lite-v1:0、質問「RAGとは何ですか？3行で説明してください。」の入力 12 トークン・出力 119 トークン（stopReason は end_turn）、Lambda の実行時間 3,298.76 ms（初回の起動 Init Duration 332.11 ms、メモリ 128 MB 中 90 MB 使用）を確かめた。共有の Bedrock への切り替えの行はなく、自分のアカウントの Bedrock で動いた。
  - 公開範囲：画面の URL は誰でも開けるが、ログインしないと質問できない。ログインせずに API を呼ぶと HTTP 401 が返り、API Gateway が Cognito のトークンを確かめて止めるので Lambda は呼ばれない。画面に Create Account はなく、allowed_emails に書いた 1 つのアドレスだけがログインできる。
  - 構成（terraform state list より）：画面の配信＝aws_cloudfront_distribution.website（と aws_cloudfront_origin_access_control）、画面ファイルの保存＝aws_s3_bucket.website と aws_s3_object（index_html・config_js・frontend 2 件）、利用者の認証＝aws_cognito_user_pool・aws_cognito_user_pool_client・aws_cognito_user、API の入口＝aws_api_gateway_rest_api.chatbot と authorizer（cognito）・method・integration・stage（prod）など、アプリの処理＝aws_lambda_function.chat と aws_lambda_permission.api_gateway、回答の生成＝aws_iam_role_policy.chat_lambda_bedrock（Bedrock を呼ぶ権限）、ログ＝aws_cloudwatch_log_group.chat_lambda。リソースは 36 件。
  - 月額試算：利用者 100 人 × 1 日 10 回 × 20 日 ＝ 20,000 回。1 回あたり入力 12・出力 119 トークン、Nova Lite の単価（Amazon Bedrock の料金ページ、地理的クロスリージョン推論・米国東部（バージニア北部）・Standard Tier、2026-12-14 確認）は 100 万トークンあたり入力 USD 0.06・出力 USD 0.24。1 回あたり約 USD 0.000029、推論の月額は約 USD 0.59。会話を続けると履歴も入力に入るので、実際はこれより増える。ほかに Lambda・API Gateway・CloudFront・S3・CloudWatch Logs の利用料もかかる（無料利用枠を引く前の金額で考える）。
- AI ツールを使った箇所と、自分で確かめた範囲：手順書と、ログの集計・月額の計算スクリプトを Claude に作らせた。コマンドは自分で実行し、plan の差分（削除や置き換えがないこと）、apply の結果、画面での回答、ログのモデル名とトークン数、料金ページの単価は自分で確かめた。
- 気づき・疑問：
  - plan を保存してから apply するので、読んだ内容だけが適用される。モデルの変更も戻しも、Lambda の環境変数 1 つの update in-place で済み、削除や置き換えが起きないことを plan で事前に確かめられた。
  - 安いモデルに替えると、費用は月 USD 0.59 から 0.25 と半分以下になったが、回答が誤りになった（下の実装の記録）。費用の数字だけでモデルを選ぶと、品質の低下に気づけない。第8回の品質ゲートのように、モデルを変えるときは同じ評価で測ってから切り替える必要があると感じた。
  - 疑問：本番でモデルを替えるときは、全員を一度に切り替えるのではなく、一部の利用者だけで試してから広げる方法（発展2 のカナリア）が必要になるのではないか。

### 実装 の記録

- 変更したところと理由：terraform.tfvars の model_id を us.amazon.nova-lite-v1:0 から us.amazon.nova-micro-v1:0 に変えた。より小さく単価の安いモデルで、回答の質・速さ・費用がどう変わるかを確かめるため。
- plan の差分（最後の行と、変わるリソース）：

```text
  # aws_lambda_function.chat will be updated in-place
              ~ "MODEL_ID"                = "us.amazon.nova-lite-v1:0" -> "us.amazon.nova-micro-v1:0"
Plan: 0 to add, 1 to change, 0 to destroy.
  ~ model_id                   = "us.amazon.nova-lite-v1:0" -> "us.amazon.nova-micro-v1:0"
```

  apply は Apply complete! Resources: 0 added, 1 changed, 0 destroyed. だった。

- 変更の前後の結果（同じ質問での違い）：質問「RAGとは何ですか？3行で説明してください。」

| 項目 | Nova Lite（変更前） | Nova Micro（変更後） |
|---|---|---|
| 入力／出力トークン | 12／119 | 12／87 |
| Lambda の実行時間 | 3,298.76 ms（初回の起動を含まない。別に Init 332 ms） | 2,855.83 ms |
| 推論の月額試算（20,000 回） | USD 0.59 | USD 0.25 |
| 回答 | 「Retrieval-Augmented Generation」と正しく説明（外部の知識源を検索し、その情報で回答を生成する） | 「Runway AGI の略で、特定の企業が開発中の AI プロジェクト」と誤った説明 |

  費用は半分以下になったが、Nova Micro は RAG を別の言葉と取り違え、もっともらしい誤りを答えた。出力も短くなった。実行時間は Nova Micro のほうが約 0.4 秒短かったが、出力が短いことも影響しており、1 回の測定なので速さの差は参考程度とした。このアプリの用途では、Nova Micro への切り替えは採用しない。

- 戻し方と、戻した結果：terraform.tfvars の model_id を sed で us.amazon.nova-lite-v1:0 に書き戻した（terraform.tfvars は Git に入っていないので、git restore では戻らない）。plan の差分は "MODEL_ID" = "us.amazon.nova-micro-v1:0" -> "us.amazon.nova-lite-v1:0"、Plan: 0 to add, 1 to change, 0 to destroy. で、apply は Apply complete! Resources: 0 added, 1 changed, 0 destroyed. だった。戻した後に同じ質問を送ると、ログは Using model: us.amazon.nova-lite-v1:0（03:06 UTC）になり、terraform plan は No changes. だった。

## 片付け

- 片付けの状況：済
- `terraform destroy` の最後の行：Destroy complete! Resources: 36 destroyed.
- state バケット削除の最後の行：バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。
