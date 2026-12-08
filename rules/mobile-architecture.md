# Mobile Architecture Rules

モバイルアプリケーションのアーキテクチャ設計に関する必須ルール。Flutter / iOS / Android プロジェクトに適用する。

コード例（UseCase、Repository、BLoC / Riverpod / MVVM、ディレクトリ構成）は `~/.claude/skills/mobile-architecture-patterns/examples.md` にある。設計・実装・レビューで具体例が必要なときに読む。

---

## 1. Clean Architecture の3レイヤー

| レイヤー | 責務 | 含まれるもの | 依存先 |
|---------|------|-------------|--------|
| **Presentation** | UI 表示と入力処理 | Widget, Screen, BLoC / ViewModel | Domain のみ |
| **Domain** | ビジネスロジック | UseCase, Entity, Repository Interface | なし（最内層） |
| **Data** | データ取得・永続化 | Repository Impl, DataSource, DTO, Mapper | Domain のみ |

### 依存ルール（CRITICAL）

```
Presentation → Domain ✅
Data → Domain ✅
Domain → Presentation ❌ 絶対禁止
Domain → Data ❌ 絶対禁止
Presentation → Data ❌ 禁止（Domain 経由で利用）
```

Domain Layer はフレームワークに依存しない（`package:flutter/...` などを import しない）。

---

## 2. 構成要素の原則

| 構成要素 | 原則 |
|---------|------|
| UseCase | 1 UseCase = 1 ビジネスロジック。Domain Layer に置く。取得・作成・取消を1クラスにまとめない |
| Repository | インターフェースは Domain Layer、実装は Data Layer。Remote と Local のデータソースを抽象化する |
| DTO と Entity | 分離し、Mapper で変換する。DTO を Presentation に渡さない |
| 状態管理 | 単方向データフローにする（BLoC なら Event → BLoC → State）。パターン（BLoC / Riverpod / MVVM）はプロジェクト内で統一する |

---

## 3. ディレクトリ構成

機能別（feature-first）に分け、各機能の下に `domain/`、`data/`、`presentation/` を置く。共通部品は `core/`、依存性注入の設定は `di/` に置く。

---

## チェックリスト

### アーキテクチャ設計時
- [ ] 3レイヤー（Presentation, Domain, Data）に分離しているか
- [ ] 依存の方向は内側にのみ向いているか（Domain が最内層）
- [ ] Domain Layer にフレームワーク固有のコードが含まれていないか
- [ ] UseCase は1つの責務のみを持っているか
- [ ] Repository インターフェースは Domain Layer に配置されているか
- [ ] Repository 実装は Data Layer に配置されているか

### コードレビュー時
- [ ] Presentation Layer から直接 DataSource にアクセスしていないか
- [ ] Domain Layer に import 'package:flutter/...' 等がないか
- [ ] UseCase が複数のビジネスロジックを混在させていないか
- [ ] DTO と Entity が適切に分離されているか（Mapper が存在するか）
- [ ] ディレクトリ構成がテンプレートに従っているか（テンプレートは `mobile-architecture-patterns` スキルの `examples.md` 8 節）
- [ ] 状態管理パターン（BLoC / Riverpod / MVVM）が統一されているか
