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

- STEP 4 の apply の最後の行：Apply complete! Resources: 36 added, 0 changed, 0 destroyed.（`terraform state list` で 36 個のリソースを確認）
- STEP 4 の `cloudfront_distribution_id`：E27HTZCAV18D0R
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-21T03:44:43 Using model: us.amazon.nova-lite-v1:0
2026-12-21T03:44:44 Bedrock response: {"output": {"message": {"content": [{"text": "LoRA（Low-Rank Adaptation）は、大規模言語モデルの効率的な微調整を可能にする技術です。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 13, "outputTokens": 30, "totalTokens": 43, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-21T03:44:44 REPORT Duration: 2530.64 ms	Billed Duration: 2870 ms	Memory Size: 128 MB	Max Memory Used: 91 MB	Init Duration: 338.79 ms
2026-12-21T03:44:45 Using model: us.amazon.nova-lite-v1:0
2026-12-21T03:44:46 Bedrock response: {"output": {"message": {"content": [{"text": "AWS Lambdaは、AWSが提供するサーバーレスコンピューティングサービスで、コードを実行する際のサーバー管理から解放されます。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 14, "outputTokens": 34, "totalTokens": 48, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-21T03:44:46 REPORT Duration: 564.24 ms	Billed Duration: 565 ms	Memory Size: 128 MB	Max Memory Used: 91 MB
```

- 気づき・疑問：画面からのログインは時間が取れず試せなかった。代わりに `aws lambda invoke` で Lambda に直接 2 問送り、ログを確かめた（ログの RequestId は省いた）。ログインしないで API を呼ぶと 401 で、Lambda まで届かない。1 回目は Init Duration があって 2.5 秒、2 回目は 0.56 秒で、コールドスタートの差が見えた。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：演習の STEP 1〜5 を Codespaces で行った。plan が「36 to add, 0 to change, 0 to destroy」で作成だけなのを確かめてから apply した。動作は Lambda への直接の呼び出しとログ、ログイン前の API（401）で確かめた。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - 動作：2026-12-21 03:44（UTC）に 2 問。モデルは us.amazon.nova-lite-v1:0。トークンは入力 13・出力 30 と、入力 14・出力 34。Lambda の実行時間は 2530 ms（初回、Init 339 ms）と 564 ms。メモリは 128 MB 中 91 MB。
  - 公開範囲：画面の URL（CloudFront）と API の URL は、URL を知っていれば誰でも開ける。ただし API はログインしないと 401 で、質問できない。サインアップは画面にも Cognito にもなく、`allowed_emails` に書いた自分のアドレスだけがログインできる。ログインしないと、画面は開けても質問を送れない。
  - 構成（`terraform state list` より）：画面の配信は `aws_cloudfront_distribution.website` と `aws_s3_bucket.website`（画面ファイルは `aws_s3_object.*`、S3 は `aws_s3_bucket_public_access_block` で非公開、CloudFront だけが `aws_cloudfront_origin_access_control` で読む）。ログインは `aws_cognito_user_pool.chatbot`・`aws_cognito_user_pool_client.chatbot`・`aws_cognito_user.allowed[0]`。API は `aws_api_gateway_rest_api.chatbot` と `aws_api_gateway_authorizer.cognito`（トークンの確認）。回答を作る処理は `aws_lambda_function.chat`、権限は `aws_iam_role.chat_lambda` と `aws_iam_role_policy.chat_lambda_bedrock`（bedrock:InvokeModel など）、ログは `aws_cloudwatch_log_group.chat_lambda`。LLM は Bedrock の Nova Lite（Terraform のリソースではなく、呼び出すだけ）。
  - 月額試算：利用者 100 人 × 1 日 10 回 × 20 日 = 20,000 回と仮定。1 回あたり入力 14・出力 32 トークン（ログの 2 問の平均くらい）。単価は Nova Lite で入力 $0.06・出力 $0.24（100 万トークンあたり）。20,000 ×（14 × 0.06 + 32 × 0.24）/ 1,000,000 ≒ 0.17 ドル／月。会話を続けると前の会話も入力に入るので、10 往復の会話なら入力はその何倍にもなる。それでも数ドル以内だと思う。Lambda・API Gateway・CloudFront・S3・ログの料金はこれと別で、無料枠の条件はまだ確かめていない。
- AI ツールを使った箇所と、自分で確かめた範囲：コマンドの整理に AI を使った。plan の最後の行、apply 後のリソース数、401、ログのトークン数と時間は自分で見て確かめた。単価は 2026-12-21 に調べたが、Bedrock の料金ページで Nova Lite の行を見つけられず、まとめサイトの値（2 つのサイトで同じ値）を使った。
- 気づき・疑問：
  - 質問 1 回の推論代は 0.00001 ドルほどで、思っていたよりずっと安い。費用はモデルより、会話の長さとほかのサービスの料金で決まりそう。
  - 画面の URL は誰でも開けるので、URL を人に教えないことと、ログインで API を守ることの 2 つで守っているのが分かった。
  - 期限が過ぎていたので、基礎のあとすぐに片付けた。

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

- 片付けの状況：済（2026-12-21）
- `terraform destroy` の最後の行：Destroy complete! Resources: 36 destroyed.
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。
- 削除後に CLI で Lambda・CloudFront・S3 の一覧を見て、何も残っていないことを確かめた。
