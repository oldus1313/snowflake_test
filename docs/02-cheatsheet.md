# 暗記チートシート

## 1. 数値まとめ

### 保持期間・キャッシュ

| 項目 | 値 |
|---|---|
| Time Travel（Permanent, Standard） | 0〜1 日（デフォルト 1） |
| Time Travel（Permanent, Enterprise 以上） | **0〜90 日** |
| Time Travel（Transient / Temporary） | **0〜1 日** |
| Fail-safe（Permanent のみ） | **7 日固定・変更不可** |
| Fail-safe（Transient / Temporary） | **なし** |
| クエリ結果キャッシュ | **24 時間**（再利用で最大 **31 日**） |
| ウェアハウスキャッシュ（ローカル SSD） | WH サスペンドで消失 |
| COPY のロード済みファイルメタデータ | **64 日** |
| Snowpipe のロード済みファイルメタデータ | **14 日** |
| ACCOUNT_USAGE の履歴保持 | **365 日**（遅延 45分〜3時間） |
| INFORMATION_SCHEMA の履歴保持 | 7 日〜6 ヶ月（遅延なし、削除済みオブジェクトは含まない） |

### サイズ・課金

| 項目 | 値 |
|---|---|
| マイクロパーティション | 非圧縮 **50〜500 MB** |
| VARCHAR / VARIANT 最大 | **16 MB**（16,777,216 バイト） |
| ロード推奨ファイルサイズ | 圧縮後 **100〜250 MB** |
| アンロードのデフォルト `MAX_FILE_SIZE` | **16 MB** |
| ウェアハウス課金 | **秒単位・最低 60 秒**（起動・再開時） |
| XS ウェアハウス | **1 クレジット/時**（サイズが 1 段上がるごとに倍） |
| Cloud Services 層 | 日次 WH 消費の **10% まで無料** |
| Snowpipe のファイルオーバーヘッド | 1,000 ファイルあたり **0.06 クレジット** |
| `AUTO_SUSPEND` デフォルト | **600 秒**（10 分） |
| `MAX_CONCURRENCY_LEVEL` デフォルト | **8** |
| `STATEMENT_TIMEOUT_IN_SECONDS` デフォルト | **172800 秒**（2 日） |

### ウェアハウスサイズとクレジット

| サイズ | クレジット/時 |
|---|---|
| X-Small | 1 |
| Small | 2 |
| Medium | 4 |
| Large | 8 |
| X-Large | 16 |
| 2X-Large | 32 |
| 3X-Large | 64 |
| 4X-Large | 128 |
| 5X-Large | 256 |
| 6X-Large | 512 |

---

## 2. エディション別機能

| 機能 | 必要な最低エディション |
|---|---|
| Time Travel 90 日 | Enterprise |
| マルチクラスタウェアハウス | Enterprise |
| マテリアライズドビュー | Enterprise |
| Search Optimization Service | Enterprise |
| Query Acceleration Service | Enterprise |
| 列レベルセキュリティ（マスキングポリシー） | Enterprise |
| 行アクセスポリシー | Enterprise |
| オブジェクトタグ／データ分類 | Enterprise |
| 年次リキー（Rekeying） | Enterprise |
| Tri-Secret Secure（顧客管理キー） | Business Critical |
| AWS PrivateLink / Azure Private Link | Business Critical |
| HIPAA / PCI DSS 対応 | Business Critical |
| データベースのフェイルオーバー／フェイルバック | Business Critical |
| 専用メタデータストア・完全分離環境 | VPS |

> データベース**レプリケーション**自体は Standard から可能。**フェイルオーバー／フェイルバック**が Business Critical 以上。

---

## 3. 紛らわしいペア対照表

| ペア | 決め手 |
|---|---|
| **Snowpipe** ↔ **Snowpipe Streaming** | ファイル単位の継続ロード ↔ **行単位**のストリーミング（ファイル不要・低レイテンシ） |
| **COPY INTO** ↔ **Snowpipe** | ユーザー管理 WH・バッチ・同期 ↔ サーバーレス・イベント駆動・非同期 |
| **Dynamic Table** ↔ **Stream + Task** | 宣言的・目標状態 + `TARGET_LAG` ↔ CDC + 独自 MERGE ロジック |
| **Result Cache** ↔ **Warehouse Cache** | 同一クエリ＋データ不変で **WH 起動不要** ↔ WH のローカル SSD、**サスペンドで消える** |
| **Metadata Cache** ↔ **Result Cache** | Cloud Services 層。`COUNT(*)`, `MIN/MAX` などをスキャンなしで返す ↔ クエリ結果そのもの |
| **マスキングポリシー** ↔ **行アクセスポリシー** | **列**の値を隠す ↔ **行**をフィルタする |
| **Secure View** ↔ **Materialized View** | 定義を隠す・最適化が効かない ↔ 事前計算、**単一テーブル・JOIN 不可**、Enterprise+ |
| **Clustering** ↔ **Search Optimization** | 範囲・ソート順に効く、超大テーブル ↔ **ピンポイント検索（等値・IN）** に効く |
| **Scale Up** ↔ **Scale Out** | クエリが**重い**（スピル発生）→ WH サイズを上げる ↔ クエリが**待たされる**（キューイング）→ マルチクラスタ |
| **Maximized** ↔ **Auto-scale** | `MIN = MAX` で常時全クラスタ稼働 ↔ `MIN < MAX` で needed に応じて増減 |
| **Standard** ↔ **Economy**（スケーリングポリシー） | キューイングを最小化（積極的に起動） ↔ クレジット節約優先（起動を遅らせる） |
| **Transient** ↔ **Temporary** | セッションをまたいで存続・Fail-safe なし ↔ **セッション終了で消滅** |
| **Time Travel** ↔ **Fail-safe** | ユーザーが `AT`/`BEFORE`/`UNDROP` で自己復旧 ↔ **7日固定**、Snowflake サポートのみ |
| **Zero-copy Clone** ↔ **Secure Data Sharing** | 同一アカウント内で独立した書き込み可能コピー ↔ アカウント間・**読み取り専用**の参照 |
| **ACCOUNT_USAGE** ↔ **INFORMATION_SCHEMA** | 365日・遅延あり・**削除済みオブジェクトを含む** ↔ 遅延なし・保持短い・削除済みを含まない |
| **SECURITYADMIN** ↔ **USERADMIN** | 全体のグラント管理（USERADMIN を継承） ↔ ユーザーとロールの**作成**のみ |
| **SYSADMIN** ↔ **ACCOUNTADMIN** | WH・DB などオブジェクト作成 ↔ 最上位（請求・アカウント設定） |
| **外部テーブル** ↔ **Iceberg テーブル** | 読み取り専用・外部ファイルを参照 ↔ オープンテーブル形式・書き込み可（Snowflake 管理カタログ時） |
| **プライマリロール** ↔ **セカンダリロール** | 作成物のオーナーになる 1 つのロール ↔ 権限チェックにのみ追加で使われるロール群 |

---

## 4. 3層アーキテクチャ

| 層 | 役割 | 課金 |
|---|---|---|
| **Cloud Services** | 認証、メタデータ管理、クエリ最適化、アクセス制御、インフラ管理 | 日次 WH 消費の 10% を超えた分のみ |
| **Query Processing（Virtual Warehouse）** | クエリ実行 MPP コンピュート | クレジット（秒単位・最低60秒） |
| **Database Storage** | マイクロパーティション化された列指向の圧縮データ | 圧縮後 TB 単価（月平均） |

---

## 5. ロール階層

```
ORGADMIN（組織レベル：アカウント作成・管理。他とは独立）

ACCOUNTADMIN
 ├── SECURITYADMIN
 │    └── USERADMIN        （ユーザー／ロールの作成）
 └── SYSADMIN
      └── （カスタムロールはここに紐づけるのがベストプラクティス）

PUBLIC （全ユーザー・全ロールに自動付与）
```

- `ACCOUNTADMIN` はデフォルトロールにしない、MFA 必須、最小人数に限定
- カスタムロールは **SYSADMIN に付与する**のがベストプラクティス
- オーナーシップは**常に 1 ロールのみ**。Managed Access Schema ではスキーマオーナーがグラントを一元管理

---

## 6. ステージの種類

| 種類 | 参照方法 | 用途 |
|---|---|---|
| User Stage | `@~` | ユーザー個人用。削除・変更不可 |
| Table Stage | `@%<table_name>` | そのテーブル専用。ファイル形式は指定不可 |
| Named Internal Stage | `@<stage_name>` | 複数テーブル・複数ユーザーで共有。推奨 |
| External Stage | `@<stage_name>` | S3 / Azure Blob / GCS を参照。Storage Integration と組み合わせる |

---

## 7. よく出るコマンド／オプション

| 項目 | ポイント |
|---|---|
| `COPY INTO <table>` の `ON_ERROR` | `ABORT_STATEMENT`(既定) / `CONTINUE` / `SKIP_FILE` / `SKIP_FILE_n` / `SKIP_FILE_n%`。**Snowpipe の既定は `SKIP_FILE`** |
| `VALIDATION_MODE` | `RETURN_n_ROWS` / `RETURN_ERRORS` / `RETURN_ALL_ERRORS`。**データはロードされない** |
| `FORCE = TRUE` | ロード済みメタデータを無視して再ロード（重複の原因になる） |
| `PURGE = TRUE` | ロード成功後にステージのファイルを削除 |
| `MATCH_BY_COLUMN_NAME` | 半構造化データを列名で自動マッピング |
| `PUT` / `GET` | 内部ステージへのアップロード／ダウンロード。**Snowsight ワークシートでは実行不可**（SnowSQL 等が必要）。GET は内部ステージのみ |
| `UNDROP TABLE/SCHEMA/DATABASE` | Time Travel 期間内 |
| `AT` / `BEFORE` | `TIMESTAMP =` / `OFFSET =` / `STATEMENT =` |
| `FLATTEN` / `LATERAL FLATTEN` | 半構造化データの展開 |
| `:` `::` | VARIANT のパス参照 / キャスト |

---

## 8. ロード可能な半構造化フォーマット

**JSON / Avro / ORC / Parquet / XML**（＋構造化の CSV/TSV 等の区切りファイル）

- アンロードで対応するのは **CSV / JSON / Parquet** のみ

---

## 9. Secure Data Sharing の要点

- データは**コピーされない**（メタデータ参照）
- **プロバイダがストレージ料金**、**コンシューマがコンピュート料金**を負担
- 共有できるもの：テーブル、外部テーブル、Iceberg テーブル、**セキュアビュー**、**セキュアマテリアライズドビュー**、**セキュア UDF**
- コンシューマは共有 DB に対して**書き込み・再共有・クローン・Time Travel ができない**
- Snowflake アカウントを持たない相手には **Reader Account**（プロバイダが作成・費用負担）
- **クロスリージョン／クロスクラウド**の共有にはレプリケーション（またはリスティングの自動フルフィルメント）が必要
