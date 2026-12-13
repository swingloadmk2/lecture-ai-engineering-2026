# 第7回 解答



## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎 
- やったこと：基礎の宿題内容
- 基礎の記録（動作・公開範囲・構成・月額試算）：
  ◆Planは以下のとおり
  Changes to Outputs:
  + aws_region                 = "us-east-1"
  + chat_lambda_function_name  = "simplechat-chat"
  + model_id                   = "us.amazon.nova-lite-v1:0"

  ◆applyの最後の行は以下のとおり
  website_bucket_name = "simplechat-web-00d38eb110a4ca9238105acd3e"
  ◆Curlのログは以下のとおり
HTTP/2 401 
content-type: application/json
content-length: 26
date: Sun, 13 Dec 2026 04:16:24 GMT
x-amz-apigw-id: (省略）
x-amzn-requestid:  (省略）
access-control-allow-origin: *
access-control-allow-headers: Content-Type,X-Amz-Date,Authorization,X-Api-Key,X-Amz-Security-Token
x-amzn-errortype: UnauthorizedException
x-cache: Error from cloudfront
via: 1.1  (省略） (CloudFront)
x-amz-cf-pop: SIN3-P5
x-amz-cf-id:  (省略）

  ◆動作ログの結果以下のとおり
Using model: us.amazon.nova-lite-v1:0
 Bedrock response: {"output": {"message": {"content": [{"text": "東京スカイツリーは、2012年6月から正式名称が「東京スカイツリー」となり、公式ウェブサイトによると、東京スカイツリーの総高さは634メートルです。\nこれは日本で一番高い塔である東京スカイツリーは、海外の測定法に合わせて地上高を計算すると、アンテナを含めて634メートルの高さになります。\n\n参考：https://www.tokyo-skytree.jp/info/news/2023/02475.php"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 10, "outputTokens": 122, "totalTokens": 132, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
REPORT RequestId: f8b08031-17ad-47a6-81d4-45979ea11243       Duration: 6059.64 ms    Billed Duration: 6365 ms        Memory Size: 128 MB     Max Memory Used: 92 MB  Init Duration: 304.52 ms
  
  ◆公開範囲
  　ID、めーるあどれすを登録した自分のみ
　◆構成
　　Cloud Front
  　S3:aws_s3_bucket.website,aws_s3_bucket_cors_configuration.website,aws_s3_bucket_policy.website,aws_s3_bucket_public_access_block.website,aws_s3_object.config_js,aws_s3_object.frontend,aws_s3_object.frontend
   API Gateway:aws_lambda_permission.api_gateway
   Cognito:aws_cognito_user_pool.chatbot,aws_cognito_user_pool_client.chatbot
   Lambda:aws_lambda_function.chat
   Bedrock
  ◆月額試算
  　今回なげたような簡単な質問を一人あたり1日１０回、３０日間、１００人で使ったと仮定する（３００００問）
   １回で入力１０トークン、出力１２２トークン。１Mトークンあたり入力が0.3$,出力が2.5＄なので、合計は9.24$
  
   
- AI ツールを使った箇所と、自分で確かめた範囲：
  AIツール使ってない
  
- 気づき・疑問：


## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：済 / 後で行う（予定の時期：　　）
- `terraform destroy` の最後の行：
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
