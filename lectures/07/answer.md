# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：    terraform apply "day7.tfplan"
(参考：Plan: 36 to add, 0 to change, 0 to destroy.)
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
      + source_code_hash               = "wLaoooYIl62rRhr3LpcUN2ME5TSAPDCbkJJ6kz9TmP8="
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

- STEP 4 の apply の最後の行：website_bucket_name = "simplechat-web-8334cdbc1b9d159bdfca1f588b"
（参考：Apply complete! Resources: 36 added, 0 changed, 0 destroyed.）
- STEP 4 の `cloudfront_distribution_id`： "E22KXC0MET10WF"
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/1.1 401 Unauthorized
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-06T07:31:48.251000+00:00 2026/12/06/[$LATEST]6e6ee2c0bf4c47cf96455083c7924684 Using model: us.amazon.nova-lite-v1:0
2026-12-06T07:31:49.121000+00:00 2026/12/06/[$LATEST]6e6ee2c0bf4c47cf96455083c7924684 Bedrock response: {"output": {"message": {"content": [{"text": "そうですね、素晴らしい天気ですね！こんな晴れた日は、外に出かけて自然を満喫したり、スポーツをしたりするのに最適な日です。何か特別な計画はありますか？それともただ天気を楽しみたいだけですか？"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 8, "outputTokens": 54, "totalTokens": 62, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T07:31:49.123000+00:00 2026/12/06/[$LATEST]6e6ee2c0bf4c47cf96455083c7924684 REPORT RequestId: 5cbe84eb-8bfb-4ac7-986e-61433b2e6256    Duration: 2626.95 ms    Billed Duration: 2969 ms        Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 341.79 ms
```

- 気づき・疑問：
  - Terraform の plan では 36 件の追加が予定され、apply でも 36 件が作成された。Lambda の ARN など、作成後に確定する値は plan で `(known after apply)` と表示されることが分かった。
  - ログイン前に API を呼ぶと `401 Unauthorized` が返り、ログイン後の質問では Lambda のログに Amazon Nova Lite の応答が記録された。認証に失敗したリクエストは API Gateway の段階で止まり、Lambda の実行まで進まないことが分かった。
  - 今回の質問では入力 8 トークン、出力 54 トークンで、Lambda の実行時間は約 2.63 秒、初期化時間は約 0.34 秒だった。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：Terraformを用いてAWS上にチャットアプリを構築し、認証、LLMの応答、CloudWatch Logsを確認した。月額試算を行った。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - 動作
    - 2026年12月6日 16:31:49.121（日本時間）に、ログイン後に送った質問への日本語の回答が Lambda の `Bedrock response` ログに記録された。使用モデルは Amazon Nova Lite（`us.amazon.nova-lite-v1:0`）で、入力 8 トークン、出力 54 トークン、合計 62 トークンだった。Lambda の `REPORT` では、実行時間が 2,626.95 ms、初期化時間が 341.79 ms だった。
  - 公開範囲
    - CloudFront の画面はインターネットに公開されており、URL を知っていれば誰でもログイン画面を開ける。画面ファイルを置く S3 バケットは非公開で、CloudFront を経由して配信する。
    - 利用者の自己登録は無効で、`allowed_emails` に登録されて招待された利用者だけがログインできる。チャット API（`POST /chat`）で質問を送り回答を受け取るには、ログイン時に発行される有効な Cognito ID トークンが必要になる。ログインせずに呼び出したときは `401 Unauthorized` が返った。
  - 構成

    | 役割 | 対応する Terraform リソース・設定 |
    | --- | --- |
    | 画面の配信 | Amazon CloudFront の `aws_cloudfront_distribution.website`。オリジンアクセス制御は `aws_cloudfront_origin_access_control.website`。 |
    | 画面ファイルの保存 | Amazon S3 の `aws_s3_bucket.website`。HTML、設定ファイル、JS・CSS を `aws_s3_object.index_html`、`aws_s3_object.config_js`、`aws_s3_object.frontend` に配置する。 |
    | 利用者の認証 | Amazon Cognito の `aws_cognito_user_pool.chatbot` と `aws_cognito_user_pool_client.chatbot`。招待する利用者は `aws_cognito_user.allowed` で作成する。 |
    | API の入口 | Amazon API Gateway の `aws_api_gateway_rest_api.chatbot` と `aws_api_gateway_stage.prod`。`aws_api_gateway_authorizer.cognito` がトークンを検証し、`POST /chat` を Lambda に渡す。 |
    | アプリの処理 | AWS Lambda の `aws_lambda_function.chat`。Python で質問を受け取り、Bedrock を呼び出して回答を返す。 |
    | 回答の生成 | Amazon Bedrock の Amazon Nova Lite。`aws_lambda_function.chat` の環境変数 `MODEL_ID` で指定し、`aws_iam_role_policy.chat_lambda_bedrock` で呼び出し権限を設定する。 |
    | ログ | Amazon CloudWatch Logs の `aws_cloudwatch_log_group.chat_lambda` にモデル、応答、実行時間を記録する。 |
    | Terraform state の保存 | 画面配信用とは別の S3 バケットをセットアップ用スクリプトで作り、Terraform の S3 バックエンドに指定する。 |

  - 月額試算
    - 課題文の例に沿って、利用者 100 人 × 1 日 10 回 × 月 20 日で、月 20,000 回の質問を仮定した。1 回あたりの入力を 8 トークン、出力を 54 トークンとすると、月の合計は入力 160,000 トークン、出力 1,080,000 トークンになる。会話を続けると、履歴が入力に含まれるため入力トークン数が増える。
    - 米国東部（バージニア北部、`us-east-1`）から呼び出す Amazon Nova Lite のオンデマンド標準料金として、100 万トークンあたり入力 0.06 USD、出力 0.24 USD を使った。[Amazon Bedrock の料金](https://aws.amazon.com/bedrock/pricing/)・[AWS の Nova Lite 単価資料](https://aws.amazon.com/blogs/machine-learning/prompting-for-the-best-price-performance/)
    - 計算式は `20,000 × (8 × 0.06 + 54 × 0.24) ÷ 1,000,000 = 0.2688 USD`。Bedrock の推論費用は **月約 0.27 USD**（無料利用枠・クレジット適用前）となる。Lambda、API Gateway、CloudFront、S3、CloudWatch Logs などの利用料金は別途かかる。
    - AWS Free Tier の対象やクレジットの残高・有効期限は、アカウントの契約プランや作成時期によって異なる。[AWS Free Tier FAQ](https://aws.amazon.com/free/free-tier-faqs/)
- AI ツールを使った箇所と、自分で確かめた範囲：
  - AI ツールを使った箇所：月額試算
  - 自分で確かめた範囲：Terraformの実行、アプリの動作確認、CloudWatch Logsの確認
- 気づき・疑問：Terraformを利用することで、複数のAWSサービスをまとめて構築できることが分かった。また、認証、アプリケーション処理、LLM推論が独立したサービスとして構成されていることを理解した。実際の運用では、会話履歴の増加によるトークン数や費用の増加も考慮する必要がある。


### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：
- plan の差分（最後の行と、変わるリソース）：
- 変更の前後の結果（同じ質問での違い）：
- 戻し方と、戻した結果：

### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：
- API の仕様（認証・リクエストとレスポンスの形）：
- API キーの渡し方：
- 観測した失敗と、その原因・修正の根拠：
- 動作の結果（Lambda のログなど）：
- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：

### 発展2 の記録

<!-- 発展2 まで進んだら書きます。plan やログは、必要な部分を貼り付けてかまいません（アカウント ID・メールアドレスは伏せます。plan は STEP 3 の手順 5 のコマンドの結果から貼ります）。 -->

- 2-1 判断の基準（Green を出す前に決めたもの）：
- 2-1 Green の変更：
- 2-1 各段階の plan の最後の行（エイリアス化・カナリア・切り替え・切り戻し）：
- 2-1 カナリアの結果（バージョンごとの回数、ログで見た違い）：
- 2-1 切り替えたか、切り戻したか、その理由：
- 2-1 切り戻しにかかった時間：
- 2-1 Terraform を通さずに切り戻したときの plan と、どちらにそろえたか：
- 2-2 使った AI と、指示（貼り付け）：
- 2-2 ① デプロイの報告と、自分の判断：
- 2-2 ② カナリアの状況の報告と、自分の判断：
- 2-2 ③ 切り替えの報告と、自分の判断：
- 2-2 AI の誤り・ルールに反した動き、自分で行った 2-1 との違い：

## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：済
- `terraform destroy` の最後の行：Destroy complete! Resources: 36 destroyed.
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。
