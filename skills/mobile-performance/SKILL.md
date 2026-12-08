---
name: mobile-performance
description: Mobile performance and battery optimization examples - location and network tuning, widget rebuild reduction, list and image optimization, isolates, memory leak prevention, background tasks and profiling tools. Use when optimizing or investigating performance, memory or battery issues.
---

# モバイル パフォーマンス

バッテリー消費とパフォーマンスを最適化するためのコード例と、プロファイリングの手引き。

常時読み込まれるルール `.claude/rules/battery-performance.md` は、原則・基準・チェックリストだけを持つ。このスキルは、その原則を実装するときの具体例を提供する（TFSE-014）。

## 使い方

1. まず `.claude/rules/battery-performance.md` の原則とチェックリストを確認する
2. 実装・レビューで具体例が必要になったら、同じフォルダの `examples.md` から該当する節を読む
3. Flutter のプロジェクトでは Dart の例を使う。Swift / Kotlin の例は、ネイティブ実装や Platform Channel を扱うときだけ参照する

## examples.md の内容

| 節 | 内容 |
|----|------|
| 1 | パフォーマンスバジェット |
| 2 | バッテリー消費の主要因と対策（位置情報、ネットワーク） |
| 3 | Flutter パフォーマンス最適化（リビルド、リスト、画像、Isolate） |
| 4 | メモリリーク検出パターン |
| 5 | バックグラウンド処理（BGTaskScheduler / WorkManager / workmanager） |
| 6 | プロファイリングツール（Flutter DevTools / Instruments / Android Profiler） |
