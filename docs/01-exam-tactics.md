# 解答テクニック編

## 1. 「断定表現（always / never）はバツ」は使えるか

一般的なマークシート試験の裏ワザとして知られる「絶対語を含む選択肢を切る」は、**SnowPro Core では単独で使うと事故ります。**

理由は明快で、Snowflake には**仕様として絶対に真の命題が多い**からです。

### 絶対語だが「正しい」もの（選んでよい）

| 命題 | 補足 |
|---|---|
| データは**常に**自動的に暗号化される | 保存時 AES-256、転送時 TLS。**無効化できない** |
| マイクロパーティションは**イミュータブル**（不変） | 更新は新しいマイクロパーティションの生成として実現される |
| Fail-safe は**7日固定**で、設定変更は**一切できない** | ユーザーはクエリできない。Snowflake サポート経由のみ |
| Temporary / Transient テーブルに Fail-safe は**存在しない** | Time Travel も最大 1 日 |
| ストレージ課金は**常に**圧縮後のサイズ | |
| 共有されたデータは**コピーされない** | Secure Data Sharing はメタデータ参照 |
| Zero-copy Clone は作成時点で**追加ストレージを消費しない** | 変更が入った分だけ課金 |
| 標準ロール `PUBLIC` は**すべての**ユーザー／ロールに自動付与される | |
| オブジェクトのオーナーは**常に 1 つのロール**のみ | |

### 絶対語だと「誤り」になりやすいもの

| パターン | なぜ誤りか |
|---|---|
| 「〜すれば**必ず**クエリが速くなる」 | パフォーマンスは常に条件付き |
| 「**すべての**テーブルにクラスタリングキーを設定すべき」 | 大規模テーブルかつ特定のアクセスパターンのときだけ |
| 「マルチクラスタは**常に**個々のクエリを高速化する」 | 高速化するのは**同時実行**であって単一クエリではない |
| 「Time Travel は**どのエディションでも** 90 日」 | Standard は最大 1 日 |
| 「ウェアハウスを大きくすれば**必ず**コストが下がる」 | 条件次第 |

### 使える判定軸

> **仕様の話か、チューニングの話か。**
> 暗号化・不変性・Fail-safe・エディション制限・課金モデルなど「仕様」領域の断定は正しいことが多い。
> 性能・コスト最適化など「チューニング」領域の断定はほぼ誤り。

---

## 2. 本当に効く消去ルール 6 つ

### ルール1：存在しない機能名は即バツ（最強）

Snowflake の選択肢には**もっともらしい造語ディストラクタ**が頻繁に混ざります。1 問数秒で切れるので費用対効果が最大です。

| 実在しないもの | 正しくは |
|---|---|
| `TRANSIENT SCHEMA` / `TEMPORARY SCHEMA` | スキーマに種類はない。Transient はデータベース・テーブル・ステージ |
| 「Schema Stage」 | ステージは User(`@~`) / Table(`@%tbl`) / Named / External の 4 種 |
| 「Fail-safe の保持期間設定」 | 7 日固定、変更不可 |
| 「Fail-safe をクエリする」 | ユーザーはアクセス不可 |
| 「Standard Edition のマルチクラスタウェアハウス」 | Enterprise 以上 |
| `SNOWFLAKE_ADMIN` / `DBADMIN` などの偽ロール | 実在は ORGADMIN / ACCOUNTADMIN / SECURITYADMIN / USERADMIN / SYSADMIN / PUBLIC |
| 「Materialized View に JOIN を書く」 | 単一テーブルのみ |
| 「外部テーブルへの INSERT」 | 外部テーブルは読み取り専用 |

### ルール2：エディションで機械的に切る

「この要件を満たすのに必要な最低エディションは？」は暗記一発です。

- **Standard**：基本機能すべて。Time Travel は 0〜1 日
- **Enterprise 以上**：マルチクラスタ WH / マテリアライズドビュー / Search Optimization / Query Acceleration / Time Travel 90日 / 列レベルセキュリティ（マスキングポリシー）/ 行アクセスポリシー / 年次リキー
- **Business Critical 以上**：Tri-Secret Secure / PrivateLink / HIPAA・PCI 対応 / フェイルオーバー・フェイルバック
- **VPS**：専用の Snowflake 環境（分離されたメタデータストア）

### ルール3：設問の「最後の一文」を先に読む

長文シナリオは、要求語を先に拾ってから読むと迷いません。

| 設問のキーワード | 寄せる方向 |
|---|---|
| `MOST cost-effective`（最もコスト効率がよい） | サーバーレス / 自動サスペンド / 小さい WH |
| `LEAST operational overhead`（運用負荷が最小） | 自動化機能（Snowpipe, Dynamic Table, サーバーレスタスク, 自動クラスタリング） |
| `improve concurrency` / `queries are queuing`（キューイング） | **スケールアウト**（マルチクラスタ WH） |
| `single query is slow` / `improve query performance` | **スケールアップ**（WH サイズを上げる） |
| `without copying data`（コピーせずに） | Secure Data Sharing / Zero-copy Clone |
| `without storing credentials`（認証情報を保存せずに） | Storage Integration |
| `near real-time` / `low latency` | Snowpipe Streaming |
| `recover a dropped table`（削除したテーブルの復旧） | Time Travel の `UNDROP` |

### ルール4：「自動か手動か」の軸で切る

Snowflake は「Snowflake が自動でやる」ことを推す製品なので、**運用負荷を減らす選択肢が正解になりやすい**傾向があります。

- 自動クラスタリング、自動サスペンド／レジューム、サーバーレスタスク、Snowpipe、Dynamic Table
- ただし「コスト最小」を問われたら、自動＝クレジット消費なので必ずしも正解ではない点に注意

### ルール5：Multiple Select は個数から逆算する

「Select TWO」なら、**明確に正しいと言える選択肢を 2 つ**そろえます。3 つ候補が残ったら、最も具体性の高いものではなく、**設問の要件に直接答えているもの**を残します。

### ルール6：紛らわしいペアの識別が本丸

COF-C03 は「機能を知っているか」ではなく「似た機能を区別できるか」を問います。詳細は [02-cheatsheet.md](02-cheatsheet.md) の対照表を参照。

---

## 3. やってはいけないこと

- **ダンプサイトの使用**：`examtopics` `certempire` `certkingdom` などは内容が旧 COF-C02 準拠で古く、かつ Snowflake の受験規約違反（合格取り消し・認定剥奪のリスク）
- **新機能の深追い**：Cortex / Iceberg / Clean Rooms は用途レベルまで。API や構文は出ない
- **SQL の知識で押し切ろうとする**：SQL が書けても Snowflake 固有の概念（マイクロパーティション、キャッシュ階層、エディション、課金モデル）は別途覚える必要がある
