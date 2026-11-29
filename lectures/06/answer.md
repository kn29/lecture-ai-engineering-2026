# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：
  - aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Amazon S3 バージョニング 概要'})
  - aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Using versioning in S3 buckets'})
- 気づき・疑問：
  - 気づき
    - MCP サーバーのツールはサーバー名を接頭辞として持つため、通常の関数登録と同じ形式でモデルに渡されながら、サーバー間でツール名を区別できることが分かった。
    - STEP 3ではコマンドで取得・起動するサーバーを設定に加えるだけでツールが利用でき、STEP 4ではURLに接続するだけでAWSのツールが利用できた。
  - 疑問
    - 今回使ったAWS Knowledge MCP以外にも、AWSで使えるMCPサーバーはあるのか。
  - 調べた結果
    - AWS APIやCDK、個別のAWSサービスを扱うMCPサーバーもある。AWSリソースを操作するものはAWS認証情報やIAM権限が関係するため、提供元・必要な権限・実行内容を確認して使う必要がある。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：実装
- やったこと：`app/mcp_server.py` で `tools.make_quiz` をMCPツールとして公開し、「第99回のクイズを作って」と質問してトレースを確認した。
- 結果：ツール一覧に `glossary_make_quiz` が追加された。トレースでは `glossary_make_quiz({'lecture': 99})` が呼ばれ、`[tool return]` に「第99回の用語が用語集に見つかりませんでした。」と表示された。モデルはその結果を使い、第99回は用語集に登録されていないと回答した。関連するMCPサーバーテストは6件通過した。最初の全テストでは `app/agent.py` に登録されていないツールを期待する5件が失敗したため、既存機能を `search_materials` と共存させて復元した。修正後は `uv run pytest -q` で37件すべて通過した。
- 気づき・疑問：範囲外の入力でも、ツールが説明文を `return` で返すと `[tool return]` としてモデルに渡り、モデルが利用者向けの回答を作れることが分かった。

## 修正対応

### 発端：宿題「実装」後のテスト失敗

`make_quiz` をMCPサーバーに登録したあと、関連する `tests/test_mcp_server.py` は6件通過した一方、全体の `uv run pytest -q` は30件通過・5件失敗だった。失敗したのは次の `tests/test_agent.py` のテストで、いずれも `TestModel was configured to call unknown tool ...` となっていた。

- `test_glossary_result_reaches_the_model`：`search_glossary` がエージェントに登録されていない
- `test_learning_log_context_is_registered`：`get_learning_log_context` が登録されていない
- `test_main_asks_cli_approval_when_model_returns_text_instead_of_save_tool`：学習記録作成後のCLI承認・保存の流れが動作しない
- `test_learning_log_is_saved_only_after_approval`：承認対象の `save_learning_log` が登録されていない
- `test_learning_log_is_not_saved_when_approval_is_denied`：同じく保存ツールの承認フローを実行できない

最初は、現行の `app/agent.py` の仕様に合わせて古いテストを更新するべきか、過去の機能を実装に戻すべきかを調べた。

### 判断に使った背景情報

- 現在の `app/agent.py` では `search_materials` だけが有効なツールとして登録されており、用語集・講義要約・クイズ・学習記録の登録とCLIの承認処理はコメントアウトされていた。一方、それらの関数は `app/tools.py` に残っていた。
- `tests/test_agent.py` には過去の各ツールの利用や、学習記録を承認後にのみ保存する動作を確認するテストが残っていた。つまり、テストはコードに実装されていない機能を要求していた。
- `lectures/03/problem.md` は用語集検索・講義要約・クイズをエージェントに登録する演習と、`requires_approval=True` を使う学習記録保存の宿題を説明している。`lectures/03/answer.md` にも、承認後だけ保存する実装と確認結果が記録されている。
- `lectures/04/problem.md` は第3回のエージェントの指示文を基に回答を評価する課題であり、過去の機能をなくす指示は見当たらなかった。
- `lectures/05/problem.md` は第3回の「モデル＋ループ＋ツール」の形を使い、講義資料の取得方法を検索・Tree・Graphなどに発展させる課題だった。既存の用語集や承認機能を削除する指示はなかった。`lectures/01` と `lectures/02` は主に素のLLMとLoRAの課題で、今回のエージェント機能の判断には直接関係しなかった。
- その後、コメントアウトはコンフリクトを解消するためで、機能を停止する意図はなかったことが確認できた。

この経緯と課題の連続性を踏まえ、テストを削ったり期待を弱めたりするのではなく、過去の機能を `search_materials` と共存させて復元する方針にした。宿題の `make_quiz` MCP登録とは別に、`app.agent` 自体の機能継続性を直す対応である。

### 実施した修正

- `app/agent.py` の指示文を統合した。講義資料の根拠には引き続き `search_materials` を使い、講座用語には `search_glossary`、回の要点には `get_lecture_summary`、確認問題には `make_quiz` を使うようにした。学習記録では `get_learning_log_context` で回答を確認し、保存時は `save_learning_log` を使うよう明記した。
- エージェントに `search_glossary`、`get_lecture_summary`、`make_quiz`、`get_learning_log_context`、`save_learning_log` を再登録し、既存の `search_materials` も維持した。モデルが承認待ちの `DeferredToolRequests` を返せるよう、出力型にも追加した。
- CLIで承認待ちが返った場合、ツール名と引数を表示して利用者に確認し、承認・拒否の結果と会話履歴を使ってエージェントを再開する処理を戻した。`save_learning_log` は引き続き `requires_approval=True` のため、承認前にファイル保存は実行されない。
- 標準入力が閉じていて承認を確認できない場合は、承認を拒否するようにした。また、保存ツールの呼び出しを利用者が拒否した場合、自然文出力を保存する別経路の確認を重ねて出さないようにした。モデルが保存ツールを呼ばず文章だけを返した場合の従来のフォールバックも、明示的な保存依頼に限り、内容を表示して別途承認を得てから保存する。
- `tests/test_agent.py` に、`search_materials` と復元したツールが共に公開されること、入力が閉じた場合に保存しないこと、保存ツールの拒否後に別経路から再度保存を促さないことを確認するテストを追加した。

### 修正後の確認結果

- `uv run python -m app.agent --list-tools` で6つのツール（5つの復元ツールと `search_materials`）が表示された。APIキーを使わずに一覧を確認できた。
- 承認拒否・標準入力終了時にファイルが作られないことを含む `tests/test_agent.py` のテストが通過した。
- 全テストを再実行し、`uv run pytest -q` は **37件すべて通過**した。
- Pylanceの `app/agent.py` 診断は0件で、Python構文エラーもなく、`git diff --check` も通過した。
