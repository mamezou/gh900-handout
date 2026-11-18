> **このリポジトリは 2026-11-18 に [training-demos の github/gh900/handout](https://github.com/mamezou/training-demos/tree/main/github/gh900/handout) へ移しました。** これからの更新は移動先で行います。このリポジトリはアーカイブして、更新しません。

# GH-900 GitHub Foundations 受講者向け配布資料

研修で使う演習（GitHub Skills / Microsoft Learn）は英語です。このリポジトリに日本語の手順を置いています。
演習中は、英語の画面とこの日本語を並べて読んでください。

## 使い方

- 演習は GitHub Skills の日本語版テンプレート（`mamezou/skills-ja-*`）から始めます。手順は自分のリポジトリの Issues（M15 は README）に日本語で表示されます。各資料の「演習の開始」リンクから作ってください。
- 各演習は「開始リンク」から自分のリポジトリを作って始めます。リンクは各ファイルの冒頭にあります。
- ボタン名、ファイル名、ブランチ名、コミットメッセージは、画面と同じにするため英語のままです。**指定された名前は変えずに入力してください。** 自動チェックがその名前を見ています。
- 作ったリポジトリと Codespace は、研修が終わるまで削除しないでください（後のモジュールで使います）。Codespace は停止だけしてください。
- 各モジュールの最後に、Microsoft Learn の「モジュール評価」（知識チェック、日本語）を受けます。Learn へのサインインが必要です。
- **日本語の資料は英語の原本を訳したものです。訳と画面が食い違うとき、または訳の意味が取れないときは、英語の原本を正として確認してください。** 原本のリンクは各表の「原本（英語）」列にあります。
- 手順を進める場所は、原本ではなく自分のリポジトリの **Issues**（M15 は README）です。自動チェックは自分のリポジトリを見ているため、原本は読む用として開いてください。

## 出典とライセンス

この資料の演習手順（M01・M02・M04・M05・M06・M08・M11・M14・M15）は、[GitHub Skills](https://github.com/skills) の各演習（GitHub, Inc. ほか、MIT ライセンス）にもとづく日本語訳と補足です。元のライセンス文は [LICENSE](LICENSE) に置いています。

## はじめに

| 資料 | 用途 |
| --- | --- |
| [研修で最初に開く 3 つのサイト](access-guide.md) | 初日の冒頭。ESI (Training Key)・Learn・GitHub のサインイン先と手順 |
| [GitHub アカウントの作成とサインイン](github-account-setup.md) | 初日の冒頭。アカウントが未作成の人はここから |

## Day 1

| モジュール | 資料 | 演習の場所 | 原本（英語） |
| --- | --- | --- | --- |
| M01 Git の概要 | [演習 1：Git を試す](m01-exercise.md) | Codespace（CLI と VS Code） | [原本](https://github.com/skills/introduction-to-git) |
| M01 補足 | [変更の確認、ファイルの除外、コミットのやり直し](m01-git-supplement.md) | 自習用 | — |
| M02 GitHub の概要 | [演習 2：GitHub のガイドツアー](m02-exercise.md) | ブラウザー | [原本](https://github.com/skills/introduction-to-github) |
| M04 コードスキャン (任意実施) | [演習 4：CodeQL でコードスキャン](m04-exercise.md) | ブラウザー | [原本](https://github.com/skills/introduction-to-codeql) |
| M05 GitHub Copilot | [演習 5：Copilot を使い始める](m05-exercise.md) | Codespace | [原本](https://github.com/skills/getting-started-with-github-copilot) |
| M06 Codespaces | [演習 6：Codespaces でコーディング](m06-exercise.md) | Codespace | [原本](https://github.com/skills/code-with-codespaces) |
| M08 Markdown | [演習 8：Markdown でコミュニケーション](m08-exercise.md) | ブラウザー | [原本](https://github.com/skills/communicate-using-markdown) |

## Day 2

| モジュール | 資料 | 演習の場所 | 原本（英語） |
| --- | --- | --- | --- |
| M09 オープンソースへの貢献 | [演習 9：最初の pull request](m09-exercise.md) | ブラウザー + Codespace | [原本](https://github.com/firstcontributions/first-contributions) |
| M10 InnerSource | [リポジトリ診断チェックリスト](m10-checklist.md) | 講師の画面共有を見て判定 | [原本](https://learn.microsoft.com/en-us/training/modules/manage-innersource-program-github/) |
| M11 セキュアなリポジトリ | [演習 11：サプライチェーンを保護する](m11-exercise.md) | ブラウザー | [原本](https://github.com/skills/secure-repository-supply-chain) |
| M14 pull request | [演習 14：pull request をレビューする](m14-exercise.md) | ブラウザー | [原本](https://github.com/skills/review-pull-requests) |
| M15 リポジトリ履歴 | [演習 15：点をつなげる](m15-exercise.md) | ブラウザー | [原本](https://github.com/skills/connect-the-dots) |
| M16 Copilot と Python | [演習 16：Python Web API を更新する](m16-exercise.md) | Codespace | [原本](https://learn.microsoft.com/en-us/training/modules/introduction-copilot-python/5-exercise-python-web-api) |

## 参考

- [GH-900 試験の学習ガイド](https://learn.microsoft.com/ja-jp/credentials/certifications/resources/study-guides/gh-900)
- [GitHub Foundations Part 1（Learn、日本語）](https://learn.microsoft.com/ja-jp/training/paths/github-foundations/)
- [GitHub Foundations Part 2（Learn、日本語）](https://learn.microsoft.com/ja-jp/training/paths/github-foundations-2/)
- [GitHub Docs（日本語）](https://docs.github.com/ja)
