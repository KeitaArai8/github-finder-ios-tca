---
name: verify
description: GitHubFinder を専用シミュレータでビルド・起動し、変更した画面を実際に操作して動作を確かめる。xcodebuild や simctl を直接実行する代わりに使うと、チュートリアルの省略、英字入力、Package.resolved の固定まで済んだ状態で確認を始められる。画面・Reducer・Data 層のコードを変更したあと、コミットや完了報告の前に使う。「動作確認して」「アプリを動かして」「スクショを撮って」と頼まれたときにも使う。ドキュメントや CI 設定だけの変更では使わない。
---

# /verify — 変更をアプリで確かめる

変更した画面を操作し、期待どおりの表示になったことを見てから報告する。ビルドとテストが通っても、表示や操作の不具合は残ることがあるため。

## 1. ビルドして起動する

リポジトリ直下で実行する。

専用シミュレータがすでにあるときは、先にシミュレータ操作ツールで接続する。ほかのセッションが使用中と表示されたら、以降の手順に出てくる `GitHubFinder Verify` をすべて `GitHubFinder Verify 2` に変えて実行する。同じシミュレータで進めると、`uninstall` が相手の確認を壊すため。

```bash
set -e
SIM="GitHubFinder Verify"
xcrun simctl list devices available | grep -qF "$SIM (" || xcrun simctl create "$SIM" "iPhone 17"
xcrun simctl bootstatus "$SIM" -b
xcrun simctl spawn "$SIM" defaults write -g AppleKeyboards -array "en_US@sw=QWERTY;hw=Automatic"

xcodebuild build -quiet \
  -project GitHubFinder.xcodeproj -scheme GitHubFinder \
  -destination "platform=iOS Simulator,name=$SIM" \
  -derivedDataPath DerivedData \
  -onlyUsePackageVersionsFromResolvedFile -skipMacroValidation \
  CODE_SIGN_IDENTITY=-

xcrun simctl uninstall "$SIM" com.k-arai.GitHubFinder
xcrun simctl install "$SIM" DerivedData/Build/Products/Debug-iphonesimulator/GitHubFinder.app
xcrun simctl launch --terminate-running-process "$SIM" com.k-arai.GitHubFinder \
  -hasCompletedTutorial YES -AppleLanguages "(ja)"
```

- **専用シミュレータだけを使う**: ほかのシミュレータには別のアプリやデータが入っていることがある。
- **`AppleKeyboards`**: 日本語キーボードのままだと、入力した英字の検索語がかなに変換される。
- **`-onlyUsePackageVersionsFromResolvedFile`**: 付けないと、`Package.resolved` の依存バージョンが書き換わることがある。
- **`uninstall`**: 前回のお気に入りと検索履歴を消す。残っていると、下の表の操作の結果が変わる。専用シミュレータのデータは確認用なので、消してよい。
- **`-hasCompletedTutorial YES`**: 初回チュートリアルを飛ばす。チュートリアルを変更したときは、この引数なしで起動する。
- **`-AppleLanguages "(ja)"`**: 下の表の文言と画面の表示をそろえる。

## 2. 画面を操作する

タップと文字入力は `simctl` ではできない。使えるシミュレータ操作ツール（デスクトップアプリの iOS Simulator ツール、Xcode の MCP サーバーなど）に、専用シミュレータを指定して使う。どれも使えなければ、起動画面のスクリーンショットまで確かめ、操作は未確認と報告する。

変更に関係する行と、その操作で影響を受ける画面を確かめる。変更した画面や状態が表にないときは、そこへ行き着く操作と期待する表示を先に決めてから確かめる。

| 画面 | 操作 | 期待する表示 |
|---|---|---|
| 検索 | 検索欄に `swift-composable-architecture` と入力 | 「検索中...」のあと、`pointfreeco/swift-composable-architecture` を含む一覧 |
| 検索 | 行の「お気に入りに追加」をタップ | ボタンが「お気に入りから削除」に変わる |
| 検索 | 「閉じる」で検索を終える | 「最近の検索」に検索語が残る |
| お気に入り | タブを開く | 追加したリポジトリと、その言語のフィルタ |
| 設定 | タブを開く | 「プライバシーポリシー」「利用規約」「バージョン」 |

- 検索欄は、タップしたあとカーソルが出たことを確かめてから入力する。起動直後は 1 回のタップで入力状態にならず、文字が入らないことがある。
- キーボードが出ている間はタブバーが隠れる。「閉じる」をタップしてからタブを切り替える。
- GitHub API は認証なしで、検索は 1 分に 10 回まで。エラー表示が出たら、1 分待ってからやり直す。

スクリーンショットは `xcrun simctl io "GitHubFinder Verify" screenshot <保存先>` で撮り、リポジトリの外に保存する。

## 3. ユニットテストを実行する

```bash
RESULT="$(mktemp -d)/Verify.xcresult"
STATUS=0

xcodebuild test -quiet \
  -project GitHubFinder.xcodeproj -scheme GitHubFinder \
  -destination "platform=iOS Simulator,name=GitHubFinder Verify" \
  -derivedDataPath DerivedData \
  -onlyUsePackageVersionsFromResolvedFile -skipMacroValidation \
  -only-testing:GitHubFinderTests -parallel-testing-worker-count 1 \
  -resultBundlePath "$RESULT" \
  CODE_SIGN_IDENTITY=- || STATUS=$?

xcrun xcresulttool get test-results summary --path "$RESULT"
(exit $STATUS)
```

- `-parallel-testing-worker-count 1`: シミュレータの複製を作らせないための指定。
- `-quiet` を付けると件数が出ないため、合否と件数は、`xcresulttool` が出す `result`、`passedTests`、`failedTests` で確かめる。

## 4. 報告する

- 操作した画面と、見えた結果
- テストの結果
- 確かめていないこと（なければ「なし」）

最後に `git status -s` を実行し、意図しない変更が残っていないことを確かめる。
