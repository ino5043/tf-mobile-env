---
name: mobile-testing-patterns
description: Mobile test code examples - unit, BLoC, widget, golden and integration tests for Flutter, XCTest and XCUITest, JUnit and Compose tests, fixtures, fakes, coverage and CI setup. Use when writing or reviewing mobile tests.
---

# モバイルテスト パターン

テストピラミッドの各層のテストコード例。

常時読み込まれるルール `.claude/rules/mobile-testing.md` は、原則・基準・チェックリストだけを持つ。このスキルは、その原則を実装するときの具体例を提供する（TFSE-014）。

## 使い方

1. まず `.claude/rules/mobile-testing.md` の原則とチェックリストを確認する
2. 実装・レビューで具体例が必要になったら、同じフォルダの `examples.md` から該当する節を読む
3. Flutter のプロジェクトでは Dart の例を使う。Swift / Kotlin の例は、ネイティブ実装や Platform Channel を扱うときだけ参照する

## examples.md の内容

| 節 | 内容 |
|----|------|
| 1 | テストピラミッド |
| 2 | Flutter テスト（Unit / BLoC / Widget / Golden / Integration） |
| 3 | iOS テスト（XCTest / XCUITest） |
| 4 | Android テスト（JUnit / Compose Testing） |
| 5 | テストデータ管理（Fixture / Factory、Mock / Fake の使い分け） |
| 6 | Device Farm テスト（Firebase Test Lab） |
| 7 | テストカバレッジと CI 設定 |

例は mockito で書かれている。プロジェクトが mocktail を使っている場合は、プロジェクトの流儀に合わせる。TDD の進め方は `/mobile-tdd` と mobile-tdd-guide エージェントを使う。
