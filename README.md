# ホームページ共同開発の練習

HTML・CSSでホームページを作成し、GitHubでの共同開発を練習するリポジトリです。

## 役割分担

| 担当 | 作業内容 | ブランチ |
| --- | --- | --- |
| kimiting | ヘッダー・ナビゲーション | `feature/header-navigation` |
| Codex | お問い合わせページ | `feature/contact-page` |

## 開発の流れ

1. 担当の作業用ブランチでファイルを編集する。
2. 差分を確認し、`git add`、`git commit`を行う。
3. 作業用ブランチをGitHubにプッシュする。
4. `main`に向けてプルリクエストを作成する。
5. kimitingが内容を確認した後、GitHub上でマージする。

初回のREADMEによるリポジトリ初期化を除き、`main`には直接変更を加えません。
Codexは各ステップで確認を待ち、無断でマージしません。
