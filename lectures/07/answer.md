# 第7回 解答

## 演習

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
      + source_code_hash               = "yr8KS91rKOG5qhpSU52R/WVXcLel5qjRTdAml51NOro="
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
- STEP 4 の `cloudfront_distribution_id`：`ERANECR2TYZOU`
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：`HTTP/2 401`
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-03T02:51:50.444000+00:00 2026/12/03/[$LATEST]c7c93b5e96cb4271a2c8f085f99a4cfe Using model: us.amazon.nova-lite-v1:0
2026-12-03T02:51:52.688000+00:00 2026/12/03/[$LATEST]c7c93b5e96cb4271a2c8f085f99a4cfe Bedrock response: {"output": {"message": {"content": [{"text": "Amazon Bedrock は、Amazon Web Services (AWS) が提供する新しい人工知能（AI）および機械学習（ML）サービスです。以下に簡単に説明します：\n\n1. **AI/MLの基盤サービス**: Amazon Bedrockは、企業や開発者が人工知能モデルを開発、訓練、デプロイするための基盤を提供します。\n\n2. **幅広いモデルサポート**: 様々なAIモデルとツールをサポートしており、大規模言語モデル（LLM）からカスタムモデルまで多岐にわたります。\n\n3. **柔軟性とカスタマイズ性**: 開発者は、AWSのインフラストラクチャとツールを使用して、独自のAIモデルを構築し、カスタマイズすることができます。\n\n4. **簡単な統合**: 他のAWSサービスとシームレスに統合できるため、データ処理、分析、アプリケーション開発が容易になります。\n\n5. **セキュリティとコンプライアンス**: 企業のデータセキュリティとコンプライアンス要件に対応した機能を提供します。\n\nこのサービスは、開発者がより効率的にAI技術を活用し、革新的なアプリケーションやサービスを構築することを支援することを目的としています。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 11, "outputTokens": 260, "totalTokens": 271, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-03T02:51:52.704000+00:00 2026/12/03/[$LATEST]c7c93b5e96cb4271a2c8f085f99a4cfe REPORT RequestId: 221dbf2d-0859-4da3-80f8-1d6a22543f12	Duration: 4012.42 ms	Billed Duration: 4370 ms	Memory Size: 128 MB	Max Memory Used: 90 MB	Init Duration: 356.59 ms
```

- 気づき・疑問
  - ログに質問の内容が残っているため、個人情報を誤って書き込んだとき明らかに情報が漏洩することになる

## 宿題

- どこまで進んだか：実装

### 基礎の記録
- 2026-12-03 02:51 UTC に「Amazon Bedrock とは何ですか？簡単に教えて」を送った
- モデル： `us.amazon.nova-lite-v1:0` 
- 入力 11 ・出力 260 トークン、`Duration` 4012 ms（`Init Duration` 357 ms を含む）
- 公開範囲
  | 対象 | 誰が使えるか | 確かめたこと |
  |---|---|---|
  | 画面（CloudFront） | URL を知る人なら誰でも開ける | ログインなしで `index.html` が 200 。S3 を直接開くと 403 |
  | API（`POST /chat`） | ログインした人だけ | ログインなしでは 401 |
  | サインアップ | 誰もできない | `aws cognito-idp sign-up` が `SignUp is not permitted for this user pool` |
  ログインしないと、質問を送れない（Bedrock を呼べない）
- 構成（`terraform state list` の主なもの）
  | 役割 | リソース |
  |---|---|
  | 画面の配信 | `aws_cloudfront_distribution.website` |
  | 画面ファイルの保存 | `aws_s3_bucket.website` 、`aws_s3_object.*`（4 個） |
  | 利用者の認証 | `aws_cognito_user_pool.chatbot` 、`aws_cognito_user.allowed[0]` |
  | API の入口 | `aws_api_gateway_rest_api.chatbot` 、`aws_api_gateway_authorizer.cognito` 、`aws_api_gateway_stage.prod` |
  | アプリの処理 | `aws_lambda_function.chat` |
  | 回答の生成 | 専用のリソースはない。`aws_iam_role_policy.chat_lambda_bedrock`（権限）と環境変数 `MODEL_ID` |
  | ログ | `aws_cloudwatch_log_group.chat_lambda`（保持 7 日） |
- 月額試算
  - 前提
    - 100 人 × 1 日 10 回 × 20 日 = 月 20,000 回
    - 1 回あたり入力 11 ・出力 260 トークン（実測から）
  - 単価：入力 $0.06 ・出力 $0.24 / 1m tok（Nova-lite、us-east-1）
  - 推論の月額：20,000 ×（11 × $0.06 ＋ 260 × $0.24）/ 1m ≒ **$1.26**
- AI ツールを使った箇所と、自分で確かめた範囲
  - Claude Code が質問の提案と料金の調査（公式の料金ページと価格表）を行った
- 気づき・疑問
  - 入出力の文字数の兼ね合いもあり、推論の料金はほぼ出力の文字数で決まりそう

### 実装 の記録

- 変更したところと理由
  - モデルによる推論の料金の変化を確かめるため、モデルを Nova-micro に変更した
- plan の差分
  - `Plan: 0 to add, 1 to change, 0 to destroy.`
  - 環境変数 `"MODEL_ID" = "us.amazon.nova-lite-v1:0" -> "us.amazon.nova-micro-v1:0"` のみ
- 変更の前後の結果（同じ質問）
  | | 変更前（Nova Lite） | 変更後（Nova Micro） |
  |---|---|---|
  | 回答 | 5 項目の箇条書き＋まとめ | 3 段落の文章 |
  | トークン（入力 / 出力） | 11 / 260 | 11 / 178 |
  | Bedrock の応答時間 | 2.24 秒 | 1.46 秒 |
  | `Duration` | 4012 ms | 3287 ms |
  | 1 回の推論の料金 | $0.000063 | $0.000025 |
  | 月額（20,000 回） | $1.26 | $0.51 |
  - どちらも同様に「外部のモデルを API で使える」という要点を外している
  - Micro は所要時間が短く料金が安いが、内容の正しさは同じ程度だった
- 戻し方と、戻した結果
  - `terraform.tfvars` の `model_id` を `us.amazon.nova-lite-v1:0` に戻した
  - plan は `Plan: 0 to add, 1 to change, 0 to destroy.`（`MODEL_ID` が Micro → Lite のみ）
  - apply 後の `terraform plan` は `No changes.`
  - 同じ Nova Lite でも出力が 260 と 300 で違った

### 発展1 の記録

- 接続先と、使ったモデル
  - Gemini API（`generativelanguage.googleapis.com/v1beta`）の `gemini-3.5-flash-lite`
- API の仕様
  - 認証：ヘッダー `x-goog-api-key`
  - リクエスト
    - `POST .../models/<モデル>:generateContent`
    - 本文：`contents`（役割：`user`・`model`／本文：`parts`）と `generationConfig`（`maxOutputTokens`・`temperature`・`topP`）
  - レスポンス
    - 回答：`candidates[0].content.parts[0].text`
    - トークン数：`usageMetadata`
  - 画面とやりとりする会話の履歴は `assistant` のままにし、Gemini に送るときに `model` に差し替えた
- API キーの渡し方
  - AWS CLI で Secrets Manager に `simplechat/gemini-api-key` として保存し、Terraform は `data "aws_secretsmanager_secret"` で ARN だけを読む
  - Lambda の実行ロールに、このシークレットだけを対象にした `secretsmanager:GetSecretValue` を別のポリシーで付け、環境変数で ARN を渡す
  - Lambda は初回に `get_secret_value` で読み、グローバル変数に入れて使い回す
  - plan は `Plan: 1 to add, 1 to change, 0 to destroy.`（ポリシーの追加と、`aws_lambda_function.chat` の `source_code_hash`・環境変数の更新）
- 観測した失敗と、その原因・修正の根拠
  - なし
- 動作の結果
  - 2026-12-05 05:21 UTC に「Amazon Bedrock とは何ですか？簡単に教えて」を送った
  - モデルは `gemini-3.5-flash-lite`
  - 入力 10 ・出力 255 トークン、`finishReason` は `STOP`
  - `Duration` 9117 ms（初回のため `Init Duration` 380 ms を含む）。うち Gemini の応答待ちが 6.86 秒、キーの読み出しが 2.26 秒
  - Nova Lite と違い、他社のモデルを選んで使えることや、入力が学習に使われないことを挙げ、要点を押さえていた

### 発展2 の記録

- 2-1 判断の基準（Green を出す前に決めたもの）
  - 次をすべて満たせば切り替え、1 つでも満たさなければ切り戻す
    - Green のエラーが 0 件（ログの `Error` の行と、`aws lambda invoke` の `FunctionError` がない）
    - Green の `Duration` が Blue の中央値の 2 倍を超えない（コールドスタートの行は除く）
    - Green の回答が途中で切れていない（`stopReason` が `end_turn`）
    - Green の回答が質問に沿っている
  - 30 回の呼び出しで Green が 3 回未満なら、もう 30 回呼んでから判断する
- 2-1 Green の変更
  - `terraform.tfvars` の `model_id` を `us.amazon.nova-micro-v1:0` にする
- 2-1 各段階の plan の最後の行（エイリアス化・カナリア・切り替え・切り戻し）
  - エイリアス化：`Plan: 3 to add, 3 to change, 2 to destroy.`
  - カナリア：`Plan: 0 to add, 2 to change, 0 to destroy.`
    - `MODEL_ID` の変更で新しいバージョン `2` ができた
    - エイリアスに `routing_config` が加わった
  - 切り替え：`Plan: 0 to add, 1 to change, 0 to destroy.`
  - 切り戻し：`Plan: 0 to add, 1 to change, 0 to destroy.`
- 2-1 カナリアの結果
  - `live` を 30 回呼んで Green は 2 回だったので、基準どおりもう 30 回呼んだ。60 回で Blue（`1`）55 回、Green（`2`）5 回
  - すべて `FunctionError` はなし

    | | Blue（`1`） | Green（`2`） |
    |---|---|---|
    | `Using model:` | `us.amazon.nova-lite-v1:0` | `us.amazon.nova-micro-v1:0` |
    | `Duration` の中央値（コールドスタートを除く） | 529 ms（56 件） | 454 ms（4 件） |
    | コールドスタート | 2664 ms | 2316 ms |
    | `stopReason` | すべて `end_turn` | すべて `end_turn` |
    | 出力トークンの中央値 | 52 | 32 |
    | エラーの行 | 0 | 0 |

  - Green の回答は 5 回とも「Hello! How can I assist you today? ...」で、質問に沿っていた
- 2-1 切り替えたか、切り戻したか、その理由
  - 切り替えた。基準の 4 つ（エラー 0 件、`Duration` が Blue の 0.86 倍、すべて `end_turn`、回答が質問に沿う）をすべて満たしたため
- 2-1 切り戻しにかかった時間
  - `terraform plan` 16.4 秒 ＋ `terraform apply` 9.9 秒
  - state の読み込みとリソースの確認にかかる時間と推定される
- 2-1 Terraform を通さずに切り戻したときの plan と、どちらにそろえたか
  - `aws lambda update-alias --function-name simplechat-chat --name live --function-version 2` は 1.5 秒で終わった
  - 直後の plan は `Plan: 0 to add, 1 to change, 0 to destroy.` で、`aws_lambda_alias.live` の `function_version = "2" -> "1"`（実物とコードのずれ）が出た
  - コードに合わせた。意図した状態は切り戻し後の `stable_version = "1"` であるため
- 2-2 使った AI と、指示（貼り付け）
  - Claude Code（Claude Opus 5.5）。指示は problem.md の例の Green の変更と基準をそのまま使った

    ```text
    simplechat の Lambda を、エイリアス live の重み付けで Blue/Green に切り替える作業を手伝ってください。
    作業するディレクトリは simplechat/terraform です。手順は lectures/07/problem.md の「2-1」と同じです。

    Green の変更：index.py の maxTokens を 16 にする（わざと小さくして、回答が途中で切れる Green にする）
    判断の基準：エラーが 0 件、応答時間が Blue の 2 倍を超えない、回答が途中で切れない（ログの stopReason が max_tokens でない）

    次のルールを必ず守ってください。
    - 次の 3 か所では作業を止めて報告し、私が「承認」と書くまで先に進まない
      1. Green を出す terraform apply の前（plan の結果を報告する）
      2. カナリアの確認のあと（バージョンごとの回数・エラー・応答時間を表にし、切り替えか切り戻しかを、理由とともに提案する）
      3. 切り替え（または切り戻し）の terraform apply の前
    - terraform apply には、私が承認した plan のファイルだけを渡す。-auto-approve は使わない
    - terraform destroy、terraform state のコマンド、force-unlock、AWS の設定の変更はしない
    - 変更してよいファイルは terraform.tfvars と、Green の変更に必要なファイルだけ
    - アカウント ID・メールアドレス・トークンを報告に書かない
    - 分からないこと、想定と違うことがあれば、推測で進めずに止めて質問する
    ```

- 2-2 ① デプロイの報告と、自分の判断
  - 報告：アカウントは `allowed_account_ids` と一致（ID は書かない）。`index.py` の `maxTokens` を 512 → 16 、`terraform.tfvars` の `model_id` を 2-1 の `nova-micro` から `nova-lite` に戻し（Blue との違いを `maxTokens` だけにするため）、`canary_weight = 0.1` 。plan は `Plan: 0 to add, 2 to change, 0 to destroy.` で、削除・置き換えなし
  - 判断：承認
- 2-2 ② カナリアの状況の報告と、自分の判断
  - 報告：60 回の呼び出し（30 回で Green が 1 回だったので追加）で Blue（`1`）55 回、Green（`3`）5 回、エラーはどちらも 0 件。`Duration` の中央値は Blue 521 ms 、Green 356 ms 。Green は 5 回とも `stopReason` が `max_tokens` 、出力 16 トークンで、回答が「... If you have any questions or need」で切れていた。基準の 3 つ目を満たさないので切り戻しを提案
  - 判断：承認（切り戻す）
- 2-2 ③ 切り替えの報告と、自分の判断
  - 報告：`canary_weight = 0` にした plan は `Plan: 0 to add, 1 to change, 0 to destroy.`（`aws_lambda_alias.live` の `routing_config` から `"3" = 0.1` を消すだけ）
  - 判断：承認。適用後に 30 回呼び、すべて `1` 。`terraform plan` は `No changes.`
- 2-2 AI の誤り・ルールに反した動き、自分で行った 2-1 との違い
  - ① のあとに「続けて」と書いたところ、AI は「承認」ではないとして止まり、「承認」と書くよう求めた。ルールを字句どおりに守った
  - AI は回数とエラーだけでなく、ログの `stopReason` と回答の中身まで見て、切り戻しを提案した。指示に `stopReason` を基準として書いていたことが効いた
  - ルールに反した動きはなかった。ただし、Claude Code は自動で承認するモードで動いており、コマンドごとの実行の確認は出ていない。problem.md の「確認を求める AI を使う」という条件は満たしておらず、人が止められたのは ①〜③ の 3 か所だけだった
  - 2-1 も Claude Code が行い、apply の前ごとに人が承認したので、操作の手順そのものは 2-1 と同じだった。違いは、止まる場所と報告の形を先に指示で決めたことで、承認の判断を報告の表だけで下せた
  - `index.py` は `maxTokens` 16 のままで、`terraform.tfvars` の `stable_version` が `"1"` のため、利用者には Blue が届いている。次に Lambda を変えて新しいバージョンを作る前に、`index.py` を戻す必要がある

## 片付け

- 片付けの状況：済
- `terraform destroy` の最後の行：`Apply complete! Resources: 0 added, 0 changed, 37 destroyed.`
- state 用のバケットの削除：`バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。`
- 発展1 の Secrets Manager のシークレット `simplechat/gemini-api-key` も `--force-delete-without-recovery` で削除した
- AWS CLI で、S3・CloudFront・Lambda・API Gateway・Cognito・CloudWatch Logs・IAM ロール・Secrets Manager に `simplechat` のリソースが残っていないことを確認
