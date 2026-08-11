# ドメイン1：Snowflake AI Data Cloud の機能とアーキテクチャ（約31%・全60問）

> 最も配点が大きいドメインです。3層アーキテクチャ、マイクロパーティション、ウェアハウス、ストレージ（Time Travel / Fail-safe / クローン）を確実に取ってください。

---

## 1-1. アーキテクチャの基礎

**Q1.** Snowflake のアーキテクチャを構成する 3 つの層はどれか。（Select THREE）

- A. Database Storage
- B. Query Processing
- C. Cloud Services
- D. Data Ingestion Layer

<details><summary>解答を見る</summary>

**正解: A, B, C**

Snowflake は Database Storage（ストレージ）、Query Processing（仮想ウェアハウス）、Cloud Services（認証・メタデータ・最適化）の 3 層構成。「Data Ingestion Layer」という層は存在しない典型的な造語ディストラクタ。
</details>

**Q2.** 認証、メタデータ管理、クエリの最適化、アクセス制御を担当するのはどの層か。

- A. Database Storage
- B. Query Processing
- C. Cloud Services
- D. Virtual Warehouse

<details><summary>解答を見る</summary>

**正解: C**

Cloud Services 層は「Snowflake の頭脳」にあたり、認証・インフラ管理・メタデータ管理・クエリのパースと最適化・アクセス制御を担当する。
</details>

**Q3.** Cloud Services 層の課金について正しいものはどれか。

- A. 常に無料である
- B. 1 日の仮想ウェアハウスのクレジット消費量の 10% を超えた分だけ課金される
- C. ストレージ料金に含まれる
- D. 仮想ウェアハウスと同じ単価で常に課金される

<details><summary>解答を見る</summary>

**正解: B**

Cloud Services の消費が日次の WH クレジット消費の 10% 以内であれば無料。超過分のみ課金される。「常に無料」は言い過ぎで誤り。
</details>

**Q4.** Snowflake のアーキテクチャの説明として最も適切なものはどれか。

- A. 純粋な Shared-Disk アーキテクチャ
- B. 純粋な Shared-Nothing アーキテクチャ
- C. Shared-Disk と Shared-Nothing のハイブリッド
- D. 単一ノードのモノリシックアーキテクチャ

<details><summary>解答を見る</summary>

**正解: C**

集中管理された永続ストレージ（Shared-Disk 的）に対し、MPP コンピュートクラスタがローカルにデータをキャッシュして処理する（Shared-Nothing 的）ハイブリッド構成。
</details>

**Q5.** Snowflake が実行可能なクラウドプラットフォームはどれか。（Select THREE）

- A. Amazon Web Services (AWS)
- B. Microsoft Azure
- C. Google Cloud Platform (GCP)
- D. Oracle Cloud Infrastructure (OCI)

<details><summary>解答を見る</summary>

**正解: A, B, C**

AWS / Azure / GCP の 3 つ。OCI やオンプレミスへのデプロイはサポートされない。
</details>

**Q6.** Snowflake の提供形態として正しいものはどれか。

- A. オンプレミスにインストール可能なソフトウェア
- B. 顧客の VPC 内にデプロイするアプライアンス
- C. SaaS（Software as a Service）
- D. コンテナイメージとして配布される PaaS

<details><summary>解答を見る</summary>

**正解: C**

Snowflake は完全な SaaS であり、インストールも管理も不要。ハードウェアやソフトウェアの選定・構成・保守はすべて Snowflake 側が行う。
</details>

**Q7.** Snowflake のオブジェクト階層として正しい順序はどれか。

- A. Organization → Account → Database → Schema → Table
- B. Account → Organization → Database → Schema → Table
- C. Organization → Database → Account → Schema → Table
- D. Account → Database → Table → Schema

<details><summary>解答を見る</summary>

**正解: A**

Organization が複数の Account を束ね、Account の下に Database、その下に Schema、さらにその下にテーブルやビューなどのスキーマオブジェクトが入る。
</details>

**Q8.** 新しいデータベースを作成したとき、自動的に作成されるスキーマはどれか。（Select TWO）

- A. PUBLIC
- B. INFORMATION_SCHEMA
- C. ACCOUNT_USAGE
- D. SNOWFLAKE

<details><summary>解答を見る</summary>

**正解: A, B**

各データベースには `PUBLIC` スキーマと `INFORMATION_SCHEMA` が自動作成される。`ACCOUNT_USAGE` は共有データベース `SNOWFLAKE` 内のスキーマであり、各 DB には作られない。
</details>

**Q9.** Snowflake のエディションのうち、Tri-Secret Secure を利用できる最低エディションはどれか。

- A. Standard
- B. Enterprise
- C. Business Critical
- D. Virtual Private Snowflake

<details><summary>解答を見る</summary>

**正解: C**

Tri-Secret Secure（顧客管理キーと Snowflake 管理キーの複合マスターキー）は Business Critical 以上。PrivateLink や HIPAA / PCI 対応も同じく Business Critical 以上。
</details>

**Q10.** マテリアライズドビューと Search Optimization Service を利用するために必要な最低エディションはどれか。

- A. Standard
- B. Enterprise
- C. Business Critical
- D. VPS

<details><summary>解答を見る</summary>

**正解: B**

マテリアライズドビュー、Search Optimization、Query Acceleration、マルチクラスタ WH、Time Travel 90 日、列レベルセキュリティはいずれも Enterprise 以上。
</details>

**Q11.** 完全に分離された Snowflake 環境（専用のメタデータストアを含む）を必要とする金融機関に適したエディションはどれか。

- A. Standard
- B. Enterprise
- C. Business Critical
- D. Virtual Private Snowflake (VPS)

<details><summary>解答を見る</summary>

**正解: D**

VPS は他の Snowflake アカウントから完全に分離された環境を提供する最上位エディション。
</details>

**Q12.** Snowflake のリリースについて正しいものはどれか。

- A. 年 2 回のメジャーリリースのみ
- B. 週次でリリースされ、顧客側でのダウンタイムは発生しない
- C. 顧客がアップグレード時期を任意に選べる
- D. 四半期ごとに顧客がインストール作業を行う

<details><summary>解答を見る</summary>

**正解: B**

Snowflake は週次でリリースを行い、透過的に適用されるためダウンタイムは不要。動作変更（Behavior Change）は バンドルとして段階的に有効化され、一定期間はテスト可能。
</details>

---

## 1-2. 仮想ウェアハウス

**Q13.** X-Small の仮想ウェアハウスは 1 時間あたり何クレジットを消費するか。

- A. 0.5
- B. 1
- C. 2
- D. 4

<details><summary>解答を見る</summary>

**正解: B**

X-Small = 1 クレジット/時。以降サイズが 1 段上がるごとに倍（S=2, M=4, L=8, XL=16, 2XL=32 …）。
</details>

**Q14.** 仮想ウェアハウスの課金方式として正しいものはどれか。

- A. 分単位で課金され、最低 10 分
- B. 秒単位で課金され、起動・再開時に最低 60 秒
- C. 時間単位で切り上げ課金
- D. 実行されたクエリ数に応じた課金

<details><summary>解答を見る</summary>

**正解: B**

秒単位課金だが、起動または再開のたびに最低 60 秒分が課金される。頻繁な起動・停止の繰り返しは非効率になり得る。
</details>

**Q15.** 単一の複雑なクエリが遅く、クエリプロファイルでリモートストレージへのスピルが確認された。最も適切な対応はどれか。

- A. マルチクラスタウェアハウスの最大クラスタ数を増やす
- B. ウェアハウスのサイズを大きくする（スケールアップ）
- C. `AUTO_SUSPEND` を短くする
- D. スケーリングポリシーを Economy に変更する

<details><summary>解答を見る</summary>

**正解: B**

スピルはメモリ／ローカルディスク不足のサイン。**単一クエリの性能**問題はスケールアップで解決する。マルチクラスタ（スケールアウト）は同時実行性の問題にのみ効く。
</details>

**Q16.** 多数のユーザーが同時にクエリを投げており、クエリがキューイングしている。最も適切な対応はどれか。

- A. ウェアハウスのサイズを X-Small から 4X-Large に変更する
- B. マルチクラスタウェアハウスを有効にして最大クラスタ数を増やす（スケールアウト）
- C. マテリアライズドビューを作成する
- D. Time Travel の保持期間を短くする

<details><summary>解答を見る</summary>

**正解: B**

キューイング＝**同時実行性**の問題なのでスケールアウト。個々のクエリが遅いわけではないのでサイズ変更は的外れ。
</details>

**Q17.** マルチクラスタウェアハウスを利用できる最低エディションはどれか。

- A. Standard
- B. Enterprise
- C. Business Critical
- D. すべてのエディションで利用可能

<details><summary>解答を見る</summary>

**正解: B**

Enterprise 以上。「Standard でマルチクラスタ」は頻出のディストラクタ。
</details>

**Q18.** マルチクラスタウェアハウスで `MIN_CLUSTER_COUNT = 3`、`MAX_CLUSTER_COUNT = 3` と設定した場合のモードはどれか。

- A. Auto-scale モード
- B. Maximized モード
- C. Economy モード
- D. Standard モード

<details><summary>解答を見る</summary>

**正解: B**

MIN と MAX が同じ値なら **Maximized** モードで、起動中は常に全クラスタが稼働する。MIN < MAX なら Auto-scale モード。なお Standard / Economy は**スケーリングポリシー**の名前であってモードではない。
</details>

**Q19.** スケーリングポリシー `ECONOMY` の特徴として正しいものはどれか。

- A. キューイングを最小化するため、積極的にクラスタを起動する
- B. クレジットを節約するため、クラスタの起動を保守的に行う
- C. クラスタを一切追加しない
- D. ウェアハウスのサイズを自動で変更する

<details><summary>解答を見る</summary>

**正解: B**

`STANDARD`（既定）はキューイング最小化を優先して即座にクラスタを起動、`ECONOMY` はクレジット節約を優先して起動を遅らせる（＝多少のキューイングを許容する）。
</details>

**Q20.** `AUTO_SUSPEND` のデフォルト値（SQL でウェアハウスを作成した場合）はどれか。

- A. 60 秒
- B. 300 秒
- C. 600 秒
- D. 3600 秒

<details><summary>解答を見る</summary>

**正解: C**

`CREATE WAREHOUSE` のデフォルトは 600 秒（10 分）。短くしすぎるとウェアハウスキャッシュが失われて再読み込みのコストがかかる点にも注意。
</details>

**Q21.** ウェアハウスのサイズを変更したとき、その効果はいつから現れるか。

- A. 実行中のクエリを含むすべてのクエリに即座に適用される
- B. 変更後に実行される（またはキューに入っている）クエリから適用される
- C. ウェアハウスを再起動するまで適用されない
- D. 次の週次リリースまで適用されない

<details><summary>解答を見る</summary>

**正解: B**

実行中のクエリは元のサイズで完了する。サイズ変更は次に実行されるクエリから有効になる。
</details>

**Q22.** リソースモニターについて正しいものはどれか。（Select TWO）

- A. アカウントレベルまたはウェアハウスレベルで設定できる
- B. アクションとして NOTIFY / SUSPEND / SUSPEND_IMMEDIATE を設定できる
- C. ストレージ使用量に対して上限を設定できる
- D. デフォルトで SYSADMIN が作成できる

<details><summary>解答を見る</summary>

**正解: A, B**

リソースモニターは**クレジット（コンピュート）**の監視であり、ストレージは対象外。作成できるのは ACCOUNTADMIN のみ（MONITOR / MODIFY 権限は他ロールに付与可能）。
</details>

**Q23.** リソースモニターが監視対象としないものはどれか。

- A. 仮想ウェアハウスのクレジット消費
- B. Snowpipe などサーバーレス機能のクレジット消費
- C. アカウント全体のウェアハウスクレジット消費
- D. 特定のウェアハウスのクレジット消費

<details><summary>解答を見る</summary>

**正解: B**

リソースモニターは仮想ウェアハウスのクレジットを対象とし、Snowpipe・自動クラスタリング・マテリアライズドビューの保守などのサーバーレス機能は対象外。コスト管理には Budgets などを併用する。
</details>

**Q24.** ウェアハウスがサスペンドされたときに失われるものはどれか。

- A. クエリ結果キャッシュ
- B. メタデータキャッシュ
- C. ウェアハウス（ローカルディスク）キャッシュ
- D. マイクロパーティションの統計情報

<details><summary>解答を見る</summary>

**正解: C**

ローカル SSD 上のウェアハウスキャッシュはサスペンドで破棄される。結果キャッシュとメタデータキャッシュは Cloud Services 層にあるので影響を受けない。
</details>

---

## 1-3. ストレージとマイクロパーティション

**Q25.** マイクロパーティションのサイズ（非圧縮）として正しいものはどれか。

- A. 1〜10 MB
- B. 16〜64 MB
- C. 50〜500 MB
- D. 1〜2 GB

<details><summary>解答を見る</summary>

**正解: C**

非圧縮で 50〜500 MB。圧縮されて保存されるため、実際のストレージ消費はこれより小さい。
</details>

**Q26.** マイクロパーティションの特徴として正しいものはどれか。（Select TWO）

- A. 列指向で格納される
- B. 作成後に変更可能（ミュータブル）である
- C. 自動的に作成され、ユーザーが管理する必要はない
- D. ユーザーが明示的にサイズを指定する

<details><summary>解答を見る</summary>

**正解: A, C**

マイクロパーティションは列指向・**イミュータブル**（不変）・自動生成。更新は新しいマイクロパーティションの作成として実現される。サイズはユーザーが指定できない。
</details>

**Q27.** クエリのプルーニング（枝刈り）を可能にしているものはどれか。

- A. ウェアハウスのローカル SSD キャッシュ
- B. 各マイクロパーティションについて保持されるメタデータ（列ごとの最小値・最大値など）
- C. マテリアライズドビュー
- D. Fail-safe

<details><summary>解答を見る</summary>

**正解: B**

Snowflake は各マイクロパーティションの列ごとの MIN/MAX、個別値数、NULL 数などのメタデータを保持しており、これを使って不要なパーティションを読み飛ばす。
</details>

**Q28.** クラスタリングキーの設定を検討すべきなのはどのような場合か。

- A. すべてのテーブル
- B. 数百行程度の小さなディメンションテーブル
- C. 数テラバイト規模で、特定の列による絞り込みが頻繁に行われ、クエリ性能が劣化しているテーブル
- D. 一時テーブル

<details><summary>解答を見る</summary>

**正解: C**

クラスタリングキーはコスト（自動クラスタリングのクレジット）が発生するため、大規模テーブルかつ明確な性能問題があるときにのみ検討する。「すべてのテーブルに設定すべき」は典型的な誤答。
</details>

**Q29.** クラスタリングの状態を評価するために使う関数はどれか。

- A. `SYSTEM$CLUSTERING_INFORMATION`
- B. `SYSTEM$PIPE_STATUS`
- C. `SYSTEM$WHITELIST`
- D. `SYSTEM$ESTIMATE_SEARCH_OPTIMIZATION_COSTS`

<details><summary>解答を見る</summary>

**正解: A**

`SYSTEM$CLUSTERING_INFORMATION` はクラスタリング深度などの情報を返す。**クラスタリング深度は小さいほど良い**。
</details>

**Q30.** Snowflake のストレージ課金の基準として正しいものはどれか。

- A. 非圧縮のデータサイズ
- B. 圧縮後のデータサイズ（月間の平均）
- C. テーブル数
- D. クエリ実行回数

<details><summary>解答を見る</summary>

**正解: B**

常に**圧縮後**のサイズで、1 ヶ月の日次平均に対して課金される。Time Travel と Fail-safe が保持するデータもストレージ課金の対象。
</details>

---

## 1-4. テーブル種別・Time Travel・Fail-safe・クローン

**Q31.** Transient テーブルの特徴として正しいものはどれか。（Select TWO）

- A. Fail-safe 期間が存在しない
- B. Time Travel は最大 1 日
- C. セッション終了時に自動的に削除される
- D. Time Travel は最大 90 日

<details><summary>解答を見る</summary>

**正解: A, B**

Transient は Fail-safe なし・Time Travel 最大 1 日。セッション終了で消えるのは **Temporary** テーブル。
</details>

**Q32.** Temporary テーブルについて正しいものはどれか。

- A. 他のセッションからも参照できる
- B. 作成したセッションが終了すると削除される
- C. Fail-safe が 7 日間適用される
- D. Time Travel を 90 日に設定できる

<details><summary>解答を見る</summary>

**正解: B**

Temporary テーブルはセッションスコープで、他セッションからは見えず、セッション終了で自動削除される。Fail-safe なし、Time Travel は最大 1 日。
</details>

**Q33.** Fail-safe について正しいものはどれか。（Select TWO）

- A. 保持期間は 7 日間で変更できない
- B. ユーザーが `SELECT ... AT` でクエリできる
- C. Snowflake サポート経由でのみ復旧できる
- D. Transient テーブルにも適用される

<details><summary>解答を見る</summary>

**正解: A, C**

Fail-safe は Permanent オブジェクトのみ、7 日固定、ユーザーからはアクセス不可（Snowflake サポートによるベストエフォート復旧）。「保持期間を設定する」「Fail-safe をクエリする」は存在しない操作。
</details>

**Q34.** Enterprise Edition の Permanent テーブルで設定できる Time Travel の最大日数はどれか。

- A. 1 日
- B. 7 日
- C. 30 日
- D. 90 日

<details><summary>解答を見る</summary>

**正解: D**

Enterprise 以上で 0〜90 日。Standard は 0〜1 日（デフォルト 1）。
</details>

**Q35.** 誤って `DROP TABLE ORDERS;` を実行してしまった。Time Travel 期間内にテーブルを復旧するコマンドはどれか。

- A. `RESTORE TABLE ORDERS;`
- B. `UNDROP TABLE ORDERS;`
- C. `RECOVER TABLE ORDERS;`
- D. `ROLLBACK TABLE ORDERS;`

<details><summary>解答を見る</summary>

**正解: B**

`UNDROP` はテーブル・スキーマ・データベースに対して使える。`RESTORE` や `RECOVER` は Snowflake に存在しないコマンド。
</details>

**Q36.** 30 分前の状態のデータをクエリするために使える構文はどれか。（Select TWO）

- A. `SELECT * FROM t AT(OFFSET => -1800);`
- B. `SELECT * FROM t BEFORE(STATEMENT => '<query_id>');`
- C. `SELECT * FROM t ROLLBACK 30 MINUTES;`
- D. `SELECT * FROM t FAILSAFE(30);`

<details><summary>解答を見る</summary>

**正解: A, B**

Time Travel は `AT` / `BEFORE` 句で `TIMESTAMP =` `OFFSET =` `STATEMENT =` を指定する。C と D は存在しない構文。
</details>

**Q37.** Zero-copy Clone について正しいものはどれか。（Select TWO）

- A. クローン作成時点では追加のストレージコストが発生しない
- B. 元のテーブルのデータが物理的にコピーされる
- C. クローン後に加えた変更分に対してのみストレージ課金される
- D. クローンしたテーブルは読み取り専用である

<details><summary>解答を見る</summary>

**正解: A, C**

クローンはメタデータ操作であり、作成時点ではマイクロパーティションを共有する。変更（書き込み）が発生した分だけ新しいマイクロパーティションが作られ課金される。クローンは書き込み可能。
</details>

**Q38.** データベースをクローンしたとき、クローンに**含まれない**ものはどれか。

- A. テーブル
- B. ビュー
- C. 内部の名前付きステージ
- D. シーケンス

<details><summary>解答を見る</summary>

**正解: C**

内部の名前付きステージ（および内部ステージを参照するパイプ）はクローンされない。外部ステージはクローンされる。
</details>

**Q39.** クローンしたテーブルについて正しいものはどれか。

- A. 元テーブルのロード履歴（COPY のファイルメタデータ）を引き継ぐ
- B. 元テーブルのロード履歴を引き継がないため、同じファイルを再ロードできる
- C. 元テーブルへの変更が自動的に反映される
- D. クローン元が削除されるとクローンも削除される

<details><summary>解答を見る</summary>

**正解: B**

クローンはロード履歴を引き継がない。クローンは作成後は完全に独立したオブジェクトで、元テーブルの変更は反映されないし、元が削除されても影響を受けない。
</details>

**Q40.** Time Travel の保持期間をアカウント全体で設定するパラメータはどれか。

- A. `DATA_RETENTION_TIME_IN_DAYS`
- B. `MAX_DATA_EXTENSION_TIME_IN_DAYS`
- C. `STATEMENT_TIMEOUT_IN_SECONDS`
- D. `TIME_TRAVEL_DAYS`

<details><summary>解答を見る</summary>

**正解: A**

`DATA_RETENTION_TIME_IN_DAYS` はアカウント・データベース・スキーマ・テーブルの各レベルで設定でき、下位が上位を上書きする。
</details>

---

## 1-5. ビュー・ステージ・データ型

**Q41.** セキュアビュー（Secure View）の特徴として正しいものはどれか。（Select TWO）

- A. ビューの定義が非オーナーには見えない
- B. 通常のビューより高速に実行される
- C. 一部のクエリ最適化が適用されない
- D. Enterprise Edition 以上が必要

<details><summary>解答を見る</summary>

**正解: A, C**

セキュアビューは定義を隠蔽し、内部データが推測されないよう一部の最適化（述語プッシュダウンなど）を無効化する。そのため**通常のビューより遅くなる可能性がある**。エディション制限はない。
</details>

**Q42.** マテリアライズドビューの制約として正しいものはどれか。（Select TWO）

- A. 単一のテーブルからのみ作成できる
- B. JOIN を含めることができる
- C. `ORDER BY` を含めることができない
- D. Standard Edition で利用できる

<details><summary>解答を見る</summary>

**正解: A, C**

マテリアライズドビューは単一テーブルのみで JOIN 不可、`ORDER BY` / `HAVING` / `LIMIT` / ウィンドウ関数 / UDF も使用不可。Enterprise 以上が必要。
</details>

**Q43.** ユーザーステージを参照する記法はどれか。

- A. `@~`
- B. `@%mytable`
- C. `@mystage`
- D. `@@user`

<details><summary>解答を見る</summary>

**正解: A**

`@~` = ユーザーステージ、`@%<table>` = テーブルステージ、`@<name>` = 名前付き（内部／外部）ステージ。
</details>

**Q44.** 複数のテーブルと複数のユーザーで共有するファイル置き場として最も適切なステージはどれか。

- A. ユーザーステージ
- B. テーブルステージ
- C. 名前付き内部ステージ
- D. スキーマステージ

<details><summary>解答を見る</summary>

**正解: C**

名前付き内部ステージはデータベースオブジェクトなので権限を付与でき、ファイル形式もアタッチできる。「スキーマステージ」は存在しない。
</details>

**Q45.** 半構造化データを格納するための Snowflake のデータ型はどれか。（Select THREE）

- A. VARIANT
- B. OBJECT
- C. ARRAY
- D. JSON

<details><summary>解答を見る</summary>

**正解: A, B, C**

半構造化型は VARIANT / OBJECT / ARRAY の 3 つ。`JSON` という名前のデータ型は存在しない（JSON はファイル形式）。
</details>

**Q46.** VARIANT 列に格納できる 1 値あたりの最大サイズはどれか。

- A. 1 MB
- B. 8 MB
- C. 16 MB
- D. 制限なし

<details><summary>解答を見る</summary>

**正解: C**

VARIANT は圧縮後 16 MB が上限。VARCHAR も最大 16,777,216 バイト（16 MB）。
</details>

---

## 1-6. キャッシュ

**Q47.** 同じクエリを 2 回目に実行したところ、ウェアハウスがサスペンド中にもかかわらず即座に結果が返った。使われたのはどれか。

- A. ウェアハウスキャッシュ
- B. クエリ結果キャッシュ
- C. メタデータキャッシュ
- D. Search Optimization Service

<details><summary>解答を見る</summary>

**正解: B**

クエリ結果キャッシュは Cloud Services 層にあるため、ウェアハウスを起動せずに結果を返せる（＝コンピュートコストがかからない）。
</details>

**Q48.** クエリ結果キャッシュの保持期間として正しいものはどれか。

- A. 24 時間。再利用されるたびに延長され、最大 31 日
- B. 7 日固定
- C. 31 日固定
- D. ウェアハウスがサスペンドされるまで

<details><summary>解答を見る</summary>

**正解: A**

24 時間保持され、再利用されるたびにリセットされるが、最初の実行から最大 31 日で破棄される。
</details>

**Q49.** クエリ結果キャッシュが使われる条件として正しいものはどれか。（Select TWO）

- A. クエリ文字列が構文的に完全に一致している
- B. 参照しているテーブルのデータが変更されていない
- C. 同じユーザーが実行している
- D. 同じウェアハウスを使用している

<details><summary>解答を見る</summary>

**正解: A, B**

ユーザーやウェアハウスが違っても、権限を満たしていれば結果キャッシュは共有される。`CURRENT_TIMESTAMP()` のような非決定的関数を含む場合は使われない。
</details>

**Q50.** `SELECT COUNT(*) FROM large_table;` がウェアハウスを起動せずに即座に返った。理由はどれか。

- A. 結果キャッシュから返された
- B. メタデータキャッシュ（Cloud Services 層の統計情報）から返された
- C. マテリアライズドビューが使われた
- D. Search Optimization が使われた

<details><summary>解答を見る</summary>

**正解: B**

行数・列の MIN/MAX などはメタデータとして保持されているため、テーブルスキャンなしで返せる。初回実行でも起こる点が結果キャッシュとの違い。
</details>

---

## 1-7. 新機能（COF-C03 追加範囲）

**Q51.** Dynamic Table の説明として最も適切なものはどれか。

- A. 変更データを追跡するためのオブジェクトで、消費するとオフセットが進む
- B. クエリ結果を宣言的に定義し、指定した `TARGET_LAG` に向けて Snowflake が自動的に更新するテーブル
- C. 外部のクラウドストレージ上のファイルを読み取り専用で参照するテーブル
- D. セッション終了時に削除されるテーブル

<details><summary>解答を見る</summary>

**正解: B**

Dynamic Table は「望ましい結果の状態」を SQL で宣言し、鮮度目標（TARGET_LAG）に向けて Snowflake が自動でリフレッシュする。A は Stream、C は外部テーブル、D は Temporary テーブル。
</details>

**Q52.** 変更データキャプチャ（CDC）に対してカスタムの MERGE ロジックを適用する必要がある場合、最も適切なのはどれか。

- A. Dynamic Table
- B. Stream + Task
- C. マテリアライズドビュー
- D. 外部テーブル

<details><summary>解答を見る</summary>

**正解: B**

「目標状態の宣言＋自動リフレッシュ」なら Dynamic Table、「CDC セマンティクス＋独自の MERGE ロジック」なら Stream + Task。この対比は COF-C03 の頻出パターン。
</details>

**Q53.** Apache Iceberg テーブルを使う主な理由はどれか。

- A. Snowflake のネイティブテーブルより常に高速だから
- B. オープンなテーブル形式で、顧客管理のストレージ上のデータを他のエンジンとも共有できるから
- C. Time Travel が無制限に使えるから
- D. ストレージが無料になるから

<details><summary>解答を見る</summary>

**正解: B**

Iceberg テーブルは Parquet ベースのオープンテーブル形式を採用し、顧客所有のストレージに置いたデータを Snowflake 以外のエンジンからも扱える点が価値。「常に高速」は誤り。
</details>

**Q54.** Snowpipe Streaming が Snowpipe より適しているのはどのようなケースか。

- A. 1 時間ごとに大きな CSV ファイルをバッチロードする
- B. アプリケーションから行単位でデータを低レイテンシに書き込む
- C. 既存の履歴データを一括で初期ロードする
- D. データをクラウドストレージにアンロードする

<details><summary>解答を見る</summary>

**正解: B**

Snowpipe はステージ上の**ファイル**を取り込むのに対し、Snowpipe Streaming はファイルを介さず**行単位**で書き込むため、レイテンシが小さい。
</details>

**Q55.** Snowflake Cortex の AI 関数として提供されているものはどれか。（Select TWO）

- A. `SNOWFLAKE.CORTEX.SUMMARIZE`
- B. `SNOWFLAKE.CORTEX.TRANSLATE`
- C. `SNOWFLAKE.CORTEX.CLUSTER_TABLE`
- D. `SNOWFLAKE.CORTEX.AUTO_INDEX`

<details><summary>解答を見る</summary>

**正解: A, B**

Cortex の LLM 関数には `COMPLETE` `SUMMARIZE` `TRANSLATE` `SENTIMENT` `EXTRACT_ANSWER` `EMBED_TEXT_*` などがある。C と D は存在しない。試験では**用途レベル**が分かれば十分で、構文の暗記は不要。
</details>

**Q56.** 非構造化テキストに対する高品質な検索サービスを提供する Cortex の機能はどれか。

- A. Cortex Analyst
- B. Cortex Search
- C. Cortex Agents
- D. Cortex Guard

<details><summary>解答を見る</summary>

**正解: B**

Cortex Search はテキストに対する検索（RAG の検索層）、Cortex Analyst は構造化データに対する自然言語クエリ、Cortex Agents は複数ツールを組み合わせて動作するエージェント。
</details>

**Q57.** Trust Center の目的として最も適切なものはどれか。

- A. データ共有先の一覧を管理する
- B. アカウントのセキュリティ設定を継続的にスキャンし、リスクと推奨事項を提示する
- C. クエリのコストを可視化する
- D. データの系譜（リネージ）を表示する

<details><summary>解答を見る</summary>

**正解: B**

Trust Center は CIS ベンチマークや脅威インテリジェンスに基づくスキャナでアカウントのセキュリティポスチャを評価する機能。
</details>

**Q58.** Snowflake の Git 連携で実現できることはどれか。

- A. Snowflake のテーブルデータを自動的に GitHub にバックアップする
- B. Git リポジトリをステージとして参照し、その中の SQL やノートブックを Snowflake から実行する
- C. Git のコミット履歴を Time Travel として使う
- D. Git リポジトリを外部テーブルとしてクエリする

<details><summary>解答を見る</summary>

**正解: B**

Git リポジトリを Snowflake 内のステージ的なオブジェクトとして登録し、ブランチ／タグを参照してファイルを取得・実行できる。
</details>

**Q59.** Snowpark について正しいものはどれか。

- A. Snowflake 専用の BI ダッシュボードツール
- B. Python / Java / Scala で Snowflake 上のデータ処理を記述し、Snowflake のコンピュートで実行する開発フレームワーク
- C. データをローカルにダウンロードして処理するクライアントライブラリ
- D. データ共有のためのマーケットプレイス

<details><summary>解答を見る</summary>

**正解: B**

Snowpark は処理を**データ側にプッシュダウン**して Snowflake のコンピュートで実行する。データをクライアントに持ってこない点が重要。
</details>

**Q60.** Snowsight で提供される機能はどれか。（Select TWO）

- A. SQL ワークシートとクエリ履歴の確認
- B. ダッシュボードによる可視化
- C. `PUT` コマンドによるローカルファイルのアップロード
- D. オンプレミス Snowflake のインストール管理

<details><summary>解答を見る</summary>

**正解: A, B**

Snowsight は Web UI でワークシート、ダッシュボード、監視、管理を提供する。`PUT` はローカルファイルシステムへのアクセスが必要なため Snowsight ワークシートでは実行できず、SnowSQL やドライバ経由で実行する。
</details>
