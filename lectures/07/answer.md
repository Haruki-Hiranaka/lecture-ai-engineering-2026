# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：`Plan: 36 to add, 0 to change, 0 to destroy.`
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

- STEP 4 の apply の最後の行：`Apply complete! Resources: 36 added, 0 changed, 0 destroyed.`
- STEP 4 の `cloudfront_distribution_id`：`EPP45MEKZU9SW`
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：`HTTP/2 401`
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-04T04:11:12 Using model: us.amazon.nova-lite-v1:0
2026-12-04T04:11:13 Bedrock response: {"output": {"message": {"content": [{"text": "Terraformの`plan`コマンドは、インフラストラクチャを変更するための具体的な計画を表示し、どのような変更が行われるかをユーザーに示します。`apply`コマンドは、`plan`で確認した変更を実行し、実際のインフラストラクチャを更新します。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 13, "outputTokens": 69, "totalTokens": 82, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-04T04:11:13 REPORT RequestId: e2a5eeef-c066-4ec3-9300-a77063dc5961	Duration: 3078.34 ms	Billed Duration: 3374 ms	Memory Size: 128 MB	Max Memory Used: 90 MB	Init Duration: 295.07 ms
```

- 気づき・疑問：
  - STEP 1 の `aws bedrock-runtime converse` で回答が返ったので、自分のアカウントの Bedrock がそのまま使えた（ログに `Switching to the shared Bedrock role` の行は出ていない）。
  - plan の `aws_iam_role_policy.chat_lambda_bedrock` で、Lambda に許される操作が `bedrock:InvokeModel`・`bedrock:InvokeModelWithResponseStream`・`sts:AssumeRole`（共有ロール用）だけであることを確かめた。
  - 上のログは、Lambda を `aws lambda invoke` で直接呼んだときのもの。画面（CloudFront の URL）からのログインと質問は、仮パスワードで本人がログインして回答が返ることを確かめた。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎 / 実装 / 発展2（2-1 まで）。発展1 と 発展2 の 2-2 は行っていない
- やったこと：
  - 基礎：演習の STEP 1〜5 を行い、ログ・公開範囲・構成・月額を記録した
  - 実装：`terraform.tfvars` の `model_id` を `us.amazon.nova-micro-v1:0` に変え、plan を読んでから apply し、同じ質問で Nova Lite と比べた。そのあと元に戻した
  - 発展2（2-1）：Lambda を `publish = true` にしてエイリアス `live` 経由の構成にし、Green（Nova Micro）を 10% だけ流して確かめてから全体を切り替え、Terraform で切り戻した。Terraform を通さない切り戻しのずれも確かめた
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - 動作：2026-12-04 04:11 UTC（13:11 JST）に「Terraformのplanとapplyの違いを2文で教えて」を送った。モデルは `us.amazon.nova-lite-v1:0`、トークン数は入力 13・出力 69（合計 82）、`stopReason` は `end_turn`。Lambda の実行時間は 3078 ms（初回のためコールドスタート、`Init Duration` 295 ms）、メモリは 128 MB 中 90 MB を使用
  - 公開範囲：
    - 画面の URL（CloudFront）は、URL を知っていれば誰でも開ける。ただし画面からはサインアップできず（Create Account のタブがない）、ログインできるのは `allowed_emails` に書いた自分のアドレスだけ
    - API（API Gateway の `/chat`）は Cognito の ID トークンがないと 401 になる（ログイン前に `curl` で呼んで `HTTP/2 401` を確認。このとき Lambda は呼ばれず、ログにも出ない）
    - ログインしないと、質問を送ること（Bedrock を呼ぶこと）ができない。画面のファイル（HTML・JS）は見られる
  - 構成（`terraform state list` で確かめた、data を含めて 44 行）：
    - 画面の配信：`aws_s3_bucket.website`（画面のファイルの置き場）、`aws_cloudfront_distribution.website`（公開 URL と HTTPS、キャッシュ）、S3 へのアップロード（`aws_s3_object` の画面ファイル）
    - ログイン：`aws_cognito_user_pool.chatbot`、ユーザープールのクライアント、`aws_cognito_user.allowed[0]`（`allowed_emails` のユーザー）
    - API：`aws_api_gateway_rest_api.chatbot`、`/chat` の POST と OPTIONS（CORS）、Cognito のオーソライザー、`aws_api_gateway_stage.prod`
    - 処理：`aws_lambda_function.chat`、実行ロール `aws_iam_role.chat_lambda` と Bedrock を呼ぶ権限 `aws_iam_role_policy.chat_lambda_bedrock`、API Gateway から呼ぶ許可 `aws_lambda_permission.api_gateway`
    - ログ：`aws_cloudwatch_log_group.chat_lambda`（保持 7 日）
    - LLM：Amazon Bedrock の `us.amazon.nova-lite-v1:0`（Terraform では作らず、Lambda から呼ぶ）
  - 月額試算（推論のみ）：
    - 前提：利用者 100 人 × 1 日 10 回 × 20 日 = 20,000 回／月、1 回あたり入力 13・出力 69 トークン（上のログの `usage`。会話を続けると履歴も入力に入るので、実際はもっと増える）
    - 単価：Nova Lite（us-east-1、オンデマンド）入力 0.06 ドル／100 万トークン、出力 0.24 ドル／100 万トークン（Amazon Bedrock の料金ページ https://aws.amazon.com/bedrock/pricing/ の Amazon Nova の欄。2026-12-04 に開いたところ、表が読み込まれず数字を画面で確かめきれなかったので、公開されている標準の単価で計算した）
    - 計算：20,000 ×（13 × 0.06 + 69 × 0.24）÷ 1,000,000 = 約 0.35 ドル／月
    - 履歴を毎回 1,000 トークン送る使い方なら、入力だけで 20,000 × 1,000 × 0.06 ÷ 1,000,000 = 1.2 ドル増える。Lambda・API Gateway・CloudFront・S3・CloudWatch Logs も利用量で課金されるので、推論より桁が大きくなる可能性がある（無料利用枠は別に確かめる必要がある）
- AI ツールを使った箇所と、自分で確かめた範囲：
  - AI（Claude）に、コマンドの組み立て、`terraform.tfvars` と発展2 の Terraform の変更（problem.md に書かれたコードのとおり）、ログの集計スクリプト、この answer.md の下書きを手伝ってもらった
  - plan の件数と変わるリソース、apply の結果、401 の応答、ログのモデル名・トークン数・実行時間、カナリアの振り分けの回数は、ターミナルの出力で確かめた
- 気づき・疑問：
  - plan を `-out` で保存して apply すると、読んだ計画以外は適用されないので安心できた。毎回「Plan: ○ to add …」の数が予想と合っているかを見る習慣が大事だと感じた
  - 最初の呼び出しは `Init Duration` のぶん遅い（コールドスタート）。2 回目以降の応答時間は 0.4〜0.6 秒ほどだった

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：`terraform.tfvars` の `model_id` を `us.amazon.nova-lite-v1:0` から `us.amazon.nova-micro-v1:0` に変えた。単価がより安いモデルで、短い質問なら回答の質がどれくらい変わるか、料金がどれくらい下がるかを見るため
- plan の差分（最後の行と、変わるリソース）：`Plan: 0 to add, 1 to change, 0 to destroy.`。`aws_lambda_function.chat` が update in-place で、環境変数 `MODEL_ID` が `"us.amazon.nova-lite-v1:0" -> "us.amazon.nova-micro-v1:0"` に変わるだけだった。apply の結果は `Apply complete! Resources: 0 added, 1 changed, 0 destroyed.`
- 変更の前後の結果（同じ質問での違い）：質問は「Terraformのplanとapplyの違いを2文で教えて」
  - 前（Nova Lite）：2 文で答えた。出力 69 トークン、3078 ms（コールドスタート）
  - 後（Nova Micro）：「二つの主要コマンドです。」から始まる 3 文になり、2 文という指示を守らなかった。最後が「インフラストラク」で単語が途切れていた（`stopReason` は `end_turn`）。出力 83 トークン、2727 ms（コールドスタート、`Init Duration` 373 ms）
  - 同じ条件の月額試算では、Nova Micro（入力 0.035 ドル・出力 0.14 ドル／100 万トークン）は約 0.24 ドルで、Nova Lite の約 0.35 ドルより安い。ただし指示に従う力は Lite のほうが良かった
- 戻し方と、戻した結果：`terraform.tfvars` は Git に入っていないので、`model_id` を手で `us.amazon.nova-lite-v1:0` に書き直し、plan（`Plan: 0 to add, 1 to change, 0 to destroy.`、`MODEL_ID` が micro → lite）を読んでから apply した（`Apply complete! Resources: 0 added, 1 changed, 0 destroyed.`）。そのあと `terraform plan` が `No changes.` になることを確かめた

### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：行っていない
- API の仕様（認証・リクエストとレスポンスの形）：
- API キーの渡し方：
- 観測した失敗と、その原因・修正の根拠：
- 動作の結果（Lambda のログなど）：
- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：

### 発展2 の記録

<!-- 発展2 まで進んだら書きます。plan やログは、必要な部分を貼り付けてかまいません（アカウント ID・メールアドレスは伏せます。plan は STEP 3 の手順 5 のコマンドの結果から貼ります）。 -->

- 2-1 判断の基準（Green を出す前に決めたもの）：
  - Green のエラー（ログの `Error` の行）が 0 件
  - コールドスタートを除いた Green の平均の応答時間（`REPORT` の `Duration`）が、Blue の 2 倍を超えない
  - 回答が途中で切れない（`stopReason` が `end_turn`）
  - Green の呼び出しが 3 件未満なら、もう 30 回呼んでから判断する
- 2-1 Green の変更：`model_id` を `us.amazon.nova-micro-v1:0` にした（1 か所だけ）
- 2-1 各段階の plan の最後の行（エイリアス化・カナリア・切り替え・切り戻し）：
  - エイリアス化：`Plan: 3 to add, 3 to change, 2 to destroy.`（`aws_lambda_alias.live` の作成、`aws_api_gateway_integration.chat_post`・`aws_api_gateway_stage.prod`・`aws_lambda_function.chat` の更新、`aws_api_gateway_deployment.chatbot` と `aws_lambda_permission.api_gateway` の置き換え）。適用後の最初のバージョンは `1`
  - カナリア：`Plan: 0 to add, 2 to change, 0 to destroy.`（`aws_lambda_function.chat` の `MODEL_ID` が lite → micro、`aws_lambda_alias.live` に `additional_version_weights` が加わる）。適用後の最新バージョンは `2`
  - 切り替え：`Plan: 0 to add, 1 to change, 0 to destroy.`（`aws_lambda_alias.live` の `function_version` が `"1" -> "2"`、`routing_config` が消える）。`Apply complete! Resources: 0 added, 1 changed, 0 destroyed.`
  - 切り戻し：`Plan: 0 to add, 1 to change, 0 to destroy.`（`function_version` が `"2" -> "1"`）。`Apply complete! Resources: 0 added, 1 changed, 0 destroyed.`
- 2-1 カナリアの結果（バージョンごとの回数、ログで見た違い）：
  - 1 回目の 30 回：バージョン 1 が 28 回、バージョン 2 が 2 回。Green が 3 件未満だったので、基準どおりもう 30 回呼んだ
  - 2 回目の 30 回：バージョン 1 が 27 回、バージョン 2 が 3 回（合計で Green は 5 回）
  - ログ（ログストリーム名の `[1]`・`[2]` で集計）：
    - バージョン 1：`Using model: us.amazon.nova-lite-v1:0`、エラー 0、`stopReason` はすべて `end_turn`、平均出力 62 トークン、コールドスタートを除いた平均 596 ms（55 件）
    - バージョン 2：`Using model: us.amazon.nova-micro-v1:0`、エラー 0、`stopReason` はすべて `end_turn`、平均出力 41 トークン、コールドスタートを除いた平均 402 ms（4 件）
- 2-1 切り替えたか、切り戻したか、その理由：基準をすべて満たした（エラー 0、応答時間は Blue より短い、回答は途中で切れていない）ので、全体を Green（バージョン 2）に切り替えた。切り替えたあと 10 回呼んで、10 回ともバージョン 2 が答えた。そのあと、手順 6 の練習として Terraform でバージョン 1 に切り戻した（実装で見たとおり、Nova Micro は「2 文で」のような指示を守らないことがあり、`Hello` だけの確認では質の差が見えないことにも気づいた）
- 2-1 切り戻しにかかった時間：`stable_version = "1"` に書き換えてから、plan と apply が終わるまで 31 秒（`date +%s` の差で計測）。切り戻したあと 5 回呼んで、5 回ともバージョン 1 が答えた。古いバージョン 1 は消えずに残っているので、作り直さずに戻せた
- 2-1 Terraform を通さずに切り戻したときの plan と、どちらにそろえたか：`aws lambda update-alias --function-name <関数名> --name live --function-version 2` は 2 秒で終わった。そのあとの `terraform plan` には `function_version = "2" -> "1"` と `Plan: 0 to add, 1 to change, 0 to destroy.` が出て、実物とコードがずれていることが分かった。コード（`stable_version = "1"`）を正として、plan を読んでから apply し（`Apply complete! Resources: 0 added, 1 changed, 0 destroyed.`）、そのあと `terraform plan` が `No changes.` になることを確かめた。緊急時の CLI の切り戻しは速いが、そのままにすると次の apply で元に戻ってしまうので、すぐに `terraform.tfvars` を実物に合わせる（または今回のようにコードに合わせて apply し直す）必要があると考えた
- 2-2 使った AI と、指示（貼り付け）：行っていない
- 2-2 ① デプロイの報告と、自分の判断：
- 2-2 ② カナリアの状況の報告と、自分の判断：
- 2-2 ③ 切り替えの報告と、自分の判断：
- 2-2 AI の誤り・ルールに反した動き、自分で行った 2-1 との違い：

## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：済（2026-12-04 に片付けた。発展1 と 2-2 は行わずに終えた）
- `terraform destroy` の最後の行：`Destroy complete! Resources: 37 destroyed.`（発展2 で作ったエイリアスを含む。発展1 の Secrets Manager のシークレットは作っていない）
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：`バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。`
