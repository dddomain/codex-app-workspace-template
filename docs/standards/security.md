# セキュリティ標準

## 秘密情報

- `.env` の値、API キー、トークン、秘密鍵、認証情報、本番設定を出力、要約、commit、公開しない。
- 秘密ファイルは、必要な場合に限り存在や期待されるキー名だけを確認する。
- 秘密ではないプレースホルダーには `.env.example` を使う。
- ログ、スクリーンショット、生成レポート、貼り付けられたターミナル出力も秘密情報漏えい経路として扱う。

## 環境ファイルと認証情報

- 認証情報の値を読み取ったり出力したりしない。
- 明示的な承認なしに、秘密情報を変更、ローテーション、削除しない。
- 本番認証情報をリポジトリへ保存しない。

## 認証と認可

次を確認します。

- 各 route、API、action、data object に誰がアクセスできるか。
- UI チェックだけでなく、server-side authorization が実施されているか。
- session 期限、token 検証、role check、ownership check。
- 未知の user、role、resource に対する default-deny。

## 入力検証

- 信頼できない入力は境界で検証する。
- request body、query parameter、upload file、外部 API response、local file は、証明できない限り信頼しない。
- 可能な場合は schema validation または framework 標準の validation を使い、場当たり的な文字列処理を避ける。

## ログとデータ取扱い

- secret、token、password、private key、個人情報、機微な業務データを log に出さない。
- error と diagnostic では機微な値を redact する。
- user data を扱うアプリでは、保存期間と削除挙動を明確にする。

## 依存関係

依存関係を追加する前に次を行います。

- 明示的な承認を得る。
- 保守状況、license、既知のセキュリティ問題、transitive dependency の影響を確認する。
- 必要に応じて standard library または既存依存関係を優先する。

## ネットワークと外部 API

外部 API 呼び出し、download、package install、telemetry、network access には明示的な承認が必要です。利用する service、目的、送信データ、認証方式、失敗時の挙動を記録します。

