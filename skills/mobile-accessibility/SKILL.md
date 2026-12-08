---
name: mobile-accessibility
description: Accessibility implementation examples for mobile UI - Semantics and screen reader labels, contrast, touch targets, font scaling, focus order, reduced motion and accessibility tests (WCAG 2.1 AA). Use when building or reviewing screens and widgets.
---

# モバイル アクセシビリティ

WCAG 2.1 AA に沿ったアクセシビリティ対応のコード例。

常時読み込まれるルール `.claude/rules/accessibility.md` は、原則・基準・チェックリストだけを持つ。このスキルは、その原則を実装するときの具体例を提供する（TFSE-014）。

## 使い方

1. まず `.claude/rules/accessibility.md` の原則とチェックリストを確認する
2. 実装・レビューで具体例が必要になったら、同じフォルダの `examples.md` から該当する節を読む
3. Flutter のプロジェクトでは Dart の例を使う。Swift / Kotlin の例は、ネイティブ実装や Platform Channel を扱うときだけ参照する

## examples.md の内容

| 節 | 内容 |
|----|------|
| 1 | スクリーンリーダー対応（Flutter Semantics / iOS / Android） |
| 2 | カラーコントラスト、色だけに依存しない情報伝達 |
| 3 | タッチターゲットサイズと間隔 |
| 4 | フォントスケーリング対応 |
| 5 | ナビゲーション順序の制御 |
| 6 | アクセシビリティテスト（手動ツール、`meetsGuideline` による自動テスト） |
| 7 | モーション・アニメーション配慮 |
