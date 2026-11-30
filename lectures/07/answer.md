# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：
Plan: 36 to add, 0 to change, 0 to destroy.

- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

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
              + "SHARED_BEDROCK_ROLE_ARN" = "arn:aws:iam::801829805030:role/simplechat-shared-bedrock"
            }
        }

      + ephemeral_storage (known after apply)

      + logging_config (known after apply)

      + tracing_config (known after apply)
    }

- STEP 4 の apply の最後の行：
Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`：
EOS3PYK90NGKH
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401 
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

44870b9d831bb683e87fe Using model: us.amazon.nova-lite-v1:0
2026-11-30T12:58:36.395000+00:00 2026/11/30/[$LATEST]0152fdcfa8d44870b9d831bb683e87fe Bedrock response: {"output": {"message": {"content": [{"text": "申し訳ありませんが、私は性的コンテンツに関する情報を提供することはできません。そのようなリクエストには応じられません。興味のある他のトピックや、質問や相談があれば、お手伝いできる範囲でお答えしますので、ぜひ教えてください。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 6, "outputTokens": 61, "totalTokens": 67, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-11-30T12:58:36.399000+00:00 2026/11/30/[$LATEST]0152fdcfa8d44870b9d831bb683e87fe REPORT RequestId: 098a4e5c-7543-4266-b30b-8ab80b674845    Duration: 2992.05 ms    Billed Duration: 3329 msMemory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 336.14 ms
2026-11-30T13:01:11.619000+00:00 2026/11/30/[$LATEST]0152fdcfa8d44870b9d831bb683e87fe Using model: us.amazon.nova-lite-v1:0
2026-11-30T13:01:15.131000+00:00 2026/11/30/[$LATEST]0152fdcfa8d44870b9d831bb683e87fe Bedrock response: {"output": {"message": {"content": [{"text": "スイカは、夏の代表的な果物の一つです。その特徴は、大きくて重い果実、緑色の外皮、赤い果肉、そして中には多くの種子が含まれていることです。スイカは主に水分を含んでおり、その水分量は約90%に及ぶため、暑い夏の日にはとてもさっぱりと食べられて人気があります。\n\nスイカの原産地はアフリカだと考えられており、古代エジプトで栽培されていた記録があります。現在では、世界中の温帯や熱帯地域で広く栽培されています。\n\nスイカを食べる際には、大きくて均一な形のものを選ぶと良いでしょう。また、表面がツルツルしているものよりも、少し凹凸があるものが重さの割に果肉が多い傾向にあります。\n\nスイカはビタミンC、ビタミンA、リコピンなどの栄養素を含んでおり、健康にも良い果物です。リコピンは抗酸化作用があり、心臓病やがんの予防に効果があるとされています。\n\nスイカとは何か、具体的にどんな話題について話したいですか？例えば、スイカの栽培方法、スイカを使ったレシピ、スイカに関する面白い事実など、何でも結構です。教えてください！"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 4, "outputTokens": 296, "totalTokens": 300, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-11-30T13:01:15.141000+00:00 2026/11/30/[$LATEST]0152fdcfa8d44870b9d831bb683e87fe REPORT RequestId: 3dbed7e5-9d0d-4dcb-90be-e3f1d08fbca8    Duration: 3537.45 ms    Billed Duration: 3538 msMemory Size: 128 MB     Max Memory Used: 90 MB
2026-11-30T13:01:25.771000+00:00 2026/11/30/[$LATEST]0152fdcfa8d44870b9d831bb683e87fe Using model: us.amazon.nova-lite-v1:0
2026-11-30T13:01:29.948000+00:00 2026/11/30/[$LATEST]0152fdcfa8d44870b9d831bb683e87fe Bedrock response: {"output": {"message": {"content": [{"text": "スイカに関連する画像分析をする場合は、いくつかのポイントや方法を検討することができます。以下にいくつか例を挙げます：\n\n### 1. スイカの品質評価\n- **色分析**：スイカの外皮の色を確認して、熟しているかどうかを判断します。緑色が濃く、表面がツルツルしているものが一般的に熟しています。\n- **重量と形状分析**：スイカの大きさや重量、形状を分析して、果肉の量や均一性を確認します。\n- **表面の傷や欠陥の検出**：表面に傷や欠陥がないかをチェックします。これらは品質に影響を与える可能性があります。\n\n### 2. 栽培状況の分析\n- **葉の状態**：スイカの葉の色や状態を分析して、植物の健康状態を確認します。例えば、葉が黄色くなっていれば、水分不足や病気の可能性があるかもしれません。\n- **果実の発育状況**：スイカの成長過程を画像で追跡して、発育の適正さや病気の兆候を分析します。\n\n### 3. 収穫適期の判断\n- **外皮の硬さの分析**：スイカの外皮を叩いて音を確認したり、硬さを測定することで、収穫の適期を判断します。\n- **糖度分析**：スイカの糖度を予測するために画像解析と機械学習モデルを用いて、糖度の高いスイカを特定します。\n\n### 4. マーケティングやブランドの分析\n- **ブランドロゴの検出**：スイカのパックやパッケージに表示されているブランドロゴを検出します。\n- **品質表示の読み取り**：農産物検査証明書や品質表示の読み取りを自動化する。\n\nこれらの分析は、コンピュータービジョンと機械学習技術を用いて実現できます。例えば、以下のようなステップで実施できます：\n\n1. **データ収集**：スイカに関する多様な画像データを収集します。\n2. **データ前処理**：収集した画像データをクリーニングして、分析に適した形式にします。\n"}], "role": "assistant"}}, "stopReason": "max_tokens", "usage": {"inputTokens": 309, "outputTokens": 512, "totalTokens": 821, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-11-30T13:01:29.962000+00:00 2026/11/30/[$LATEST]0152fdcfa8d44870b9d831bb683e87fe REPORT RequestId: 6f0b3909-3841-445f-996b-327c9acf6c63    Duration: 4190.57 ms    Billed Duration: 4191 msMemory Size: 128 MB     Max Memory Used: 90 MB

- 気づき・疑問：入力した文章は出てこないことがわかった。
性的なコンテンツはブロックし、端的で回答の予測が立たないものでもそれらしいものを回答していた。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
動作：時刻: 入力2026-11-30T13:01:29.948000+00:00
          出力2026-11-30T13:01:29.962000+00:00
     リクエストID:
          6f0b3909-3841-445f-996b-327c9acf6c63
     モデル:us.amazon.nova-lite-v1:0,
     トークン数:入力309
               出力512
               合計821
     実行時間:4190.57ms

公開範囲:[画面]urlがあればログイン画面まで遷移可能
        [API]認証されていないリクエストは拒否
        [サインアップ]管理者のみユーザーを作成可能
        ログインしていないとチャットボットツールアプリを使うことができない

構成:画面の配信(CDN)
     →aws_cloudfront_distribution.website
     aws_cloudfront_origin_access_control.website
     aws_cloudwatch_log_group.chat_lambda
    画面ファイルの保存
    →aws_s3_bucket.website
     aws_s3_bucket_cors_configuration.website
     aws_s3_bucket_policy.website
     aws_s3_bucket_public_access_block.website
     aws_s3_object.config_js
     aws_s3_object.frontend["assets/index-CcxwEGk7.css"]
     aws_s3_object.frontend["assets/index-Y9S7VBKr.js"]
     aws_s3_object.index_html
    利用者の認証
    →aws_cognito_user.allowed[0]
     aws_cognito_user_pool.chatbot
     aws_cognito_user_pool_client.chatbot
    APIの入り口
    →aws_api_gateway_method.chat_post
    アプリの処理
    →aws_lambda_function.chat
    回答の生成
    →aws_iam_role_policy.chat_lambda_bedrock
    ログ
    →aws_cloudwatch_log_group.chat_lambda


- AI ツールを使った箇所と、自分で確かめた範囲：サインアップの公開範囲を確認するためににAIツールを使用
以下のコードを使用
grep -n "allow_admin_create_user_only" *.tf
Trueが帰ってきたため、管理者のみユーザを作成可能であることがわかった
- 気づき・疑問：listで一覧表記をした際にCloudfrontでも複数の種類がある(api_gatewayに関しては17種類もあった)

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
