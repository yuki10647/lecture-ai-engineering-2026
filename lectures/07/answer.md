# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：
```
Plan: 36 to add, 0 to change, 0 to destroy.

Changes to Outputs:
  + api_gateway_url            = (known after apply)
  + aws_account_id             = "<ACCOUNT_ID>"
  + aws_region                 = "us-east-1"
  + chat_api_endpoint          = (known after apply)
  + chat_lambda_function_name  = "simplechat-chat"
  + cloudfront_distribution_id = (known after apply)
  + cloudfront_url             = (known after apply)
  + model_id                   = "us.amazon.nova-lite-v1:0"
  + user_pool_client_id        = (known after apply)
  + user_pool_id               = (known after apply)
  + website_bucket_name        = (known after apply)
```

- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：
```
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

- STEP 4 の apply の最後の行：
```
Apply complete! Resources: 36 added, 0 changed, 0 destroyed.

Outputs: 
...
```

- STEP 4 の `cloudfront_distribution_id`："E3EYISF7HB8J8W"
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401 
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：
```
2026-12-07T05:30:11.942000+00:00 2026/12/07/[$LATEST]fbcdcc2388d94ff0845ca08b0e237f04 Using model: us.amazon.nova-lite-v1:0
2026-12-07T05:30:12.728000+00:00 2026/12/07/[$LATEST]fbcdcc2388d94ff0845ca08b0e237f04 Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！今日はどんなお手伝いが必要でしょうか？質問があれば気軽にどうぞ。😊"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 2, "outputTokens": 23, "totalTokens": 25, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-07T05:30:12.743000+00:00 2026/12/07/[$LATEST]fbcdcc2388d94ff0845ca08b0e237f04 REPORT RequestId: 5beac664-8e5a-4724-ac95-1a4d135452fa    Duration: 2624.44 ms    Billed Duration: 2990 ms        Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 365.48 ms
```

- 気づき・疑問：STEP5手順7は何も入力していないときはLambdaのログは何も表示されなかった。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：基礎の記録
- 基礎の記録：
```
動作
1.時刻：2026-12-07T05:30:11
2.使ったモデル ：us.amazon.nova-lite-v1:0
3.トークン数："inputTokens": 2, "outputTokens": 23, "totalTokens": 25
4.実行時間：Billed Duration: 2990 ms (Duration: 2624.44 ms)

公開範囲
1.画面のURLを使える条件：CloudFrontのURLを知っている
2.APIを使える条件：アプリにログインをし、Cognitoの認証を得ている
3.サインアップをできる条件：allowed_emailsに登録されたアドレス
4.ログインしないとできないこと：チャットの送信・回答取得

構成
1.画面の配信(CloudFront)
例：aws_cloudfront_origin_access_control.website, aws_cloudfront_distribution.website
2.画面ファイルの保存(S3)
例：aws_s3_bucket.website, aws_s3_bucket_cors_configuration.website, aws_s3_object, aws_s3_bucket_policy.website
3.利用者の認証(Cognito)
例：aws_cognito_user_pool.chatbot, aws_cognito_user_pool_client.chatbot, aws_cognito_user
4.APIの入り口(API Gateway)
例：aws_api_gateway_rest_api.chatbot, aws_api_gateway_resource.chat, aws_api_gateway_gateway_response, aws_api_gateway_authorizer.cognitoなど
5.アプリの処理(Lambda)
例：aws_lambda_function.chat, aws_lambda_permission.api_gateway
6.回答の生成(Bedrock)
例：aws_iam_role_policy.chat_lambda_bedrock
7.ログ(CloudWatchLogs)
例：aws_cloudwatch_log_group.chat_lambda

月額試算
質問数：500人×30回×20日＝300,000回
一回当たりの入出力トークン：入力 - 10000 tokens, 出力 - 2000 tokens
Amazon Nova Lite： InputToken/1M=0.03, OutputToken/1M=0.12
計算：300,000 * (10000 * $0.03/Million + 2000 * $0.12/Million) = $90 + $72 = $162
結果：$162/month
```

- AI ツールを使った箇所と、自分で確かめた範囲：公開範囲と構成はAIを用いた。
- 気づき・疑問：コーディングをAIに任せるのが主流になってくるとトークン数がとんでもないことになると感じる。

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
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：バケット simplechat-tfstate-************-us-east-1 を削除しました。
