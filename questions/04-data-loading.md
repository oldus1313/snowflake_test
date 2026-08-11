# ドメイン4：データロードと接続性（約18%・全36問）

> COPY INTO のオプションと Snowpipe 系の使い分けが中心です。数値（64日 / 14日 / 100〜250MB / 16MB）は確実に押さえてください。

---

## 4-1. バルクロード（COPY INTO）

**Q1.** ステージ上のファイルをテーブルにバルクロードするコマンドはどれか。

- A. `INSERT INTO ... SELECT FROM @stage`
- B. `COPY INTO <table> FROM @stage`
- C. `LOAD DATA INFILE`
- D. `BULK INSERT`

<details><summary>解答を見る</summary>

**正解: B**

`COPY INTO <table>` がバルクロード。`COPY INTO <location>` はアンロード（方向が逆）なので混同しないこと。
</details>

**Q2.** COPY コマンドが「どのファイルを既にロードしたか」を記録するメタデータの保持期間はどれか。

- A. 14 日
- B. 30 日
- C. 64 日
- D. 90 日

<details><summary>解答を見る</summary>

**正解: C**

COPY のロード履歴メタデータは **64 日**。Snowpipe は **14 日**。この 2 つの数字の混同が頻出のひっかけ。
</details>

**Q3.** バルクロードにおける `ON_ERROR` のデフォルト値はどれか。

- A. `CONTINUE`
- B. `SKIP_FILE`
- C. `ABORT_STATEMENT`
- D. `SKIP_FILE_10%`

<details><summary>解答を見る</summary>

**正解: C**

バルク COPY の既定は `ABORT_STATEMENT`（1 件でもエラーがあれば全体を中止）。一方 **Snowpipe の既定は `SKIP_FILE`**。
</details>

**Q4.** 実際にはロードせずにファイルの検証だけを行いたい。使うべきオプションはどれか。

- A. `VALIDATION_MODE`
- B. `DRY_RUN = TRUE`
- C. `ON_ERROR = CONTINUE`
- D. `PURGE = FALSE`

<details><summary>解答を見る</summary>

**正解: A**

`VALIDATION_MODE = RETURN_ERRORS`（または `RETURN_n_ROWS` / `RETURN_ALL_ERRORS`）。**データはロードされない**点が重要。`DRY_RUN` は存在しない。
</details>

**Q5.** 既にロード済みのファイルを、メタデータを無視して強制的に再ロードするオプションはどれか。

- A. `FORCE = TRUE`
- B. `PURGE = TRUE`
- C. `OVERWRITE = TRUE`
- D. `ON_ERROR = CONTINUE`

<details><summary>解答を見る</summary>

**正解: A**

`FORCE = TRUE` はロード履歴を無視するため、**重複データの原因**になる。試験では「重複が発生した理由」として問われることがある。
</details>

**Q6.** ロード成功後にステージ上のファイルを自動的に削除するオプションはどれか。

- A. `PURGE = TRUE`
- B. `FORCE = TRUE`
- C. `DELETE = TRUE`
- D. `TRUNCATE = TRUE`

<details><summary>解答を見る</summary>

**正解: A**

`PURGE = TRUE`。ベストエフォートであり、削除に失敗してもエラーにはならない。
</details>

**Q7.** ロードに推奨されるファイルサイズはどれか。

- A. 圧縮後 1〜5 MB
- B. 圧縮後 100〜250 MB
- C. 圧縮後 1〜2 GB
- D. 非圧縮 500 MB〜1 GB

<details><summary>解答を見る</summary>

**正解: B**

圧縮後 100〜250 MB 程度が推奨。小さすぎるとオーバーヘッドが大きく、大きすぎると並列化が効かない。
</details>

**Q8.** ロード処理を高速化する方法として正しいものはどれか。（Select TWO）

- A. ファイルを推奨サイズに分割して並列度を上げる
- B. ウェアハウスのサイズを上げる
- C. `ON_ERROR = CONTINUE` を指定する
- D. Time Travel の保持期間を長くする

<details><summary>解答を見る</summary>

**正解: A, B**

COPY の並列度はウェアハウスのスレッド数とファイル数の両方に依存する。エラー処理オプションや Time Travel はロード速度と無関係。
</details>

**Q9.** ロード時に実行できる変換として正しいものはどれか。（Select TWO）

- A. 列の並べ替えや省略
- B. キャストや簡単な式の適用
- C. 複数テーブルの JOIN
- D. `GROUP BY` による集計

<details><summary>解答を見る</summary>

**正解: A, B**

`COPY INTO ... FROM (SELECT $1, $2::NUMBER FROM @stage)` の形で、列の並べ替え・省略・キャスト・単純な式は可能。JOIN や集計、`ORDER BY` は不可。
</details>

**Q10.** 半構造化ファイルの項目名とテーブルの列名で自動的にマッピングしたい。使うオプションはどれか。

- A. `MATCH_BY_COLUMN_NAME`
- B. `AUTO_MAP = TRUE`
- C. `INFER_SCHEMA = TRUE`
- D. `COLUMN_MATCH = AUTO`

<details><summary>解答を見る</summary>

**正解: A**

`MATCH_BY_COLUMN_NAME = CASE_SENSITIVE | CASE_INSENSITIVE | NONE`。なお `INFER_SCHEMA` は関数であり、ステージ上のファイルからスキーマを推定する別の機能。
</details>

**Q11.** ロードでエラーになった行の詳細を確認する関数はどれか。

- A. `VALIDATE`
- B. `SYSTEM$PIPE_STATUS`
- C. `RESULT_SCAN`
- D. `CHECK_JSON`

<details><summary>解答を見る</summary>

**正解: A**

`VALIDATE(table_name, JOB_ID => '...')` で過去の COPY 実行のエラーを確認できる。
</details>

---

## 4-2. ステージとファイル形式

**Q12.** ローカルのファイルを内部ステージにアップロードするコマンドはどれか。

- A. `PUT`
- B. `GET`
- C. `COPY INTO`
- D. `UPLOAD`

<details><summary>解答を見る</summary>

**正解: A**

`PUT` がアップロード、`GET` がダウンロード。**どちらも Snowsight のワークシートからは実行できず**、SnowSQL やドライバ経由で実行する。
</details>

**Q13.** `GET` コマンドについて正しいものはどれか。

- A. 外部ステージからもダウンロードできる
- B. 内部ステージからのみダウンロードできる
- C. テーブルから直接ダウンロードできる
- D. クエリ結果を直接ダウンロードできる

<details><summary>解答を見る</summary>

**正解: B**

`GET` は内部ステージ専用。外部ステージのファイルはクラウドプロバイダのツールで取得する。
</details>

**Q14.** 内部ステージにアップロードされたファイルについて正しいものはどれか。

- A. 自動的に圧縮・暗号化される
- B. 暗号化されない
- C. ユーザーが手動で暗号化する必要がある
- D. 圧縮のみ行われ暗号化はされない

<details><summary>解答を見る</summary>

**正解: A**

`PUT` はデフォルトで gzip 圧縮し、内部ステージ上のファイルは常に暗号化される。
</details>

**Q15.** ファイル形式（File Format）オブジェクトを使う利点はどれか。

- A. 複数の COPY 文で同じ形式定義を再利用できる
- B. ロード速度が上がる
- C. ストレージコストが下がる
- D. Time Travel が有効になる

<details><summary>解答を見る</summary>

**正解: A**

名前付きファイル形式は再利用可能で、ステージやテーブルに関連付けることもできる。
</details>

**Q16.** ロードでサポートされる半構造化ファイル形式はどれか。（Select THREE）

- A. JSON
- B. Avro
- C. Parquet
- D. YAML

<details><summary>解答を見る</summary>

**正解: A, B, C**

JSON / Avro / ORC / Parquet / XML がサポートされる。YAML はサポートされない。
</details>

**Q17.** アンロード（`COPY INTO <location>`）でサポートされるファイル形式はどれか。（Select THREE）

- A. CSV
- B. JSON
- C. Parquet
- D. Avro

<details><summary>解答を見る</summary>

**正解: A, B, C**

アンロードで対応するのは CSV / JSON / Parquet の 3 つのみ。ロードとアンロードで対応形式が異なる点が頻出のひっかけ。
</details>

**Q18.** アンロード時のデフォルトの最大ファイルサイズはどれか。

- A. 16 MB
- B. 100 MB
- C. 250 MB
- D. 5 GB

<details><summary>解答を見る</summary>

**正解: A**

デフォルト `MAX_FILE_SIZE` は 16 MB。1 ファイルにまとめたい場合は `SINGLE = TRUE` を指定する（この場合サイズ上限に注意）。
</details>

---

## 4-3. Snowpipe と継続的ロード

**Q19.** Snowpipe の特徴として正しいものはどれか。（Select TWO）

- A. サーバーレスのコンピュートを使用する
- B. ユーザーが指定した仮想ウェアハウスを使用する
- C. クラウドストレージのイベント通知で自動起動できる
- D. バッチ処理専用でリアルタイム性はない

<details><summary>解答を見る</summary>

**正解: A, C**

Snowpipe は Snowflake 管理のサーバーレスリソースで動作し、S3 イベント通知などで自動取り込み（auto-ingest）できる。REST API による起動も可能。
</details>

**Q20.** Snowpipe のロード履歴メタデータの保持期間はどれか。

- A. 14 日
- B. 30 日
- C. 64 日
- D. 90 日

<details><summary>解答を見る</summary>

**正解: A**

Snowpipe は 14 日。COPY は 64 日。
</details>

**Q21.** Snowpipe の課金に含まれるものはどれか。（Select TWO）

- A. サーバーレスコンピュートの使用量
- B. ファイル数に応じたオーバーヘッド（1,000 ファイルあたり 0.06 クレジット）
- C. ユーザーのウェアハウスのクレジット
- D. ストレージ料金の割増

<details><summary>解答を見る</summary>

**正解: A, B**

Snowpipe はユーザーの WH を使わない。多数の小さなファイルを送るとファイル数オーバーヘッドが効いてコスト効率が悪化する。
</details>

**Q22.** パイプの状態を確認する関数はどれか。

- A. `SYSTEM$PIPE_STATUS`
- B. `SYSTEM$STREAM_HAS_DATA`
- C. `SYSTEM$CLUSTERING_INFORMATION`
- D. `VALIDATE_PIPE_LOAD`

<details><summary>解答を見る</summary>

**正解: A**

`SYSTEM$PIPE_STATUS('<pipe_name>')` がパイプの実行状態や保留ファイル数を返す。エラー確認には `COPY_HISTORY` / `VALIDATE_PIPE_LOAD` も使う。
</details>

**Q23.** Snowpipe Streaming が Snowpipe と異なる点はどれか。

- A. ファイルを介さず行単位で直接書き込む
- B. ユーザーのウェアハウスを使用する
- C. バッチ処理に最適化されている
- D. 外部テーブルにのみ書き込める

<details><summary>解答を見る</summary>

**正解: A**

Snowpipe Streaming はステージ上のファイルを必要とせず、クライアント SDK から行を直接書き込むためレイテンシが小さい。
</details>

**Q24.** IoT デバイスから毎秒大量のイベントを、可能な限り低いレイテンシで Snowflake に取り込みたい。最も適切な方法はどれか。

- A. 1 時間ごとに CSV を作成して COPY INTO
- B. Snowpipe（auto-ingest）
- C. Snowpipe Streaming
- D. 外部テーブル

<details><summary>解答を見る</summary>

**正解: C**

「near real-time」「low latency」「行単位」というキーワードが出たら Snowpipe Streaming。
</details>

**Q25.** Kafka コネクタについて正しいものはどれか。

- A. Kafka トピックのデータを Snowflake のテーブルにロードする
- B. Snowflake のデータを Kafka に送信する
- C. Kafka を Snowflake のウェアハウスとして使う
- D. Kafka のトピックを外部テーブルとして参照する

<details><summary>解答を見る</summary>

**正解: A**

Snowflake Kafka コネクタは Kafka → Snowflake の取り込み方向。内部的に Snowpipe または Snowpipe Streaming を使う。
</details>

---

## 4-4. 外部テーブル・Iceberg

**Q26.** 外部テーブルについて正しいものはどれか。（Select TWO）

- A. 読み取り専用である
- B. データは Snowflake のストレージにコピーされる
- C. クラウドストレージ上のファイルを参照する
- D. `INSERT` で書き込める

<details><summary>解答を見る</summary>

**正解: A, C**

外部テーブルは外部ストレージ上のファイルをメタデータ経由で参照する読み取り専用オブジェクト。データはコピーされない。
</details>

**Q27.** 外部テーブルのクエリ性能を改善する方法として適切なものはどれか。（Select TWO）

- A. パーティション（`PARTITION BY`）を定義する
- B. 外部テーブル上にマテリアライズドビューを作成する
- C. 外部テーブルにクラスタリングキーを設定する
- D. 外部テーブルに INSERT して行数を増やす

<details><summary>解答を見る</summary>

**正解: A, B**

パーティション定義でスキャン範囲を絞り、必要ならマテリアライズドビューで結果を Snowflake 側に保持する。外部テーブルへの書き込みはできない。
</details>

**Q28.** ディレクトリテーブル（Directory Table）の役割はどれか。

- A. ステージ上のファイルのメタデータ（ファイル名・サイズ・更新日時など）をカタログ化する
- B. ステージ上のファイルを自動的にロードする
- C. ステージ上のファイルを暗号化する
- D. ステージを外部テーブルに変換する

<details><summary>解答を見る</summary>

**正解: A**

ディレクトリテーブルはステージに紐づくファイルカタログ。非構造化データ（画像・PDF など）の管理でよく使われる。
</details>

**Q29.** Iceberg テーブルについて正しいものはどれか。

- A. データは常に Snowflake の内部ストレージに保存される
- B. 顧客管理のクラウドストレージ上に Parquet ベースのオープン形式で保存される
- C. 読み取り専用である
- D. Standard Edition では利用できない

<details><summary>解答を見る</summary>

**正解: B**

Iceberg テーブルは顧客所有のストレージに標準的なオープン形式で保存され、他エンジンからもアクセスできる。Snowflake 管理カタログの場合は書き込みも可能。
</details>

---

## 4-5. コネクタ・ドライバ・クライアント

**Q30.** Snowflake が提供するコマンドラインクライアントはどれか。

- A. SnowSQL
- B. SnowCLI Legacy
- C. Snowshell
- D. SnowTerm

<details><summary>解答を見る</summary>

**正解: A**

SnowSQL が CLI クライアント。`PUT` / `GET` の実行にも使われる。
</details>

**Q31.** Snowflake がサポートするドライバ／コネクタはどれか。（Select THREE）

- A. JDBC ドライバ
- B. ODBC ドライバ
- C. Python コネクタ
- D. ODBC 専用の Snowflake ハードウェアアプライアンス

<details><summary>解答を見る</summary>

**正解: A, B, C**

JDBC / ODBC / Python / Node.js / Go / .NET / PHP のドライバ、Spark・Kafka コネクタが提供される。ハードウェアアプライアンスは存在しない。
</details>

**Q32.** Snowflake の SQL REST API の用途として正しいものはどれか。

- A. HTTP 経由で SQL 文を実行し結果を取得する
- B. ファイルをステージにアップロードする
- C. ウェアハウスを物理的に増設する
- D. Snowflake をオンプレミスにデプロイする

<details><summary>解答を見る</summary>

**正解: A**

SQL REST API はドライバをインストールせずに HTTP で SQL を実行できる。
</details>

**Q33.** Snowpark の処理が実行される場所はどれか。

- A. クライアントのローカルマシン
- B. Snowflake の仮想ウェアハウス
- C. クラウドストレージ
- D. Cloud Services 層

<details><summary>解答を見る</summary>

**正解: B**

Snowpark は処理を Snowflake 側にプッシュダウンして仮想ウェアハウスで実行する。データをクライアントに転送しない点が価値。
</details>

---

## 4-6. 総合シナリオ

**Q34.** 毎日 1 回、S3 に置かれた大きなファイル群を確実に取り込みたい。運用負荷とコストのバランスとして最も一般的な方法はどれか。

- A. Snowpipe Streaming
- B. スケジュールされた Task から `COPY INTO` を実行する、または Snowpipe の auto-ingest を使う
- C. 外部テーブルを毎回作り直す
- D. `PUT` で毎日手動アップロードする

<details><summary>解答を見る</summary>

**正解: B**

日次のファイルベースのバッチであれば COPY（Task でスケジュール）か Snowpipe が適切。行単位の低レイテンシ要件がないので Snowpipe Streaming は過剰。
</details>

**Q35.** COPY を再実行したところ同じデータが二重にロードされてしまった。原因として最も可能性が高いものはどれか。

- A. `ON_ERROR = CONTINUE` を指定していた
- B. `FORCE = TRUE` を指定していた
- C. `VALIDATION_MODE` を指定していた
- D. `PURGE = TRUE` を指定していた

<details><summary>解答を見る</summary>

**正解: B**

`FORCE = TRUE` はロード履歴を無視するため重複ロードが起きる。通常は履歴（64 日）により同じファイルはスキップされる。
</details>

**Q36.** データロードに関する記述として**誤っている**ものはどれか。

- A. 内部ステージ上のファイルは常に暗号化される
- B. `VALIDATION_MODE` を指定するとデータがロードされたうえで検証結果が返る
- C. Snowpipe はサーバーレスコンピュートを使用する
- D. アンロードで使える形式は CSV / JSON / Parquet である

<details><summary>解答を見る</summary>

**正解: B**

`VALIDATION_MODE` を指定した場合、**データはロードされない**（検証のみ）。ここを取り違えさせるのが定番のひっかけ。
</details>
