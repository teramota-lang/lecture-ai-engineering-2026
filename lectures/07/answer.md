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

- STEP 4 の apply の最後の行：Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`：E1U53MTOUHM6XO
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401 
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-03T07:46:47.374000+00:00 2026/12/03/[$LATEST]4838a80dc0294e77bfeed4019d1f1fa8 Using model: us.amazon.nova-lite-v1:0
2026-12-03T07:46:52.222000+00:00 2026/12/03/[$LATEST]4838a80dc0294e77bfeed4019d1f1fa8 Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！お日柄が良さそうだと気分も明るくなりますよね。でも、熊本では雨だったんですね。天気は変わりやすいですから、外出の際は傘を持って出かけるといいですね。熊本は自然が豊かで、雨の後の景色も格別です。何か特別な予定はありますか？"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 23, "outputTokens": 81, "totalTokens": 104, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-03T07:46:52.235000+00:00 2026/12/03/[$LATEST]4838a80dc0294e77bfeed4019d1f1fa8 REPORT RequestId: 06f5fe92-aae5-4f8f-8a87-5833fd567487       Duration: 6731.02 ms    Billed Duration: 7090 ms        Memory Size: 128 MB     Max Memory Used: 92 MB     Init Duration: 358.91 ms
```

- 気づき・疑問：短い質問でも、Lambdaの実行時間が約6.7秒かかった。LLMの応答は通常のAPIより長いことを実際に確かめられた。仮パスワードの入力ミスでログインできず、コピーして貼り付けることで解決した。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：Terraformでチャットアプリを自分のAWSアカウントにデプロイした（plan：36 to add、apply完了）。公開URLからCognitoでログインしてチャットの回答を確認し、ログイン前のAPIが401になること、Lambdaのログ（使用モデル・トークン数・実行時間）を確認した。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：動作：ログイン後に質問を送り、Nova Liteから回答が返った。1回の入力23トークン・出力81トークン、実行時間は約6.7秒。公開範囲：allowed_emailsに入れた自分のアドレスだけがログインできる。認証なしのAPI呼び出しは401。構成：CloudFront＋S3（画面）、Cognito（認証）、API Gateway＋Lambda（処理）、Bedrock（Nova Lite）、CloudWatch Logs（ログ）。stateはS3に保存。月額試算（LLM利用料のみ）：月100回、1回あたり入力1,000・出力300トークンと仮定し、入力0.1M×$0.06＋出力0.03M×$0.24＝約$0.013。Lambda・API Gateway・CloudFront等は公式単価を未確認のため、今回は試算していない。
- AI ツールを使った箇所と、自分で確かめた範囲：手順の案内とエラーの原因の切り分けにAI（Claude）を使った。plan（追加のみ・削除なし・別アカウントなし）、ログイン、401、Lambdaのログは、自分で実行して結果を目で確かめた。
- 気づき・疑問：URLをコピーしたときにターミナルのプロンプトが付いて開けなかった。terraform output -raw は末尾に改行が付かないので注意が必要だと分かった。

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
