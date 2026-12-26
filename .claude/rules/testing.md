---
paths:
  - "GitHubFinder/**/*.swift"
  - "GitHubFinderTests/**/*.swift"
  - "Packages/**/*.swift"
---

# テストの規約

- Reducer の挙動を変更したら、対応する `TestStore` のテストを同じ PR で追加・更新する。
- Repository / DataSource の挙動を変更したら、対応するテストを同じ PR で追加・更新する。
- ユニットテストは Swift Testing（`@Test`、`#expect`、`#require`）で書く。
- 各テストに `// Arrange:`、`// Act:`、`// Assert:` のコメントを付け、コロンのあとに何を用意・実行・検証するかを書く。
- 依存クライアントの応答が `@Shared` の State を書き換えるテストでは、`EffectGate` で応答を待たせ、`store.send` の検証が終わってから `open()` する。待たせないと、応答が先に処理されてテストが不安定になる。
