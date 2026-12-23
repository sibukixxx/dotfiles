# ai-rules/ - AI Agent 共有ルール

## 概要

`.claude/rules/` に格納されたルールをソースとし、各AIコーディングツール向けの
設定ファイルを生成する。ルールの実体は `.claude/rules/core/` にあり、
このディレクトリには生成スクリプトと出力ファイルを置く。

## 対応ツール

| ツール | 設定ファイル | 配置先 |
|--------|-------------|--------|
| Claude Code | `.claude/rules/` | `~/.claude/rules/` (global) |
| Cursor | `.cursorrules` | プロジェクトルート |
| GitHub Copilot | `.github/copilot-instructions.md` | プロジェクトルート |
| Cline | `.clinerules` | プロジェクトルート |
| Windsurf | `.windsurfrules` | プロジェクトルート |
| Aider | `.aider.conf.yml` | プロジェクトルート |

## 使い方

```bash
# プロジェクトルートで実行 → 各ツール向けファイルを生成
make ai-rules

# 特定のプロジェクトに配置
cp ai-rules/generated/.cursorrules /path/to/project/
cp ai-rules/generated/.github/copilot-instructions.md /path/to/project/.github/
```

## UI ガイドラインをリポジトリに置く

`~/.claude/rules/` を読まないエージェント(Codex、Cursor、クラウド実行)にも使わせるリポジトリには、
正本の `ui.md` からフロントマターを除いたコピーを置き、`AGENTS.md` の UI の項目から参照する。
コピーは編集せず、そのリポジトリ固有の内容は `AGENTS.md` に書く。正本を変えたら同じコマンドで更新する。

```bash
sed '1,/^---$/d' .claude/rules/core/ui.md | sed '1{/^$/d;}' > /path/to/project/docs/ui-guidelines.md
```

## ルールのソース (Single Source of Truth)

`.claude/rules/core/` 以下のファイルが正本:

- `design.md` - 設計原則 (SOLID, YAGNI, 命名規則)
- `ui.md` - UI ガイドライン (文言、レイアウト、動作、一貫性。`make ai-rules` の生成対象外)
- `tdd.md` - TDD ルール (Red→Green→Refactor)
- `testing.md` - テスト共通ルール
- `security.md` - セキュリティチェックリスト
- `commit.md` - コミット規約
- `ai-agent-o11y.md` - AI Agent Observability
- `references/` - テストダブル、テスト命名規則
