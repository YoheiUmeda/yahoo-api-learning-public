# yahoo-api-learning-public

Yahoo!ショッピング商品検索APIを利用したWeb API学習アプリケーションの、公開用ページ一式です。

## このリポジトリの目的

このリポジトリは、Web API（Yahoo!ショッピング商品検索API）の学習・技術検証を目的として個人で
開発しているアプリケーションについて、その概要・プライバシーポリシー・利用規約などを公開するための
静的サイトを管理するものです。

**このリポジトリにはアプリケーション本体のソースコードは含まれていません。** ここに含まれるのは、
GitHub Pagesで公開する案内ページ（HTML / CSS）のみです。

## 公開ページ一覧

- `index.html` — ホーム（アプリケーション概要の紹介）
- `about.html` — アプリケーション概要
- `privacy.html` — プライバシーポリシー
- `terms.html` — 利用規約
- `sitemap.html` — サイトマップ（人間向け）
- `sitemap.xml` — サイトマップ（検索エンジン向け）
- `robots.txt` — クローラー向け設定
- `404.html` — 404エラーページ
- `styles.css` — 共通スタイルシート

## ローカルでのプレビュー方法

このディレクトリで以下を実行し、ブラウザで `http://localhost:8080/` を開いてください。

```
python -m http.server 8080
```

## GitHub Pages URL

https://YoheiUmeda.github.io/yahoo-api-learning-public/

## コンテンツの更新方法

対象のHTMLファイルを編集し、`main` ブランチにpushしてください。GitHub Actionsのワークフロー
（`.github/workflows/pages.yml`）が自動的に実行され、GitHub Pagesへ再デプロイされます。

## デプロイの仕組み

`main` ブランチへのpushをトリガーに、GitHub Actionsが以下を実行します。

1. リポジトリのチェックアウト
2. Pages設定の構成（`actions/configure-pages`）
3. 静的ファイルのアップロード（`actions/upload-pages-artifact`）
4. GitHub Pagesへのデプロイ（`actions/deploy-pages`）

## 問い合わせ先

お問い合わせは、このリポジトリのIssues、またはGitHubプロフィールをご利用ください。

- [GitHub Issues（このリポジトリ）](https://github.com/YoheiUmeda/yahoo-api-learning-public/issues)
- [GitHubプロフィール](https://github.com/YoheiUmeda)

## 注意事項

- Client ID等のAPI認証情報は、このリポジトリに絶対にコミットしないでください。
- APIキーは、このリポジトリに絶対にコミットしないでください。
- `.env` ファイルは、このリポジトリに絶対にコミットしないでください。
- 実際の商品データや検索履歴等を、この公開ページに掲載しないでください。
