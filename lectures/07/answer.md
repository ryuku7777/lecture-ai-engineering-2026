# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：Plan: `"Plan: 36 to add, 0 to change, 0 to destroy."`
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

- STEP 4 の apply の最後の行：website_bucket_name = `"simplechat-web-6015ac408c54a4f92f381ce3e1"`
- STEP 4 の `cloudfront_distribution_id`：`cloudfront_distribution_id = "EF25P4QPZ7VG8"`
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：`HTTP/2 401`
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-12T10:09:22.479000+00:00 2026/12/12/[$LATEST]9b88d72a119b45719a5f450fe7bb6f05 Using model: us.amazon.nova-lite-v1:0
2026-12-12T10:09:23.303000+00:00 2026/12/12/[$LATEST]9b88d72a119b45719a5f450fe7bb6f05 Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！今日はどんなことをお手伝いできるでしょうか？質問があれば、いつでもどうぞ！"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 3, "outputTokens": 23, "totalTokens": 26, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-12T10:09:23.320000+00:00 2026/12/12/[$LATEST]9b88d72a119b45719a5f450fe7bb6f05 REPORT RequestId: 4e33c78d-2efb-48f3-82d9-8a3efa67d004    Duration: 2700.31 ms    Billed Duration: 3064 ms        Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 363.65 ms
```

- 気づき・疑問：細かい部分の知識は全然ないが、この簡単な手順でしっかりとデプロイすることができてとても便利だと感じた。また、ログインを自分だけに制限したりはしたが、もっとセキュリティ的に強くするにはどうすればいいのか少々気になってきた。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：初回デプロイしたアプリの動作ログ・公開範囲・AWS構成・月額推論コストを確認し、以下に記録した。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：

| 記録すること | 書く内容 |
|---|---|
| 動作 | ・時刻：`2026-12-12T10:09:22.479Z` 〜 `10:09:23.320Z`（UTC）<br>・使ったモデル：`us.amazon.nova-lite-v1:0`（Amazon Nova Lite）<br>・トークン数：入力 3 tokens / 出力 23 tokens / 合計 26 tokens<br>・実行時間：`Duration: 2700.31 ms`（初回起動のため `Init Duration: 363.65 ms` を含み、課金時間 `Billed Duration` は `3064 ms`） |
| 公開範囲 | ・画面の URL：CloudFront 経由でインターネット公開されており、URL を知っていればブラウザでログイン画面自体は表示できる。<br>・サインアップ：自己サインアップは無効化されており、事前に Cognito へ登録されたユーザーのみ利用可能。<br>・API と未ログイン時：未ログイン状態で API を叩くと `HTTP/2 401` が返って拒否され、チャット機能（Lambda / Bedrock の呼び出し）はログイン済みユーザーしか利用できない。 |
| 構成 | ・画面配信（CDN）：Amazon CloudFront（`aws_cloudfront_distribution`）<br>・画面ファイル保存：Amazon S3（`aws_s3_bucket`）<br>・利用者認証：Amazon Cognito（`aws_cognito_user_pool` / `aws_cognito_user_pool_client`）<br>・API の入口・トークン検証：Amazon API Gateway（`aws_apigatewayv2_api` / `aws_apigatewayv2_authorizer`）<br>・アプリの処理：AWS Lambda（`aws_lambda_function.chat`）<br>・推論・回答生成：Amazon Bedrock（モデル `us.amazon.nova-lite-v1:0`、IAM ロール経由で呼び出し）<br>・ログ記録：Amazon CloudWatch Logs（`aws_cloudwatch_log_group`） |
| 月額試算 | ・前提条件：利用者 100人 × 1日 10回 × 20日 = **月 20,000回** の質問を仮定。Amazon Nova Lite（米国リージョン・Standard）の単価は **入力 $0.06 / 100万トークン、出力 $0.24 / 100万トークン**。<br>・① STEP 5 の実測トークン数（入力 3 / 出力 23 tokens）のまま計算した場合：$20,000 \times (3 \times 0.06 + 23 \times 0.24) \div 1,000,000 = \mathbf{\$0.114\text{ / 月}}$（約 $0.11）。<br>・② 会話履歴を含め 1回あたり入力 2,000 / 出力 500 tokens と仮定した場合：$20,000 \times (2,000 \times 0.06 + 500 \times 0.24) \div 1,000,000 = \mathbf{\$4.80\text{ / 月}}$。<br>※上記は無料利用枠適用前の推論のみの試算であり、別途 Lambda・API Gateway・CloudFront・S3・CloudWatch Logs の利用料がかかる。 |

- AI ツールを使った箇所と、自分で確かめた範囲：
  - AI ツールを使った箇所：月額試算の計算式の整理や、構成要素と AWS サービスの対応関係の言語化に AI を活用した。
  - 自分で確かめた範囲：Codespaces 上での `terraform plan` / `apply` の実行、ブラウザでのログインおよびチャット応答の動作確認、未ログイン状態での `curl` による `401` 応答の確認、CloudWatch Logs からの実行時刻・トークン数・実行時間の取得はすべて自分の手で実行して確認した。
- 気づき・疑問：認証（Cognito）と API Gateway の組み合わせにより、画面自体は公開しつつバックエンドの推論 API は未ログインユーザーを `401` で確実に遮断できる仕組みが Terraform でコード化されている点が分かりやすかった。また、月額試算をしてみると、短いやり取りだけなら月2万回でも $0.11 程度と非常に安価だが、会話履歴が増えて入力トークンが膨らむとコストが数十倍に跳ね上がるため、履歴の圧縮（コンパクション）やトークン上限の設計が運用コストに直結することを実感した。


## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：済
- `terraform destroy` の最後の行：`Releasing state lock. This may take a few moments...`
`Destroy complete! Resources: 36 destroyed.`
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
`Versions: 9 件を削除しました。`
`DeleteMarkers: 4 件を削除しました。`
`バケット simplechat-tfstate-950049560194-us-east-1 を削除しました。`
