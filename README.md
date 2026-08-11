# SnowPro Core (COF-C03) 試験対策

Snowflake **SnowPro Core Certification COF-C03**（2026年2月16日リリース。旧 COF-C02 は英語版 2026年5月14日で提供終了）向けの学習ノートと問題集。

## 目次

### 解説編
| ファイル | 内容 |
|---|---|
| [docs/00-exam-overview.md](docs/00-exam-overview.md) | 試験概要・出題範囲・当日の時間戦略 |
| [docs/01-exam-tactics.md](docs/01-exam-tactics.md) | 解答テクニック（「断定表現はバツ」は通用するか／消去法のルール） |
| [docs/02-cheatsheet.md](docs/02-cheatsheet.md) | 暗記用チートシート（数値・紛らわしいペア・エディション別機能） |

### 問題集（全 200 問）
| ファイル | ドメイン | 配点 | 問題数 |
|---|---|---|---|
| [questions/01-architecture.md](questions/01-architecture.md) | Snowflake AI Data Cloud の機能とアーキテクチャ | 約31% | 60 |
| [questions/02-querying-performance.md](questions/02-querying-performance.md) | クエリ・パフォーマンス・変換 | 約21% | 42 |
| [questions/03-governance.md](questions/03-governance.md) | アカウントアクセスとガバナンス | 約20% | 40 |
| [questions/04-data-loading.md](questions/04-data-loading.md) | データロードと接続性 | 約18% | 36 |
| [questions/05-collaboration.md](questions/05-collaboration.md) | データコラボレーション | 約10% | 22 |

各問題は `<details>` で解答・解説を折りたたんでいます。GitHub 上ではクリックで開けます。

## 使い方（推奨手順）

1. `docs/00` `docs/01` を読んで試験の形と解き方の型を把握する
2. ドメイン別問題集を **配点の大きい 01 → 02 → 03 → 04 → 05 の順**で解く
3. 間違えた問題のキーワードを `docs/02-cheatsheet.md` で復習する
4. 2周目は解説を読まずに 8 割を目標にする

## 注意事項

- 本教材は公式ドキュメントおよび公開情報をもとに作成した**独自の練習問題**です。実際の試験問題ではありません。
- `examtopics` `certempire` などのいわゆるダンプサイトは、内容が旧 COF-C02 準拠で古いうえに Snowflake の受験規約違反（認定剥奪リスク）にあたるため使用しないでください。
- 数値や仕様は Snowflake のリリースにより変わります。最終確認は必ず[公式ドキュメント](https://docs.snowflake.com/)と公式 Exam Guide (PDF) で行ってください。
