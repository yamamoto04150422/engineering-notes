# engineering-notes

フロントエンドエンジニアとして学んだこと・考えたことを残すナレッジベースです。
技術ドキュメントだけでなく、設計の考え方、仕事への取り組み方、読書メモも含みます。

## 構成

| フォルダ | 内容 |
|---|---|
| `document/` | 技術ドキュメント。`frontend/`、`backend/`、`api/`（HTTP・OpenAPI・REST）、`infra/`（Docker・クラウド・CI/CD）、`git/`、`security/`、`vscode/` |
| `design-document/thinking/` | 設計の考え方。BFF、RPC、テストフェーズ、要件定義など |
| `work/` | 仕事への取り組み方。ディープワーク、ペアプロ、リモート組織（GitLab）など |
| `reading/` | 読書メモ。テーマごとにまとめる |
| `link/` | 参考リンク集 |

## 主な技術スタック

Next.js / React / TypeScript / Spring Boot

## 書き方のルール

- 1ファイル1テーマ
- フォルダ名は小文字のケバブケース（例：`jest-rtl`、`open-api`）
- Markdownのファイル名はパスカルケース（例：`HttpCache.md`）
- 読書メモは本ごとではなくテーマごとにまとめる
- 「読んだ内容」と「仕事でどう使うか」を分けて書く

## 経緯

もともとは [next-express](https://github.com/yamamoto04150422/next-express) の `memo/` 配下で管理していました。
コミット履歴ごとこのリポジトリに移しています。
