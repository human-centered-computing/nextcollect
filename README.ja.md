[English](README.md) · [Türkçe](README.tr.md) · [Deutsch](README.de.md) · [العربية](README.ar.md) · [Kurmancî](README.ku.md) · [Español](README.es.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md)

# NextCollect

## 目的

NextCollect は、設定した間隔で許可済みの情報源からデータを自動取得し、出所付きで観測を記録する。人を中心にした分析・報告に利用できる信頼性のある履歴データセットを用意し、繰り返しの手作業を減らす。

**許可された情報源 → 定期収集 → 検証と正規化 → 冪等な永続化 → 実行記録と監視。**

## 対象範囲の案

- 機関ごとに情報源、コネクター、収集予定（間隔またはカレンダー）、時間帯、許可フィールド、保存先、責任者、保持方針を定義する。
- 版管理された最小権限のコネクターを通じ、承認済みの API、データベース、またはファイルから取得する。情報源と取得それぞれの時刻、情報源識別子、実行 ID、スキーマ版を保存する。
- レコードを検証し、再試行で重複させずに検証済みデータを保存する。方針に従い履歴のスナップショットまたは増分を保持する。未実施の収集時間帯、エラー、再試行結果を追跡し、制御された再実行や補完を可能にする。
- 実行状態、最後の成功時刻、鮮度を表示し、障害が続けば担当者に通知する。認証情報をコード、ログ、エクスポートに含めない。

## モジュール間の境界

NextCollect は定期収集ジョブ、チェックポイント、収集履歴を担当する。NextIntegration は再利用可能なコネクター、NextData は構造化データ管理とスキーマ、NextStorage はファイルとオブジェクトの保存を担当する。NextForm は人が提出するフォームであり定期取得ではない。NextConfig は機関固有の設定、NextID/NextRole は人とサービス主体の認可、NextLog/NextMonitor と NextAudit は監視や独立監査の証拠を担当する。

## 受け入れ基準の案

合成または明示的に許可されたデータで、設定間隔での収集、正しい時刻と出所、冪等な再試行、情報源停止からの復旧、無効レコードの検証・隔離、テナント分離、認可されたアクセス、保持方針の適用を実証する。手作業の負荷とデータ鮮度を事前に定めた基準と比較する。実装は人への便益が確認された証拠ではない。

- **独立した製品リポジトリ:** [NextCollect](https://github.com/human-centered-computing/nextcollect)
- [フレームワーク仕様](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextCollect/README.md) · [フレームワークのカタログ](https://github.com/human-centered-computing/nextlife-framework/blob/main/README.md) · [NextRoadmap の分析](https://github.com/human-centered-computing/nextroadmap/tree/main/NextCollect)
- [NextIntegration](https://github.com/human-centered-computing/nextintegration) · [NextData](https://github.com/human-centered-computing/nextdata) · [NextStorage](https://github.com/human-centered-computing/nextstorage) · [NextConfig](https://github.com/human-centered-computing/nextconfig) · [NextID](https://github.com/human-centered-computing/nextid) · [NextRole](https://github.com/human-centered-computing/nextrole) · [NextLog](https://github.com/human-centered-computing/nextlog) · [NextMonitor](https://github.com/human-centered-computing/nextmonitor) · [NextAudit](https://github.com/human-centered-computing/nextaudit) · [NextForm](https://github.com/human-centered-computing/nextform)

**状況：**非公開の文書・計画作業用スペース。リポジトリ作成は収集サービス、スケジューラー、接続された情報源、定期ジョブ、本番データの収集またはデプロイを認可するものでも、稼働の実績を示すものでもない。
