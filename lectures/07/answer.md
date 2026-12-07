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
- STEP 4 の `cloudfront_distribution_id`：EQA7VFR4VJ6PP
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-07T07:25:40.693000+00:00 2026/12/07/[$LATEST]11b3ab90b91e45e7bc4b35f5f17f35de Using model: us.amazon.nova-lite-v1:0
2026-12-07T07:25:41.578000+00:00 2026/12/07/[$LATEST]11b3ab90b91e45e7bc4b35f5f17f35de Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！今日はどんなお手伝いが必要ですか？何か質問があれば、遠慮なく聞いてくださいね。😊"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 2, "outputTokens": 28, "totalTokens": 30, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-07T07:25:41.580000+00:00 2026/12/07/[$LATEST]11b3ab90b91e45e7bc4b35f5f17f35de REPORT RequestId: c31c2ba1-dda9-4878-b73c-b8574e6bbe99    Duration: 2575.47 ms      Billed Duration: 2884 ms        Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 308.40 ms
```

- 気づき・疑問：
　Terraform で `terraform apply day7.tfplan` のように保存した plan を渡すことで、
  レビュー時点と同じ内容だけが適用される仕組みが安全だと感じた

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：
  lec07 ブランチを作成し、Codespace を Rebuild して Terraform / AWS CLI を導入
  AWS SSO でログインし、配布された自分用アカウントに接続
  setup-state-bucket.sh を実行し、state 用 S3 バケットを作成
  frontend を npm ci / npm run build でビルド
  terraform.tfvars に allowed_account_ids と allowed_emails を設定
  terraform init / fmt / validate / plan で変更計画を確認し、
  Lambda の環境変数・権限が想定どおりであることを確認
  terraform apply day7.tfplan で 36 リソースを作成
  CloudFront URL にブラウザでアクセスし、Cognito で初回ログイン・
  仮パスワード変更・チャット送信を実施
  認証なしで curl を叩き、HTTP 401 が返ることを確認
  Lambda ログで Bedrock 呼び出しと usage を確認

- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
動作】
- CloudFront URL で Cognito ログイン後、質問に対し Nova Lite が日本語で回答
- Lambda ログで Using model / Bedrock response / REPORT を確認
  - inputTokens=2, outputTokens=28, Billed Duration=2884ms, Memory=90MB/128MB

【公開範囲】
- フロント: CloudFront 経由のみ (S3 は OAC + Public Access Block で直アクセス不可)
- API: API Gateway + Cognito User Pools Authorizer で保護 (未認証は 401)
- Cognito: admin_create_user_only=true でサインアップ無効
  allowed_emails に登録したアドレスのみログイン可
- Bedrock 権限: Lambda IAM Role に InvokeModel / InvokeModelWithResponseStream のみ付与

【構成】
- 配信: CloudFront → S3 (フロントエンド静的ファイル)
- API : CloudFront or 直接 → API Gateway (REST) → Lambda (Python 3.14) → Bedrock
- 認証: Cognito User Pool + App Client
- ログ: CloudWatch Logs (/aws/lambda/simplechat-chat, 保持 7 日)
- モデル: us.amazon.nova-lite-v1:0 (us-east-1、クロスリージョン推論プロファイル)

【月額試算】想定: 1 日 50 回 × 30 日 = 1,500 リクエスト/月
- 1 回あたり実測: 入力 2 / 出力 28 トークン、Billed 2884ms、128MB
- Bedrock Nova Lite (us-east-1)
  - 入力: 2 × 1,500 = 3,000 tokens × $0.00006/1K ≈ $0.00018
  - 出力: 28 × 1,500 = 42,000 tokens × $0.00024/1K ≈ $0.01008
- Lambda
  - GB秒: 0.128GB × 2.884s × 1,500 ≈ 553.7 GB秒
  - 553.7 × $0.0000166667 ≈ $0.0092
  - リクエスト: 1,500 × $0.20/100万 ≈ $0.0003
- API Gateway REST: 1,500 × $3.50/100万 ≈ $0.0053
- CloudFront: 無料枠内と想定 (1TB/月 まで無料)
- S3 / CloudWatch Logs: 微小 (<$0.10)
- 合計: 約 $0.03〜$0.15 / 月 (無料枠適用時はほぼ $0)

- AI ツールを使った箇所と、自分で確かめた範囲：
【AI を使った箇所】
- 月額試算の計算手順の整理（単価×使用量の式の立て方）

【自分で確かめた範囲】
- Bedrock / Lambda / API Gateway の単価は AWS 公式料金ページで確認
- plan / apply / curl / aws logs tail の実行と出力は自分で実施
- Lambda ログの usage 値から 1 回あたりのトークン数を直接計測
- 認証ありのチャット動作をブラウザで実機確認

- 気づき・疑問：
【気づき】
- plan を day7.tfplan に保存してから apply することで、
  レビュー時点のスナップショットだけが適用される安全性を体感した
- CloudFront 作成に約 2 分 49 秒かかり、他リソースと比べ突出して遅い
- Cognito Authorizer が API Gateway 層で 401 を返すため、
  未認証リクエストは Lambda まで届かず課金も発生しない
- Lambda の Init Duration 308ms は Cold Start 由来。Billed Duration 2884ms の
  大半は Bedrock API のレスポンス待ちと推測

【疑問】
- Nova Lite の応答が 2.5 秒かかっているが、ストリーミング
  (InvokeModelWithResponseStream) を使えば体感レイテンシは改善するのか
- Lambda のメモリを 128 → 256MB に増やした場合、Bedrock 待ち時間が支配的なので
  コストは倍になるが速度はほぼ変わらないのではないか
- allowed_emails を増やした場合、Cognito の MAU 課金がどのタイミングで
  カウントされるか（ログインしないユーザーはカウントされない？）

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
