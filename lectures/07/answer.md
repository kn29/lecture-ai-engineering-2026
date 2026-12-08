# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：
  - Plan: 36 to add, 0 to change, 0 to destroy.
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

```
{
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
  - Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`："E3MQVB4J7CUK1R"
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```
2026-12-08T08:58:48.871000+00:00 2026/12/08/[$LATEST]c4463deeea5c46d19f8ba9b89f6e47b1 Using model: us.amazon.nova-lite-v1:0
2026-12-08T08:58:49.670000+00:00 2026/12/08/[$LATEST]c4463deeea5c46d19f8ba9b89f6e47b1 Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！今日はどんなことをお手伝いできるでしょうか？何か質問や話したいことがありますか？"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 2, "outputTokens": 24, "totalTokens": 26, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-08T08:58:49.672000+00:00 2026/12/08/[$LATEST]c4463deeea5c46d19f8ba9b89f6e47b1 REPORT RequestId: a28c863f-3fbd-435f-a13f-face74cebcad    Duration: 2590.96 ms    Billed Duration: 2930 ms   Memory Size: 128 MB      Max Memory Used: 90 MB  Init Duration: 338.23 ms
```

- 気づき・疑問：awsのコンソール画面のアクセス方法が分からなかった。

## 宿題

- 進んだ範囲：基礎・実装・発展1まで（発展2は未着手）
- やったこと：
  - 基礎：STEP 5 のログ、公開範囲、Terraform state のリソース、推論料金を整理した。
  - 実装：`maxTokens` を変更して同じ質問を送り、差分を plan で確認してから適用・復元した。
  - 発展1：Gemini API を Lambda から呼び出し、Secrets Manager を使って API キーを渡した。確認後、Bedrock 構成へ復元した。
- AI ツールを使った箇所と、自分で確かめた範囲：
  - AI が実装と記録の整理を支援した。AWS の plan/apply、Lambda の直接呼び出し、CloudWatch Logs、Terraform の復元後の差分を確認した。
  - Gemini の動作確認は Lambda の直接呼び出しで行った。Gemini に切り替えた状態でのブラウザーからのログイン・画面操作は未確認。
- 気づき・疑問：
  - `maxTokens` は応答の長さと実行時間に影響し、値を小さくしすぎると回答が途中で終わる。
  - AWS マネジメントコンソールは、IAM Identity Center のポータル（`https://d-9567b5c296.awsapps.com/start`）にサインインし、割り当てられたアカウントと `Student` ロールから開く。

### 基礎の記録

| 項目 | 記録 |
|---|---|
| 動作 | STEP 5 のログ：`us.amazon.nova-lite-v1:0`、入力 2 トークン、出力 24 トークン、`stopReason=end_turn`、Duration 2590.96 ms（Init Duration 338.23 ms）。 |
| 公開範囲 | CloudFront の画面は URL を知っていれば表示できるが、ログインできるのは `allowed_emails` に登録したアドレスだけ。画面からのサインアップは不可。API は Cognito 認証で保護され、未認証の `curl` は `HTTP/2 401` を返した。URL は記載しない。 |
| 構成 | 下表を参照。Terraform state にあるリソースで対応を確認した。 |
| 月額試算 | 下表の前提で推論分は **約 $0.1176/月**。Lambda 等の AWS サービス料金は含めない。 |

| 役割 | Terraform state の主なリソース |
|---|---|
| 画面の配信 | `aws_cloudfront_distribution.website`、`aws_cloudfront_origin_access_control.website` |
| 画面ファイルの保存 | `aws_s3_bucket.website`、`aws_s3_object.index_html`、`aws_s3_object.frontend[...]`、`aws_s3_object.config_js` |
| 利用者の認証 | `aws_cognito_user_pool.chatbot`、`aws_cognito_user_pool_client.chatbot`、`aws_cognito_user.allowed[0]` |
| API の入口 | `aws_api_gateway_rest_api.chatbot`、`aws_api_gateway_authorizer.cognito`、`aws_api_gateway_integration.chat_post`、`aws_api_gateway_stage.prod` |
| アプリの処理 | `aws_lambda_function.chat`、`aws_iam_role.chat_lambda` |
| 回答の生成 | Lambda から `us.amazon.nova-lite-v1:0` を呼び出す。呼び出し権限は `aws_iam_role_policy.chat_lambda_bedrock`。Bedrock のモデル自体は Terraform 管理リソースではない。 |
| ログ | `aws_cloudwatch_log_group.chat_lambda` |
| Terraform state | S3 backend に保存。アプリの Terraform state list には backend バケット自体は含まれない。 |

| 試算項目 | 前提・計算 |
|---|---|
| 1か月の質問数 | 100 人 × 1 日 10 回 × 20 日 = 20,000 回 |
| 1 回あたりの tokens | STEP 5 のログから入力 2、出力 24 tokens。会話履歴が増えると入力 tokens も増える。 |
| 単価 | Amazon Nova Lite（US East、オンデマンドのテキスト推論）：入力 $0.06 / 100万 tokens、出力 $0.24 / 100万 tokens。最新の単価は[Amazon Bedrock 料金ページ](https://aws.amazon.com/bedrock/pricing/)で要確認。 |
| 入力分 | 20,000 × 2 × $0.06 ÷ 1,000,000 = **$0.0024** |
| 出力分 | 20,000 × 24 × $0.24 ÷ 1,000,000 = **$0.1152** |
| 推論の合計 | **$0.1176/月**（無料利用枠を差し引く前。Lambda、API Gateway、CloudFront、S3、CloudWatch Logs 等は別途） |

### 実装の記録

- 変更したところと理由：
  - `simplechat/lambda/index.py` の `maxTokens` を 512 から 16 に変更した。
  - 出力上限を小さくしたとき、応答の長さと実行時間がどう変わるかを確認するため。
- plan/apply と差分：

| 段階 | plan の最後の行 | 差分・適用結果 |
|---|---|---|
| 変更 | `Plan: 0 to add, 1 to change, 0 to destroy.` | `aws_lambda_function.chat` の `source_code_hash` のみ更新（in-place）。apply は 0 added, 1 changed, 0 destroyed。 |
| 復元 | `Plan: 0 to add, 1 to change, 0 to destroy.` | `maxTokens` を 512 に戻し、Lambda の `source_code_hash` のみ更新。apply 後に Bedrock で再び応答し、最後の `terraform plan` は `No changes.`。 |

- 同じ質問での変更前後の結果：

| 状態 | モデル | 入力 / 出力 tokens | stopReason | Duration | 観測結果 |
|---|---|---:|---|---:|---|
| 変更前（`maxTokens=512`） | `us.amazon.nova-lite-v1:0` | 21 / 237 | `end_turn` | 3612.85 ms | 3つの説明を最後まで返した。 |
| 変更後（`maxTokens=16`） | `us.amazon.nova-lite-v1:0` | 21 / 16 | `max_tokens` | 2471.53 ms | 「以下の3つです」で応答が終わり、説明が途中で切れた。 |

- 戻し方と結果：
  - `git restore simplechat/lambda/index.py` でコードを戻し、再度 plan/apply した。
  - Lambda の直接呼び出しは成功し、ログの `Using model:` は `us.amazon.nova-lite-v1:0`。復元後の `terraform plan` は `No changes.`。

### 発展1の記録

- 接続先とモデル：Google Gemini API、`gemini-3.5-flash-lite`。
- API の仕様：

| 項目 | 内容 |
|---|---|
| 接続 | `POST https://generativelanguage.googleapis.com/v1beta/models/gemini-3.5-flash-lite:generateContent` |
| 認証 | `x-goog-api-key` ヘッダー |
| リクエスト | `contents` の各要素は `role`（`user` / `model`）と `parts: [{"text": "..."}]`。画面側の `assistant` は API に送るときだけ `model` に変換。生成設定は `generationConfig`（`maxOutputTokens`、`temperature`、`topP`）。 |
| レスポンス | 回答は `candidates[0].content.parts[].text`、利用量は `usageMetadata`。 |
- API キーの渡し方：
  - Codespaces の `GEMINI_API_KEY` を AWS Secrets Manager の `simplechat/gemini-api-key` に保存した。
  - Terraform はシークレット値でなく ARN のみを参照し、Lambda 実行ロールにはこのシークレットだけへの `secretsmanager:GetSecretValue` を付与。Lambda には ARN を環境変数で渡し、実行時にキーを取得して再利用する。
  - キーの値はコード、`terraform.tfvars`、`answer.md` に記載していない。
- 観測した失敗と修正：
  - Gemini API 自体の HTTP エラーは観測しなかった。最初のローカル `curl` 確認では、HTTP status の文字列を JSON の後ろに連結したため `jq` が parse error になった。レスポンス本文を別ファイルに保存し、status は別に出力する形に直すと HTTP 200 を確認できた。
  - Lambda の初回ログは API 応答全体を出力していたため、応答本文や不要な provider metadata をログに含めないように変更。以後はモデル版、finish reason、usage metadata のみ記録する。
- Lambda の動作結果：

| 確認 | 結果 |
|---|---|
| Lambda 直接呼び出し | `StatusCode=200`、`FunctionError` なし。同じ質問に Gemini の回答が返った。 |
| CloudWatch Logs | `Using model: gemini-3.5-flash-lite`、入力 18 / 出力 92 / 合計 110 tokens、`finishReason=STOP`。 |
| 実行時間 | Duration 9068.57 ms（Init Duration 357.53 ms）。この 1 回の観測値であり、性能比較の結論にはしない。 |
| Gemini API の事前確認 | HTTP 200、入力 9 / 出力 37 tokens。 |

- plan/apply と Bedrock へ戻した結果：
  - Gemini への切り替え：`Plan: 1 to add, 1 to change, 1 to destroy.`。Gemini 専用のシークレット読み取りポリシーを追加し、Bedrock ポリシーを削除、Lambda のコードと環境変数を更新した。apply は 1 added, 1 changed, 1 destroyed。
  - ログ出力の絞り込み：`Plan: 0 to add, 1 to change, 0 to destroy.`。Lambda コードのみ更新。
  - Bedrock へ復元：`Plan: 1 to add, 1 to change, 1 to destroy.`。Bedrock ポリシーを再作成し、Gemini ポリシーを削除、Lambda のコードと環境変数を復元した。apply は 1 added, 1 changed, 1 destroyed。
  - 復元後の `model_id` は `us.amazon.nova-lite-v1:0`。Lambda 直接呼び出しに成功し、`terraform plan` は `No changes.`。
- 片付け時の注意：
  - Secrets Manager のシークレットは Terraform 管理外のため、Bedrock に戻したあとも残る。片付け時に `--force-delete-without-recovery` を指定して削除した。

### 発展2の記録

- 状況：未着手。
- 今回の対象範囲外。2-1 / 2-2 の plan、カナリア、切り戻し、AI 承認記録は未記入。

## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：完了（2026-12-08）
- `terraform destroy` の最後の行：`Destroy complete! Resources: 36 destroyed.`
- Gemini API キー：Terraform 管理外の `simplechat/gemini-api-key` を削除した（`--force-delete-without-recovery`）。
- state 用バケット：
  - `delete-state-bucket.sh` の最後の行：`バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。`
  - Versions 26 件、DeleteMarkers 16 件を削除してからバケットを削除した。
- AWS CLI での残存確認（AWS マネジメントコンソールでの目視確認は未実施）：

| 確認対象 | 結果 |
|---|---|
| アプリ用 S3 バケット | なし |
| CloudFront ディストリビューション | なし |
| Lambda 関数 | なし |
| API Gateway REST API | なし |
| Cognito ユーザープール | なし |
| CloudWatch Logs グループ | なし |
| Gemini API キーのシークレット | なし |

- Codespace：この `answer.md` を保存・確認した後に停止する（手順 4）。
