# リサーチメモ

将来の判断や実装に影響するアプリ開発リサーチをここに保存します。

## 保存する場合

次のような調査は保存します。

- framework、library、platform、service の比較。
- API 挙動、制限、価格に影響する条件、互換性。
- security、privacy、compliance、運用に関するガイダンス。
- 日付、version、source link がないと古くなりやすい情報。

短い一問一答は、後続の判断に影響しない限り保存しなくて構いません。

## 命名規則

次の形式を使います。

```text
YYYY-MM-DD-topic.md
```

例:

- `2026-07-05-map-library-comparison.md`
- `2026-07-05-auth-provider-options.md`

topic は小文字のハイフン区切りにします。

## 編集ルール

`researcher` サブエージェントは、このディレクトリ内の Markdown を作成・更新できます。アプリコード、設定、標準、テンプレート、スクリプト、計画は編集しません。

リサーチメモには、source URL、source date、target version、確認済み事実、仮定、未決事項を記録します。secret、credential、private URL、機微な内部情報は含めません。

