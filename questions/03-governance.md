# ドメイン3：アカウントアクセスとガバナンス（約20%・全40問）

> RBAC の階層とオーナーシップ、そして「列を隠す vs 行を隠す」の区別が中心です。

---

## 3-1. ロールと RBAC

**Q1.** Snowflake のシステム定義ロールはどれか。（Select THREE）

- A. ACCOUNTADMIN
- B. SECURITYADMIN
- C. SYSADMIN
- D. DBADMIN

<details><summary>解答を見る</summary>

**正解: A, B, C**

システム定義ロールは ORGADMIN / ACCOUNTADMIN / SECURITYADMIN / USERADMIN / SYSADMIN / PUBLIC の 6 つ。`DBADMIN` は存在しない造語ディストラクタ。
</details>

**Q2.** 組織全体でアカウントの作成・管理を行うロールはどれか。

- A. ACCOUNTADMIN
- B. ORGADMIN
- C. SECURITYADMIN
- D. SYSADMIN

<details><summary>解答を見る</summary>

**正解: B**

ORGADMIN は組織レベルのロールで、アカウントの作成、組織内のアカウント一覧の参照、リージョンの有効化などを行う。他のロール階層とは独立している。
</details>

**Q3.** ユーザーとロールの**作成**を担当するシステムロールはどれか。

- A. USERADMIN
- B. SECURITYADMIN
- C. SYSADMIN
- D. PUBLIC

<details><summary>解答を見る</summary>

**正解: A**

USERADMIN はユーザーとロールの作成・管理。SECURITYADMIN は USERADMIN を継承しつつ、アカウント全体のグラント管理（`MANAGE GRANTS`）を行う。
</details>

**Q4.** カスタムロールを作成した場合、ベストプラクティスとして最終的にどのロールに付与すべきか。

- A. ACCOUNTADMIN
- B. SECURITYADMIN
- C. SYSADMIN
- D. PUBLIC

<details><summary>解答を見る</summary>

**正解: C**

カスタムロールは SYSADMIN に付与することで、SYSADMIN がすべてのオブジェクトを管理できる状態を保つ。これを怠ると SYSADMIN から見えないオブジェクトが生じる。
</details>

**Q5.** PUBLIC ロールについて正しいものはどれか。

- A. すべてのユーザーとロールに自動的に付与される
- B. ACCOUNTADMIN が明示的に付与する必要がある
- C. 削除できる
- D. 最も強い権限を持つ

<details><summary>解答を見る</summary>

**正解: A**

PUBLIC は自動的に全員に付与される。全社に公開してよいオブジェクトのみを PUBLIC に付与すべき。
</details>

**Q6.** Snowflake のオブジェクトのオーナーシップについて正しいものはどれか。

- A. 複数のロールが同時に 1 つのオブジェクトを所有できる
- B. 1 つのオブジェクトを所有できるロールは常に 1 つだけである
- C. ユーザーがオブジェクトを所有する
- D. オーナーシップは移譲できない

<details><summary>解答を見る</summary>

**正解: B**

所有するのは**ユーザーではなくロール**で、常に 1 つだけ。`GRANT OWNERSHIP` で移譲できる。
</details>

**Q7.** Managed Access Schema の特徴はどれか。

- A. オブジェクトのオーナーが自由に権限を付与できる
- B. スキーマのオーナー（または MANAGE GRANTS 保有ロール）のみが権限を付与できる
- C. すべてのユーザーが読み取り可能になる
- D. スキーマ内のオブジェクトが自動的に暗号化される

<details><summary>解答を見る</summary>

**正解: B**

`CREATE SCHEMA ... WITH MANAGED ACCESS` により、権限付与を一元管理できる（オブジェクトオーナーが勝手に GRANT できなくなる）。
</details>

**Q8.** 今後スキーマ内に作成されるすべてのテーブルに対して、自動的に SELECT 権限を付与したい。使うべきものはどれか。

- A. `GRANT SELECT ON ALL TABLES IN SCHEMA ...`
- B. `GRANT SELECT ON FUTURE TABLES IN SCHEMA ...`
- C. `GRANT OWNERSHIP ON SCHEMA ...`
- D. `ALTER SCHEMA ... SET AUTO_GRANT = TRUE`

<details><summary>解答を見る</summary>

**正解: B**

`ON FUTURE` が将来作成されるオブジェクトに対する自動付与。`ON ALL` は実行時点に存在するオブジェクトのみが対象。両方を実行するのが実務上のセット。
</details>

**Q9.** セカンダリロールの目的として最も適切なものはどれか。

- A. 作成したオブジェクトのオーナーを複数にする
- B. 現在のプライマリロールに加えて、他のロールが持つ権限も同時に使えるようにする
- C. ロールの階層を無視して全権限を得る
- D. ロールを一時的に無効化する

<details><summary>解答を見る</summary>

**正解: B**

`USE SECONDARY ROLES ALL` により、付与されている他のロールの権限も権限チェックに使われる。ただし**新規オブジェクトのオーナーになるのはプライマリロールのみ**。
</details>

**Q10.** ACCOUNTADMIN ロールの運用に関するベストプラクティスはどれか。（Select TWO）

- A. すべてのユーザーのデフォルトロールにする
- B. 付与する人数を最小限に絞る
- C. 多要素認証（MFA）を必須にする
- D. 日常の開発作業に使う

<details><summary>解答を見る</summary>

**正解: B, C**

ACCOUNTADMIN は最上位権限なので、少人数に限定し MFA を必須にする。デフォルトロールにはせず、日常作業には使わない。
</details>

**Q11.** ロール A にロール B を付与した場合の関係として正しいものはどれか。

- A. ロール A はロール B の権限を継承する
- B. ロール B はロール A の権限を継承する
- C. 相互に継承する
- D. 継承は発生しない

<details><summary>解答を見る</summary>

**正解: A**

`GRANT ROLE B TO ROLE A` により A が B を含む（A が上位）。権限は下位から上位へロールアップする。
</details>

**Q12.** テーブルにクエリするために必要な権限の組み合わせとして正しいものはどれか。

- A. テーブルへの SELECT のみ
- B. データベースへの USAGE、スキーマへの USAGE、テーブルへの SELECT
- C. データベースへの OWNERSHIP
- D. ウェアハウスへの OWNERSHIP

<details><summary>解答を見る</summary>

**正解: B**

親オブジェクト（DB・スキーマ）への `USAGE` がなければテーブル権限だけではアクセスできない。加えてウェアハウスへの `USAGE` が必要。
</details>

---

## 3-2. 認証とネットワークセキュリティ

**Q13.** Snowflake がサポートする認証方式はどれか。（Select THREE）

- A. キーペア認証
- B. SAML 2.0 によるフェデレーション認証（SSO）
- C. OAuth
- D. Kerberos

<details><summary>解答を見る</summary>

**正解: A, B, C**

キーペア認証、SSO（SAML 2.0）、OAuth、そして MFA（Duo）がサポートされる。Kerberos はサポートされない。
</details>

**Q14.** サービスアカウント（自動化されたジョブ）の認証方式として推奨されるものはどれか。

- A. パスワード＋MFA
- B. キーペア認証
- C. ブラウザベースの SSO
- D. Duo プッシュ通知

<details><summary>解答を見る</summary>

**正解: B**

対話的な操作ができないサービスアカウントにはキーペア認証が推奨される。MFA や SSO は人間のユーザー向け。
</details>

**Q15.** ネットワークポリシーについて正しいものはどれか。（Select TWO）

- A. 許可 IP リストと拒否 IP リストを設定できる
- B. 拒否リストが許可リストより優先される
- C. アカウントレベルにのみ設定できる
- D. ストレージへのアクセスを制御する

<details><summary>解答を見る</summary>

**正解: A, B**

ネットワークポリシーはアカウントレベルとユーザーレベルの両方に設定でき、ブロックリストが優先される。制御対象は Snowflake サービスへの接続元 IP。
</details>

**Q16.** パブリックインターネットを経由せずに Snowflake に接続したい。必要なエディションと機能の組み合わせはどれか。

- A. Standard + ネットワークポリシー
- B. Enterprise + SSO
- C. Business Critical + PrivateLink
- D. Standard + Tri-Secret Secure

<details><summary>解答を見る</summary>

**正解: C**

AWS PrivateLink / Azure Private Link / Google Cloud Private Service Connect は Business Critical 以上。
</details>

---

## 3-3. 暗号化

**Q17.** Snowflake のデータ暗号化について正しいものはどれか。（Select TWO）

- A. 保存データは AES-256 で常に暗号化される
- B. 転送中のデータは TLS で暗号化される
- C. ユーザーが暗号化を無効化できる
- D. 暗号化は Enterprise Edition 以上でのみ有効

<details><summary>解答を見る</summary>

**正解: A, B**

暗号化は常時有効かつ無効化不可、全エディション共通。「常に」を含むが**正しい**断定命題の代表例。
</details>

**Q18.** Snowflake の階層型キーモデルの構成として正しい順序はどれか。

- A. ルートキー → アカウントマスターキー → テーブルマスターキー → ファイルキー
- B. ファイルキー → テーブルマスターキー → ルートキー
- C. アカウントマスターキー → ルートキー → ファイルキー
- D. テーブルマスターキー → ルートキー → アカウントマスターキー

<details><summary>解答を見る</summary>

**正解: A**

上位のキーが下位のキーを暗号化する（キーラッピング）4 階層構造。
</details>

**Q19.** Tri-Secret Secure の説明として正しいものはどれか。

- A. 3 人の管理者の承認が必要になる仕組み
- B. 顧客管理キーと Snowflake 管理キーを組み合わせて複合マスターキーを構成する仕組み
- C. データを 3 つのリージョンに複製する仕組み
- D. 3 種類の暗号化アルゴリズムを併用する仕組み

<details><summary>解答を見る</summary>

**正解: B**

顧客がクラウドプロバイダの KMS で管理するキーと Snowflake 管理キーを組み合わせる。顧客がキーを無効化すればデータへのアクセスを止められる。Business Critical 以上。
</details>

**Q20.** Snowflake のキーローテーションについて正しいものはどれか。

- A. 30 日ごとに自動的にローテーションされる
- B. ユーザーが手動で毎回実行する必要がある
- C. ローテーションは行われない
- D. 7 日ごとにローテーションされる

<details><summary>解答を見る</summary>

**正解: A**

アカウントマスターキーとテーブルマスターキーは 30 日ごとに自動ローテーションされる。加えて **Rekeying（年次リキー）** は Enterprise 以上で有効化できる。
</details>

---

## 3-4. データガバナンス

**Q21.** 特定の列の値を、権限のないユーザーに対してマスクして表示したい。使うべき機能はどれか。

- A. 行アクセスポリシー
- B. マスキングポリシー（動的データマスキング）
- C. セキュアビュー
- D. タグ

<details><summary>解答を見る</summary>

**正解: B**

**列**の値を制御するのがマスキングポリシー。**行**を制御するのが行アクセスポリシー。この対比は頻出。
</details>

**Q22.** 営業担当者が自分の担当リージョンの行だけを参照できるようにしたい。使うべき機能はどれか。

- A. マスキングポリシー
- B. 行アクセスポリシー
- C. マテリアライズドビュー
- D. ネットワークポリシー

<details><summary>解答を見る</summary>

**正解: B**

行アクセスポリシーは行レベルセキュリティ（RLS）を実現し、マッピングテーブルと組み合わせて動的にフィルタできる。
</details>

**Q23.** マスキングポリシーと行アクセスポリシーを利用できる最低エディションはどれか。

- A. Standard
- B. Enterprise
- C. Business Critical
- D. VPS

<details><summary>解答を見る</summary>

**正解: B**

いずれも Enterprise 以上。オブジェクトタグとデータ分類も同様。
</details>

**Q24.** タグベースのマスキングポリシーの利点として最も適切なものはどれか。

- A. 列ごとに個別にポリシーを適用する手間がなくなり、タグ付けだけで一括適用できる
- B. マスキング処理が高速になる
- C. Standard Edition で利用できる
- D. ポリシーが自動的に作成される

<details><summary>解答を見る</summary>

**正解: A**

タグにマスキングポリシーを紐づけておけば、そのタグが付いた列すべてに自動適用される。大規模環境でのガバナンス運用に有効。
</details>

**Q25.** オブジェクトタグの用途として正しいものはどれか。（Select TWO）

- A. 機密データの分類とラベリング
- B. コスト配賦（誰がどれだけ使ったかの追跡）
- C. クエリのパフォーマンス向上
- D. データの暗号化

<details><summary>解答を見る</summary>

**正解: A, B**

タグはキー・バリューのメタデータで、データ分類とコスト帰属の両方に使われる。タグは階層的に継承される。
</details>

**Q26.** 自動データ分類（Data Classification）が行うことはどれか。

- A. 列の内容を分析して、個人情報などのセマンティックカテゴリを推定しタグを提案する
- B. テーブルを自動的にクラスタリングする
- C. データを自動的に暗号化する
- D. データを自動的に共有する

<details><summary>解答を見る</summary>

**正解: A**

列を分析して SEMANTIC_CATEGORY / PRIVACY_CATEGORY を推定し、システムタグとして付与できる。「Classification」を「Clustering」と混同させるのが定番のひっかけ。
</details>

**Q27.** 誰がどのデータにアクセスしたかを監査するために使うビューはどれか。

- A. `ACCESS_HISTORY`
- B. `LOAD_HISTORY`
- C. `QUERY_HISTORY`
- D. `GRANTS_TO_USERS`

<details><summary>解答を見る</summary>

**正解: A**

`SNOWFLAKE.ACCOUNT_USAGE.ACCESS_HISTORY` は、どのクエリがどの列・テーブルに触れたかを記録する。列レベルのリネージ追跡にも使われる。
</details>

**Q28.** データリネージ機能の目的として最も適切なものはどれか。

- A. データがどこから来てどこへ流れたかを可視化する
- B. データを暗号化する
- C. データをマスクする
- D. データのストレージコストを削減する

<details><summary>解答を見る</summary>

**正解: A**

上流・下流の依存関係を追跡し、影響分析やコンプライアンス対応に使う。Snowflake Horizon の一部。
</details>

**Q29.** セキュアビューを使うべきケースとして最も適切なものはどれか。

- A. クエリ性能を最大化したいとき
- B. ビューの定義（ロジック）を利用者に見せたくないとき、およびデータ共有に含めるとき
- C. 大量データを事前集計したいとき
- D. データを外部にアンロードしたいとき

<details><summary>解答を見る</summary>

**正解: B**

セキュアビューは定義を隠蔽し、最適化の一部をあえて無効にすることで基礎データの推測を防ぐ。**データ共有で共有できるのはセキュアビュー**であり、通常のビューは共有できない。
</details>

**Q30.** アグリゲーションポリシー（Aggregation Policy）の目的はどれか。

- A. 個別行の参照を禁じ、一定数以上のグループでの集計結果のみを返すようにする
- B. 集計クエリを高速化する
- C. 集計結果をキャッシュする
- D. 集計対象の列をマスクする

<details><summary>解答を見る</summary>

**正解: A**

プライバシー保護のため、最小グループサイズを満たさない結果を返さないようにする。プロジェクションポリシー（特定列を SELECT の出力に含めさせない）と併せて押さえる。
</details>

**Q31.** Trust Center が提供する機能はどれか。

- A. セキュリティ設定のスキャナによるリスク検出と推奨事項の提示
- B. データ共有の課金管理
- C. クエリのチューニング提案
- D. データのバックアップ

<details><summary>解答を見る</summary>

**正解: A**

CIS ベンチマークや脅威インテリジェンスに基づくスキャナパッケージを有効化し、アカウントのセキュリティポスチャを継続評価する。
</details>

---

## 3-5. 可用性・レプリケーション・その他

**Q32.** データベースのフェイルオーバー／フェイルバックを利用できる最低エディションはどれか。

- A. Standard
- B. Enterprise
- C. Business Critical
- D. VPS

<details><summary>解答を見る</summary>

**正解: C**

データベースの**レプリケーション**自体は Standard から可能だが、**フェイルオーバー／フェイルバック**は Business Critical 以上。
</details>

**Q33.** Snowflake のデータはデフォルトでどのように冗長化されているか。

- A. 単一のアベイラビリティゾーンに保存される
- B. リージョン内で複数のアベイラビリティゾーンに複製される
- C. 複数のリージョンに自動的に複製される
- D. 冗長化されない

<details><summary>解答を見る</summary>

**正解: B**

Snowflake は基盤クラウドのオブジェクトストレージを利用し、リージョン内で自動的に冗長化される。**クロスリージョンの冗長化は明示的なレプリケーション設定が必要**。
</details>

**Q34.** ユーザーがログインできる状態を保ちつつ、一時的にアクセスを止めたい。適切な操作はどれか。

- A. `ALTER USER ... SET DISABLED = TRUE`
- B. ユーザーを削除する
- C. ロールを削除する
- D. ウェアハウスをサスペンドする

<details><summary>解答を見る</summary>

**正解: A**

ユーザーを無効化すればログインできなくなるが、オブジェクトの所有関係やユーザー定義は残る。削除は不可逆な影響が大きい。
</details>

**Q35.** `SHOW GRANTS TO ROLE analyst;` が返すものはどれか。

- A. analyst ロールに付与されている権限
- B. analyst ロールを付与されているユーザー
- C. analyst ロールが所有するオブジェクト
- D. analyst ロールの作成者

<details><summary>解答を見る</summary>

**正解: A**

`SHOW GRANTS TO ROLE <role>` はそのロールが持つ権限、`SHOW GRANTS OF ROLE <role>` はそのロールが誰に付与されているかを返す。
</details>

**Q36.** アカウントのパラメータを変更できるのはどのロールか。

- A. PUBLIC
- B. SYSADMIN
- C. ACCOUNTADMIN
- D. USERADMIN

<details><summary>解答を見る</summary>

**正解: C**

アカウントレベルのパラメータ変更は ACCOUNTADMIN。セッションレベル・オブジェクトレベルのパラメータはそれぞれ対応する権限で変更できる。
</details>

**Q37.** 外部の API を Snowflake の SQL から呼び出すために必要なオブジェクトはどれか。

- A. Storage Integration
- B. API Integration と外部関数
- C. Notification Integration
- D. Security Integration

<details><summary>解答を見る</summary>

**正解: B**

外部関数（External Function）は API Integration を通じてクラウドのプロキシサービス（API Gateway など）を呼び出す。Storage Integration はステージ用、Notification Integration は Snowpipe 自動取り込み用。
</details>

**Q38.** クラウドストレージの認証情報を Snowflake に保存せずに外部ステージを構成したい。使うべきものはどれか。

- A. Storage Integration
- B. API Integration
- C. ネットワークポリシー
- D. Security Integration

<details><summary>解答を見る</summary>

**正解: A**

Storage Integration は IAM ロール等を用いた認証をカプセル化し、`CREATE STAGE` にキーを直接書かずに済む。「without storing credentials」というキーワードが出たらこれ。
</details>

**Q39.** SSO（SAML）を設定するために作成するオブジェクトはどれか。

- A. Security Integration
- B. Storage Integration
- C. API Integration
- D. Notification Integration

<details><summary>解答を見る</summary>

**正解: A**

SAML SSO や OAuth の設定は Security Integration として作成する。4 種類の Integration の使い分けは頻出。
</details>

**Q40.** ガバナンス機能に関する記述として**誤っている**ものはどれか。

- A. マスキングポリシーは列に適用される
- B. 行アクセスポリシーは行をフィルタする
- C. タグはオブジェクト階層に沿って継承される
- D. セキュアビューは通常のビューより常に高速である

<details><summary>解答を見る</summary>

**正解: D**

セキュアビューは一部の最適化が無効化されるため、通常のビューより**遅くなる可能性がある**。「常に高速」という断定は誤りの典型。
</details>
