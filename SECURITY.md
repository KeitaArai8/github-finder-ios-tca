# Security Policy

## Supported Versions

このリポジトリは学習用サンプルアプリのため、バージョン管理されたリリースは行っていません。セキュリティ修正は `main` ブランチに直接適用します。

## Reporting a Vulnerability

脆弱性を発見された場合は、**公開 Issue を作成しないでください**。以下の手順でご報告をお願いします。

1. **GitHub Security Advisories** から非公開でレポートを送信
   - リポジトリの **Security** タブ → **Report a vulnerability**
   - 詳細: [GitHub Docs - Privately reporting a security vulnerability](https://docs.github.com/en/code-security/security-advisories/guidance-on-reporting-and-writing-information-about-vulnerabilities/privately-reporting-a-security-vulnerability)

### Response Time

- **初回応答**: 7 営業日以内
- **修正公開**: 内容の重大度に応じて協議

## Scope

本アプリの想定動作:

- GitHub の **公開 Search API** を認証なしで利用
- 氏名やメールアドレスなどの個人情報は扱いません
- お気に入り情報（公開リポジトリのメタデータのみ）を SwiftData でローカル保存
- 検索履歴を UserDefaults でローカル保存
- App Group 経由で Widget Extension とデータを共有（端末内のみ）

## Threat Model

- **使う人と場所**: 学習目的の開発者が、自分のシミュレータや端末で使います。アプリ専用のサーバーはありません。
- **守るもの**: お気に入りと検索履歴です。失われたり壊れたりすると困りますが、認証情報は含みません。
- **信頼しない入力**: GitHub API の応答です。リポジトリ名や説明文は誰でも自由に書けるため、画面の表示、URL の組み立て、画像の読み込みでは、不正な値が来る前提でコードを書きます。
- **受け入れているリスク**:
  - 検索語は、検索のために GitHub へ送られます。端末内では検索履歴として保存され、端末のログにも伏せずに記録されます。
  - 認証なしで API を使うため、回数制限に達すると一時的に検索できません。

認証や個人情報を扱う機能を加えるときは、先にこの節を見直します。

## Out of Scope

以下は本リポジトリのスコープ外です:

- 依存ライブラリ（The Composable Architecture とその依存ライブラリ、Apple 公式フレームワーク）の脆弱性 → 各 upstream に報告してください
- 物理アクセス・jailbreak 端末を前提とした攻撃
- ソーシャルエンジニアリング
- フォーク後の独自改変による脆弱性

## Security Best Practices

本アプリで実装済みのセキュリティ対策:

- ✅ HTTPS 強制（App Transport Security）
- ✅ URL のサニタイズ（`URLComponents` による自動 percent-encoding）
- ✅ SQL インジェクション耐性（SwiftData `#Predicate` マクロ）
- ✅ 認証情報・API キーのハードコードなし
- ✅ 認証情報のログ出力なし（認証情報を扱わないため）
- ✅ App Group の最小権限設定
