# レビューの指示

## Important にするもの

- クラッシュ、データの消失、誤った表示や状態遷移につながる不具合
- お気に入りの一覧が、SwiftData、検索画面、お気に入り画面、Widget の間で食い違う変更
- `GitHubFinderData` または Widget が `ComposableArchitecture` に依存する変更（Data は Widget と共有するため）
- Reducer が `@Dependency` を通さずに、API、DB、UserDefaults、時計を直接使う変更

命名、書き方、リファクタリングの提案は、重くても Nit とする。

## 毎回確かめるもの

- Reducer、Repository、DataSource の挙動を変えた PR に、対応するテストの変更がある
- 不具合の指摘には、根拠になるコードの `file:line` を添える

## 指摘しないもの

- `Package.resolved` と `project.pbxproj` の、ツールが生成した差分の書式
