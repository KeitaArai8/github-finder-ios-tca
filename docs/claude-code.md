# Claude Code の使い方

このリポジトリで Claude Code を使うための構成と、日々の流れをまとめます。Claude への指示ではなく、人が読むための説明です。

## 構成

伝える内容の性質に合わせて、置くファイルを分けています。

| ファイル | 役割 | 読み込まれるとき |
|---|---|---|
| [CLAUDE.md](../CLAUDE.md) | すべての作業で守ること。コードから分かることは書かない | セッションの開始時 |
| [.claude/rules/testing.md](../.claude/rules/testing.md) | テストの規約 | 対象の Swift ファイルを開いたとき |
| [.claude/skills/verify](../.claude/skills/verify/SKILL.md) | アプリを動かして確かめる手順 | アプリのコードを変更したあとと、動作確認を頼んだとき |
| [.claude/skills/defacto-check](../.claude/skills/defacto-check/SKILL.md) | 公式ドキュメントの変更を調べる手順 | `/defacto-check` を実行したとき |
| [.claude/settings.json](../.claude/settings.json) | 秘密ファイルの読み取り禁止 | 常に適用される |
| [REVIEW.md](../REVIEW.md) | レビューで重く見る点と、指摘しない点 | `/code-review` を実行したとき（`main` にある内容が使われる） |

指示文は Claude が読んで従うもので、必ず守られる保証はありません。Claude Code の機能として止めたいことは `settings.json` に書きます。ただし、読み取り禁止が効くのは、ファイルを読むツールと `cat` などの一部のコマンドです。スクリプトが自分でファイルを開く場合は止められないため、秘密ファイルはリポジトリに置かないでください。

新しい指示は、Claude が実際に間違えたときに足します。先回りして増やすと、大事な指示が埋もれるためです。

## 日々の流れ

1. **完了条件を伝える**: 手順ではなく、どうなれば終わりかを書きます。
   > お気に入りを名前順に並べたとき、大文字と小文字を区別しないようにして。テストを追加し、アプリの画面でも並び順を確かめたら完了。
2. **Claude に確かめさせる**: アプリのコードを変更したら、`verify` で画面とユニットテストを確かめます。
3. **差分を見てコミットする**: 1 つのコミットには 1 つの目的だけを入れます。
4. **レビューする**: PR を出す前に `/code-review` を実行します。指摘は、根拠のコードを確かめてから直します。
5. **PR を出す**: [CONTRIBUTING.md](../CONTRIBUTING.md) に従います。`main` へのマージは人が判断します。

## 採用したもの、見送ったもの

Claude Code の公式ドキュメントと、開発者の Boris Cherny が紹介した 12 の習慣を参考にしました。習慣の内容は、本人の投稿ではなく[紹介記事](https://news.sulat.com/2026/12/24/boris-cherny-claude-code-workflow/)で確認しています。

| 習慣 | 判断 | 理由 |
|---|---|---|
| Claude 自身に確かめさせる | 採用 | `verify` で、ビルドやテストでは分からない表示の不具合も見つけられる |
| 手順ではなく目標を伝える | 採用 | 「日々の流れ」の 1 で使う |
| 方針を文書に残す | 一部採用 | 脅威モデルは [SECURITY.md](../SECURITY.md)、作らないものは [README](../README.md#やらないこと)に書く。設計は README にあるため、文書を分けない |
| レビューを自動化する | 一部採用 | `/code-review` を手元で実行する。PR ごとの自動実行は、1 人で開発する規模では使わない |
| 定型作業を定期実行する | 見送り | 依存の更新は Dependabot で足りる。`defacto-check` は前回の結果を手元に保存するため、クラウドでの定期実行には向かない |
| 外部ツールをつなぐ | 見送り | 監視やエラー収集のサービスを使っていない |
| 速度の目標を決める | 見送り | 改善したい遅い操作が、今のところない |
| Projects、クラウド実行、auto mode、解説の作成、難しい課題への再挑戦 | 対象外 | リポジトリの構成ではなく、使う人が選ぶもの |

編集のたびに自動で整形する hook も見送りました。整形ツールの標準設定では既存ファイルの半分以上が書き換わり、変更の意図が差分から読み取れなくなるためです。

## 参考

- [Best practices for Claude Code](https://code.claude.com/docs/en/best-practices)
- [CLAUDE.md と rules](https://code.claude.com/docs/en/memory)
- [Skills](https://code.claude.com/docs/en/skills)
- [Permissions](https://code.claude.com/docs/en/permissions)
- [/code-review](https://code.claude.com/docs/en/code-review-local)
