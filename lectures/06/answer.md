# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：
- STEP 2 の [tool call]：
- STEP 3 の [tool call]：
- STEP 4 の [tool call]：
- 気づき・疑問：

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎 
- やったこと：server.tool()(tools.get_lecture_summary)をmcp_server.pyに書き足して、挙動を確認した。
- 結果：

 $ uv run python -m app.mcp_agent --trace "第２回では何を学びますか?"
[server] glossary: コマンドで起動（uv run python -m app.mcp_server）
[server] fetch: コマンドで起動（uvx mcp-server-fetch==2026.11.11 --no-readability-js）
[server] aws: URL に接続（https://knowledge-mcp.global.api.aws）
[model] gemini-3.5-flash-lite
[tools] MCP サーバー（app/mcp_servers.json）
第2回では、**「ファインチューニングとLoRA」**をテーマに学びます。

主な内容は以下の通りです：

1. **事前学習とファインチューニングの違い**
   - ファインチューニングが向く場面・向かない場面（出力形式や口調の調整、新しい事実の追加など）を理解します。
2. **SFT（教師あり微調整）**
   - 入力と望ましい出力のペアを使った学習データの考え方や質の重要性を学びます。
3. **PEFTとLoRA**
   - 全パラメータを更新するのではなく、小さな低ランク行列だけを学習させることでGPUメモリや保存容量を大幅に削減する「LoRA」の仕組みを学びます。
4. **演習（Google Colab）**
   - 小さなモデルを架空のFAQデータでLoRA学習させ、学習前後でJSON形式の遵守率や内容正解率がどう変わるかを体験します。

関連回：第2回

--- trace ---
[tool call]   glossary_get_lecture_summary({'lecture': 2})
[tool return] glossary_get_lecture_summary -> # 第2回 ファインチューニングとLoRA

## この回のねらい

- 事前学習とファインチューニングの違い、ファインチューニングが向く場面と向かない場面を理解する
- LoRAの考え方を理解し、Google Colab上で小さなモデルを…
[usage] 入力 5,964 tokens / 出力 239 tokens / モデル応答 2 回

- 気づき・疑問：
  ツールとしてレクチャーのサマリーを効率的に獲得するツールを読みだしたのだと考えられるが、どういったときにこのツールを使うかについては、AI任せになる可能性があるのかどうかがよくわからなかった。
