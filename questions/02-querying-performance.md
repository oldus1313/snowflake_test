# ドメイン2：クエリ、パフォーマンス、変換（約21%・全42問）

> ドメイン1 と合わせて試験の半分以上を占めます。「単一クエリが遅い」のか「同時実行が詰まっている」のかを切り分ける問題が頻出です。

---

## 2-1. パフォーマンスチューニング

**Q1.** クエリプロファイルで「Bytes spilled to remote storage」が大きい値を示している。何を意味するか。

- A. ネットワーク帯域が不足している
- B. ウェアハウスのメモリとローカルディスクが不足し、リモートストレージに退避している
- C. 結果キャッシュが無効になっている
- D. クラスタリングキーが設定されていない

<details><summary>解答を見る</summary>

**正解: B**

スピルはメモリ不足のサイン。ローカルへのスピルより**リモートへのスピルの方が深刻**。対処はウェアハウスのサイズアップ、またはクエリの見直し（処理データ量の削減）。
</details>

**Q2.** クエリプロファイルで確認すべき、プルーニングの効き具合を示す指標はどれか。

- A. Partitions scanned / Partitions total
- B. Bytes sent over the network
- C. Number of rows returned
- D. Queued overload time

<details><summary>解答を見る</summary>

**正解: A**

スキャンしたパーティション数が総数に近いほどプルーニングが効いていない。クラスタリングキーや WHERE 句の見直しを検討する。
</details>

**Q3.** クエリ履歴で `Queued (overload)` の時間が長い。原因として最も可能性が高いものはどれか。

- A. クエリが複雑すぎる
- B. ウェアハウスの同時実行スロットが埋まっている
- C. データがクラスタリングされていない
- D. 結果キャッシュが使えない

<details><summary>解答を見る</summary>

**正解: B**

キューイングは同時実行性の問題。マルチクラスタウェアハウス（スケールアウト）、あるいはワークロードの分離（別ウェアハウス）で解消する。
</details>

**Q4.** Search Optimization Service が最も効果を発揮するのはどのようなクエリか。

- A. テーブル全体を集計する `GROUP BY` クエリ
- B. 大規模テーブルに対する等値・IN 条件による選択性の高いポイントルックアップ
- C. 複数テーブルを結合する大規模な分析クエリ
- D. 日付範囲での絞り込みクエリ

<details><summary>解答を見る</summary>

**正解: B**

Search Optimization は「針を干し草から探す」タイプの検索に効く。日付などの**範囲**での絞り込みはクラスタリングキーの領域。
</details>

**Q5.** Query Acceleration Service (QAS) の説明として正しいものはどれか。

- A. ウェアハウスのサイズを自動的に変更する
- B. スキャンやフィルタなど一部の処理をサーバーレスのコンピュートリソースにオフロードする
- C. 結果キャッシュの保持期間を延長する
- D. マイクロパーティションを再編成する

<details><summary>解答を見る</summary>

**正解: B**

QAS は外れ値的に重いクエリの一部をサーバーレスリソースへオフロードして高速化する。Enterprise 以上。
</details>

**Q6.** マテリアライズドビューを使うべきケースとして最も適切なものはどれか。

- A. 頻繁に更新される表に対して、毎回異なる複雑な JOIN を実行する
- B. 変更頻度が低い大規模テーブルに対し、同じ集計クエリが繰り返し実行される
- C. 一度きりのアドホック分析
- D. 半構造化データを展開して保存したい

<details><summary>解答を見る</summary>

**正解: B**

MV はベーステーブルの更新に応じて自動保守される（＝更新が多いとコストが増える）。更新が少なく、同じ集計が繰り返されるケースが最適。
</details>

**Q7.** マテリアライズドビューについて正しいものはどれか。

- A. ベーステーブルが更新されると自動的に保守される
- B. ユーザーが手動でリフレッシュする必要がある
- C. 複数のテーブルを JOIN できる
- D. Standard Edition で利用できる

<details><summary>解答を見る</summary>

**正解: A**

自動保守（バックグラウンドのサーバーレス処理でクレジットを消費）。単一テーブルのみ、Enterprise 以上。
</details>

**Q8.** クエリオプティマイザがマテリアライズドビューを利用する条件として正しいものはどれか。

- A. クエリで明示的にマテリアライズドビューを参照する必要がある
- B. ベーステーブルに対するクエリでも、オプティマイザが自動的に書き換えて利用できる
- C. マテリアライズドビューは常に無視される
- D. セキュアビューと組み合わせたときのみ利用される

<details><summary>解答を見る</summary>

**正解: B**

ベーステーブルへのクエリでも、オプティマイザが有効と判断すれば自動的に MV を利用する（クエリの書き換え）。
</details>

**Q9.** 同じウェアハウスで、重い ETL バッチと対話的な BI クエリが競合している。最も適切な対応はどれか。

- A. ウェアハウスのサイズを 2 倍にする
- B. ワークロードごとに別々のウェアハウスを作成する
- C. `STATEMENT_TIMEOUT_IN_SECONDS` を短くする
- D. Time Travel を無効にする

<details><summary>解答を見る</summary>

**正解: B**

Snowflake ではワークロードの分離をウェアハウスの分離で行うのが基本。ストレージは共有されたままで、コンピュートだけを分離できるのが強み。
</details>

**Q10.** `MAX_CONCURRENCY_LEVEL` のデフォルト値はどれか。

- A. 1
- B. 8
- C. 16
- D. 100

<details><summary>解答を見る</summary>

**正解: B**

デフォルト 8。値を下げると 1 クエリあたりに割り当てられるリソースが増えるが、同時実行できるクエリ数は減る。
</details>

**Q11.** `STATEMENT_TIMEOUT_IN_SECONDS` のデフォルト値はどれか。

- A. 300 秒
- B. 3600 秒
- C. 86400 秒
- D. 172800 秒

<details><summary>解答を見る</summary>

**正解: D**

172800 秒＝2 日。暴走クエリのコスト対策として、実務では短く設定することが推奨される。
</details>

**Q12.** 「クエリが遅い」場合の一般的な調査順序として最も適切なものはどれか。

- A. まずウェアハウスを最大サイズに変更する
- B. まずクエリプロファイルでボトルネック（スピル、プルーニング、結合の膨張）を特定する
- C. まずクラスタリングキーを設定する
- D. まず Search Optimization を有効にする

<details><summary>解答を見る</summary>

**正解: B**

原因を特定する前にリソースを増やすのはコストを増やすだけになりやすい。「MOST cost-effective」を問う設問では特にこの考え方が問われる。
</details>

**Q13.** クエリプロファイルで、結合後の行数が入力行数より極端に多くなっている。何が疑われるか。

- A. プルーニング不足
- B. Exploding join（結合キーの重複による行の膨張）
- C. 結果キャッシュの失効
- D. マイクロパーティションの断片化

<details><summary>解答を見る</summary>

**正解: B**

意図しない多対多結合（デカルト積に近い状態）。結合条件の見直しが必要。
</details>

**Q14.** ウェアハウスを頻繁にサスペンド／レジュームすると起こりうる問題はどれか。

- A. 結果キャッシュが失われる
- B. ローカルディスクキャッシュが失われ、再度リモートストレージから読み直す必要がある
- C. メタデータが失われる
- D. Time Travel が無効になる

<details><summary>解答を見る</summary>

**正解: B**

ウェアハウスキャッシュ（ローカル SSD）はサスペンドで消える。加えて起動のたびに最低 60 秒課金される点にも注意。
</details>

---

## 2-2. SQL と半構造化データ

**Q15.** VARIANT 列 `src` の中の JSON `{"customer": {"id": 100}}` から id を取り出す式はどれか。

- A. `src.customer.id`
- B. `src:customer.id`
- C. `src->customer->id`
- D. `src[customer][id]`

<details><summary>解答を見る</summary>

**正解: B**

VARIANT のパス参照はコロン `:` から始め、以降はドット記法またはブラケット記法。型変換は `::`（例：`src:customer.id::NUMBER`）。
</details>

**Q16.** 配列を持つ半構造化データを行に展開する関数はどれか。

- A. `FLATTEN`
- B. `PARSE_JSON`
- C. `OBJECT_CONSTRUCT`
- D. `ARRAY_AGG`

<details><summary>解答を見る</summary>

**正解: A**

`FLATTEN` はテーブル関数で、通常 `LATERAL FLATTEN(input => ...)` の形で使う。返される列には `SEQ` `KEY` `PATH` `INDEX` `VALUE` `THIS` がある。
</details>

**Q17.** 文字列を VARIANT に変換する関数はどれか。

- A. `TO_VARIANT`
- B. `PARSE_JSON`
- C. `TO_JSON`
- D. `CHECK_JSON`

<details><summary>解答を見る</summary>

**正解: B**

`PARSE_JSON` は JSON 文字列を解釈して VARIANT にする。逆に `TO_JSON` は VARIANT を JSON 文字列にする。
</details>

**Q18.** 数十億行のテーブルで、おおよそのユニークユーザー数を高速に求めたい。最も適切な関数はどれか。

- A. `COUNT(DISTINCT user_id)`
- B. `APPROX_COUNT_DISTINCT(user_id)`
- C. `COUNT(user_id)`
- D. `ARRAY_SIZE(ARRAY_AGG(user_id))`

<details><summary>解答を見る</summary>

**正解: B**

`APPROX_COUNT_DISTINCT`（HyperLogLog）は誤差を許容する代わりに大幅に高速。「approximate」「estimate」「概算」というキーワードが出たらこれ。
</details>

**Q19.** テーブルからランダムなサンプルを取得する構文はどれか。

- A. `SELECT * FROM t SAMPLE (10);`
- B. `SELECT * FROM t RANDOM 10;`
- C. `SELECT TOP RANDOM 10 * FROM t;`
- D. `SELECT * FROM t LIMIT RANDOM 10;`

<details><summary>解答を見る</summary>

**正解: A**

`SAMPLE` / `TABLESAMPLE` を使う。`SAMPLE (10)` は約 10% の行を返す（`SAMPLE (10 ROWS)` なら 10 行）。
</details>

**Q20.** 直前に実行したクエリの結果を再利用してさらにクエリするための関数はどれか。

- A. `RESULT_SCAN`
- B. `LAST_QUERY`
- C. `QUERY_HISTORY`
- D. `GET_RESULT`

<details><summary>解答を見る</summary>

**正解: A**

`SELECT * FROM TABLE(RESULT_SCAN(LAST_QUERY_ID()))` の形で使う。`SHOW` コマンドの結果を絞り込むときにもよく使われる。
</details>

**Q21.** Snowflake のトランザクションについて正しいものはどれか。

- A. すべての DML は自動コミットされ、明示的なトランザクションは使えない
- B. `BEGIN` / `COMMIT` / `ROLLBACK` による明示的トランザクションが使える
- C. トランザクションはネストできる
- D. DDL はトランザクションに含めることができる

<details><summary>解答を見る</summary>

**正解: B**

デフォルトは自動コミットだが `BEGIN...COMMIT` で明示的に制御できる。**DDL は暗黙的に現在のトランザクションをコミットする**。トランザクションのネストは不可。
</details>

**Q22.** UDF と ストアドプロシージャの違いとして正しいものはどれか。

- A. UDF は値を返し、SQL 文の中で呼び出せる
- B. ストアドプロシージャは SELECT 文の中で呼び出せる
- C. UDF は DDL / DML を実行できる
- D. 両者に違いはない

<details><summary>解答を見る</summary>

**正解: A**

UDF は式として SQL 内で呼べるが、DDL/DML の実行はできない。ストアドプロシージャは `CALL` で単独実行し、DDL/DML を含む手続き的処理が書ける。
</details>

**Q23.** 1 行の入力に対して複数行を返すユーザー定義関数の種類はどれか。

- A. スカラー UDF
- B. UDTF（User-Defined Table Function）
- C. ストアドプロシージャ
- D. 外部関数

<details><summary>解答を見る</summary>

**正解: B**

UDTF はテーブル関数として `TABLE(...)` 構文で呼び出す。
</details>

**Q24.** UDF を記述できる言語はどれか。（Select THREE）

- A. SQL
- B. JavaScript
- C. Python
- D. Ruby

<details><summary>解答を見る</summary>

**正解: A, B, C**

SQL / JavaScript / Python / Java / Scala がサポートされる。Ruby はサポートされない。
</details>

---

## 2-3. Stream / Task / Dynamic Table

**Q25.** Stream の役割として正しいものはどれか。

- A. テーブルに対する変更（挿入・更新・削除）を追跡する
- B. データを外部にストリーミング出力する
- C. クエリ結果をキャッシュする
- D. ファイルを自動でロードする

<details><summary>解答を見る</summary>

**正解: A**

Stream は CDC オブジェクト。オフセットを保持し、消費（DML のソースとして利用）するとオフセットが進む。
</details>

**Q26.** Stream の種類として存在するものはどれか。（Select TWO）

- A. Standard（デルタ）
- B. Append-only
- C. Delete-only
- D. Merge-only

<details><summary>解答を見る</summary>

**正解: A, B**

Standard（挿入・更新・削除すべてを追跡）、Append-only（挿入のみ）、Insert-only（外部テーブル用）の 3 種。Delete-only / Merge-only は存在しない。
</details>

**Q27.** Stream が「stale（陳腐化）」になるのはどのような場合か。

- A. 一定期間消費されず、オフセットがテーブルの Time Travel 保持期間を超えた場合
- B. ウェアハウスがサスペンドされた場合
- C. 結果キャッシュが失効した場合
- D. テーブルがクラスタリングされた場合

<details><summary>解答を見る</summary>

**正解: A**

Stream はテーブルの Time Travel を利用して変更を追跡するため、保持期間を超えると読み取れなくなる（stale）。定期的に消費するか、保持期間を長くする必要がある。
</details>

**Q28.** Task について正しいものはどれか。（Select TWO）

- A. CRON 式または一定間隔でスケジュール実行できる
- B. ユーザー管理のウェアハウス、またはサーバーレスコンピュートで実行できる
- C. 1 つの Task に複数の親 Task を持たせることはできない
- D. Task は必ず Stream と組み合わせる必要がある

<details><summary>解答を見る</summary>

**正解: A, B**

Task は DAG を構成でき、複数の親を持てる（後続 Task）。Stream との組み合わせは一般的だが必須ではない。
</details>

**Q29.** Stream に新しいデータがあるかを Task の実行条件にするために使う関数はどれか。

- A. `SYSTEM$STREAM_HAS_DATA`
- B. `SYSTEM$PIPE_STATUS`
- C. `SYSTEM$TASK_STATUS`
- D. `STREAM_COUNT`

<details><summary>解答を見る</summary>

**正解: A**

`WHEN SYSTEM$STREAM_HAS_DATA('my_stream')` を Task に付けることで、変更がないときの無駄な実行（＝クレジット消費）を防げる。
</details>

**Q30.** Dynamic Table の `TARGET_LAG` が意味するものはどれか。

- A. クエリのタイムアウト時間
- B. ベーステーブルに対してどれだけデータが古くなることを許容するかという鮮度目標
- C. ウェアハウスの自動サスペンド時間
- D. Time Travel の保持期間

<details><summary>解答を見る</summary>

**正解: B**

`TARGET_LAG` は鮮度の目標値。Snowflake がこの目標を満たすようにリフレッシュのスケジュールを自動的に決める。短くするほどコストが上がる。
</details>

**Q31.** 複数の変換ステップからなるパイプラインを、最小の運用負荷で構築したい。最も適切なものはどれか。

- A. 手動で毎日 SQL を実行する
- B. Dynamic Table をチェーンさせる
- C. 外部テーブルを使う
- D. マテリアライズドビューを JOIN する

<details><summary>解答を見る</summary>

**正解: B**

Dynamic Table は依存関係を自動的に解決し、DAG として連鎖させられる。「LEAST operational overhead」というキーワードが出たら自動化機能を選ぶ。
</details>

---

## 2-4. メタデータとモニタリング

**Q32.** 過去 1 年間のクエリ履歴を調べたい。適切なのはどれか。

- A. `INFORMATION_SCHEMA.QUERY_HISTORY`
- B. `SNOWFLAKE.ACCOUNT_USAGE.QUERY_HISTORY`
- C. `SHOW QUERIES`
- D. `RESULT_SCAN`

<details><summary>解答を見る</summary>

**正解: B**

`ACCOUNT_USAGE` は 365 日保持。`INFORMATION_SCHEMA` は 7 日〜6 ヶ月と保持期間が短い。
</details>

**Q33.** `ACCOUNT_USAGE` ビューの特徴として正しいものはどれか。（Select TWO）

- A. データの反映に 45 分〜3 時間の遅延がある
- B. 削除されたオブジェクトの情報も含まれる
- C. 遅延なくリアルタイムに反映される
- D. 削除されたオブジェクトは含まれない

<details><summary>解答を見る</summary>

**正解: A, B**

`ACCOUNT_USAGE` は遅延あり・削除済みを含む・365 日保持。`INFORMATION_SCHEMA` は遅延なし・削除済みを含まない・保持期間が短い。この対比は頻出。
</details>

**Q34.** `INFORMATION_SCHEMA` について正しいものはどれか。

- A. `SNOWFLAKE` データベースの中にある
- B. 各データベースの中に自動的に作成される
- C. ACCOUNTADMIN のみが参照できる
- D. 履歴データを 365 日保持する

<details><summary>解答を見る</summary>

**正解: B**

`INFORMATION_SCHEMA` は各データベース内に自動作成されるスキーマ。`ACCOUNT_USAGE` は共有データベース `SNOWFLAKE` 内のスキーマ。
</details>

**Q35.** どのクエリがどれだけコストを消費したかを確認するために有用なビューはどれか。

- A. `WAREHOUSE_METERING_HISTORY`
- B. `LOAD_HISTORY`
- C. `GRANTS_TO_ROLES`
- D. `TABLES`

<details><summary>解答を見る</summary>

**正解: A**

`ACCOUNT_USAGE.WAREHOUSE_METERING_HISTORY` でウェアハウスごとのクレジット消費を確認できる。クエリ単位の分析は `QUERY_HISTORY` と組み合わせる。
</details>

---

## 2-5. 総合シナリオ

**Q36.** 毎朝 9 時に同じダッシュボードクエリが多数実行されるが、データは夜間バッチで 1 回しか更新されない。コストを最小化する方法として最も適切なものはどれか。

- A. ウェアハウスのサイズを大きくする
- B. クエリ結果キャッシュが効くようにクエリを完全に同一の文字列にする
- C. マルチクラスタウェアハウスを有効にする
- D. Time Travel を無効にする

<details><summary>解答を見る</summary>

**正解: B**

データが変わっておらず同一クエリであれば結果キャッシュが効き、ウェアハウスを起動せずに返せるため**コンピュートコストがゼロ**になる。
</details>

**Q37.** 大規模テーブルに対する `WHERE event_date BETWEEN ... AND ...` のクエリが遅い。最も適切な対応はどれか。

- A. `event_date` にクラスタリングキーを設定する
- B. Search Optimization を有効にする
- C. セキュアビューを作成する
- D. `AUTO_SUSPEND` を延長する

<details><summary>解答を見る</summary>

**正解: A**

範囲検索でのプルーニング改善はクラスタリングキーの役割。等値・IN のポイントルックアップなら Search Optimization。
</details>

**Q38.** ウェアハウスが夜間に起動しっぱなしでコストが膨らんでいる。最も直接的な対策はどれか。

- A. `AUTO_SUSPEND` を適切な値に設定する
- B. ウェアハウスのサイズを小さくする
- C. リソースモニターでストレージを制限する
- D. クラスタリングキーを削除する

<details><summary>解答を見る</summary>

**正解: A**

`AUTO_SUSPEND`（および `AUTO_RESUME`）でアイドル時のクレジット消費を止める。リソースモニターは併用すると効果的だがストレージは対象外。
</details>

**Q39.** 開発チームに本番と同じ大規模データセットを提供したいが、ストレージコストは増やしたくない。最も適切な方法はどれか。

- A. `CREATE TABLE ... AS SELECT` でコピーする
- B. Zero-copy Clone を作成する
- C. データをアンロードして再ロードする
- D. マテリアライズドビューを作成する

<details><summary>解答を見る</summary>

**正解: B**

Zero-copy Clone は作成時に追加ストレージを消費せず、書き込み可能な独立コピーが即座に手に入る。
</details>

**Q40.** 特定のクエリが暴走して大量のクレジットを消費するのを防ぎたい。最も適切なパラメータはどれか。

- A. `STATEMENT_TIMEOUT_IN_SECONDS`
- B. `DATA_RETENTION_TIME_IN_DAYS`
- C. `MAX_CONCURRENCY_LEVEL`
- D. `AUTO_SUSPEND`

<details><summary>解答を見る</summary>

**正解: A**

指定秒数を超えたステートメントは自動的にキャンセルされる。アカウント・ユーザー・ウェアハウス・セッションの各レベルで設定できる。
</details>

**Q41.** クエリ結果キャッシュが使われない原因になりうるものはどれか。（Select TWO）

- A. クエリに `CURRENT_TIMESTAMP()` が含まれている
- B. 参照テーブルのデータが更新された
- C. 実行するユーザーが前回と異なる
- D. 使用するウェアハウスが前回と異なる

<details><summary>解答を見る</summary>

**正解: A, B**

非決定的関数を含む場合とデータが変わった場合は使われない。ユーザーやウェアハウスが違っても、権限が十分なら結果キャッシュは共有される。
</details>

**Q42.** 「クエリのパフォーマンスを改善するために、まず検討すべきこと」として Snowflake が推奨するアプローチはどれか。

- A. すべてのテーブルにクラスタリングキーを設定する
- B. 常に最大サイズのウェアハウスを使う
- C. クエリプロファイルで実際のボトルネックを特定してから対処する
- D. Search Optimization をすべてのテーブルで有効にする

<details><summary>解答を見る</summary>

**正解: C**

A・B・D はいずれも「絶対語＋チューニング領域」の組み合わせで、典型的な誤答パターン。まず計測してから対処するのが正解。
</details>
