# CLAUDE.md — tf-mobile-env

## Project Overview

モバイルアプリ開発向けの Claude Code 標準環境パッケージ。
tf-standard-env（共通コア）の上に、モバイル固有のエージェント・ルール・スキル・コマンドを追加する。

## Prerequisites

- tf-standard-env >= 2.0.0 がインストール済みであること

## Install

```bash
# 共通コアが未インストールの場合
cd ../10_tf-standard-env && npm run install:env

# モバイルパッケージをインストール（agents / commands / skills を ~/.claude/ に配置）
npm run install:env

# プロジェクトに CLAUDE.md を初期化し、ルールを <project>/.claude/rules/ に配置
npm run install:env -- --project /path/to/mobile-project
```

> **ルールはプロジェクト単位で配布します**（TFSE-009）。
> `npm run install:env` だけでは領域ルールは読み込まれません。対象プロジェクトごとに `--project` を実行してください。
> 旧方式で `~/.claude/rules/` に入った領域ルールは、`npm run install:env` 実行時に自動で削除されます。

インストーラは、配布したファイルを `~/.claude/.tfse/tf-mobile-env.json` に記録します（TFSE-013）。

- このパッケージが配らなくなったファイルは、次のインストールで `~/.claude/` からも削除されます。自分で編集したファイルは削除されず、警告が表示されます。
- `npm run install:env -- --uninstall` は、記録に載っているファイルだけを削除します。共通コアやほかのパッケージのファイルは残ります。`--dry-run` を付けると、削除されるファイルの確認だけを行います。
- `scripts/lib/` の 2 ファイルは、tf-standard-env の同名ファイルのコピーです。直すときは tf-standard-env 側を直してからコピーし直します。
- インストーラのテストは `npm test` で実行します。一時フォルダを使うので、実際の `~/.claude/` は変更しません。

## Components

| カテゴリ | 数 | 内容 |
|---------|---|------|
| Agents | 5 | mobile-architect, ui-ux-reviewer, platform-bridge, release-manager, mobile-tdd-guide |
| Rules | 7 | mobile-architecture, responsive-design, offline-first, mobile-security, accessibility, battery-performance, mobile-testing |
| Skills | 13 | store-submission, deeplink-setup, push-notification, state-management, ci-mobile, app-scaffold, mobile-architecture-patterns, mobile-security-patterns, mobile-accessibility, mobile-offline-sync, mobile-testing-patterns, mobile-responsive-layout, mobile-performance |
| Commands | 4 | /mobile-review, /store-check, /device-matrix, /mobile-tdd |

ルールはプロジェクトの全セッションで常時読み込まれるため、原則・基準・チェックリストに絞っています（TFSE-014）。コード例は、対応するスキルの `examples.md` にあります。ルールの冒頭に、その場所が書かれています。

| ルール | コード例のあるスキル |
|--------|---------------------|
| mobile-architecture | mobile-architecture-patterns |
| mobile-security | mobile-security-patterns |
| accessibility | mobile-accessibility |
| offline-first | mobile-offline-sync |
| mobile-testing | mobile-testing-patterns |
| responsive-design | mobile-responsive-layout |
| battery-performance | mobile-performance |

ストアガイドラインは、リリース時にしか使わないためルールから外し、`store-submission` スキルの `store-guidelines.md` に置いています。

ルールが指すコード例は `~/.claude/skills/` にあるため、`--project` だけでなく、`npm run install:env`（グローバル）も実行してください。

## Key Principles

1. **Clean Architecture**: Presentation → Domain → Data のレイヤー分離
2. **Flutter First**: クロスプラットフォーム開発を最優先
3. **アクセシビリティ**: VoiceOver/TalkBack 対応を標準化
4. **オフラインファースト**: ネットワーク不達時でも基本機能が動作

## Architecture

共通コア（tf-standard-env）から継承:
- SOLID, OOP, DDD 基本概念
- git-workflow, ADR, tradeoffs
- error-handling, security, observability

モバイル固有で追加:
- MVVM / Clean Architecture / BLoC パターン
- レスポンシブ UI 設計
- モバイルセキュリティ（Keychain, Keystore）
- ストアガイドライン準拠
