---
name: mobile-offline-sync
description: Offline-first implementation examples - cache strategies, local storage selection, sync queue, conflict resolution, optimistic UI updates and network monitoring. Use when designing or implementing data fetching, persistence or sync.
---

# オフライン同期 パターン

オフラインファースト設計を実装するためのコード例。

常時読み込まれるルール `.claude/rules/offline-first.md` は、原則・基準・チェックリストだけを持つ。このスキルは、その原則を実装するときの具体例を提供する（TFSE-014）。

## 使い方

1. まず `.claude/rules/offline-first.md` の原則とチェックリストを確認する
2. 実装・レビューで具体例が必要になったら、同じフォルダの `examples.md` から該当する節を読む
3. Flutter のプロジェクトでは Dart の例を使う。Swift / Kotlin の例は、ネイティブ実装や Platform Channel を扱うときだけ参照する

## examples.md の内容

| 節 | 内容 |
|----|------|
| 1 | オフラインファースト設計原則（構成図） |
| 2 | キャッシュ戦略の実装（Cache First / Network First / Stale While Revalidate） |
| 3 | ローカルストレージの比較と drift (SQLite) の例 |
| 4 | 同期キューの設計と実装 |
| 5 | コンフリクト解決パターン |
| 6 | 楽観的 UI 更新とロールバック |
| 7 | ネットワーク状態の監視 |
