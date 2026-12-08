---
name: mobile-architecture-patterns
description: Clean Architecture code examples for mobile apps - layer rules, UseCase, Repository, BLoC, Riverpod, MVVM and directory templates for Flutter, iOS and Android. Use when designing or reviewing feature structure.
---

# モバイルアーキテクチャ パターン

Clean Architecture（Presentation / Domain / Data）に沿った機能の構成と、状態管理パターンのコード例。

常時読み込まれるルール `.claude/rules/mobile-architecture.md` は、原則・基準・チェックリストだけを持つ。このスキルは、その原則を実装するときの具体例を提供する（TFSE-014）。

## 使い方

1. まず `.claude/rules/mobile-architecture.md` の原則とチェックリストを確認する
2. 実装・レビューで具体例が必要になったら、同じフォルダの `examples.md` から該当する節を読む
3. Flutter のプロジェクトでは Dart の例を使う。Swift / Kotlin の例は、ネイティブ実装や Platform Channel を扱うときだけ参照する

## examples.md の内容

| 節 | 内容 |
|----|------|
| 1 | Clean Architecture の3レイヤーと依存ルール |
| 2 | UseCase パターン（Dart / Swift / Kotlin） |
| 3 | Repository パターン（Remote + Local） |
| 4 | Flutter: BLoC パターン |
| 5 | Flutter: Riverpod パターン |
| 6 | iOS: MVVM + Combine |
| 7 | Android: MVVM + ViewModel + Hilt |
| 8 | ディレクトリ構成テンプレート（Flutter / iOS / Android） |

状態管理の選び方は `state-management` スキル、新規プロジェクトの雛形は `app-scaffold` スキルを参照する。
