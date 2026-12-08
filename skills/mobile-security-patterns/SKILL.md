---
name: mobile-security-patterns
description: Mobile security implementation examples - certificate pinning, secure storage, root/jailbreak detection, obfuscation, biometric auth and TLS configuration, mapped to OWASP Mobile Top 10. Use when implementing or reviewing auth, token storage or network code.
---

# モバイルセキュリティ パターン

OWASP Mobile Top 10 に沿ったセキュリティ実装のコード例。

常時読み込まれるルール `.claude/rules/mobile-security.md` は、原則・基準・チェックリストだけを持つ。このスキルは、その原則を実装するときの具体例を提供する（TFSE-014）。

## 使い方

1. まず `.claude/rules/mobile-security.md` の原則とチェックリストを確認する
2. 実装・レビューで具体例が必要になったら、同じフォルダの `examples.md` から該当する節を読む
3. Flutter のプロジェクトでは Dart の例を使う。Swift / Kotlin の例は、ネイティブ実装や Platform Channel を扱うときだけ参照する

## examples.md の内容

| 節 | 内容 |
|----|------|
| 1 | OWASP Mobile Top 10 対応表 |
| 2 | 証明書ピンニング（Dart / Swift / Kotlin） |
| 3 | シークレット管理（flutter_secure_storage / Keychain / Android Keystore） |
| 4 | Root / Jailbreak 検出 |
| 5 | 難読化（R8 / ProGuard、Flutter `--obfuscate`） |
| 6 | バイオメトリクス認証 |
| 7 | クリップボード保護 |
| 8 | スクリーンキャプチャ防止 |
| 9 | SSL/TLS 設定（Network Security Config、ATS） |
