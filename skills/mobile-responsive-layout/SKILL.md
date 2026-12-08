---
name: mobile-responsive-layout
description: Responsive and adaptive layout examples - breakpoints, LayoutBuilder, SafeArea, foldables, orientation, font scaling and responsive grids for Flutter, iOS and Android. Use when building or reviewing screens for multiple screen sizes.
---

# レスポンシブ レイアウト

多様な画面サイズに対応するレイアウトのコード例。

常時読み込まれるルール `.claude/rules/responsive-design.md` は、原則・基準・チェックリストだけを持つ。このスキルは、その原則を実装するときの具体例を提供する（TFSE-014）。

## 使い方

1. まず `.claude/rules/responsive-design.md` の原則とチェックリストを確認する
2. 実装・レビューで具体例が必要になったら、同じフォルダの `examples.md` から該当する節を読む
3. Flutter のプロジェクトでは Dart の例を使う。Swift / Kotlin の例は、ネイティブ実装や Platform Channel を扱うときだけ参照する

## examples.md の内容

| 節 | 内容 |
|----|------|
| 1 | Adaptive と Responsive の違い |
| 2 | 画面サイズ分類と判定（Flutter / iOS Size Classes / Android Window Size Classes） |
| 3 | セーフエリア対応 |
| 4 | 折りたたみ端末対応 |
| 5 | 向き対応（Portrait / Landscape） |
| 6 | フォントスケーリング |
| 7 | レスポンシブグリッド |
| 8 | パディング・最大幅の可変化 |
