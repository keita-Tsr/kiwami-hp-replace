## Development

When starting the dev server, use background mode:

```
astro dev --background
```

Manage the background server with `astro dev stop`, `astro dev status`, and `astro dev logs`.

## Documentation

Full documentation: https://docs.astro.build

Consult these guides before working on related tasks:

- [Adding pages, dynamic routes, or middleware](https://docs.astro.build/en/guides/routing/)
- [Working with Astro components](https://docs.astro.build/en/basics/astro-components/)
- [Using React, Vue, Svelte, or other framework components](https://docs.astro.build/en/guides/framework-components/)
- [Adding or managing content](https://docs.astro.build/en/guides/content-collections/)
- [Adding styles or using Tailwind](https://docs.astro.build/en/guides/styling/)
- [Supporting multiple languages](https://docs.astro.build/en/guides/internationalization/)


## 作業開始時

- 最初に以下を読むこと
  - docs/requirements.md
  - docs/spec.md
  - docs/tech-selected.md
  - docs/local/roadmap.md
- 現在のブランチとGitの状態を確認すること
- 編集する前に、目的と変更範囲を説明すること

## 実装ルール

- AstroとTypeScriptの既存構成を維持する
- 要件や仕様を勝手に変更しない
- 関係のないコードを修正しない
- 秘密情報をGitへ追加しない

## 確認ルール

- 実装後に `npm run build` を実行する
- 必要に応じてPCとスマートフォン表示を確認する
- エラーが出た場合は修正してから完了とする

## 必ずユーザーへ確認する操作

以下を行う直前に作業を止め、影響を説明すること。

- 費用の発生
- 有料プランへの変更
- DNSの変更
- メール設定の変更
- 外部サービスへの公開
- APIキーなどの秘密情報の入力
- ファイルやデータの削除

## 作業完了時

- 変更した内容
- 確認結果
- 残っている課題
- 次に行う作業

を初心者にも分かる日本語で説明すること。