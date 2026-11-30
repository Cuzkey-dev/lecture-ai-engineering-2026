# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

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

- STEP 4 の apply の最後の行：Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`：EN7C7H78C7ZDC
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/1.1 401 Unauthorized
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-11-30T17:49:52.586000+00:00 2026/11/30/[$LATEST]7738bdd9bc084aafa3515fb2a3bd2f00 Using model: us.amazon.nova-lite-v1:0
2026-11-30T17:49:56.250000+00:00 2026/11/30/[$LATEST]7738bdd9bc084aafa3515fb2a3bd2f00 Bedrock response: {"output": {"message": {"content": [{"text": "日本の首都は東京です。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 14, "outputTokens": 8, "totalTokens": 22, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-11-30T17:49:56.265000+00:00 2026/11/30/[$LATEST]7738bdd9bc084aafa3515fb2a3bd2f00 REPORT RequestId: f09436e9-9e51-4f78-99c0-40abb9962d75	Duration: 5500.42 ms	Billed Duration: 5877 ms	Memory Size: 128 MB	Max Memory Used: 92 MB	Init Duration: 375.83 ms
```

- 気づき・疑問：STEP 1 の Bedrock の確認では `ThrottlingException`（Too many tokens per day）が出た。`--filter-pattern` に `?Switching` を足して見ると、アプリの Lambda も最初の呼び出しで `Switching to the shared Bedrock role` の行を出して共有のロールに切り替わっていた。1 回目の実行時間（約 5.5 秒）には、自分のアカウントで断られてから共有のロールを引き受ける分が含まれていると考えられる。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：演習で作ったアプリ（変更なし）に、同じ会話で2問（「日本の首都はどこですか？一文で答えてください。」→「その都市の人口はおよそ何人ですか？一文で答えてください。」）を送り、Lambda のログ、`curl`、`terraform state list` で動作・公開範囲・構成を確かめた。月額は Bedrock・Lambda・API Gateway の単価を AWS Price List API（`aws pricing get-products`、us-east-1）で調べて積み上げた
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - 動作：2026-11-30T17:49:52Z と 17:52:40Z の2回とも `Using model: us.amazon.nova-lite-v1:0`。1問目は入力 14・出力 8 トークン、Billed Duration 5,877 ms（Init 376 ms を含む初回。自分のアカウントの Bedrock が `ThrottlingException` で、共有のロールへ切り替えた分も入る）。2問目は前の会話も入力に入るので入力 45・出力 15 トークンに増え、Billed Duration 453 ms。メモリは 128 MB 中 92 MB 使用
  - 公開範囲：画面（CloudFront の URL）は誰でも開けるが、使えるのは `allowed_emails` に書いた1アドレスのユーザーだけ。画面に Create Account のタブはなく、サインアップはできない（Cognito のユーザーは Terraform の `aws_cognito_user` で作る）。API はログインせずに呼ぶと `HTTP/1.1 401 Unauthorized` で、API Gateway の Cognito オーソライザーが止めるので Lambda も呼ばれない。ログインしないと質問も回答も得られない。S3 の画面ファイルはパブリックアクセスブロックで直接は読めず、CloudFront（OAC）経由だけで配信される
  - 構成（`terraform state list`）：画面の配信＝`aws_cloudfront_distribution.website`・`aws_cloudfront_origin_access_control.website`／画面ファイルの保存＝`aws_s3_bucket.website` と `aws_s3_object.frontend[...]`・`index_html`・`config_js`（公開設定は `aws_s3_bucket_public_access_block`・`aws_s3_bucket_policy`）／認証＝`aws_cognito_user_pool.chatbot`・`aws_cognito_user_pool_client.chatbot`・`aws_cognito_user.allowed[0]`／API の入口＝`aws_api_gateway_rest_api.chatbot`・`aws_api_gateway_authorizer.cognito`・`aws_api_gateway_method.chat_post`・`aws_api_gateway_stage.prod` ほか／アプリの処理＝`aws_lambda_function.chat`・`aws_lambda_permission.api_gateway`／回答の生成（呼び出す権限）＝`aws_iam_role.chat_lambda`・`aws_iam_role_policy.chat_lambda_bedrock`／ログ＝`aws_cloudwatch_log_group.chat_lambda`。リソースは36個
  - 月額試算（無料利用枠を引く前）：前提は 利用者 100 人 × 1 日 10 回 × 20 日 = 20,000 回／月、1回あたり 2問目の実測（入力 45・出力 15 トークン、Billed Duration 453 ms、128 MB）。単価（us-east-1）は Nova Lite 入力 $0.00006／1K トークン・出力 $0.00024／1K トークン、Lambda $0.0000166667／GB-秒・$0.0000002／リクエスト、API Gateway（REST）$0.0000035／リクエスト
    - 推論：20,000 ×（45 × 0.00006 ＋ 15 × 0.00024）÷ 1,000 ＝ 20,000 × $0.0000063 ＝ **約 $0.13**
    - Lambda：20,000 × 0.125 GB × 0.453 秒 ＝ 1,132.5 GB-秒 → $0.019、リクエスト $0.004
    - API Gateway：20,000 × $0.0000035 ＝ $0.07
    - 合計 約 $0.22／月（CloudFront・S3・CloudWatch Logs は含めていない。どれも転送量・保存量に応じた料金で、この規模では小さい見込み）。会話が長くなると前の会話がすべて入力に入るので、入力トークンは往復の回数に比例して増える。1問目だけの実測（14・8 トークン）で計算すると推論は約 $0.06
- AI ツールを使った箇所と、自分で確かめた範囲：AI エージェント（Claude Code）がコマンドの実行と記録を行った。plan が作成だけであること、Lambda の権限、401 の応答、ログのトークン数と実行時間、単価は、それぞれのコマンドの出力と Price List API の値で確かめた
- 気づき・疑問：この規模だと推論より API Gateway や Lambda の固定的な料金のほうが目立つ。Lambda は初回だけ 5.9 秒かかっており、試算を初回の値で行うと Lambda の料金が約13倍に見積もられるので、ウォームな呼び出しの値を使った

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

- 片付けの状況：済 / 後で行う（予定の時期：　　）
- `terraform destroy` の最後の行：
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
