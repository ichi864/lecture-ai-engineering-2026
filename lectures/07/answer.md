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
- STEP 4 の `cloudfront_distribution_id`：E1VA83GRNP1CTX
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-02T06:00:11.508000+00:00 2026/12/02/[$LATEST]2dd00b1e9f0b452e9446ad1e4809a788 Using model: us.amazon.nova-lite-v1:0
2026-12-02T06:00:13.762000+00:00 2026/12/02/[$LATEST]2dd00b1e9f0b452e9446ad1e4809a788 Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！さまざまな種類の質問や話題についてお手伝いできます。以下にいくつか例を挙げています：\n\n1. **情報提供**: さまざまなトピックに関する情報や知識の共有。\n2. **アドバイス**: 生活、学習、キャリアなどに関するアドバイス。\n3. **クリエイティブなサポート**: アイデアの生成、ストーリーの執筆、詩や歌の作成など。\n4. **学習のお手伝い**: 数学、科学、歴史、言語学習などに関する質問の回答。\n5. **テクノロジーサポート**: 基本的なテクノロジーの質問や使い方のアドバイス。\n6. **エンターテイメント**: 映画、本、音楽、ゲームなどのおすすめ。\n7. **健康とウェルネス**: 基本的な健康情報やウェルネスのヒント（医療相談ではありません）。\n8. **言語学習**: 日本語学習のサポートや他の言語でお手伝い。\n\n具体的に何が知りたいか、相談したいことがあれば教えてくださいね！😊"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 42, "outputTokens": 241, "totalTokens": 283, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-02T06:00:13.770000+00:00 2026/12/02/[$LATEST]2dd00b1e9f0b452e9446ad1e4809a788 REPORT RequestId: f5d2a181-5332-4763-a570-8754090bb4af    Duration: 4021.81 ms    Billed Duration: 4389 ms       Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 366.87 ms
```

- 気づき・疑問：手順に従って上手く実行できた。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：実装
- やったこと：画面の歓迎メッセージを講義向けに変更し、ビルド・Terraform plan/apply を実行した。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - 動作：2026-12-02 のログで `us.amazon.nova-lite-v1:0`、入力 42 tokens、出力 241 tokens、実行時間 4021.81 ms を確認した。
  - 公開範囲：画面は CloudFront で配信。Cognito の `allowed_emails` に登録された利用者だけがログインでき、サインアップは不可。API は Cognito 認証が必要で、未認証のリクエストは `HTTP/2 401`。
  - 構成：CloudFront → S3（画面）、Cognito（認証）、API Gateway → Lambda → Bedrock（チャット）。ログは CloudWatch Logs。Terraform の state list で各リソースを確認した。
  - 月額試算：利用者 100 人 × 1 日 10 回 × 20 日 = 20,000 回/月と仮定。1 回あたり入力 42・出力 241 tokens、Nova Lite の単価を入力 $0.06／出力 $0.24 per 1M tokens とすると、推論料金は約 $1.21/月。無料利用枠適用前で、会話履歴の増加分と Lambda・API Gateway・CloudFront・S3・CloudWatch Logs の料金は含まない（[Bedrock 料金](https://aws.amazon.com/bedrock/pricing/)）。
- AI ツールを使った箇所と、自分で確かめた範囲：AI に画面文言の変更、plan の確認、記録の整理を依頼した。`npm run build`、Terraform plan/apply、CloudFront から配信された JavaScript 内の変更後文言、apply 後の Terraform plan が `No changes` であることを確認した。同じ質問でのログイン後の応答比較は未実施。
- 気づき・疑問：画面の文言だけを変更したため、Lambda やモデル設定には差分がない。CloudFront から新しい画面の文言を取得できた。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：[App.jsx](../../simplechat/frontend/src/App.jsx) の空の会話画面を、講義向けの案内に変更した。汎用的な案内を講義内容に合わせ、利用者が質問しやすくするため。
  - 変更前：「Bedrock Chatbot へようこそ！」「何でも質問してください。」
  - 変更後：「AIエンジニアリングを、対話で学ぼう」「講義の内容や実装で迷ったことを、日本語で気軽に質問してください。」
- plan の差分（最後の行と、変わるリソース）：
  - 変更時：`Plan: 1 to add, 1 to change, 1 to destroy.` 新しいハッシュ付き JavaScript の S3 object を作成し、古い object を削除。`index.html` を更新。S3 バケットと CloudFront の削除・置換はなし。
  - 切り戻し時：`Plan: 1 to add, 1 to change, 1 to destroy.` 元のハッシュ付き JavaScript の S3 object を作成し、変更後の object を削除。`index.html` を更新。S3 バケットと CloudFront の削除・置換はなし。
- 変更の前後の結果（同じ質問での違い）：変更後、CloudFront の JavaScript から新しい見出し「AIエンジニアリングを、対話で学ぼう」を確認した。同じ質問を使ったログイン後の応答比較は未実施のため、回答内容の差は未確認。画面文言以外のコードは変更していない。
- 戻し方と、戻した結果：`git restore -- simplechat/frontend/src/App.jsx` で元に戻し、`cd simplechat/frontend && npm run build` を実行。`simplechat/terraform` で作成した `rollback.tfplan` を確認後、`terraform apply rollback.tfplan` を実行した。結果は `Apply complete! Resources: 1 added, 1 changed, 1 destroyed.`。CloudFront から元の見出し「Bedrock Chatbot へようこそ！」が取得でき、新しい見出しが含まれないことを確認した。再実行した `terraform plan` は `No changes`。その後、変更画面にしてほしいとの依頼を受けて同じ変更を再適用し、現在は変更後の見出しが配信されている。再適用は `Apply complete! Resources: 1 added, 1 changed, 1 destroyed.`、その後の `terraform plan` は `No changes`。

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
