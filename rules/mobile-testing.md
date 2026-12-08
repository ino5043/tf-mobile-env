# Mobile Testing Rules

モバイルアプリのテスト戦略に関する必須ルール。品質を保証しつつ効率的なテストピラミッドを構築する。

テストコードの例（Unit / BLoC / Widget / Golden / Integration、iOS・Android、Fixture、カバレッジと CI の設定）は `~/.claude/skills/mobile-testing-patterns/examples.md` にある。テストを書くときに読む。TDD の進め方は `/mobile-tdd` と mobile-tdd-guide エージェントが担う。

---

## 1. テストピラミッド

| テスト種別 | 割合 | 実行速度 | テスト対象 |
|-----------|------|---------|-----------|
| **Unit** | 60% | 高速 (ms) | UseCase, Entity, Repository, Utility |
| **Widget / UI** | 25% | 中速 (100ms) | Widget 単体、画面コンポーネント |
| **Integration** | 10% | 低速 (s) | 画面遷移、API 結合、DB 操作 |
| **E2E** | 5% | 最低速 (10s+) | ユーザーシナリオ全体（実機、クリティカルフロー） |

## 2. 実装の原則

- AAA パターン（Arrange - Act - Assert）で書く
- テストは互いに独立させる。ほかのテストの結果や実行順に依存しない
- 非同期のテストでは、適切に `await` / `pump` / `pumpAndSettle` する
- テストデータは Fixture / Factory で管理する
- テストダブルを使い分ける

| 種別 | 用途 |
|------|------|
| Mock | メソッド呼び出しの検証 |
| Fake | 簡易的な代替実装（インメモリの Repository など） |
| Stub | 固定値を返す |

- Golden Test の基準画像は、UI を変えたら更新する
- アクセシビリティのガイドライン検証（`meetsGuideline`）を Widget Test に含める（`accessibility.md`）

## 3. カバレッジとエビデンス

- カバレッジは 80% 以上（`flutter test --coverage`）
- テスト結果（JUnit XML）とカバレッジレポートを CI の Artifact として保存する。失敗時も保存する（共通コアの `test-evidence.md`）

---

## チェックリスト

### テスト設計時
- [ ] テストピラミッドの比率（Unit 60%, Widget 25%, Integration 10%, E2E 5%）を意識しているか
- [ ] クリティカルなビジネスロジックに Unit Test があるか
- [ ] 主要な UI コンポーネントに Widget Test があるか
- [ ] ユーザーの主要フロー（ログイン、注文等）に E2E テストがあるか
- [ ] テストデータが Fixture / Factory パターンで管理されているか

### テスト実装時
- [ ] AAA パターン（Arrange-Act-Assert）に従っているか
- [ ] Mock / Fake を適切に使い分けているか
- [ ] 非同期テストで適切に await / pumpAndSettle しているか
- [ ] Golden Test の基準画像が最新か
- [ ] テストが独立して実行可能か（他テストに依存していないか）

### CI / CD 時
- [ ] テストカバレッジが 80% 以上か
- [ ] テスト結果を JUnit XML で出力しているか
- [ ] カバレッジレポートを Artifact としてアップロードしているか
- [ ] 主要デバイスでの Device Farm テストを実行しているか
- [ ] テスト失敗時に Artifact（スクリーンショット、ログ）を保存しているか
