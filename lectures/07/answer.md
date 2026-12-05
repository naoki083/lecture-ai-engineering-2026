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
              + "SHARED_BEDROCK_ROLE_ARN" = "arn:aws:iam::[アカウントID伏せ字]:role/simplechat-shared-bedrock"
            }
        }

      + ephemeral_storage (known after apply)

      + logging_config (known after apply)

      + tracing_config (known after apply)
    }
```

- STEP 4 の apply の最後の行：Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`：E30IGFL664MNBL
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-05T06:28:04.573000+00:00 2026/12/05/[$LATEST]d8e4b2ee25c543cca01cc5e601750e92 Using model: us.amazon.nova-lite-v1:0
2026-12-05T06:28:08.940000+00:00 2026/12/05/[$LATEST]d8e4b2ee25c543cca01cc5e601750e92 Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！私は色々なことができますよ。以下にいくつか例を挙げます：\n\n1. **情報提供**: さまざまなトピックに関する質問に答えます。例えば、科学、歴史、技術、文化などについて話題を提供できます。\n\n2. **言語サポート**: 日本語の文法、語彙、表現方法についての質問に答えることができます。また、英語や他の言語への翻訳も可能です。\n\n3. **学習サポート**: 勉強のアドバイス、問題の解き方、理解を深めるためのヒントを提供できます。\n\n4. **クリエイティブなサポート**: 物語のアイデア、詩や文章の書き方についてのアドバイス、アイデア出しなどをサポートします。\n\n5. **プログラミングの質問**: プログラミング言語（Python、JavaScriptなど）に関する質問やコードの例を提供します。\n\n6. **アドバイス**: 日常生活でのちょっとしたアドバイス（例えば、料理レシピ、旅の計画など）も提供できます。\n\n何か具体的な質問やニーズがあれば、ぜひ教えてください！"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 9, "outputTokens": 244, "totalTokens": 253, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-05T06:28:08.953000+00:00 2026/12/05/[$LATEST]d8e4b2ee25c543cca01cc5e601750e92 REPORT RequestId: 6d932f22-94c5-4e99-b9c0-612c695ea918    Duration: 6105.01 ms    Billed Duration: 6446 ms        Memory Size: 128 MB      Max Memory Used: 92 MB  Init Duration: 340.54 ms
```

- 気づき・疑問：

今回の演習を通して、AIを利用したアプリを公開するには、AIモデルだけでなく、認証やデータの保存、ログの管理など、さまざまなサービスを組み合わせる必要があると分かった。また、Bedrockの利用制限やログイン時のエラーが発生したことで、アプリを正常に動かすためには、エラーの原因を一つずつ確認することが重要だと感じた。今後、利用者が増えた場合に、応答速度やAWSの利用料金がどの程度変化するのか疑問に思った。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎

- やったこと：

Terraformを使用して、AWS上にAmazon Bedrockを利用するチャットアプリをデプロイした。公開されたアプリでCognitoによるログイン認証を行い、Nova Liteから日本語の回答が返ることを確認した。また、ログインしていない状態でAPIにアクセスすると401エラーが返ることを確かめた。さらに、CloudWatch Logsから実行モデル、トークン数、実行時間、メモリ使用量を確認した。

- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：

**【1. 動作】**

2026年12月5日に、AWSにデプロイしたチャットアプリから日本語の質問を送信し、Amazon BedrockのNova Liteから正常に回答が返ることを確認した。

CloudWatch Logsでは、使用モデルが`us.amazon.nova-lite-v1:0`であることを確認できた。また、入力トークン数は9、出力トークン数は244、合計253トークンだった。Lambdaの実行時間は6105.01ms、最大使用メモリは92MBだった。

最初はBedrockの利用上限に関するエラーが発生したが、その後、実際のチャットアプリから正常に回答を取得できた。

**【2. 公開範囲】**

チャットアプリのログイン画面はCloudFrontを通じて公開されている。ただし、チャット機能を利用するにはAmazon Cognitoによるログイン認証が必要である。

ログインできるのは、Terraformの`allowed_emails`に登録したメールアドレスのユーザーだけであり、利用者が自由にアカウントを作成することはできない。

また、ログインせずにAPIへリクエストを送信したところ、`HTTP/2 401`が返された。このことから、認証されていない利用者によるAPIへのアクセスが正しく拒否されることを確認できた。

**【3. 構成】**

今回のチャットアプリは、複数のAWSサービスを組み合わせて構築されている。

- Amazon CloudFront：Webアプリの画面を配信する。
- Amazon S3：HTMLやJavaScriptなどのファイルを保存する。
- Amazon Cognito：ユーザーのログイン認証を行う。
- Amazon API Gateway：チャットのリクエストを受け付け、認証を確認する。
- AWS Lambda：質問を処理し、Bedrockを呼び出す。
- Amazon Bedrock：Nova Liteを使用して回答を生成する。
- Amazon CloudWatch Logs：モデルの応答や処理時間などのログを保存する。

さらに、Terraformのstateを保存するためのS3バケットも作成した。

この構成から、画面の配信、認証、アプリの処理、AIによる回答生成などを、それぞれ異なるサービスが担当していることが分かった。

**【4. 月額試算】**

チャットアプリの利用条件を、利用者100人、1人あたり1日10回の質問、月20日間の利用と仮定した。

1か月の質問回数は、

100人 × 10回 × 20日 ＝ **20,000回**

となる。

1回あたりのトークン数は、今回のCloudWatch Logsで確認した入力9トークン、出力244トークンを使用する。

Amazon Nova Liteの単価を、入力100万トークンあたり0.06米ドル、出力100万トークンあたり0.24米ドルと仮定すると、1回あたりの推論料金は、

(9 × 0.06 ÷ 1,000,000) ＋ (244 × 0.24 ÷ 1,000,000)

＝ **0.0000591米ドル**

となる。

したがって、1か月の推論料金は、

0.0000591 × 20,000 ＝ **1.182米ドル**

となり、月額約1.18米ドルと試算できた。

ただし、これは1回あたりのトークン数が常に同じと仮定した場合の計算である。実際には、質問の長さや会話履歴によってトークン数が増加するため、料金は変動する。

また、今回の試算はBedrockの推論料金のみであり、Lambda、API Gateway、CloudFront、S3、CloudWatch Logsなどの料金は含まれていない。無料利用枠も差し引いていない。実際の月額費用を算出するには、これらのサービスの料金も確認する必要がある。

参考：Amazon Bedrock公式料金ページ  
https://aws.amazon.com/bedrock/pricing/

- AI ツールを使った箇所と、自分で確かめた範囲：

ChatGPTを使用して、AWSやTerraformの操作手順、各コマンドの意味、エラーの原因の調査方法について説明を受けた。また、演習結果の整理や月額料金の試算、提出用の文章作成にもAIを活用した。

一方、Codespacesでのコマンドの実行、Terraformのplanとapplyの確認、AWSへのデプロイ、Cognitoによるログイン、チャットアプリの動作確認、CloudWatch Logsの取得は自分で行った。また、ログインしていない状態でAPIへのアクセスが拒否されることや、最後にAWSのリソースが削除されたことも、自分で実行結果を確認した。

- 気づき・疑問：

今回の演習を通して、AIを利用したアプリを公開するには、複数のAWSサービスを連携させる必要があると分かった。また、アプリが正常に動作しないときには、認証設定やログを確認して原因を一つずつ調べることが重要だと学んだ。今後は、利用者が増えた場合の応答速度や料金の変化についても詳しく調べたい。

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
- 2-1 カナリアの結果：
- 2-1 切り替えたか、切り戻したか、その理由：
- 2-1 切り戻しにかかった時間：
- 2-1 Terraform を通さずに切り戻したときの plan と、どちらにそろえたか：
- 2-2 使った AI と、指示：
- 2-2 ① デプロイの報告と、自分の判断：
- 2-2 ② カナリアの状況の報告と、自分の判断：
- 2-2 ③ 切り替えの報告と、自分の判断：
- 2-2 AI の誤り・ルールに反した動き、自分で行った 2-1 との違い：

## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：済
- `terraform destroy` の最後の行：Destroy complete! Resources: 36 destroyed.
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：バケットを削除しました。（Versions：9件、DeleteMarkers：4件を削除）