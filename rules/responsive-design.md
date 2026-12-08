# Responsive Design Rules

モバイルアプリのレスポンシブ UI 設計に関する必須ルール。多様な画面サイズ・デバイスに適応する UI を構築する。

コード例（ブレークポイント判定、Adaptive レイアウト、SafeArea、折りたたみ端末、向き対応、グリッド）は `~/.claude/skills/mobile-responsive-layout/examples.md` にある。画面を実装・レビューするときに読む。

---

## 1. Responsive と Adaptive

| 概念 | 定義 | 使う場面 |
|------|------|---------|
| **Responsive** | 同じレイアウトが画面サイズに応じて伸縮する | フォーム、リスト、カード |
| **Adaptive** | 画面サイズに応じて別のレイアウトに切り替える | Phone → Tablet での2ペイン化、ナビゲーションの変更 |

## 2. ブレークポイント

| カテゴリ | 幅 (dp/pt) | デバイス例 |
|---------|-----------|-----------|
| **Compact** | < 600 | Phone（縦） |
| **Medium** | 600 - 839 | Tablet（縦）、Foldable（展開） |
| **Expanded** | >= 840 | Tablet（横）、Desktop |

ナビゲーションは画面サイズに合わせる（BottomNav → NavigationRail → Drawer）。

## 3. 実装の原則

- システム UI 領域（ノッチ、Dynamic Island、ナビゲーションバー）を `SafeArea` で避ける。`Scaffold` の `AppBar` があるときは上側を二重に取らない
- 親のサイズに応じたレイアウトには `LayoutBuilder` を使う
- 画面サイズの取得には `MediaQuery.sizeOf(context)` を使う（`MediaQuery.of(context).size` は使わない。Flutter 3.10+）
- 縦・横の向きの変更でレイアウトが崩れないようにする
- フォントスケーリングを無効化しない。レイアウト保護のために上限を置く場合は 1.5 倍までとする
- 固定幅の要素には `maxWidth` を併記する。ハードコードしたサイズ値を最小限にする
- パディングとコンテンツの最大幅を、ブレークポイントに応じて変える
- 折りたたみ端末では、ヒンジ領域にコンテンツを置かない

---

## チェックリスト

### 新規画面作成時
- [ ] ブレークポイント（Compact / Medium / Expanded）に応じたレイアウトを検討したか
- [ ] SafeArea を適切に適用しているか
- [ ] 向きの変更（Portrait / Landscape）でレイアウトが崩れないか
- [ ] フォントスケーリング（最大1.5倍）でレイアウトが崩れないか
- [ ] タッチターゲットサイズが最小 44x44pt / 48x48dp 以上か
- [ ] 固定幅の要素に maxWidth を併記しているか

### Tablet / Foldable 対応時
- [ ] Adaptive レイアウト（2ペイン等）を実装しているか
- [ ] 折りたたみ端末のヒンジ領域にコンテンツが被らないか
- [ ] ナビゲーションパターンが画面サイズに適応しているか（BottomNav → NavigationRail → Drawer）

### レビュー時
- [ ] MediaQuery.of(context).size ではなく MediaQuery.sizeOf(context) を使用しているか（Flutter 3.10+）
- [ ] LayoutBuilder を使用して親のサイズに応じたレイアウトを実装しているか
- [ ] ハードコードされたサイズ値が最小限か
- [ ] パディング・マージンがレスポンシブに調整されているか
